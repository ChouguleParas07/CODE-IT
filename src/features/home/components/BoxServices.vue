<script setup lang="ts">
import { computed } from "vue";
import { Vector3 } from "three";
import { t } from "../../../i18n/utils/translate";
import AppearingText from "../../../components/AppearingText.vue";
import HologramCallout from "../../../components/HologramCallout.vue";

const point = new Vector3(0.75, 2.58, 6.75);

const emit = defineEmits<{
  "timeline:created": [timeline: gsap.core.Timeline];
}>();

const stackCategories = computed(() => [
  {
    key: "lang",
    label: t("hud-cat-lang"),
    items: ["Python", "Java", "TypeScript", "JS", "SQL"],
  },
  {
    key: "front",
    label: t("hud-cat-front"),
    items: ["React.js", "Next.js", "Vue", "Tailwind", "Redux"],
  },
  {
    key: "back",
    label: t("hud-cat-back"),
    items: ["FastAPI", "Django", "Node.js", "NestJS", "REST"],
  },
  {
    key: "data",
    label: t("hud-cat-data"),
    items: ["PostgreSQL", "MySQL", "Redis", "Docker", "Celery"],
  },
]);
</script>

<template>
  <HologramCallout
    class="box-services-callout"
    :point="point"
    side="right"
    :title="t('hud-stack-title')"
    :badge="t('hud-stack-badge')"
    compact
    footer
    @timeline:created="(tl: gsap.core.Timeline) => emit('timeline:created', tl)"
  >
    <template #default="{ registerText }">
      <div class="box-services">
        <div
          v-for="(category, catIndex) in stackCategories"
          :key="category.key"
          class="box-services-row"
        >
          <div class="box-services-cat">
            <span class="box-services-cat-index">0{{ catIndex + 1 }}</span>
            <AppearingText
              :text="category.label"
              :steps="1"
              :duration="0.28"
              @timeline:created="(tl: gsap.core.Timeline) => registerText(`cat-${category.key}`, tl, catIndex * 0.08)"
            />
          </div>

          <div class="box-services-chips">
            <span
              v-for="item in category.items"
              :key="item"
              class="box-services-chip hud-stagger"
            >
              {{ item }}
            </span>
          </div>
        </div>
      </div>
    </template>
  </HologramCallout>
</template>

<style scoped lang="scss">
.box-services-callout {
  --callout-width: 368px;
  --callout-max-width: calc(var(--svw) * 35);

  @media (orientation: landscape) and (min-height: 680px) {
    --callout-width: 444px;
    --callout-max-width: calc(var(--svw) * 35);
  }
}

.box-services {
  display: flex;
  flex-direction: column;
  gap: 5px;

  @media (orientation: landscape) and (min-height: 680px) {
    gap: 8px;
  }

  &-row {
    display: flex;
    flex-direction: column;
    gap: 3px;
    padding-bottom: 5px;
    border-bottom: 1px solid rgba(52, 191, 255, 0.16);

    &:last-child {
      padding-bottom: 0;
      border-bottom: 0;
    }

    @media (orientation: landscape) and (min-height: 680px) {
      gap: 4px;
      padding-bottom: 7px;
    }
  }

  &-cat {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #7ee8ff;

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: 11px;
    }

    &-index {
      color: var(--color-cyan-400);
      opacity: 0.85;
    }
  }

  &-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 4px;

    @media (orientation: landscape) and (min-height: 680px) {
      gap: 5px;
    }
  }

  &-chip {
    display: inline-flex;
    align-items: center;
    padding: 2px 6px;
    border-radius: 5px;
    border: 1px solid rgba(52, 191, 255, 0.36);
    background: rgba(0, 110, 190, 0.18);
    color: var(--color-text-cyan-400);
    font-size: 11px;
    line-height: 1.25;
    white-space: nowrap;
    transition:
      border-color 0.18s ease,
      background-color 0.18s ease,
      color 0.18s ease,
      box-shadow 0.18s ease,
      transform 0.18s ease;

    @media (orientation: landscape) and (min-height: 680px) {
      font-size: 12.5px;
      padding: 3px 8px;
    }

    @include mixins.hover {
      &:hover {
        border-color: #7ee8ff;
        background: rgba(52, 191, 255, 0.28);
        color: #ffffff;
        box-shadow: 0 0 10px rgba(52, 191, 255, 0.4);
        transform: translateY(-1px);
      }
    }
  }
}
</style>
