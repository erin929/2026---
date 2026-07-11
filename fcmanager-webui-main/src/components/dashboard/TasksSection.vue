<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { userApi } from '@/services/api'
import ConfirmButton from '@/components/common/ConfirmButton.vue'
import TaskDetailDialog from './TaskDetailDialog.vue'
import NewTaskDialog from './NewTaskDialog.vue'

interface Task {
  id: number
  name: string
  description: string
  category: string
  site_url: string
  schedule: string
  status: string
  created_at: string
  approved_at: string | null
  fc_task_id: string | null
  applicant_name: string
  reviewer_name: string | null
}

interface TaskForm {
  name: string
  description: string
  category: string
  site_url: string
  schedule: string
}

const statusOptions = [
  { value: 'pending', label: '待审核', color: '#f3b44d' },
  { value: 'approved', label: '已通过', color: '#36d399' },
  { value: 'rejected', label: '已拒绝', color: '#f87171' }
]

const emit = defineEmits<{
  'error': [message: string]
  'summary-change': [summary: { total: number; pending: number; approved: number; rejected: number; categories: number }]
}>()

const tasks = ref<Task[]>([])
const categories = ref<string[]>(['全部'])
const selectedCategories = ref<string[]>([])
const selectedStatuses = ref<string[]>([])
const showCreateForm = ref(false)
const showTaskInfo = ref(false)
const selectedTask = ref<Task | null>(null)

const emitSummary = () => {
  emit('summary-change', {
    total: tasks.value.length,
    pending: tasks.value.filter((task) => task.status === 'pending').length,
    approved: tasks.value.filter((task) => task.status === 'approved').length,
    rejected: tasks.value.filter((task) => task.status === 'rejected').length,
    categories: Math.max(categories.value.length - 1, 0)
  })
}

const loadTasks = async () => {
  try {
    const response = await userApi.getTasks({ page: 1, page_size: 50 })
    if (response.success) {
      tasks.value = response.data.tasks || []
      const unique = Array.from(new Set(tasks.value.map((task) => task.category).filter(Boolean)))
      categories.value = ['全部', ...unique]
      emitSummary()
    }
  } catch (err: any) {
    emit('error', err.message)
  }
}

const handleCreateTask = async (form: TaskForm) => {
  try {
    await userApi.createTask(form)
    await loadTasks()
    showCreateForm.value = false
  } catch (err: any) {
    emit('error', err.message)
  }
}

const toggleCategory = (category: string) => {
  if (category === '全部') return void (selectedCategories.value = [])
  const index = selectedCategories.value.indexOf(category)
  index === -1 ? selectedCategories.value.push(category) : selectedCategories.value.splice(index, 1)
}

const toggleStatus = (status: string) => {
  const index = selectedStatuses.value.indexOf(status)
  index === -1 ? selectedStatuses.value.push(status) : selectedStatuses.value.splice(index, 1)
}

const filteredTasks = computed(() => tasks.value.filter((task) => {
  const categoryMatch = selectedCategories.value.length === 0 || selectedCategories.value.includes(task.category)
  const statusMatch = selectedStatuses.value.length === 0 || selectedStatuses.value.includes(task.status)
  return categoryMatch && statusMatch
}))

const pendingRatio = computed(() => tasks.value.length === 0 ? 0 : Math.round((tasks.value.filter((task) => task.status === 'pending').length / tasks.value.length) * 100))
const latestTask = computed(() => [...tasks.value].sort((a, b) => new Date(b.created_at).getTime() - new Date(a.created_at).getTime())[0])

const handleTaskClick = (task: Task) => {
  selectedTask.value = task
  showTaskInfo.value = true
}

const handleTaskUpdate = (updatedTask: Task) => {
  const index = tasks.value.findIndex((task) => task.id === updatedTask.id)
  if (index !== -1) tasks.value[index] = updatedTask
  emitSummary()
}

onMounted(loadTasks)
</script>

<template>
  <section class="tasks-page">
    <div class="tasks-layout">
      <aside class="intelligence-panel">
        <span class="eyebrow">Task Overview</span>
        <h2>任务情报态势</h2>
        <div class="intel-stat primary">
          <span>待审核占比</span>
          <strong>{{ pendingRatio }}%</strong>
          <small>高占比通常意味着审核队列正在堆积。</small>
        </div>
        <div class="intel-list">
          <article class="intel-stat"><span>任务总数</span><strong>{{ tasks.length }}</strong></article>
          <article class="intel-stat"><span>分类数量</span><strong>{{ Math.max(categories.length - 1, 0) }}</strong></article>
        </div>
        <div class="latest-card">
          <span class="eyebrow alt">Latest Entry</span>
          <h3>{{ latestTask?.name || '暂无任务' }}</h3>
          <p>{{ latestTask?.description || '创建任务后，这里会显示最近的一条任务摘要。' }}</p>
        </div>
      </aside>

      <div class="tasks-section">
        <div class="section-header">
          <div><span class="eyebrow">Task Feed</span><h2>任务列表</h2></div>
          <ConfirmButton @click="showCreateForm = true" text="创建任务" />
        </div>

        <div class="filter-board">
          <div class="filter-group">
            <label>分类筛选</label>
            <div class="tags">
              <button v-for="category in categories" :key="category" type="button" class="tag" :class="{ active: category === '全部' ? selectedCategories.length === 0 : selectedCategories.includes(category) }" @click="toggleCategory(category)">{{ category }}</button>
            </div>
          </div>
          <div class="filter-group">
            <label>状态筛选</label>
            <div class="tags">
              <button v-for="status in statusOptions" :key="status.value" type="button" class="tag status-tag" :class="{ active: selectedStatuses.includes(status.value) }" :style="{ '--tag-color': status.color }" @click="toggleStatus(status.value)">{{ status.label }}</button>
            </div>
          </div>
        </div>

        <div class="tasks-grid">
          <article v-for="task in filteredTasks" :key="task.id" class="task-card" @click="handleTaskClick(task)">
            <div class="task-card-head">
              <div>
                <span class="task-category">{{ task.category || '未分类' }}</span>
                <h3>{{ task.name }}</h3>
              </div>
              <span class="status-pill" :style="{ '--status-color': statusOptions.find((item) => item.value === task.status)?.color || '#7c8ca3' }">{{ statusOptions.find((item) => item.value === task.status)?.label || task.status }}</span>
            </div>
            <p class="task-desc">{{ task.description || '暂无描述信息。' }}</p>
            <div class="task-meta-grid">
              <div><span>申请人</span><strong>{{ task.applicant_name || '未知' }}</strong></div>
              <div><span>计划时间</span><strong>{{ task.schedule || '未指定' }}</strong></div>
            </div>
            <div class="task-footer">
              <span>{{ task.created_at ? new Date(task.created_at).toLocaleString('zh-CN') : '暂无时间' }}</span>
              <a :href="task.site_url" target="_blank" @click.stop>{{ task.site_url }}</a>
            </div>
          </article>
          <div v-if="filteredTasks.length === 0" class="empty-state">
            <strong>没有符合当前筛选条件的任务</strong>
            <p>你可以调整分类或状态标签，或者直接新建任务。</p>
          </div>
        </div>
      </div>
    </div>

    <NewTaskDialog v-if="showCreateForm" @create="handleCreateTask" @close="showCreateForm = false" />
    <TaskDetailDialog v-if="showTaskInfo" :task="selectedTask" @update:task="handleTaskUpdate" @close="showTaskInfo = false" />
  </section>
</template>

<style scoped>
.tasks-layout{display:grid;grid-template-columns:minmax(290px,.72fr) minmax(0,1.5fr);gap:18px}.intelligence-panel,.tasks-section{border:1px solid rgba(130,163,210,.12);border-radius:28px;background:linear-gradient(180deg,rgba(8,20,36,.92),rgba(9,19,35,.78));box-shadow:0 18px 40px rgba(2,8,20,.2)}.intelligence-panel,.tasks-section{padding:24px}.eyebrow{color:#78c7ff;font-size:11px;font-weight:700;letter-spacing:.22em;text-transform:uppercase}.eyebrow.alt{color:#9bd8ff}.intelligence-panel h2,.tasks-section h2,.latest-card h3,.task-card h3{color:#f4f8ff;font-weight:700}.intelligence-panel h2,.tasks-section h2{margin-top:10px;font-size:28px}.intel-stat,.latest-card,.filter-board,.task-card,.empty-state{border:1px solid rgba(130,163,210,.1);border-radius:22px;background:rgba(255,255,255,.03)}.intel-stat{margin-top:18px;padding:18px}.intel-stat.primary{background:linear-gradient(135deg,rgba(39,86,142,.44),rgba(17,40,70,.68))}.intel-stat span,.intel-stat small,.latest-card p,.filter-group label,.task-desc,.task-meta-grid span,.task-footer span,.task-footer a,.empty-state p{font-family:'Segoe UI','PingFang SC','Microsoft YaHei',sans-serif}.intel-stat span,.filter-group label,.task-meta-grid span{color:rgba(170,186,210,.76);font-size:13px}.intel-stat strong{display:block;margin-top:8px;color:#f7fbff;font-size:34px;font-weight:700}.intel-stat small,.latest-card p,.task-desc,.empty-state p{display:block;margin-top:10px;color:rgba(170,186,210,.72);line-height:1.7}.intel-list{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.latest-card{margin-top:18px;padding:18px}.latest-card h3{margin-top:10px;font-size:22px}.section-header{display:flex;justify-content:space-between;gap:20px;align-items:center}.filter-board{margin-top:18px;padding:18px;display:flex;flex-direction:column;gap:16px}.filter-group{display:flex;flex-direction:column;gap:10px}.tags{display:flex;flex-wrap:wrap;gap:10px}.tag{min-height:36px;padding:0 14px;border:1px solid rgba(130,163,210,.12);border-radius:999px;background:rgba(255,255,255,.04);color:#dce9f8;cursor:pointer;transition:transform .2s ease,background-color .2s ease,border-color .2s ease}.tag:hover{transform:translateY(-1px)}.tag.active{background:rgba(75,179,253,.18);border-color:rgba(108,201,255,.28)}.status-tag.active{background:color-mix(in srgb,var(--tag-color) 18%,rgba(255,255,255,.04));border-color:color-mix(in srgb,var(--tag-color) 50%,rgba(130,163,210,.12))}.tasks-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:16px;margin-top:18px}.task-card{padding:18px;cursor:pointer;transition:transform .22s ease,border-color .22s ease,box-shadow .22s ease}.task-card:hover{transform:translateY(-3px);border-color:rgba(108,201,255,.2);box-shadow:0 18px 34px rgba(7,17,31,.24)}.task-card-head{display:flex;justify-content:space-between;gap:16px}.task-category{display:inline-block;margin-bottom:10px;color:#78c7ff;font-size:12px;font-weight:700;letter-spacing:.14em;text-transform:uppercase}.task-card h3{font-size:20px;line-height:1.3}.status-pill{align-self:flex-start;padding:6px 10px;border-radius:999px;background:color-mix(in srgb,var(--status-color) 16%,rgba(255,255,255,.04));color:var(--status-color);font-size:12px;font-weight:700;white-space:nowrap}.task-desc{min-height:54px}.task-meta-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin-top:14px}.task-meta-grid strong{display:block;margin-top:6px;color:#edf6ff;font-size:15px;font-weight:600}.task-footer{display:flex;flex-direction:column;gap:8px;margin-top:16px;padding-top:16px;border-top:1px solid rgba(130,163,210,.08)}.task-footer span{color:rgba(157,176,202,.72);font-size:12px}.task-footer a{color:#8fdcff;text-decoration:none;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.empty-state{grid-column:1/-1;padding:26px;text-align:center}.empty-state strong{color:#f5f9ff;font-size:18px;font-weight:700}@media (max-width:1100px){.tasks-layout{grid-template-columns:1fr}}@media (max-width:640px){.intelligence-panel,.tasks-section{padding:20px;border-radius:22px}.section-header,.task-card-head{flex-direction:column;align-items:flex-start}.intel-list,.task-meta-grid{grid-template-columns:1fr}}
</style>
