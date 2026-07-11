<script setup lang="ts">
import { ref, watch } from 'vue'
import { userApi } from '@/services/api'
import CancelButton from '@/components/common/CancelButton.vue'
import ConfirmButton from '@/components/common/ConfirmButton.vue'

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

const props = defineProps<{
  task: Task | null
}>()

const emit = defineEmits<{
  'update:task': [task: Task]
  'close': []
}>()

const taskInfo = ref<any>(null)
const loading = ref(false)
const isEditing = ref(false)
const editingTask = ref({
  name: '',
  description: '',
  site_url: '',
  schedule: ''
})

const statusOptions = [
  { value: 'pending', label: '待审核', color: '#f3b44d' },
  { value: 'approved', label: '已通过', color: '#36d399' },
  { value: 'rejected', label: '已拒绝', color: '#f87171' }
]

const startEditing = () => {
  editingTask.value = {
    name: props.task?.name || '',
    description: props.task?.description || '',
    site_url: props.task?.site_url || '',
    schedule: props.task?.schedule || ''
  }
  isEditing.value = true
}

const handleModifyTask = async () => {
  if (!props.task) return
  try {
    const response = await userApi.modifyTask({
      task_id: props.task.id,
      name: editingTask.value.name,
      description: editingTask.value.description,
      url: editingTask.value.site_url,
      schedule: editingTask.value.schedule
    })
    if (response.success) {
      emit('update:task', { ...props.task, ...editingTask.value })
      isEditing.value = false
      emit('close')
    }
  } catch (err) {
    console.error(err)
  }
}

watch(() => props.task, async (newTask) => {
  taskInfo.value = null
  if (newTask?.status === 'approved' && newTask.fc_task_id) {
    try {
      loading.value = true
      const response = await userApi.getTaskInfo(newTask.fc_task_id)
      if (response.success) taskInfo.value = response.data
    } catch (err) {
      console.error(err)
    } finally {
      loading.value = false
    }
  }
}, { immediate: true })
</script>

<template>
  <div class="modal-overlay" @click.self="emit('close')">
    <div class="modal-content">
      <div class="modal-head">
        <div>
          <span class="eyebrow">Task Detail</span>
          <h3>{{ task?.name || '任务详情' }}</h3>
        </div>
        <span class="status-pill" :style="{ '--status-color': statusOptions.find((item) => item.value === task?.status)?.color || '#7c8ca3' }">
          {{ statusOptions.find((item) => item.value === task?.status)?.label || task?.status }}
        </span>
      </div>

      <template v-if="task?.status === 'approved' && (taskInfo || loading)">
        <div class="intel-body">
          <div v-if="loading" class="loading">任务情报加载中...</div>
          <template v-else-if="taskInfo?.data?.data">
            <article v-for="(item, index) in taskInfo.data.data" :key="index" class="intel-entry">
              <div class="markdown-content" v-html="item.markdown"></div>
              <div class="metadata">
                <p>来源：<a :href="item.metadata.sourceURL" target="_blank">{{ item.metadata.sourceURL }}</a></p>
                <p>状态码：{{ item.metadata.statusCode }}</p>
                <p>标题：{{ item.metadata.title }}</p>
              </div>
            </article>
          </template>
        </div>
      </template>

      <template v-else>
        <div v-if="!isEditing" class="task-details">
          <div class="detail-item"><label>任务名称</label><span>{{ task?.name }}</span></div>
          <div class="detail-item"><label>分类</label><span>{{ task?.category }}</span></div>
          <div class="detail-item detail-full"><label>任务描述</label><span>{{ task?.description || '暂无描述' }}</span></div>
          <div class="detail-item"><label>网站地址</label><span>{{ task?.site_url }}</span></div>
          <div class="detail-item"><label>计划时间</label><span>{{ task?.schedule || '未指定' }}</span></div>
        </div>

        <div v-else class="task-details">
          <label class="detail-item"><label>任务名称</label><input v-model="editingTask.name" type="text" /></label>
          <label class="detail-item"><label>网站地址</label><input v-model="editingTask.site_url" type="text" /></label>
          <label class="detail-item detail-full"><label>任务描述</label><textarea v-model="editingTask.description"></textarea></label>
          <label class="detail-item"><label>计划时间</label><input v-model="editingTask.schedule" type="text" /></label>
        </div>
      </template>

      <div class="button-group">
        <CancelButton text="关闭" @click="emit('close')" />
        <ConfirmButton v-if="task?.status !== 'approved' && !isEditing" text="编辑任务" @click="startEditing" />
        <ConfirmButton v-if="isEditing" text="保存修改" @click="handleModifyTask" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-overlay{position:fixed;inset:0;background:rgba(3,8,16,.7);backdrop-filter:blur(10px);display:flex;justify-content:center;align-items:center;padding:20px;z-index:1000}.modal-content{width:min(920px,100%);max-height:90vh;overflow:auto;padding:24px;border:1px solid rgba(130,163,210,.14);border-radius:28px;background:linear-gradient(180deg,rgba(8,20,36,.96),rgba(9,19,35,.9));box-shadow:0 24px 60px rgba(0,0,0,.34)}.modal-head{display:flex;justify-content:space-between;gap:16px;align-items:flex-start}.eyebrow{color:#78c7ff;font-size:11px;font-weight:700;letter-spacing:.22em;text-transform:uppercase}.modal-head h3{margin-top:8px;color:#f4f8ff;font-size:28px;font-weight:700}.status-pill{padding:6px 10px;border-radius:999px;background:color-mix(in srgb,var(--status-color) 16%,rgba(255,255,255,.04));color:var(--status-color);font-size:12px;font-weight:700;white-space:nowrap}.intel-body{margin-top:20px;display:flex;flex-direction:column;gap:16px}.intel-entry,.metadata,.detail-item{border:1px solid rgba(130,163,210,.1);border-radius:20px;background:rgba(255,255,255,.03)}.intel-entry{padding:18px}.markdown-content{color:#eef6ff;line-height:1.7}.markdown-content :deep(h1),.markdown-content :deep(h2),.markdown-content :deep(h3){margin:0 0 10px;color:#fff}.markdown-content :deep(a),.metadata a{color:#8fdcff}.metadata{margin-top:14px;padding:14px;color:rgba(170,186,210,.76)}.metadata p{margin:6px 0}.loading{padding:28px;text-align:center;color:rgba(170,186,210,.76)}.task-details{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;margin-top:20px}.detail-item{display:flex;flex-direction:column;gap:8px;padding:16px}.detail-full{grid-column:1/-1}.detail-item label{color:rgba(170,186,210,.74);font-size:13px}.detail-item span,.detail-item input,.detail-item textarea{color:#eef6ff}.detail-item input,.detail-item textarea{width:100%;border:1px solid rgba(130,163,210,.14);border-radius:14px;background:rgba(255,255,255,.04);padding:12px 14px}.detail-item textarea{min-height:120px;resize:vertical}.button-group{display:flex;justify-content:flex-end;gap:12px;margin-top:24px}@media (max-width:640px){.modal-content{padding:20px;border-radius:22px}.modal-head,.button-group{flex-direction:column;align-items:stretch}.task-details{grid-template-columns:1fr}}
</style>
