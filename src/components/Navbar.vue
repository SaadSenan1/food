<script setup>
defineProps(['cartCount'])
defineEmits(['toggleCart'])
</script>

<template>
  <nav class="navbar">
    <h2>🍔 مطعم النخبة</h2>

    <div class="cart" @click="$emit('toggleCart')">
      🛒 {{ cartCount }}
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  background: var(--primary);
  color: white;
  padding: 15px 30px;
  display: flex;
  justify-content: space-between;
}

.cart {
  font-weight: bold;
  cursor: pointer;
}
</style>