<script setup>
import { ref, computed } from 'vue'
const menuOpen = ref(false)
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import FoodCard from './components/FoodCard.vue'
import CartSidebar from './components/CartSidebar.vue'
import Toast from './components/Toast.vue'
import Footer from './components/Footer.vue'
import pizzaImage from './components/pizza.jpg'

const foods = ref([
  { 
    id: 1, 
    name: 'برغر لحم', 
    price: 25, 
    image: 'https://images.unsplash.com/photo-1550547660-d9450f859349?w=800&auto=format&fit=crop' 
  },
  { 
    id: 2, 
    name: 'بيتزا', 
    price: 30, 
    image: pizzaImage   // 👈 هون التعديل
  },
  { 
    id: 3, 
    name: 'شاورما', 
    price: 20, 
    image: 'https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?w=800&auto=format&fit=crop' 
  },
  { 
    id: 4, 
    name: 'بطاطا', 
    price: 10, 
    image: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=800&auto=format&fit=crop' 
  }
])

const cart = ref([])
const cartOpen = ref(false)
const showToast = ref(false)

const addToCart = (food) => {
  const item = cart.value.find(i => i.id === food.id)
  if (item) item.qty++
  else cart.value.push({ ...food, qty: 1 })

  showToast.value = true
  setTimeout(() => showToast.value = false, 2000)
}

const total = computed(() =>
  cart.value.reduce((sum, item) => sum + item.price * item.qty, 0)
)
</script>

<template>
<header class="main-header">
  <div class="hamburger" :class="{ active: menuOpen }" @click="menuOpen = !menuOpen">
    <span></span>
    <span></span>
    <span></span>
  </div>

  
</header>

<div class="overlay" v-if="menuOpen" @click="menuOpen = false"></div>

<nav class="side-menu" :class="{ open: menuOpen }">
  <ul>
    <li><a href="#">الرئيسية</a></li>
    <li><a href="#">القائمة</a></li>
    <li><a href="#">العروض</a></li>
    <li><a href="#">من نحن</a></li>
    <li><a href="#">تواصل معنا</a></li>
  </ul>
</nav>
  <Navbar :cartCount="cart.length" @toggleCart="cartOpen = !cartOpen" />

  <Hero />

  <section class="section container">
    <h2 style="color: var(--primary); margin-bottom: 30px;">القائمة</h2>

    <div class="grid">
      <FoodCard
        v-for="food in foods"
        :key="food.id"
        :food="food"
        @add="addToCart"
      />
    </div>
  </section>

  <CartSidebar
    :open="cartOpen"
    :cart="cart"
    :total="total"
    @close="cartOpen = false"
  />

  <Toast v-if="showToast" />
  <Footer />
</template>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
</style>