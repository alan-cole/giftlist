<template>
  <div class="accordion">
    <button
      class="accordion__toggle"
      :class="{ 'accordion__toggle--expanded': expanded }"
      @click="expanded = !expanded"
    >
      <span class="accordion__label">{{ label }}</span>
      <span class="accordion__stats">
        <span v-if="stats" v-for="stat in stats" class="accordion__stat">{{ stat }}</span>
      </span>
    </button>
    <div class="accordion__container" :class="{ 'accordion__container--expanded': expanded }">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
  import { ref } from 'vue'

  const props = defineProps({
    label: String,
    stats: Array,
  })

  const expanded = ref(false)
</script>

<style>
.accordion {
  border: 1px solid var(--blue);
  border-radius: 4px;
  box-shadow: 0px 2px 2px rgba(0, 0, 0, 0.10);
  padding: 0;
  overflow: hidden;

  .accordion__container {
    display: none;

    &.accordion__container--expanded {
      display: block;
    }
  }
}

.accordion__toggle {
  width: 100%;
  background-color: var(--blue);
  color: white;
  font-family: var(--default-font);
  font-weight: normal;
  font-size: 18px;
  text-align: left;
  border: 0;
  margin: 0;
  padding: 8px;
  padding-right: 46px;
  cursor: pointer;
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 4px;

  &::after {
    content: '';
    width: 32px;
    height: 32px;
    display: inline-block;
    background-image: url('../assets/icons/icon_down_white.svg');
    position: absolute;
    right: 4px;
    top: 0;
    bottom: 0;
    margin: auto;
  }

  &.accordion__toggle--expanded {
    &::after {
      background-image: url('../assets/icons/icon_up_white.svg');
    }
  }
}

.accordion__stats {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
}

.accordion__stat {
  font-size: 10px;
  white-space: nowrap;
}
</style>
