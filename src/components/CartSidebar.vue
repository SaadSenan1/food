<script setup>
defineProps(['open','cart','total'])
defineEmits(['close'])
</script>

<template>
  <div class="overlay" v-if="open" @click="$emit('close')"></div>

  <div class="cart" :class="{ active: open }">
    <h2>سلة الطلبات</h2>

    <div v-for="item in cart" :key="item.id">
      {{ item.name }} × {{ item.qty }}
    </div>

    <hr />

    <strong>المجموع: {{ total }}$</strong>
  </div>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
}

.cart {
  position: fixed;
  top: 30px;
  left: -350px;
  width: 200px;
  height: 100%;
  background: white;
  padding: 20px;
  transition: 0.4s;

  z-index:9999;
}

.cart.active {
  left: 0;
}
</style>