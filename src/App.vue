<script setup>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import CourseInfo from './components/CourseInfo.vue'
import StatsSection from './components/StatsSection.vue'
import StudentProfile from './components/StudentProfile.vue'
import AssignmentList from './components/AssignmentList.vue'
import ActivityTimeline from './components/ActivityTimeline.vue'

//Data
const course = {
  courseName: 'Frontend Frameworks (Vue 3)',
  instructor: 'Prof. Evans',
  progress: 60
}

const student = {
  avatar: 'https://placehold.co/150',
  fullName: 'Seyha',
  email: 'Seyha@edu.com',
  batch: '2026-A',
  track: 'Full Stack Development'
}

const stats = [
  {
    title: 'Lessons Completed',
    value: '12 / 20'
  },
  {
    title: 'Exercises Done',
    value: '8 / 10'
  },
  {
    title: 'Current Score',
    value: '92%'
  },
  {
    title: 'Attendance Rate',
    value: '95%'
  }
]

const assignments = [
  {
    title: 'Composition API Quiz',
    dueDate: 'June 10',
    status: 'completed'
  },
  {
    title: 'Props Lab Exercise',
    dueDate: 'June 15',
    status: 'pending'
  }
]

const activities = [
  {
    activityName: 'Submitted Exercise',
    date: '2 mins ago',
    type: 'submit'
  },
  {
    activityName: 'Quiz Completed',
    date: '1 hour ago',
    type: 'quiz'
  }
]
</script>

<template>
  <Header />

  <CourseInfo
    :courseName="course.courseName"
    :instructor="course.instructor"
    :progress="course.progress"
  />

  <StatsSection :stats="stats" />

  <div class="main-grid">
    <StudentProfile
      :avatar="student.avatar"
      :fullName="student.fullName"
      :email="student.email"
      :batch="student.batch"
      :track="student.track"
    />

    <AssignmentList :assignments="assignments" />

    <ActivityTimeline :activities="activities" />
  </div>

  <Footer />
</template>

<style scoped>
.main-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 1.5rem;
  margin-top: 1.5rem;
}

@media (max-width: 1024px) {
  .main-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 768px) {
  .main-grid {
    grid-template-columns: 1fr;
  }
}
</style>