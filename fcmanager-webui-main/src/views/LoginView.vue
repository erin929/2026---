<script setup lang="ts">
import { computed, ref } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import { userApi } from '@/services/api'

const router = useRouter()
const username = ref('')
const password = ref('')
const errorMessage = ref('')
const isLoading = ref(false)

const canSubmit = computed(() => username.value.trim() !== '' && password.value.trim() !== '')

const handleSubmit = async () => {
  try {
    isLoading.value = true
    errorMessage.value = ''

    const response = await userApi.login(username.value, password.value)
    localStorage.setItem('token', response.access_token)
    router.push('/dashboard')
  } catch (error: any) {
    errorMessage.value = error.message
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <main class="auth-page">
    <section class="auth-shell">
      <aside class="auth-aside">
        <RouterLink to="/" class="brand-link">FCManager</RouterLink>
        <p class="aside-tag">登录入口</p>
        <h1>回到任务台，继续处理你的检索与审核流程。</h1>
        <p class="aside-copy">
          登录后可以查看账户资料、任务状态以及当前系统中的审核与结果回看信息。
        </p>

        <ul class="aside-list">
          <li>账户登录状态校验</li>
          <li>任务与资料统一管理</li>
          <li>与后端接口直接联动</li>
        </ul>
      </aside>

      <div class="auth-card">
        <div class="card-header">
          <p>欢迎回来</p>
          <h2>登录系统</h2>
        </div>

        <form class="auth-form" @submit.prevent="handleSubmit">
          <label class="field">
            <span>用户名</span>
            <input
              v-model="username"
              type="text"
              placeholder="请输入用户名"
              :disabled="isLoading"
              required
            />
          </label>

          <label class="field">
            <span>密码</span>
            <input
              v-model="password"
              type="password"
              placeholder="请输入密码"
              :disabled="isLoading"
              required
            />
          </label>

          <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>

          <button class="submit-button" type="submit" :disabled="isLoading || !canSubmit">
            {{ isLoading ? '登录中...' : '登录' }}
          </button>

          <p class="switch-text">
            还没有账号？
            <RouterLink to="/register">立即注册</RouterLink>
          </p>
        </form>
      </div>
    </section>
  </main>
</template>

<style scoped>
.auth-page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  background:
    radial-gradient(circle at left top, rgba(183, 143, 70, 0.18), transparent 26%),
    linear-gradient(180deg, #0b1120 0%, #0e1628 55%, #09101b 100%);
}

.auth-shell {
  width: min(1100px, 100%);
  display: grid;
  grid-template-columns: minmax(320px, 0.95fr) minmax(360px, 0.85fr);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 28px;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(20px);
  box-shadow: 0 22px 60px rgba(0, 0, 0, 0.24);
}

.auth-aside,
.auth-card {
  padding: 42px;
}

.auth-aside {
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0.02));
  color: #ecf1f8;
}

.brand-link,
.switch-text a {
  color: #e2c382;
}

.brand-link {
  display: inline-block;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.aside-tag,
.card-header p,
.field span {
  margin-top: 22px;
  color: #8fb2ea;
  font-size: 12px;
  letter-spacing: 0.24em;
  text-transform: uppercase;
}

.auth-aside h1,
.card-header h2 {
  margin-top: 16px;
  color: #f3f5f8;
  font-family: Georgia, 'Times New Roman', 'STZhongsong', serif;
}

.auth-aside h1 {
  font-size: clamp(30px, 4vw, 48px);
  line-height: 1.12;
}

.aside-copy,
.aside-list li,
.field input,
.error-message,
.switch-text,
.submit-button {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.aside-copy {
  margin-top: 18px;
  line-height: 1.9;
  color: rgba(236, 241, 248, 0.74);
}

.aside-list {
  margin-top: 24px;
  padding-left: 18px;
}

.aside-list li {
  color: rgba(236, 241, 248, 0.76);
  line-height: 2;
}

.auth-card {
  background: rgba(7, 12, 22, 0.72);
}

.card-header h2 {
  font-size: 34px;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 18px;
  margin-top: 26px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.field span {
  margin-top: 0;
}

.field input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.04);
  color: #f1f5fb;
  font-size: 15px;
  transition: border-color 0.25s ease, background-color 0.25s ease, box-shadow 0.25s ease;
}

.field input::placeholder {
  color: rgba(241, 245, 251, 0.38);
}

.field input:focus {
  outline: none;
  border-color: rgba(226, 195, 130, 0.65);
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 0 0 4px rgba(226, 195, 130, 0.08);
}

.error-message {
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(170, 59, 59, 0.16);
  color: #ffb4b4;
  font-size: 14px;
}

.submit-button {
  margin-top: 6px;
  padding: 14px 18px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #d4b06b 0%, #f0dec2 100%);
  color: #09111b;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.25s ease, box-shadow 0.25s ease, opacity 0.25s ease;
  box-shadow: 0 14px 28px rgba(138, 106, 48, 0.28);
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-1px);
}

.submit-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.switch-text {
  color: rgba(236, 241, 248, 0.72);
  text-align: center;
}

@media (max-width: 920px) {
  .auth-shell {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .auth-page {
    padding: 14px;
  }

  .auth-aside,
  .auth-card {
    padding: 28px 22px;
  }

  .auth-shell {
    border-radius: 22px;
  }
}
</style>
