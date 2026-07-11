<script setup lang="ts">
import { ref } from 'vue'
import CancelButton from '@/components/common/CancelButton.vue'
import ConfirmButton from '@/components/common/ConfirmButton.vue'
import ErrorNotification from '@/components/common/ErrorNotification.vue'

interface TaskForm {
  name: string
  description: string
  category: string
  site_url: string
  schedule: string
}

const emit = defineEmits<{
  'create': [form: TaskForm]
  'close': []
}>()

const taskForm = ref<TaskForm>({
  name: '',
  description: '',
  category: '',
  site_url: '',
  schedule: ''
})

const errorMessage = ref('')
const showError = ref(false)

const validateTaskForm = () => {
  if (!taskForm.value.name.trim()) throw new Error('任务名称不能为空')
  if (!taskForm.value.category.trim()) throw new Error('分类不能为空')
  if (!taskForm.value.site_url.trim()) throw new Error('网站地址不能为空')
}

const handleCreate = () => {
  try {
    validateTaskForm()
    emit('create', taskForm.value)
  } catch (error: any) {
    errorMessage.value = error.message
    showError.value = true
  }
}
</script>

<template>
  <div class="modal-overlay" @click.self="emit('close')">
    <div class="modal-content">
      <div class="modal-head">
        <div>
          <span class="eyebrow">Create Task</span>
          <h3>创建新任务</h3>
        </div>
      </div>

      <form class="form-grid" @submit.prevent="handleCreate">
        <label class="field">
          <span>任务名称</span>
          <input v-model="taskForm.name" type="text" placeholder="请输入任务名称" required />
        </label>
        <label class="field">
          <span>分类</span>
          <input v-model="taskForm.category" type="text" placeholder="例如：漏洞、站点、情报" required />
        </label>
        <label class="field field-full">
          <span>网站地址</span>
          <input v-model="taskForm.site_url" type="url" placeholder="https://example.com" required />
        </label>
        <label class="field field-full">
          <span>任务描述</span>
          <textarea v-model="taskForm.description" placeholder="补充任务背景、目标和注意事项"></textarea>
        </label>
        <label class="field field-full">
          <span>计划时间</span>
          <input v-model="taskForm.schedule" type="text" placeholder="例如：2025-03-01 / 每周同步" />
        </label>

        <div class="button-group field-full">
          <CancelButton @click="emit('close')" />
          <ConfirmButton @click="handleCreate" text="创建任务" />
        </div>
      </form>
    </div>
  </div>

  <ErrorNotification :message="errorMessage" :show="showError" @close="showError = false" />
</template>

<style scoped>
.modal-overlay{position:fixed;inset:0;background:rgba(3,8,16,.7);backdrop-filter:blur(10px);display:flex;justify-content:center;align-items:center;padding:20px;z-index:1000}.modal-content{width:min(760px,100%);padding:24px;border:1px solid rgba(130,163,210,.14);border-radius:28px;background:linear-gradient(180deg,rgba(8,20,36,.96),rgba(9,19,35,.9));box-shadow:0 24px 60px rgba(0,0,0,.34)}.eyebrow{color:#78c7ff;font-size:11px;font-weight:700;letter-spacing:.22em;text-transform:uppercase}.modal-head h3{margin-top:8px;color:#f4f8ff;font-size:28px;font-weight:700}.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px;margin-top:22px}.field{display:flex;flex-direction:column;gap:10px}.field-full{grid-column:1/-1}.field span{color:rgba(170,186,210,.8);font-size:13px}.field input,.field textarea{width:100%;border:1px solid rgba(130,163,210,.14);border-radius:16px;background:rgba(255,255,255,.04);padding:14px 16px;color:#eef6ff}.field textarea{min-height:140px;resize:vertical}.button-group{display:flex;justify-content:flex-end;gap:12px;margin-top:8px}@media (max-width:640px){.modal-content{padding:20px;border-radius:22px}.form-grid{grid-template-columns:1fr}.button-group{flex-direction:column}}
</style>
