export const PROFILE_SAMPLES = 64;
export const BASE_RADIUS = 38;

export type Grok1ShapeId =
  | 'sphere'
  | 'capsule'
  | 'heartChubby'
  | 'star6'
  | 'starFlower'
  | 'cloud'
  | 'droplet'
  | 'pumpkin';

export interface Grok1ShapeSpec {
  id: Grok1ShapeId;
  label: string;
  pinnedColor?: string;
  eyeScale?: number;
  eyeOffsetY?: number;
  radii: number[];
}

/**
 * Samples a closed polar radius function r(theta) across 64 uniform angles,
 * normalized so the average radius matches Bloub's BASE_RADIUS (38).
 */
function samplePolar(fn: (theta: number) => number, targetRadius = BASE_RADIUS): number[] {
  const raw: number[] = [];
  let sum = 0;
  for (let i = 0; i < PROFILE_SAMPLES; i++) {
    const theta = (i / PROFILE_SAMPLES) * Math.PI * 2;
    const r = Math.max(4, fn(theta));
    raw.push(r);
    sum += r;
  }
  const scale = targetRadius / (sum / PROFILE_SAMPLES);
  return raw.map((r) => Number((r * scale).toFixed(3)));
}

/**
 * Ray-casts from origin (0,0) at angle theta against a dense closed polygon
 * so non-polar silhouettes (like heartChubby) map 1:1 to Bloub's 64 rays.
 */
function profileFromPolygon(points: Array<[number, number]>, targetRadius = BASE_RADIUS): number[] {
  const radii: number[] = [];
  let sum = 0;

  for (let i = 0; i < PROFILE_SAMPLES; i++) {
    const theta = (i / PROFILE_SAMPLES) * Math.PI * 2;
    const dx = Math.cos(theta);
    const dy = Math.sin(theta);
    let bestT = targetRadius;

    for (let j = 0; j < points.length; j++) {
      const [x1, y1] = points[j];
      const [x2, y2] = points[(j + 1) % points.length];
      const vx = x2 - x1;
      const vy = y2 - y1;
      const denom = dx * vy - dy * vx;
      if (Math.abs(denom) < 1e-9) continue;

      const t = (x1 * vy - y1 * vx) / denom;
      const u = (x1 * dy - y1 * dx) / denom;
      if (t > 0 && u >= 0 && u <= 1) {
        bestT = t;
        break;
      }
    }
    radii.push(bestT);
    sum += bestT;
  }

  const scale = targetRadius / (sum / PROFILE_SAMPLES);
  return radii.map((r) => Number((r * scale).toFixed(3)));
}

function buildChubbyHeartPolygon(steps = 256): Array<[number, number]> {
  const pts: Array<[number, number]> = [];
  for (let i = 0; i < steps; i++) {
    const t = (i / steps) * Math.PI * 2;
    // Parametric chubby heart curve matching Grok Bot 1.0's rounded silhouette
    const x = 16 * Math.pow(Math.sin(t), 3);
    const y = -(13 * Math.cos(t) - 4.2 * Math.cos(2 * t) - 1.6 * Math.cos(3 * t) - 0.5 * Math.cos(4 * t));
    // Soften the bottom tip & top cleft slightly for vinyl-toy roundness
    pts.push([x, y + 1.8]);
  }
  return pts;
}

export const GROK_1_SHAPES: Record<Grok1ShapeId, Grok1ShapeSpec> = {
  sphere: {
    id: 'sphere',
    label: 'Sphere (Blob)',
    radii: samplePolar(() => 1),
  },
  capsule: {
    id: 'capsule',
    label: 'Capsule',
    eyeScale: 0.9,
    radii: samplePolar((theta) => {
      // Superellipse elongated horizontally (a = 1.24, b = 0.82, n = 3.2)
      const a = 1.24;
      const b = 0.82;
      const n = 3.2;
      const c = Math.pow(Math.abs(Math.cos(theta) / a), n);
      const s = Math.pow(Math.abs(Math.sin(theta) / b), n);
      return 1 / Math.pow(c + s, 1 / n);
    }),
  },
  heartChubby: {
    id: 'heartChubby',
    label: 'Chubby Heart',
    eyeScale: 0.86,
    eyeOffsetY: -1.5,
    radii: profileFromPolygon(buildChubbyHeartPolygon()),
  },
  star6: {
    id: 'star6',
    label: '6-Point Star',
    eyeScale: 0.82,
    radii: samplePolar((theta) => {
      // Rounded 6-lobe star aligned with vertical symmetry
      return 1 + 0.19 * Math.cos(6 * (theta - Math.PI / 2));
    }),
  },
  starFlower: {
    id: 'starFlower',
    label: 'Star Flower',
    eyeScale: 0.85,
    radii: samplePolar((theta) => {
      // 5-petal soft flower silhouette
      return 1 + 0.16 * Math.cos(5 * (theta - Math.PI / 2));
    }),
  },
  cloud: {
    id: 'cloud',
    label: 'Cloud',
    eyeScale: 0.88,
    eyeOffsetY: 1.0,
    radii: samplePolar((theta) => {
      // Asymmetric 5-bump fluffy cloud profile
      return (
        1 +
        0.11 * Math.cos(5 * theta + 0.4) +
        0.05 * Math.sin(3 * theta - 0.6)
      );
    }),
  },
  droplet: {
    id: 'droplet',
    label: 'Droplet',
    eyeScale: 0.88,
    eyeOffsetY: 3.0,
    radii: samplePolar((theta) => {
      // Tapered top (-PI/2) and rounded heavy base (+PI/2)
      const sin = Math.sin(theta);
      const cos = Math.cos(theta);
      const topPinch = sin < 0 ? 1 - 0.22 * Math.pow(-sin, 2.4) * Math.pow(Math.abs(cos), 0.7) : 1;
      const bottomBulge = sin > 0 ? 1 + 0.12 * Math.pow(sin, 1.5) : 1 + 0.14 * Math.pow(-sin, 3);
      return topPinch * bottomBulge;
    }),
  },
  pumpkin: {
    id: 'pumpkin',
    label: 'Pumpkin',
    pinnedColor: '#FF6700', // Pinned orange per Grok Bot 1.0 rules
    eyeScale: 0.86,
    eyeOffsetY: 1.5,
    radii: samplePolar((theta) => {
      // Wide ribbed squash body with subtle top stem bump at -PI/2
      const rx = 1.15;
      const ry = 0.88;
      const baseOval = 1 / Math.hypot(Math.cos(theta) / rx, Math.sin(theta) / ry);
      const ribs = 1 + 0.045 * Math.cos(6 * theta);
      const stemAngleDiff = Math.atan2(Math.sin(theta + Math.PI / 2), Math.cos(theta + Math.PI / 2));
      const stem = Math.exp(-Math.pow(stemAngleDiff / 0.16, 2)) * 0.18;
      return baseOval * ribs + stem;
    }),
  },
};

/**
 * Converts a 64-sample radial array into a smooth closed Catmull-Rom SVG path,
 * matching Bloub's silhouette renderer.
 */
export function radiiToSvgPath(radii: number[], tension = 0.5): string {
  const n = radii.length;
  const pts = radii.map((r, i) => {
    const a = (i / n) * Math.PI * 2;
    return [Math.cos(a) * r, Math.sin(a) * r] as const;
  });

  let d = `M ${pts[0][0].toFixed(2)} ${pts[0][1].toFixed(2)}`;
  for (let i = 0; i < n; i++) {
    const p0 = pts[(i - 1 + n) % n];
    const p1 = pts[i];
    const p2 = pts[(i + 1) % n];
    const p3 = pts[(i + 2) % n];

    const cp1x = p1[0] + ((p2[0] - p0[0]) / 6) * tension * 2;
    const cp1y = p1[1] + ((p2[1] - p0[1]) / 6) * tension * 2;
    const cp2x = p2[0] - ((p3[0] - p1[0]) / 6) * tension * 2;
    const cp2y = p2[1] - ((p3[1] - p1[1]) / 6) * tension * 2;

    d += ` C ${cp1x.toFixed(2)} ${cp1y.toFixed(2)}, ${cp2x.toFixed(2)} ${cp2y.toFixed(2)}, ${p2[0].toFixed(2)} ${p2[1].toFixed(2)}`;
  }
  return `${d} Z`;
}
