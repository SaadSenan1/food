<script setup>
defineProps(['food'])
defineEmits(['add'])
</script>

<template>
  <div class="card">
    <img :src="food.image" />
    <h3>{{ food.name }}</h3>
    <p>{{ food.price }}$</p>
    <button @click="$emit('add', food)">أضف للسلة</button>
  </div>
</template>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.07);
  padding: 15px;
  text-align: center;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 25px rgba(0,0,0,0.15);
}

img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 10px;
}

button {
  background: var(--primary);
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 8px;
}
</style>