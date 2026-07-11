<script setup lang="ts">
import { ref } from 'vue'

const activeMenu = ref('profile')

const props = defineProps<{
  username: string
  isAdmin?: boolean
}>()

const emit = defineEmits<{
  (e: 'change', key: string): void
}>()

interface MenuItem {
  key: string
  label: string
  count: string
  hint: string
}

const menuItems: MenuItem[] = [
  { key: 'profile', label: '身份档案', count: '01', hint: '账户、角色与基础信息' },
  { key: 'tasks', label: '任务情报台', count: '02', hint: '任务追踪、分类筛选与详情分析' }
]

const handleMenuClick = (key: string) => {
  activeMenu.value = key
  emit('change', key)
}
</script>

<template>
  <aside class="side-menu">
    <div class="menu-shell">
      <div class="brand-block" @click="$router.push('/')">
        <div class="brand-mark">FC</div>
        <div>
          <p>FCManager</p>
          <small>Threat Intelligence Console</small>
        </div>
      </div>

      <div class="menu-overview">
        <span class="panel-label">Workspace</span>
        <h2>分析控制台</h2>
        <p>把任务、资料与结果视图汇总到一个更像情报平台的工作区里。</p>
      </div>

      <nav class="menu-list">
        <button
          v-for="item in menuItems"
          :key="item.key"
          type="button"
          :class="['menu-item', { active: activeMenu === item.key }]"
          @click="handleMenuClick(item.key)"
        >
          <span class="menu-count">{{ item.count }}</span>
          <span class="menu-text">
            <strong>{{ item.label }}</strong>
            <small>{{ item.hint }}</small>
          </span>
        </button>
      </nav>

      <div class="status-card">
        <span class="panel-label">Session</span>
        <div class="status-row">
          <span class="status-dot"></span>
          <strong>在线</strong>
        </div>
        <p>当前前端已切换为更高信息密度的暗色指挥台风格。</p>
      </div>

      <div :class="['user-card', { 'admin-rainbow': isAdmin }]">
        <span class="panel-label">Operator</span>
        <strong>{{ username }}</strong>
        <small>{{ isAdmin ? '管理员权限已启用' : '标准用户权限' }}</small>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.side-menu {
  width: 310px;
  min-width: 310px;
  padding: 20px;
}

.menu-shell {
  position: sticky;
  top: 20px;
  min-height: calc(100vh - 40px);
  display: flex;
  flex-direction: column;
  gap: 18px;
  padding: 24px 20px;
  border: 1px solid rgba(131, 164, 212, 0.14);
  border-radius: 28px;
  background:
    linear-gradient(180deg, rgba(9, 21, 38, 0.96), rgba(7, 16, 29, 0.92));
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.03), 0 22px 50px rgba(1, 8, 18, 0.38);
  backdrop-filter: blur(20px);
}

.brand-block {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.03);
  cursor: pointer;
  transition: transform 0.22s ease, background-color 0.22s ease;
}

.brand-block:hover {
  transform: translateY(-1px);
  background: rgba(255, 255, 255, 0.05);
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 54px;
  height: 54px;
  border-radius: 18px;
  background: linear-gradient(135deg, #51b7ff 0%, #82fff0 100%);
  color: #03101d;
  font-size: 20px;
  font-weight: 800;
  letter-spacing: 0.08em;
  box-shadow: 0 16px 34px rgba(78, 180, 255, 0.22);
}

.brand-block p,
.brand-block small,
.menu-overview p,
.menu-item small,
.status-card p,
.user-card small {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.brand-block p {
  color: #f5f9ff;
  font-size: 18px;
  font-weight: 700;
}

.brand-block small {
  color: rgba(171, 190, 216, 0.72);
}

.panel-label {
  color: #78c7ff;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
}

.menu-overview,
.status-card,
.user-card {
  padding: 16px;
  border-radius: 20px;
  border: 1px solid rgba(123, 155, 198, 0.12);
  background: rgba(255, 255, 255, 0.03);
}

.menu-overview h2,
.user-card strong {
  margin-top: 8px;
  color: #f2f7ff;
}

.menu-overview h2 {
  font-size: 24px;
  font-weight: 700;
}

.menu-overview p,
.status-card p,
.user-card small {
  margin-top: 10px;
  color: rgba(174, 190, 212, 0.76);
  line-height: 1.75;
}

.menu-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 14px;
  width: 100%;
  padding: 16px;
  text-align: left;
  border: 1px solid rgba(123, 155, 198, 0.08);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.02);
  color: #dce8f5;
  cursor: pointer;
  transition: transform 0.22s ease, border-color 0.22s ease, background-color 0.22s ease, box-shadow 0.22s ease;
}

.menu-item:hover {
  transform: translateX(3px);
  border-color: rgba(90, 182, 255, 0.22);
  background: rgba(75, 179, 253, 0.08);
}

.menu-item.active {
  border-color: rgba(96, 197, 255, 0.3);
  background: linear-gradient(135deg, rgba(44, 93, 150, 0.44), rgba(16, 48, 82, 0.62));
  box-shadow: 0 16px 36px rgba(16, 48, 82, 0.32);
}

.menu-count {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.06);
  color: #89d1ff;
  font-weight: 700;
}

.menu-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.menu-text strong {
  font-size: 15px;
  font-weight: 700;
}

.menu-text small {
  color: rgba(184, 199, 221, 0.68);
  line-height: 1.45;
}

.status-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
  color: #edf8ff;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #36d399;
  box-shadow: 0 0 14px rgba(54, 211, 153, 0.55);
}

.user-card {
  margin-top: auto;
}

.user-card strong {
  display: block;
  font-size: 18px;
  word-break: break-all;
}

.admin-rainbow strong {
  background: linear-gradient(90deg, #5fd0ff, #7ffff1, #f7d37d, #ff9c7d, #e18bff, #5fd0ff);
  background-size: 200% auto;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: rainbow 4s linear infinite;
}

@keyframes rainbow {
  0% { background-position: 0% 50%; }
  100% { background-position: 200% 50%; }
}

@media (max-width: 1180px) {
  .side-menu {
    width: 100%;
    min-width: 0;
    padding: 20px 20px 0;
  }

  .menu-shell {
    position: static;
    min-height: auto;
  }
}
</style>
