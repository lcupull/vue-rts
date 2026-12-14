<template>
  <div class="market" :style="style" title="Нейтральный рынок">
    <div class="market__billboard" :style="billboardStyle">
      <img
        class="market__sprite"
        :src="marketSprite"
        alt="Рыночная лавка"
        draggable="false"
      />
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";
import { ISO_ROTATION_DEG, ISO_SCALE_Y } from "@/config/game";
import marketSprite from "@/assets/resources/market.svg";

const props = defineProps({ market: { type: Object, required: true } });
const size = computed(() => props.market.width ?? props.market.size ?? 96);
const style = computed(() => ({
  left: `${props.market.position.x - size.value / 2}px`,
  top: `${props.market.position.y - size.value / 2}px`,
  width: `${size.value}px`,
  height: `${props.market.height ?? size.value}px`,
}));
const billboardStyle = {
  transform: `rotate(${-ISO_ROTATION_DEG}deg) scale(1, ${1 / ISO_SCALE_Y})`,
};
</script>

<style scoped lang="scss">
.market {
  position: absolute;
  cursor: pointer;
  pointer-events: none;

  &__billboard {
    position: absolute;
    left: 50%;
    top: 50%;
    transform-origin: 0 0;
    pointer-events: none;
  }

  &__sprite {
    position: absolute;
    left: 0;
    top: 0;
    display: block;
    width: 104px;
    max-width: none;
    transform: translate(-50%, -100%);
    user-select: none;
  }
}
</style>
