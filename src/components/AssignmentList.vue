<script setup>
import AssignmentCard from './AssignmentCard.vue'

defineProps({
  assignments: Array
})
</script>

<template>
  <div class="assignments-card">
    <h3 class="section-title">Upcoming Assignments</h3>

    <AssignmentCard
      v-for="(assignment,index) in assignments"
      :key="index"
      :title="assignment.title"
      :dueDate="assignment.dueDate"
      :status="assignment.status"
    />
  </div>
</template>

<style scoped>
.assignments-card {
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