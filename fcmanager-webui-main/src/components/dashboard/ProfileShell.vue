<script setup lang="ts">
import { computed } from 'vue'
import SideMenu from '@/components/dashboard/SideMenu.vue'
import ProfileSection from '@/components/dashboard/ProfileSection.vue'
import TasksSection from '@/components/dashboard/TasksSection.vue'
import ErrorNotification from '@/components/common/ErrorNotification.vue'

const activeView = defineModel<string>('activeView', { default: 'profile' })

const props = defineProps<{
  username: string
  isAdmin?: boolean
  profileCompletion: number
  taskSummary: {
    total: number
    pending: number
    approved: number
    rejected: number
    categories: number
  }
}>()

const emit = defineEmits<{
  (e: 'change', key: string): void
}>()

const summaryCards = computed(() => [
  { label: '任务总量', value: String(props.taskSummary.total).padStart(2, '0'), tone: 'blue' },
  { label: '待审核', value: String(props.taskSummary.pending).padStart(2, '0'), tone: 'amber' },
  { label: '已通过', value: String(props.taskSummary.approved).padStart(2, '0'), tone: 'green' },
  { label: '分类数', value: String(props.taskSummary.categories).padStart(2, '0'), tone: 'slate' }
])

const viewLabel = computed(() => activeView.value === 'tasks' ? '任务情报台' : '身份档案')

const viewDescription = computed(() => activeView.value === 'tasks'
  ? '以更高密度的卡片、标签和概览区组织任务筛选与任务详情。'
  : '突出用户角色、资料完整度与基础信息编辑入口。')

const handleMenuChange = (menu: string) => {
  activeView.value = menu
  emit('change', menu)
}
</script>

<template>
  <div class="workspace-shell">
    <SideMenu
      @change="handleMenuChange"
      :username="username"
      :isAdmin="isAdmin"
    />

    <div class="workspace-main">
      <header class="workspace-header">
        <div>
          <span class="eyebrow">Operational View</span>
          <h1>{{ viewLabel }}</h1>
          <p>{{ viewDescription }}</p>
        </div>

        <div class="header-side">
          <div class="completion-card">
            <span>资料完整度</span>
            <strong>{{ profileCompletion }}%</strong>
            <div class="progress-track">
              <div class="progress-fill" :style="{ width: `${profileCompletion}%` }"></div>
            </div>
          </div>
        </div>
      </header>

      <section class="summary-grid">
        <article
          v-for="card in summaryCards"
          :key="card.label"
          class="summary-card"
          :class="card.tone"
        >
          <span>{{ card.label }}</span>
          <strong>{{ card.value }}</strong>
        </article>
      </section>

      <div class="workspace-content">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.workspace-shell {
  display: grid;
  grid-template-columns: 310px minmax(0, 1fr);
  min-height: 100vh;
  width: 100%;
}

.workspace-main {
  padding: 24px 24px 28px 0;
  overflow: hidden;
}

.workspace-header {
  display: flex;
  justify-content: space-between;
  align-items: stretch;
  gap: 20px;
  padding: 22px 26px;
  border: 1px solid rgba(130, 163, 210, 0.12);
  border-radius: 28px;
  background: linear-gradient(180deg, rgba(8, 20, 36, 0.9), rgba(10, 22, 40, 0.8));
  box-shadow: 0 18px 44px rgba(2, 8, 20, 0.26);
}

.eyebrow {
  color: #78c7ff;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
}

.workspace-header h1 {
  margin-top: 8px;
  color: #f4f8ff;
  font-size: clamp(28px, 3vw, 42px);
  font-weight: 700;
  line-height: 1.08;
}

.workspace-header p,
.summary-card span,
.completion-card span {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.workspace-header p {
  margin-top: 12px;
  max-width: 760px;
  color: rgba(180, 196, 218, 0.8);
}

.header-side {
  min-width: 240px;
}

.completion-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 10px;
  padding: 20px;
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.04);
}

.completion-card span {
  color: rgba(166, 184, 208, 0.74);
  font-size: 13px;
}

.completion-card strong {
  color: #f6fbff;
  font-size: 32px;
  font-weight: 700;
}

.progress-track {
  width: 100%;
  height: 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.06);
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, #2f8cdc 0%, #82fff0 100%);
  box-shadow: 0 0 16px rgba(79, 195, 255, 0.35);
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 16px;
  margin-top: 18px;
}

.summary-card {
  padding: 18px 20px;
  border: 1px solid rgba(130, 163, 210, 0.12);
  border-radius: 22px;
  background: rgba(9, 21, 39, 0.82);
  box-shadow: 0 18px 36px rgba(2, 8, 20, 0.18);
}

.summary-card span {
  color: rgba(169, 186, 209, 0.72);
  font-size: 13px;
}

.summary-card strong {
  display: block;
  margin-top: 10px;
  color: #f6fbff;
  font-size: 30px;
  font-weight: 700;
}

.summary-card.blue { box-shadow: inset 0 0 0 1px rgba(75, 179, 253, 0.08); }
.summary-card.amber { box-shadow: inset 0 0 0 1px rgba(243, 180, 77, 0.08); }
.summary-card.green { box-shadow: inset 0 0 0 1px rgba(54, 211, 153, 0.08); }
.summary-card.slate { box-shadow: inset 0 0 0 1px rgba(177, 193, 216, 0.08); }

.workspace-content {
  margin-top: 18px;
  min-height: calc(100vh - 270px);
}

@media (max-width: 1180px) {
  .workspace-shell {
    grid-template-columns: 1fr;
  }

  .workspace-main {
    padding: 20px;
  }
}

@media (max-width: 900px) {
  .workspace-header {
    flex-direction: column;
  }

  .summary-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .workspace-main {
    padding: 16px;
  }

  .workspace-header,
  .summary-card {
    border-radius: 22px;
  }

  .summary-grid {
    grid-template-columns: 1fr;
  }
}
</style>
