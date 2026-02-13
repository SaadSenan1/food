<template>
  <div class="toast">
    تمت إضافة المنتج للسلة ✅
  </div>
</template>

<style scoped>
.toast {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: var(--primary);
  color: white;
  padding: 10px 15px;
  border-radius: 8px;
  animation: fade 2s;
}

@keyframes fade {
  0% { opacity: 0; transform: translateY(20px); }
  20% { opacity: 1; transform: translateY(0); }
  80% { opacity: 1; }
  100% { opacity: 0; }
}
</style>
