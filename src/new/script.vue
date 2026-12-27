<script setup lang="ts">
import { computed, onUnmounted, ref, watch } from 'vue';
import {
  GROK_1_SHAPES,
  PROFILE_SAMPLES,
  radiiToSvgPath,
  type Grok1ShapeId,
} from '../bot/grok1Shapes';

const props = withDefaults(
  defineProps<{
    modelValue?: Grok1ShapeId;
    color?: string;
    size?: number;
    showPicker?: boolean;
  }>(),
  {
    modelValue: 'heartChubby',
    color: '#0a0a0c', // Bloub's measured 'encre' black
    size: 160,
    showPicker: true,
  }
);

const emit = defineEmits<{
  (e: 'update:modelValue', value: Grok1ShapeId): void;
}>();

const activeId = ref<Grok1ShapeId>(props.modelValue);
const currentRadii = ref<number[]>([...GROK_1_SHAPES[props.modelValue].radii]);
const currentEyeScale = ref<number>(GROK_1_SHAPES[props.modelValue].eyeScale ?? 1);
const currentEyeOffsetY = ref<number>(GROK_1_SHAPES[props.modelValue].eyeOffsetY ?? 0);

let rafId: number | null = null;

function morphTo(nextId: Grok1ShapeId) {
  const target = GROK_1_SHAPES[nextId];
  const startRadii = [...currentRadii.value];
  const startScale = currentEyeScale.value;
  const startOffsetY = currentEyeOffsetY.value;

  const targetScale = target.eyeScale ?? 1;
  const targetOffsetY = target.eyeOffsetY ?? 0;

  if (rafId !== null) cancelAnimationFrame(rafId);

  const duration = 320; // Exponential ease-out matching Bloub's non-overshooting transitions
  const startTime = performance.now();

  const step = (now: number) => {
    const rawT = Math.min(1, (now - startTime) / duration);
    const ease = 1 - Math.pow(1 - rawT, 3.5);

    const next = new Array<number>(PROFILE_SAMPLES);
    for (let i = 0; i < PROFILE_SAMPLES; i++) {
      next[i] = startRadii[i] + (target.radii[i] - startRadii[i]) * ease;
    }
    currentRadii.value = next;
    currentEyeScale.value = startScale + (targetScale - startScale) * ease;
    currentEyeOffsetY.value = startOffsetY + (targetOffsetY - startOffsetY) * ease;

    if (rawT < 1) {
      rafId = requestAnimationFrame(step);
    } else {
      rafId = null;
    }
  };

  rafId = requestAnimationFrame(step);
}

watch(
  () => props.modelValue,
  (val) => {
    if (val && val !== activeId.value) {
      activeId.value = val;
      morphTo(val);
    }
  }
);

function selectShape(id: Grok1ShapeId) {
  activeId.value = id;
  emit('update:modelValue', id);
  morphTo(id);
}

const activeSpec = computed(() => GROK_1_SHAPES[activeId.value]);
const resolvedColor = computed(() => activeSpec.value.pinnedColor ?? props.color);
const bodyPath = computed(() => radiiToSvgPath(currentRadii.value));
const shapeList = computed(() => Object.values(GROK_1_SHAPES));

onUnmounted(() => {
  if (rafId !== null) cancelAnimationFrame(rafId);
});
</script>

<template>
  <div class="bloub-grok1-wrapper">
    <svg
      :width="size"
      :height="size"
      viewBox="-54 -54 108 108"
      role="img"
      :aria-label="activeSpec.label"
    >
      <defs>
        <mask :id="`bloub-eyes-${activeId}`">
          <rect x="-54" y="-54" width="108" height="108" fill="white" />
          <!-- Bloub's measured eye capsules leaning ~26° off vertical with radial eye-fit -->
          <g
            :transform="`translate(0, ${currentEyeOffsetY.toFixed(2)}) scale(${currentEyeScale.toFixed(3)})`"
          >
            <rect
              x="-14.2"
              y="-9.6"
              width="6.4"
              height="18.8"
              rx="3.2"
              fill="black"
              transform="rotate(-26 -11 0)"
            />
            <rect
              x="7.8"
              y="-9.6"
              width="6.4"
              height="18.8"
              rx="3.2"
              fill="black"
              transform="rotate(-26 11 0)"
            />
          </g>
        </mask>
      </defs>

      <path
        :d="bodyPath"
        :fill="resolvedColor"
        :mask="`url(#bloub-eyes-${activeId})`"
      />
    </svg>

    <div v-if="showPicker" class="shape-grid">
      <button
        v-for="item in shapeList"
        :key="item.id"
        type="button"
        class="shape-btn"
        :class="{ active: item.id === activeId }"
        @click="selectShape(item.id)"
      >
        <svg width="32" height="32" viewBox="-52 -52 104 104">
          <path :d="radiiToSvgPath(item.radii)" :fill="item.pinnedColor ?? color" />
        </svg>
        <span>{{ item.label }}</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.bloub-grok1-wrapper {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
.shape-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.5rem;
}
.shape-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
  padding: 0.5rem;
  border: 1px solid #d4d4d8;
  border-radius: 0.625rem;
  background: #ffffff;
  cursor: pointer;
  font-size: 0.75rem;
}
.shape-btn.active {
  border-color: #0a0a0c;
  background: #f4f4f5;
  font-weight: 600;
}
</style>
