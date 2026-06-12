<script setup>
import StatCard from './StatCard.vue'

defineProps({
  stats: Array
})
</script>

<template>
  <div class="stats-grid">
    <StatCard
      v-for="(stat,index) in stats"
      :key="index"
      :title="stat.title"
      :value="stat.value"
    />
  </div>
</template>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  margin-bottom: 1.5rem;
}

@media (max-width: 1024px) and (min-width: 426px) {
  .stats-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 425px) {
  .stats-grid {
    display: flex;
    gap: 0.75rem;
    overflow-x: auto;
    padding-bottom: 0.5rem;
    scroll-snap-type: x mandatory;
    -webkit-overflow-scrolling: touch;
  }

  .stats-grid > * {
    flex: 0 0 160px;
    scroll-snap-align: start;
  }
}
</style>