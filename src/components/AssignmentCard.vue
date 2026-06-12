<script setup>
defineProps({
  title: String,
  dueDate: String,
  status: String
})
</script>

<template>
  <div class="assignment-item" :class="status">
    <div class="assignment-body">
      <span class="assignment-title">{{ title }}</span>
      <span class="assignment-status" :class="status">
        {{ status === 'completed' ? 'COMPLETED' : 'PENDING - ' + dueDate }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.assignment-item {
  padding: 0.75rem 0;
  border-bottom: 1px solid #f8fafc;
}

.assignment-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.assignment-body {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.assignment-title {
  font-size: 0.9rem;
  font-weight: 600;
  color: #1e293b;
}

.assignment-status {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.assignment-status.completed {
  color: #10b981;
}

.assignment-status.pending {
  color: #f59e0b;
}

.assignment-item.completed .assignment-title {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>