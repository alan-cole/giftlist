<template>
  <div
    class="nav-item"
    :class="{ 'nav-item--forward' : decal === 'arrow' }"
  >
    <slot name="before"></slot>
    <div class="nav-item__body">
      <button
        v-if="type === `button`"
        class="nav-item__link nav-item__link--clickable"
        @click="click"
      >{{ label }}</button>
      <a
        v-else-if="newWindow && to && type === `link`"
        :href="to"
        target="_blank"
        class="nav-item__link nav-item__link--clickable"
      >
        <span class="nav-item__link-label">{{ label }}</span>
        <span v-if="site" class="nav-item__link-site">{{ site }}</span>
      </a>
      <router-link
        v-else-if="!newWindow && to && type === `link`"
        :to="to"
        class="nav-item__link nav-item__link--clickable"
      >{{ label }}</router-link>
      <span
        v-else
        class="nav-item__link"
      >{{ label }}</span>
      <div v-if="displayPrice" class="nav-item__price">
        <span>{{ displayPrice }}</span>
      </div>
    </div>
    <slot name="after"></slot>
  </div>
</template>

<script>
export default {
  name: 'NavItem',
  props: {
    type: String,
    to: String,
    label: String,
    site: String,
    newWindow: Boolean,
    price: String,
    click: Function,
    decal: String
  },
  computed: {
    displayPrice () {
      const p = this.price
      return (p && !isNaN(p)) ? `$${p}` : p
    }
  }
}
</script>

<style>
.nav-item {
  display: block;
  width: 100%;
  display: flex;
  align-items: flex-start;

  .nav-item__body {
    flex-grow: 1;
    padding-right: 8px;
  }

  .nav-item__link {
    appearance: none;
    background-color: transparent;
    margin: 0;
    padding: 0;
    margin-top: 6px;
    margin-bottom: 6px;
    border: 0;
    display: inline-block;
    font-family: var(--default-font);
    font-size: 16px;
    text-align: left;
    color: var(--foreground);
    text-decoration: none;


    &.nav-item__link--clickable {
      cursor: pointer;

      .nav-item__link-label {
        text-decoration: underline;
      }

      &:hover, &:focus {
        color: var(--blue);
      }
    }
  }

  .nav-item--forward {
    &::after {
      content: '';
      width: 32px;
      height: 32px;
      flex-shrink: 0;
      background-size: 26px;
      background-repeat: no-repeat;
      background-position: center;
      margin-left: auto;
      background-image: url('../assets/icons/icon_next_blue.svg');
    }

    .nav-item__link--clickable {
      width: 100%;
    }
  }

  .nav-item__price {
    color: var(--foreground);
    font-size: 14px;
    font-family: var(--default-font);
  }

  .nav-item__link-site {
    font-size: 12px;
    background-color: var(--background-alt-2);
    padding: 1px 8px;
    border-radius: 32px;
    margin-left: 8px;
    color: var(--foreground);
    text-decoration: none;
  }
}
</style>
