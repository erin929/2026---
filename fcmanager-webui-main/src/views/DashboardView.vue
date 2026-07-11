<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { userApi } from '@/services/api'
import ProfileShell from '@/components/dashboard/ProfileShell.vue'
import ProfileSection from '@/components/dashboard/ProfileSection.vue'
import TasksSection from '@/components/dashboard/TasksSection.vue'
import ErrorNotification from '@/components/common/ErrorNotification.vue'

const activeView = ref('profile')
const errorQueue = ref<string[]>([])
const currentError = ref('')
const showError = ref(false)
const taskSummary = ref({
  total: 0,
  pending: 0,
  approved: 0,
  rejected: 0,
  categories: 0
})

interface Profile {
  nickname: string
  name: string
  department: string
  role: string
}

const profile = ref<Profile>({
  nickname: '',
  name: '',
  department: '',
  role: ''
})

const profileCompletion = computed(() => {
  const fields = [profile.value.nickname, profile.value.name, profile.value.department]
  const completed = fields.filter((item) => item && item.trim() !== '').length
  return Math.round((completed / fields.length) * 100)
})

const loadProfile = async () => {
  try {
    const response = await userApi.getProfile()
    if (response.success) {
      profile.value = response.data
    }
  } catch (err: any) {
    errorQueue.value.push(err.message)
    if (!showError.value) {
      showNextError()
    }
  }
}

onMounted(() => {
  loadProfile()
})

const handleProfileUpdate = (newProfile: Profile) => {
  profile.value = newProfile
}

const handleMenuChange = (menu: string) => {
  activeView.value = menu
}

const handleError = (message: string) => {
  errorQueue.value.push(message)
  if (!showError.value) {
    showNextError()
  }
}

const handleTaskSummaryUpdate = (summary: typeof taskSummary.value) => {
  taskSummary.value = summary
}

const showNextError = () => {
  if (errorQueue.value.length > 0) {
    currentError.value = errorQueue.value.shift() || ''
    showError.value = true
  }
}

const closeError = () => {
  showError.value = false
  setTimeout(() => {
    showNextError()
  }, 300)
}
</script>

<template>
  <div class="dashboard-container">
    <ErrorNotification
      :message="currentError"
      :show="showError"
      @close="closeError"
    />

    <ProfileShell
      v-model:activeView="activeView"
      :username="profile.nickname || profile.name || '用户'"
      :isAdmin="profile.role === 'admin'"
      :profile-completion="profileCompletion"
      :task-summary="taskSummary"
      @change="handleMenuChange"
    >
      <ProfileSection
        v-if="activeView === 'profile'"
        v-model:profile="profile"
        @error="handleError"
      />

      <TasksSection
        v-else-if="activeView === 'tasks'"
        @error="handleError"
        @summary-change="handleTaskSummaryUpdate"
      />
    </ProfileShell>
  </div>
</template>

<style scoped>
.dashboard-container {
  min-height: 100vh;
  width: 100%;
}
</style>
