<script setup>
defineProps({
  courseName: String,
  instructor: String,
  progress: Number
})
</script>

<template>
  <div class="course-info">
    <div class="course-details">
      <span class="course-label">Course:</span>
      <strong>{{ courseName }}</strong>
      <span class="separator">|</span>
      <span class="course-label">Instructor:</span>
      {{ instructor }}
    </div>
    <div class="progress-section">
      <span class="course-label">Progress:</span>
      <div class="progress-bar">
        <div class="progress-fill" :style="{ width: progress + '%' }"></div>
      </div>
      <span class="progress-text">{{ progress }}%</span>
    </div>
  </div>
</template>

<style scoped>
.course-info {
  background: #fff;
  border-radius: 10px;
  padding: 1rem 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.course-details {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
  font-size: 0.9rem;
}

.course-label {
  color: #64748b;
  font-size: 0.85rem;
}

.separator {
  color: #cbd5e1;
}

.progress-section {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.progress-bar {
  width: 120px;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4f46e5, #7c3aed);
  border-radius: 4px;
  transition: width 0.4s ease;
}

.progress-text {
  font-weight: 600;
  font-size: 0.85rem;
  color: #4f46e5;
}

@media (max-width: 768px) {
  .course-info {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>