<script setup>
defineProps({
  activityName: String,
  date: String,
  type: String
})
</script>

<template>
  <div class="activity-item">
    <div class="activity-body">
      <span class="activity-name">{{ activityName }}</span>
      <span class="activity-date">{{ date }}</span>
    </div>
  </div>
</template>

<style scoped>
.activity-item {
  padding: 0.75rem 0;
  border-bottom: 1px solid #f8fafc;
}

.activity-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.activity-body {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.activity-name {
  font-size: 0.9rem;
  font-weight: 600;
  color: #1e293b;
}

.activity-date {
  font-size: 0.78rem;
  color: #94a3b8;
}
</style>