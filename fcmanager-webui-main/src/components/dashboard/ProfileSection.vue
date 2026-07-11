<script setup lang="ts">
import { computed, ref } from 'vue'
import { userApi } from '@/services/api'
import CancelButton from '@/components/common/CancelButton.vue'
import ConfirmButton from '@/components/common/ConfirmButton.vue'

interface Profile {
  nickname: string
  name: string
  department: string
  role: string
}

const props = defineProps<{
  profile: Profile
}>()

const emit = defineEmits<{
  'update:profile': [profile: Profile]
  'error': [message: string]
}>()

const isEditing = ref(false)
const editingProfile = ref<Profile>({
  nickname: '',
  name: '',
  department: '',
  role: 'user'
})

const identityCards = computed(() => [
  { label: '显示昵称', value: props.profile.nickname || '未填写' },
  { label: '真实姓名', value: props.profile.name || '未填写' },
  { label: '所属部门', value: props.profile.department || '未填写' },
  { label: '角色级别', value: props.profile.role || 'user' }
])

const profileHighlights = computed(() => [
  {
    title: '账户状态',
    value: props.profile.nickname || props.profile.name ? '已激活' : '待完善',
    note: '建议补全昵称、姓名和部门信息。'
  },
  {
    title: '资料同步',
    value: props.profile.department ? '正常' : '需补充',
    note: '资料越完整，后续工作台识别越清晰。'
  }
])

const handleEditProfile = () => {
  isEditing.value = true
  editingProfile.value = { ...props.profile }
}

const handleSaveProfile = async () => {
  try {
    await userApi.updateProfile(editingProfile.value)
    emit('update:profile', { ...editingProfile.value })
    isEditing.value = false
  } catch (err: any) {
    emit('error', err.message)
  }
}
</script>

<template>
  <section class="profile-page">
    <div class="profile-grid">
      <article class="profile-card identity-card">
        <div class="card-head">
          <div>
            <span class="eyebrow">Identity Record</span>
            <h2>身份档案</h2>
          </div>
          <ConfirmButton v-if="!isEditing" @click="handleEditProfile" text="编辑资料" />
        </div>

        <template v-if="!isEditing">
          <div class="identity-grid">
            <div v-for="item in identityCards" :key="item.label" class="identity-item">
              <span>{{ item.label }}</span>
              <strong>{{ item.value }}</strong>
            </div>
          </div>
        </template>

        <template v-else>
          <div class="edit-grid">
            <label class="field">
              <span>昵称</span>
              <input v-model="editingProfile.nickname" type="text" placeholder="请输入昵称" />
            </label>
            <label class="field">
              <span>姓名</span>
              <input v-model="editingProfile.name" type="text" placeholder="请输入姓名" />
            </label>
            <label class="field field-full">
              <span>部门</span>
              <input v-model="editingProfile.department" type="text" placeholder="请输入部门" />
            </label>
          </div>

          <div class="button-group">
            <CancelButton @click="isEditing = false" />
            <ConfirmButton @click="handleSaveProfile" text="保存资料" />
          </div>
        </template>
      </article>

      <article class="profile-card overview-card">
        <span class="eyebrow">Profile Overview</span>
        <h3>资料态势</h3>
        <div class="overview-list">
          <div v-for="item in profileHighlights" :key="item.title" class="overview-item">
            <div>
              <p>{{ item.title }}</p>
              <small>{{ item.note }}</small>
            </div>
            <strong>{{ item.value }}</strong>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.profile-page {
  min-height: 100%;
}

.profile-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.6fr) minmax(320px, 0.9fr);
  gap: 18px;
}

.profile-card {
  border: 1px solid rgba(130, 163, 210, 0.12);
  border-radius: 28px;
  background: linear-gradient(180deg, rgba(8, 20, 36, 0.92), rgba(9, 19, 35, 0.78));
  box-shadow: 0 18px 40px rgba(2, 8, 20, 0.2);
}

.identity-card {
  padding: 28px;
}

.card-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
}

.eyebrow {
  color: #78c7ff;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
}

.identity-card h2,
.overview-card h3 {
  margin-top: 10px;
  color: #f4f8ff;
  font-size: 30px;
  font-weight: 700;
}

.identity-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  margin-top: 28px;
}

.identity-item,
.overview-item {
  padding: 18px;
  border: 1px solid rgba(130, 163, 210, 0.1);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.03);
}

.identity-item span,
.field span,
.overview-item p,
.overview-item small {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.identity-item span,
.overview-item p {
  color: rgba(170, 186, 210, 0.76);
  font-size: 13px;
}

.identity-item strong,
.overview-item strong {
  display: block;
  margin-top: 10px;
  color: #f8fbff;
  font-size: 22px;
  font-weight: 700;
  word-break: break-word;
}

.edit-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  margin-top: 28px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.field-full {
  grid-column: 1 / -1;
}

.field span {
  color: rgba(170, 186, 210, 0.8);
  font-size: 13px;
}

.field input {
  width: 100%;
  min-height: 48px;
  padding: 0 16px;
  border: 1px solid rgba(130, 163, 210, 0.14);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.04);
  color: #eef6ff;
  transition: border-color 0.22s ease, box-shadow 0.22s ease, background-color 0.22s ease;
}

.field input:focus {
  border-color: rgba(117, 203, 255, 0.36);
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 0 0 4px rgba(75, 179, 253, 0.08);
}

.button-group {
  display: flex;
  gap: 12px;
  margin-top: 24px;
}

.overview-card {
  padding: 24px;
}

.overview-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-top: 24px;
}

.overview-item {
  display: flex;
  justify-content: space-between;
  gap: 18px;
  align-items: flex-start;
}

.overview-item small {
  display: block;
  margin-top: 8px;
  color: rgba(170, 186, 210, 0.68);
  line-height: 1.6;
}

.overview-item strong {
  margin-top: 0;
  font-size: 18px;
  white-space: nowrap;
}

@media (max-width: 980px) {
  .profile-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .identity-card,
  .overview-card {
    padding: 20px;
    border-radius: 22px;
  }

  .identity-grid,
  .edit-grid {
    grid-template-columns: 1fr;
  }

  .card-head {
    flex-direction: column;
  }

  .button-group {
    flex-wrap: wrap;
  }
}
</style>
