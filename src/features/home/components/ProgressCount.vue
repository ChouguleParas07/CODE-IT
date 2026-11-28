<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import gsap from "gsap";
import { aboutProgress } from "../../../animations/transitions/about";
import { t } from "../../../i18n/utils/translate";

const progressPercentage = ref(0);

const tick = () => {
  const newValue = Math.round(aboutProgress.value * 1000) / 10;
  if (newValue !== progressPercentage.value) {
    progressPercentage.value = newValue;
  }
};

onMounted(() => {
  gsap.ticker.add(tick);
});

onBeforeUnmount(() => {
  gsap.ticker.remove(tick);
});
</script>

<template>
  <div class="progress-count grid">
    <span class="progress-count-label">{{ t("hud-scan-label") }}</span>
    <div class="progress-count-bar">
      <div class="progress-count-bar-fill" :style="{ width: `${progressPercentage}%` }"></div>
    </div>
    <p class="progress-count-percentage">{{ Math.round(progressPercentage) }}%</p>
  </div>
</template>

<style scoped lang="scss">
.progress-count {
  font-size: var(--font-size-xs);
  font-weight: 700;
  color: var(--color-text-cyan-400);
  font-family: "ProFontWindows";
  text-align: center;
  align-items: center;
  height: var(--count-height);
  will-change: transform, opacity;
  padding: 0 var(--space-sm);

  @include mixins.landscape {
    display: none;
  }

  &-label {
    grid-column: 1 / 3;
    font-size: 11px;
    letter-spacing: 0.1em;
    color: #7ee8ff;
    white-space: nowrap;
  }

  &-bar {
    width: 100%;
    height: 4px;
    border-radius: 999px;
    grid-column: 3 / 11;
    background-color: rgba(0, 82, 145, 0.45);
    border: 1px solid rgba(52, 191, 255, 0.35);
    overflow: hidden;

    &-fill {
      background: linear-gradient(90deg, var(--color-cyan-500), #7ee8ff);
      height: 100%;
      border-radius: 999px;
      box-shadow: 0 0 10px rgba(52, 191, 255, 0.8);
    }
  }

  &-percentage {
    grid-column: 11 / 13;
    white-space: nowrap;
    color: #e1f5ff;
  }
}
</style>
