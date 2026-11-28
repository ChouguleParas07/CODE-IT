<script setup lang="ts">
import { Vector3 } from "three";
import { t } from "../../../i18n/utils/translate";
import AppearingText from "../../../components/AppearingText.vue";
import HologramCallout from "../../../components/HologramCallout.vue";
import HologramBoxLine from "../../../components/HologramBoxLine.vue";
import PinIcon from "../../../components/icons/Pin.vue";

const point = new Vector3(-0.76, 3.84, 6.75);

const emit = defineEmits<{
  "timeline:created": [timeline: gsap.core.Timeline];
}>();
</script>

<template>
  <HologramCallout
    class="box-details-callout"
    :point="point"
    side="left"
    :title="t('hud-identity-title')"
    :badge="t('hud-identity-badge')"
    compact
    hide-on-portrait
    @timeline:created="(tl: gsap.core.Timeline) => emit('timeline:created', tl)"
  >
    <template #default="{ registerText }">
      <div class="box-details">
        <div class="box-details-head">
          <div class="box-details-title">
            <AppearingText
              text="Paras Chougule"
              :steps="2"
              :duration="0.4"
              @timeline:created="(tl: gsap.core.Timeline) => registerText('name', tl, 0)"
            />
          </div>
          <div class="box-details-role">
            <AppearingText
              v-if="t('hud-role')"
              :text="t('hud-role')"
              :steps="2"
              :duration="0.4"
              @timeline:created="(tl: gsap.core.Timeline) => registerText('role', tl, 0.08)"
            />
          </div>
        </div>

        <HologramBoxLine class="hud-stagger" />

        <div class="box-details-items">
          <div class="box-details-item hud-stagger">
            <PinIcon class="box-details-icon" />
            <AppearingText
              v-if="t('germany')"
              class="box-details-item-copy"
              :text="t('germany')"
              :steps="2"
              :duration="0.35"
              @timeline:created="(tl: gsap.core.Timeline) => registerText('location', tl, 0.14)"
            />
          </div>

          <div class="box-details-item hud-stagger">
            <svg class="box-details-icon box-details-svg" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <rect x="2" y="4.5" width="12" height="9" rx="1.5" stroke="currentColor" stroke-width="1.3" />
              <path d="M5.5 4.5V3a1 1 0 0 1 1-1h3a1 1 0 0 1 1 1v1.5" stroke="currentColor" stroke-width="1.3" />
              <path d="M2 8.5h12" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.7" />
            </svg>
            <AppearingText
              v-if="t('hud-exp')"
              class="box-details-item-copy"
              :text="t('hud-exp')"
              :steps="2"
              :duration="0.35"
              @timeline:created="(tl: gsap.core.Timeline) => registerText('exp', tl, 0.2)"
            />
          </div>

          <div class="box-details-item hud-stagger">
            <svg class="box-details-icon box-details-svg" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="M8 2.5 1.5 6 8 9.5 14.5 6 8 2.5Z" stroke="currentColor" stroke-width="1.3" stroke-linejoin="round" />
              <path d="M4 7.7V11.2C4 12.2 5.8 13.2 8 13.2C10.2 13.2 12 12.2 12 11.2V7.7" stroke="currentColor" stroke-width="1.3" />
            </svg>
            <AppearingText
              v-if="t('hud-edu')"
              class="box-details-item-copy"
              :text="t('hud-edu')"
              :steps="2"
              :duration="0.35"
              @timeline:created="(tl: gsap.core.Timeline) => registerText('edu', tl, 0.26)"
            />
          </div>
        </div>
      </div>
    </template>
  </HologramCallout>
</template>

<style scoped lang="scss">
.box-details-callout {
  --callout-width: 288px;
  --callout-max-width: calc(var(--svw) * 29);

  @media (orientation: landscape) and (min-height: 680px) {
    --callout-width: 318px;
    --callout-max-width: calc(var(--svw) * 29);
  }
}

.box-details {
  display: flex;
  flex-direction: column;
  gap: 5px;

  @media (orientation: landscape) and (min-height: 680px) {
    gap: 8px;
  }

  &-head {
    display: flex;
    flex-direction: column;
    gap: 1px;
  }

  &-title {
    font-size: 17px;
    font-weight: 700;
    color: var(--color-text-cyan-400);
    text-shadow: 0 0 12px rgba(52, 191, 255, 0.4);
    line-height: 1.15;

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: 21px;
    }
  }

  &-role {
    font-size: 11px;
    color: #7ee8ff;
    letter-spacing: 0.05em;
    text-transform: uppercase;

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: 12px;
    }
  }

  &-items {
    display: flex;
    flex-direction: column;
    gap: 4px;
    font-size: 12px;

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: 13px;
      gap: 6px;
    }
  }

  &-item {
    display: flex;
    align-items: center;
    gap: 8px;
    white-space: nowrap;
    color: var(--color-text-cyan-400);

    &-copy {
      flex: 1;
      min-width: 0;
    }
  }

  &-icon {
    width: 14px;
    height: 14px;
    flex-shrink: 0;
    color: var(--color-cyan-400);
    --icon-color: var(--color-cyan-400);
  }
}
</style>
