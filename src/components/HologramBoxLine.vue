<template>
  <div class="hologram-box-line" aria-hidden="true">
    <span class="hologram-box-line-node"></span>
    <span class="hologram-box-line-beam"></span>
  </div>
</template>

<style scoped lang="scss">
.hologram-box-line {
  width: 100%;
  height: 5px;
  display: flex;
  align-items: center;
  gap: 6px;

  &-node {
    width: 5px;
    height: 5px;
    border-radius: 1px;
    transform: rotate(45deg);
    background-color: var(--color-cyan-400);
    box-shadow: 0 0 8px rgba(52, 191, 255, 0.85);
    flex-shrink: 0;
  }

  &-beam {
    flex: 1;
    height: 1px;
    background: linear-gradient(
      90deg,
      rgba(52, 191, 255, 0.9) 0%,
      rgba(52, 191, 255, 0.35) 65%,
      rgba(52, 191, 255, 0.06) 100%
    );
  }
}
</style>
