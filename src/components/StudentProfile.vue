<script setup>
defineProps({
  avatar: String,
  fullName: String,
  email: String,
  batch: String,
  track: String
})
</script>

<template>
  <div class="profile-card">
    <img :src="avatar" :alt="fullName" class="profile-avatar">
    <h3 class="profile-name">{{ fullName }}</h3>
    <p class="profile-email">{{ email }}</p>
    <div class="profile-meta">
      <span class="meta-badge">Batch: {{ batch }}</span>
      <span class="meta-badge">{{ track }}</span>
    </div>
  </div>
</template>

<style scoped>
.profile-card {
  background: #fff;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  text-align: center;
}

.profile-avatar {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #eef2ff;
  margin-bottom: 0.75rem;
}

.profile-name {
  font-size: 1.15rem;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 0.25rem;
}

.profile-email {
  font-size: 0.85rem;
  color: #64748b;
  margin-bottom: 0.75rem;
}

.profile-meta {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
}

.meta-badge {
  background: #eef2ff;
  color: #4f46e5;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
}
</style>