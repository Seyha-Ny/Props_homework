<script setup>
defineProps({
  title: String,
  value: [String, Number]
})
</script>

<template>
  <div class="stat-card">
    <div class="stat-body">
      <span class="stat-value">{{ value }}</span>
      <span class="stat-title">{{ title }}</span>
    </div>
  </div>
</template>

<style scoped>
.stat-card {
  background: #fff;
  border-radius: 10px;
  padding: 1.25rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e293b;
}

.stat-title {
  font-size: 0.8rem;
  color: #64748b;
}
</style>