<script setup lang="ts">
import { ref, watchEffect, onBeforeUnmount } from "vue";
import gsap from "gsap";
import { Vector3 } from "three";
import { BREAKPOINTS } from "../utils/sizes";
import ProjectedElement from "./ProjectedElement.vue";
import HologramBox from "./HologramBox.vue";

const props = withDefaults(
  defineProps<{
    point: Vector3;
    side: "left" | "right";
    title: string;
    badge?: string;
    footer?: boolean;
    compact?: boolean;
    hideOnPortrait?: boolean;
  }>(),
  {
    footer: false,
    compact: false,
    hideOnPortrait: false,
  },
);

const emit = defineEmits<{
  "timeline:created": [timeline: gsap.core.Timeline];
}>();

const calloutRef = ref<HTMLDivElement | null>(null);
const reticleRef = ref<HTMLDivElement | null>(null);
const connectorLineRef = ref<HTMLDivElement | null>(null);
const terminalDotRef = ref<HTMLSpanElement | null>(null);
const panelRef = ref<HTMLDivElement | null>(null);
const hologramBoxRef = ref<InstanceType<typeof HologramBox> | null>(null);

const textTimelines = new Map<string, { timeline: gsap.core.Timeline; delay: number }>();
const registryVersion = ref(0);
let matchMedia: gsap.MatchMedia | null = null;

const registerText = (id: string, timeline: gsap.core.Timeline, delay = 0) => {
  textTimelines.set(id, { timeline, delay });
  registryVersion.value++;
};

watchEffect((onInvalidate) => {
  void registryVersion.value;
  const calloutEl = calloutRef.value;
  const panelEl = panelRef.value;
  const reticleEl = reticleRef.value;
  const lineEl = connectorLineRef.value;
  const terminalEl = terminalDotRef.value;
  const flashEl = hologramBoxRef.value?.flashRef ?? null;

  if (!calloutEl || !panelEl) return;

  if (matchMedia) {
    matchMedia.revert();
    matchMedia = null;
  }

  matchMedia = gsap.matchMedia();

  matchMedia.add(
    {
      isMobile: `(max-width: ${BREAKPOINTS.md - 1}px)`,
      isDesktop: `(min-width: ${BREAKPOINTS.md}px)`,
      isLandscape: `(min-aspect-ratio: 1)`,
      reducedMotion: "(prefers-reduced-motion: reduce)",
    },
    (context) => {
      const { isLandscape, reducedMotion } = context.conditions as {
        isMobile: boolean;
        isDesktop: boolean;
        isLandscape: boolean;
        reducedMotion: boolean;
      };

      const tl = gsap.timeline({ paused: true });
      const staggerEls = Array.from(panelEl.querySelectorAll<HTMLElement>(".hud-stagger"));
      const closedClip =
        props.side === "left" ? "inset(-16px -16px -28px 100%)" : "inset(-16px 100% -28px -16px)";
      const openClip = "inset(-16px -16px -28px -16px)";

      if (isLandscape && !reducedMotion) {
        if (reticleEl) {
          tl.fromTo(
            reticleEl,
            { scale: 0, opacity: 0 },
            { scale: 1, opacity: 1, duration: 0.22, ease: "back.out(2.4)" },
            0,
          );
        }

        if (lineEl) {
          tl.fromTo(
            lineEl,
            {
              scaleX: 0,
              opacity: 0,
              transformOrigin: props.side === "left" ? "right center" : "left center",
            },
            { scaleX: 1, opacity: 1, duration: 0.24, ease: "power3.out" },
            0.08,
          );
        }

        if (terminalEl) {
          tl.fromTo(
            terminalEl,
            { scale: 0, opacity: 0 },
            { scale: 1, opacity: 1, duration: 0.16, ease: "back.out(2)" },
            0.24,
          );
        }

        tl.fromTo(
          panelEl,
          {
            clipPath: closedClip,
            x: props.side === "left" ? 16 : -16,
            scale: 0.97,
            opacity: 0,
          },
          {
            clipPath: openClip,
            x: 0,
            scale: 1,
            opacity: 1,
            duration: 0.4,
            ease: "power3.out",
          },
          0.18,
        );

        if (flashEl) {
          tl.fromTo(
            flashEl,
            { yPercent: -120, opacity: 0 },
            { yPercent: 250, opacity: 0.8, duration: 0.55, ease: "power2.out" },
            0.24,
          );
          tl.to(flashEl, { opacity: 0, duration: 0.18, ease: "power1.out" }, 0.6);
        }

        if (staggerEls.length > 0) {
          tl.fromTo(
            staggerEls,
            { opacity: 0, y: 8 },
            { opacity: 1, y: 0, duration: 0.26, stagger: 0.045, ease: "power2.out" },
            0.3,
          );
        }

        for (const item of textTimelines.values()) {
          tl.add(() => {
            if (!tl.reversed()) {
              item.timeline.restart(true);
            }
          }, item.delay + 0.26);
        }
      } else {
        gsap.set(panelEl, { clipPath: openClip, x: 0, scale: 1, opacity: 1 });
        if (reticleEl) gsap.set(reticleEl, { scale: 1, opacity: 1 });
        if (lineEl) gsap.set(lineEl, { scaleX: 1, opacity: 1 });
        if (terminalEl) gsap.set(terminalEl, { scale: 1, opacity: 1 });
        if (flashEl) gsap.set(flashEl, { opacity: 0 });
        if (staggerEls.length > 0) gsap.set(staggerEls, { opacity: 1, y: 0 });

        for (const item of textTimelines.values()) {
          tl.add(() => {
            if (!tl.reversed()) {
              item.timeline.restart(true);
            }
          }, item.delay);
        }
      }

      emit("timeline:created", tl);

      return () => {
        tl.kill();
      };
    },
  );

  onInvalidate(() => {
    if (matchMedia) {
      matchMedia.revert();
      matchMedia = null;
    }
  });
});

onBeforeUnmount(() => {
  if (matchMedia) {
    matchMedia.revert();
  }
  textTimelines.clear();
});
</script>

<template>
  <ProjectedElement :point="props.point">
    <div
      ref="calloutRef"
      class="hologram-callout"
      :class="[
        `hologram-callout-${props.side}`,
        { 'hologram-callout-hide-portrait': props.hideOnPortrait },
      ]"
    >
      <div ref="reticleRef" class="hud-reticle" aria-hidden="true">
        <span class="hud-reticle-pulse"></span>
        <span class="hud-reticle-ring"></span>
        <span class="hud-reticle-core"></span>
      </div>

      <div class="hud-connector" aria-hidden="true">
        <div ref="connectorLineRef" class="hud-connector-line">
          <span class="hud-connector-signal"></span>
        </div>
        <span ref="terminalDotRef" class="hud-connector-terminal"></span>
      </div>

      <div ref="panelRef" class="hud-panel">
        <HologramBox ref="hologramBoxRef" :footer="props.footer" :compact="props.compact">
          <template #title>{{ props.title }}</template>
          <template v-if="props.badge" #badge>
            <span class="hud-badge-dot" aria-hidden="true"></span>
            <span>{{ props.badge }}</span>
          </template>
          <slot :registerText="registerText" />
        </HologramBox>
      </div>
    </div>
  </ProjectedElement>
</template>

<style scoped lang="scss">
.hologram-callout {
  --line-length: min(52px, calc(var(--svw) * 5.2));

  position: absolute;
  bottom: var(--count-height);
  width: calc(100% - var(--space-outer) * 2);
  left: var(--space-outer);
  pointer-events: auto;

  &-hide-portrait {
    display: none;

    @include mixins.landscape {
      display: block;
    }
  }

  @include mixins.landscape {
    position: relative;
    left: 0;
    bottom: 0;
    width: var(--callout-width, 340px);
    max-width: var(--callout-max-width, calc(var(--svw) * 32));
  }

  &-left {
    @include mixins.landscape {
      transform: translate(-100%, -50%);
      padding-right: var(--line-length);
    }

    .hud-reticle {
      right: 0;
      transform: translate(50%, -50%);
    }

    .hud-connector {
      right: 0;

      &-line {
        background: linear-gradient(
          to left,
          var(--color-cyan-400) 0%,
          rgba(52, 191, 255, 0.82) 60%,
          rgba(186, 233, 255, 0.95) 100%
        );
      }

      &-signal {
        animation-name: hud-signal-left;
      }

      &-terminal {
        left: 0;
        transform: translate(-50%, -50%) rotate(45deg);
      }
    }
  }

  &-right {
    @include mixins.landscape {
      transform: translate(0%, -50%);
      padding-left: var(--line-length);
    }

    .hud-reticle {
      left: 0;
      transform: translate(-50%, -50%);
    }

    .hud-connector {
      left: 0;

      &-line {
        background: linear-gradient(
          to right,
          var(--color-cyan-400) 0%,
          rgba(52, 191, 255, 0.82) 60%,
          rgba(186, 233, 255, 0.95) 100%
        );
      }

      &-signal {
        animation-name: hud-signal-right;
      }

      &-terminal {
        right: 0;
        transform: translate(50%, -50%) rotate(45deg);
      }
    }
  }
}

.hud-panel {
  position: relative;
  will-change: clip-path, transform, opacity;
}

.hud-panel :deep(.hologram-box) {
  transition:
    filter 0.25s var(--ease-power2-out),
    transform 0.25s var(--ease-power2-out);
}

@include mixins.hover {
  .hud-panel:hover :deep(.hologram-box) {
    transform: translateY(-2px);
    filter: drop-shadow(0 14px 32px rgba(0, 14, 48, 0.65)) drop-shadow(0 0 18px rgba(52, 191, 255, 0.38));
  }
}

.hud-badge-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background-color: #67f5ff;
  box-shadow: 0 0 8px #67f5ff;
}

.hud-reticle,
.hud-connector {
  display: none;

  @include mixins.landscape {
    display: block;
    position: absolute;
    top: calc(50% + 10px);
    pointer-events: none;
  }
}

.hud-reticle {
  width: 18px;
  height: 18px;
  z-index: 4;

  &-core {
    position: absolute;
    inset: 50%;
    width: 8px;
    height: 8px;
    transform: translate(-50%, -50%);
    border-radius: 50%;
    background-color: #e1f5ff;
    box-shadow:
      0 0 10px var(--color-cyan-400),
      0 0 18px rgba(52, 191, 255, 0.85);
  }

  &-ring {
    position: absolute;
    inset: 0;
    border-radius: 50%;
    border: 1.5px solid rgba(52, 191, 255, 0.85);
    box-shadow: 0 0 8px rgba(52, 191, 255, 0.45);
  }

  &-pulse {
    position: absolute;
    inset: -2px;
    border-radius: 50%;
    border: 1px solid rgba(186, 233, 255, 0.75);
    animation: hud-reticle-pulse 2.4s cubic-bezier(0.2, 0.7, 0.3, 1) infinite;
  }
}

.hud-connector {
  width: var(--line-length);
  height: 2px;
  transform: translateY(-50%);
  z-index: 3;

  &-line {
    position: relative;
    width: 100%;
    height: 1.5px;
    overflow: hidden;
    box-shadow: 0 0 8px rgba(52, 191, 255, 0.55);
  }

  &-signal {
    position: absolute;
    top: 0;
    width: 16px;
    height: 100%;
    background: linear-gradient(90deg, transparent, #ffffff, transparent);
    animation-duration: 2.2s;
    animation-timing-function: ease-in-out;
    animation-iteration-count: infinite;
  }

  &-terminal {
    position: absolute;
    top: 50%;
    width: 6px;
    height: 6px;
    background-color: #e1f5ff;
    border: 1px solid var(--color-cyan-400);
    box-shadow: 0 0 8px rgba(52, 191, 255, 0.9);
  }
}

@keyframes hud-reticle-pulse {
  0% {
    transform: scale(0.8);
    opacity: 0.9;
  }
  75%,
  100% {
    transform: scale(2.1);
    opacity: 0;
  }
}

@keyframes hud-signal-left {
  0% {
    right: -20%;
    opacity: 0;
  }
  25% {
    opacity: 1;
  }
  75% {
    opacity: 1;
  }
  100% {
    right: 110%;
    opacity: 0;
  }
}

@keyframes hud-signal-right {
  0% {
    left: -20%;
    opacity: 0;
  }
  25% {
    opacity: 1;
  }
  75% {
    opacity: 1;
  }
  100% {
    left: 110%;
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hud-reticle-pulse,
  .hud-connector-signal {
    animation: none;
    display: none;
  }
}
</style>

