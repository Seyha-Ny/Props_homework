<template>
  <header class="app-header">
    <div class="logo">
      <span class="logo-text">Vue Lab</span>
    </div>
    <h2 class="header-title">Vue.js Props Practice Lab Dashboard</h2>
  </header>
</template>

<style scoped>
.app-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.5rem;
  background: linear-gradient(135deg, #4f46e5, #7c3aed);
  border-radius: 12px;
  color: #fff;
  margin-bottom: 1.5rem;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

  .logo-text {
  font-weight: 700;
  font-size: 1.1rem;
}

.header-title {
  font-size: 1rem;
  font-weight: 500;
  opacity: 0.95;
}

@media (max-width: 425px) {
  .header-title {
    display: none;
  }

  .app-header {
    padding: 0.75rem 1rem;
  }
}
</style>