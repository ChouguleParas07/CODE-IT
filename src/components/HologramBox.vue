<script setup lang="ts">
import { computed, ref, useSlots } from "vue";

const wrapperRef = ref<HTMLDivElement | null>(null);
const flashRef = ref<HTMLDivElement | null>(null);
defineExpose({ wrapperRef, flashRef });

const props = defineProps<{
  footer?: boolean;
  compact?: boolean;
}>();

const slots = useSlots();
const classes = computed(() => [
  "hologram-box",
  {
    "hologram-box-has-title": !!slots.title,
    "hologram-box-compact": !!props.compact,
  },
]);
</script>

<template>
  <div :class="classes" ref="wrapperRef">
    <div class="hologram-box-header" v-if="slots.title">
      <div class="hologram-box-header-content">
        <span class="hologram-box-header-dot" aria-hidden="true"></span>
        <h2 class="hologram-box-header-title">
          <slot name="title"></slot>
        </h2>
      </div>
      <div class="hologram-box-curve">
        <svg viewBox="0 0 36 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="hologram-box-curve-svg">
          <path d="M35 23C18.5 23 19.5 1 2 1H0V24H36V23H35Z" class="hologram-box-curve-fill" />
          <path
            d="M0 1H2C19.5 1 18.5 23 35 23H36"
            vector-effect="non-scaling-stroke"
            class="hologram-box-curve-path"
          />
        </svg>
      </div>
      <div class="hologram-box-header-notch-right">
        <div v-if="slots.badge" class="hologram-box-header-badge">
          <slot name="badge"></slot>
        </div>
      </div>
    </div>

    <div class="hologram-box-content">
      <div class="hologram-box-scanlines" aria-hidden="true"></div>
      <div class="hologram-box-shimmer" aria-hidden="true"></div>
      <div ref="flashRef" class="hologram-box-flash" aria-hidden="true"></div>
      <span class="hologram-box-corner hologram-box-corner-bl" aria-hidden="true"></span>
      <span class="hologram-box-corner hologram-box-corner-br" aria-hidden="true"></span>
      <div class="hologram-box-inner">
        <slot></slot>
      </div>
    </div>

    <div class="hologram-box-footer" v-if="props.footer" aria-hidden="true">
      <svg class="hologram-box-footer-svg" viewBox="0 0 255 13" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path
          d="M0.257324 0.428772L14.3995 8.91406C18.1502 11.1645 23.2373 12.4288 28.5416 12.4288H225.973C231.277 12.4288 236.364 11.1645 240.115 8.91405L254.257 0.428772"
          class="hologram-box-footer-path"
          vector-effect="non-scaling-stroke"
        />
      </svg>
    </div>
  </div>
</template>

<style scoped lang="scss">
.hologram-box {
  --holo-bg-top: rgba(0, 48, 120, 0.84);
  --holo-bg-mid: rgba(0, 34, 96, 0.74);
  --holo-bg-bottom: rgba(0, 74, 145, 0.62);
  --holo-border: var(--color-cyan-400);
  --holo-glow: rgba(52, 191, 255, 0.22);

  position: relative;
  isolation: isolate;
  will-change: clip-path, transform, opacity;
  filter: drop-shadow(0 10px 28px rgba(0, 14, 48, 0.55)) drop-shadow(0 0 12px var(--holo-glow));

  &-content {
    position: relative;
    width: 100%;
    overflow: hidden;
    border: var(--stroke-md) solid var(--holo-border);
    border-radius: var(--radius-md);
    background: linear-gradient(170deg, var(--holo-bg-top) 0%, var(--holo-bg-mid) 55%, var(--holo-bg-bottom) 100%);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    box-shadow:
      inset 0 1px 0 rgba(186, 233, 255, 0.2),
      inset 0 0 22px rgba(0, 162, 255, 0.14);
    font-size: var(--font-size-md);
    line-height: var(--line-height-copy);
    padding: var(--space-sm) var(--space-md);
  }

  &-has-title &-content {
    border-radius: 0 0 var(--radius-md) var(--radius-md);
    border-top-width: 0;
    padding-top: var(--space-xs);
  }

  &-compact &-content {
    padding: var(--space-xs) var(--space-sm);

    @media (orientation: landscape) and (min-height: 680px) {
      padding: var(--space-sm) var(--space-md);
    }
  }

  &-has-title.hologram-box-compact &-content {
    padding-top: var(--space-xxs);

    @media (orientation: landscape) and (min-height: 680px) {
      padding-top: var(--space-xs);
    }
  }

  &-inner {
    position: relative;
    z-index: 2;
  }

  &-scanlines {
    position: absolute;
    inset: 0;
    z-index: 1;
    pointer-events: none;
    background: repeating-linear-gradient(
      to bottom,
      rgba(52, 191, 255, 0.055) 0px,
      rgba(52, 191, 255, 0.055) 1px,
      transparent 1px,
      transparent 4px
    );
    opacity: 0.7;
  }

  &-shimmer {
    position: absolute;
    inset: -120% 0 auto 0;
    height: 75%;
    z-index: 1;
    pointer-events: none;
    background: linear-gradient(
      to bottom,
      transparent 0%,
      rgba(52, 191, 255, 0.08) 50%,
      rgba(186, 233, 255, 0.14) 55%,
      transparent 100%
    );
    animation: holo-ambient-sweep 6.5s ease-in-out infinite;
  }

  &-flash {
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    height: 44%;
    z-index: 3;
    pointer-events: none;
    opacity: 0;
    background: linear-gradient(
      to bottom,
      transparent 0%,
      rgba(52, 191, 255, 0.32) 55%,
      rgba(225, 245, 255, 0.65) 85%,
      transparent 100%
    );
  }

  &-corner {
    position: absolute;
    width: 8px;
    height: 8px;
    z-index: 2;
    pointer-events: none;
    opacity: 0.85;

    &-bl {
      left: 5px;
      bottom: 5px;
      border-left: 1.5px solid rgba(186, 233, 255, 0.75);
      border-bottom: 1.5px solid rgba(186, 233, 255, 0.75);
      border-bottom-left-radius: 3px;
    }

    &-br {
      right: 5px;
      bottom: 5px;
      border-right: 1.5px solid rgba(186, 233, 255, 0.75);
      border-bottom: 1.5px solid rgba(186, 233, 255, 0.75);
      border-bottom-right-radius: 3px;
    }
  }

  &-curve {
    padding-bottom: calc(var(--radius-md) - var(--stroke-md));
    width: 36px;
    min-width: 36px;
    display: flex;
    justify-content: center;
    position: relative;
    z-index: 2;

    &::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: -1px;
      width: calc(100% + 2px);
      height: calc(var(--radius-md) - var(--stroke-md));
      background-color: var(--holo-bg-top);
      z-index: 1;
    }

    &-svg {
      overflow: visible;
      width: 36px;
      height: 24px;
      z-index: 2;
      display: block;
    }

    &-fill {
      fill: var(--holo-bg-top);
    }

    &-path {
      stroke: var(--holo-border);
      stroke-width: var(--stroke-md);
    }
  }

  &-header {
    width: 100%;
    display: flex;
    flex-direction: row;
    align-items: flex-start;
    height: calc(24px + var(--radius-md) - var(--stroke-md));
    position: relative;
    z-index: 2;

    &-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background-color: #7ee8ff;
      box-shadow: 0 0 8px rgba(52, 191, 255, 0.95);
      flex-shrink: 0;
      animation: holo-dot-pulse 2.4s ease-in-out infinite;
    }

    &-title {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      white-space: nowrap;
      color: var(--color-text-cyan-400);
      line-height: 1;
      text-shadow: 0 0 10px rgba(52, 191, 255, 0.45);

      @include mixins.mq("md") {
        font-size: 12px;
      }
    }

    &-content {
      border-radius: var(--radius-md) 0 0 0;
      border: var(--stroke-md) solid var(--holo-border);
      border-bottom-width: 0;
      border-right-width: 0;
      width: fit-content;
      height: 100%;
      padding: 0 var(--space-sm);
      padding-top: 2px;
      display: flex;
      align-items: center;
      gap: 7px;
      background-color: var(--holo-bg-top);
      box-shadow: inset 0 1px 0 rgba(186, 233, 255, 0.25);

      @include mixins.mq("md") {
        padding: 0 var(--space-md);
        padding-top: 2px;
      }
    }

    &-notch-right {
      position: relative;
      flex: 1;
      align-self: flex-end;
      min-width: 24px;
      height: var(--radius-md);
      border: var(--stroke-md) solid var(--holo-border);
      border-left-width: 0;
      border-bottom-width: 0;
      border-radius: 0 var(--radius-md) 0 0;
      background-color: var(--holo-bg-top);
      z-index: 1;
    }

    &-badge {
      position: absolute;
      right: 4px;
      bottom: calc(100% + 4px);
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid rgba(52, 191, 255, 0.45);
      background: rgba(0, 42, 108, 0.72);
      color: #bae9ff;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      white-space: nowrap;
      box-shadow: 0 0 12px rgba(52, 191, 255, 0.2);
    }
  }

  &-footer {
    position: absolute;
    bottom: 0;
    right: var(--space-md);
    transform: translate(0, 100%);
    width: 82px;
    pointer-events: none;
    filter: drop-shadow(0 2px 8px rgba(52, 191, 255, 0.5));

    &-path {
      fill: var(--holo-border);
    }

    &-svg {
      overflow: visible;
    }
  }
}

@keyframes holo-ambient-sweep {
  0%,
  15% {
    transform: translateY(0%);
    opacity: 0;
  }
  25% {
    opacity: 0.75;
  }
  55% {
    transform: translateY(310%);
    opacity: 0;
  }
  100% {
    transform: translateY(310%);
    opacity: 0;
  }
}

@keyframes holo-dot-pulse {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.45;
    transform: scale(0.8);
  }
}

@media (prefers-reduced-motion: reduce) {
  .hologram-box-shimmer,
  .hologram-box-header-dot {
    animation: none;
  }
}
</style>
