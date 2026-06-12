<script setup>
import ActivityItem from './ActivityItem.vue'

defineProps({
  activities: Array
})
</script>

<template>
  <div class="timeline-card">
    <h3 class="section-title">Recent Activities</h3>

    <ActivityItem
      v-for="(activity,index) in activities"
      :key="index"
      :activityName="activity.activityName"
      :date="activity.date"
      :type="activity.type"
    />
  </div>
</template>

<style scoped>
.timeline-card {
  background: #fff;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.section-title {
  font-size: 1rem;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 1rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid #f1f5f9;
}
</style>