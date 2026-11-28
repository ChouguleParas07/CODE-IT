<script setup lang="ts">
import { computed } from "vue";
import { Vector3 } from "three";
import { t } from "../../../i18n/utils/translate";
import AppearingText from "../../../components/AppearingText.vue";
import HologramCallout from "../../../components/HologramCallout.vue";
import HologramBoxLine from "../../../components/HologramBoxLine.vue";
import PinIcon from "../../../components/icons/Pin.vue";

const point = new Vector3(-0.88, 1.48, 6.75);

const emit = defineEmits<{
  "timeline:created": [timeline: gsap.core.Timeline];
}>();

const metrics = computed(() => [
  { key: "stat-1", value: t("hud-stat-1-val"), label: t("hud-stat-1-label") },
  { key: "stat-2", value: t("hud-stat-2-val"), label: t("hud-stat-2-label") },
  { key: "stat-3", value: t("hud-stat-3-val"), label: t("hud-stat-3-label") },
]);
</script>

<template>
  <HologramCallout
    class="box-description-callout"
    :point="point"
    side="left"
    :title="t('hud-overview-title')"
    :badge="t('hud-overview-badge')"
    compact
    footer
    @timeline:created="(tl: gsap.core.Timeline) => emit('timeline:created', tl)"
  >
    <template #default="{ registerText }">
      <div class="box-description">
        <div class="box-description-details">
          <div>
            <p class="box-description-details-name">Paras Chougule</p>
            <p class="box-description-details-role">{{ t("hud-role") }}</p>
          </div>
          <div class="box-description-details-location">
            <PinIcon class="box-description-details-location-icon" />
            <p class="box-description-details-location-copy">{{ t("germany") }}</p>
          </div>
        </div>

        <HologramBoxLine class="box-description-mobile-line" />

        <div class="box-description-copy">
          <AppearingText
            :text="t('about-tagline')"
            :steps="3"
            :duration="0.65"
            @timeline:created="(tl: gsap.core.Timeline) => registerText('tagline', tl, 0)"
          />
        </div>

        <HologramBoxLine class="hud-stagger" />

        <div class="box-description-metrics">
          <div v-for="metric in metrics" :key="metric.key" class="box-description-metric hud-stagger">
            <span class="box-description-metric-value">{{ metric.value }}</span>
            <span class="box-description-metric-label">{{ metric.label }}</span>
          </div>
        </div>
      </div>
    </template>
  </HologramCallout>
</template>

<style scoped lang="scss">
.box-description-callout {
  --callout-width: 348px;
  --callout-max-width: calc(var(--svw) * 33);

  @media (orientation: landscape) and (min-height: 680px) {
    --callout-width: 390px;
    --callout-max-width: calc(var(--svw) * 32);
  }
}

.box-description {
  display: flex;
  flex-direction: column;
  gap: 6px;

  @media (orientation: landscape) and (min-height: 680px) {
    gap: 9px;
  }

  &-mobile-line {
    @include mixins.landscape {
      display: none;
    }
  }

  &-details {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-sm);

    @include mixins.landscape {
      display: none;
    }

    &-name {
      font-size: var(--font-size-title-xxs);
      font-weight: 700;
      color: var(--color-text-cyan-400);
      line-height: 1.15;
    }

    &-role {
      font-size: 11px;
      color: #7ee8ff;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    &-location {
      display: flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;

      &-icon {
        width: 14px;
        --icon-color: var(--color-cyan-400);
        flex-shrink: 0;
      }

      &-copy {
        font-size: var(--font-size-xs);
        color: var(--color-text-cyan-300);
      }
    }
  }

  &-copy {
    will-change: opacity;
    font-size: 12px;
    line-height: 1.38;
    color: var(--color-text-cyan-400);

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: var(--font-size-md);
      line-height: 1.42;
    }
  }

  &-metrics {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 5px;

    @media (orientation: landscape) and (min-height: 680px) {
      gap: 8px;
    }
  }

  &-metric {
    display: flex;
    flex-direction: column;
    gap: 1px;
    padding: 4px 6px;
    border-radius: var(--radius-sm);
    border: 1px solid rgba(52, 191, 255, 0.32);
    background: rgba(0, 108, 184, 0.16);
    transition:
      border-color 0.2s ease,
      background-color 0.2s ease,
      box-shadow 0.2s ease;

    @include mixins.hover {
      &:hover {
        border-color: var(--color-cyan-400);
        background: rgba(52, 191, 255, 0.22);
        box-shadow: 0 0 12px rgba(52, 191, 255, 0.25);
      }
    }

    &-value {
      font-size: 14px;
      font-weight: 700;
      color: #8cecff;
      line-height: 1.15;
      text-shadow: 0 0 10px rgba(52, 191, 255, 0.45);

      @media (orientation: landscape) and (min-height: 680px) {
        font-size: 17px;
      }
    }

    &-label {
      font-size: 10px;
      color: var(--color-text-cyan-300);
      letter-spacing: 0.03em;
      text-transform: uppercase;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;

      @media (orientation: landscape) and (min-height: 680px) {
        font-size: 11px;
      }
    }
  }
}
</style>
