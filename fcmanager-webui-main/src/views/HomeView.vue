<script setup lang="ts">
import { RouterLink } from 'vue-router'

const metrics = [
  {
    value: '24',
    label: '今日任务',
    note: '采集、抽取与问答任务统一追踪'
  },
  {
    value: '7 类',
    label: '数据对象',
    note: '覆盖实体、关系、事件与文本证据'
  },
  {
    value: '3 步',
    label: '核心流程',
    note: '检索、关联、生成，一条链路完成'
  }
]

const capabilities = [
  {
    title: '统一入口',
    description: '把账户、任务、结果回看与基础资料集中到一个界面里，减少来回切换。'
  },
  {
    title: '图谱化组织',
    description: '不只保存文本，还把人物、组织、漏洞、事件之间的关系串起来。'
  },
  {
    title: '问答有依据',
    description: '先检索证据，再生成回答，尽量让结果能追溯、能解释。'
  }
]

const workflow = [
  {
    step: '01',
    title: '接入数据',
    description: '录入文本线索、站点信息与任务配置，形成统一数据入口。'
  },
  {
    step: '02',
    title: '构建关联',
    description: '对实体与关系进行整理，把零散信息组织成可检索结构。'
  },
  {
    step: '03',
    title: '面向问题检索',
    description: '先召回相关证据，再结合上下文生成回答，避免纯生成式输出。'
  }
]

const boardItems = [
  { label: '待审核账户', value: '06', tone: 'amber' },
  { label: '运行中任务', value: '11', tone: 'blue' },
  { label: '已归档结果', value: '128', tone: 'slate' }
]

const evidenceList = [
  '漏洞公告与版本影响范围',
  '社交平台公开情报文本',
  '历史任务结果与人工备注'
]
</script>

<template>
  <main class="home-page">
    <section class="hero">
      <header class="topbar">
        <div class="brand">
          <span class="brand-mark">FC</span>
          <div>
            <p>FCManager</p>
            <small>知识图谱情报管理平台</small>
          </div>
        </div>

        <nav class="nav-links">
          <a href="#capabilities">能力概览</a>
          <a href="#workflow">流程设计</a>
          <RouterLink to="/login">登录</RouterLink>
        </nav>
      </header>

      <div class="hero-grid">
        <div class="hero-copy">
          <p class="kicker">Knowledge Graph × Retrieval Augmented QA</p>
          <h1>把检索、图谱和任务管理放到一个真正能展示的前端里。</h1>
          <p class="summary">
            这是一个偏研究型、但尽量按产品方式组织的首页。它不强调夸张视觉，
            而是突出系统的实际结构：账户管理、任务流、证据检索与结果回看。
          </p>

          <div class="actions">
            <RouterLink class="primary-action" to="/login">进入系统</RouterLink>
            <RouterLink class="secondary-action" to="/register">申请账户</RouterLink>
          </div>

          <div class="metric-row">
            <article v-for="item in metrics" :key="item.label" class="metric-card">
              <strong>{{ item.value }}</strong>
              <span>{{ item.label }}</span>
              <p>{{ item.note }}</p>
            </article>
          </div>
        </div>

        <aside class="hero-board" aria-label="系统概览">
          <div class="board-window">
            <div class="window-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>

            <section class="board-section board-header">
              <div>
                <p class="section-label">当前状态</p>
                <h2>控制台概览</h2>
              </div>
              <span class="status-badge">online</span>
            </section>

            <section class="board-section stat-list">
              <article
                v-for="item in boardItems"
                :key="item.label"
                class="stat-item"
                :class="item.tone"
              >
                <span>{{ item.label }}</span>
                <strong>{{ item.value }}</strong>
              </article>
            </section>

            <section class="board-section trace-panel">
              <div class="trace-header">
                <div>
                  <p class="section-label">问答链路</p>
                  <h3>证据优先</h3>
                </div>
                <small>最近更新 2 分钟前</small>
              </div>

              <div class="trace-flow">
                <span>问题输入</span>
                <span>证据召回</span>
                <span>关系关联</span>
                <span>答案整理</span>
              </div>
            </section>

            <section class="board-section evidence-panel">
              <p class="section-label">已接入证据类型</p>
              <ul>
                <li v-for="item in evidenceList" :key="item">{{ item }}</li>
              </ul>
            </section>
          </div>
        </aside>
      </div>
    </section>

    <section id="capabilities" class="content-section capabilities-section">
      <div class="section-intro">
        <p class="kicker">能力概览</p>
        <h2>界面不是为了堆概念，而是为了让功能层次更清楚。</h2>
      </div>

      <div class="capability-grid">
        <article v-for="item in capabilities" :key="item.title" class="capability-card">
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
        </article>
      </div>
    </section>

    <section id="workflow" class="content-section workflow-section">
      <div class="section-intro compact">
        <p class="kicker">流程设计</p>
        <h2>从数据进入系统，到得到可追溯答案，中间每一步都能解释。</h2>
      </div>

      <div class="workflow-list">
        <article v-for="item in workflow" :key="item.step" class="workflow-card">
          <span class="workflow-step">{{ item.step }}</span>
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
        </article>
      </div>
    </section>
  </main>
</template>

<style scoped>
.home-page {
  min-height: 100vh;
  color: #e7edf5;
  background:
    radial-gradient(circle at top left, rgba(182, 145, 73, 0.16), transparent 22%),
    radial-gradient(circle at right top, rgba(68, 111, 185, 0.18), transparent 24%),
    linear-gradient(180deg, #0a1220 0%, #0d1525 52%, #0a0f19 100%);
}

.home-page::before {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
  background-size: 36px 36px;
  mask-image: radial-gradient(circle at center, #000 55%, transparent 100%);
}

.hero,
.content-section {
  position: relative;
  z-index: 1;
  width: min(1180px, calc(100% - 40px));
  margin: 0 auto;
}

.hero {
  padding: 28px 0 44px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  padding: 6px 0 28px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 46px;
  height: 46px;
  border-radius: 14px;
  background: linear-gradient(135deg, #d0aa62 0%, #8e6d2d 100%);
  color: #09111d;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.brand p,
.brand small,
.nav-links a,
.summary,
.metric-card p,
.capability-card p,
.workflow-card p,
.trace-flow span,
.evidence-panel li,
.stat-item span,
.trace-header small {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.brand p {
  font-size: 16px;
  font-weight: 600;
}

.brand small {
  color: rgba(231, 237, 245, 0.58);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 18px;
}

.nav-links a {
  color: rgba(231, 237, 245, 0.78);
  font-size: 14px;
}

.nav-links a:hover {
  color: #ffffff;
}

.hero-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.02fr) minmax(360px, 0.98fr);
  gap: 38px;
  align-items: center;
  min-height: calc(100vh - 110px);
}

.kicker,
.section-label {
  color: #8fb2ea;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.26em;
}

.hero-copy h1,
.section-intro h2,
.board-header h2,
.trace-header h3,
.capability-card h3,
.workflow-card h3 {
  font-family: Georgia, 'Times New Roman', 'STZhongsong', serif;
}

.hero-copy h1 {
  margin-top: 16px;
  max-width: 10.5ch;
  font-size: clamp(44px, 7vw, 76px);
  line-height: 1.03;
  letter-spacing: 0.015em;
}

.summary {
  max-width: 620px;
  margin-top: 22px;
  font-size: 17px;
  line-height: 1.9;
  color: rgba(231, 237, 245, 0.78);
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 34px;
}

.primary-action,
.secondary-action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 140px;
  padding: 13px 22px;
  border-radius: 999px;
  font-weight: 600;
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease,
    border-color 0.25s ease,
    background-color 0.25s ease;
}

.primary-action {
  color: #08111d;
  background: linear-gradient(135deg, #d7b370 0%, #f0dcc0 100%);
  box-shadow: 0 14px 30px rgba(145, 115, 55, 0.3);
}

.secondary-action {
  color: #ecf2fb;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.05);
}

.primary-action:hover,
.secondary-action:hover {
  transform: translateY(-2px);
}

.metric-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin-top: 36px;
}

.metric-card,
.board-window,
.capability-card,
.workflow-card {
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(255, 255, 255, 0.045);
  backdrop-filter: blur(18px);
  box-shadow: 0 18px 50px rgba(0, 0, 0, 0.2);
}

.metric-card {
  padding: 18px;
  border-radius: 20px;
}

.metric-card strong {
  display: block;
  font-size: 30px;
  color: #e1c58d;
}

.metric-card span {
  display: block;
  margin-top: 8px;
  font-size: 15px;
  font-weight: 600;
}

.metric-card p {
  margin-top: 8px;
  font-size: 13px;
  line-height: 1.75;
  color: rgba(231, 237, 245, 0.65);
}

.hero-board {
  display: flex;
  justify-content: center;
}

.board-window {
  width: min(100%, 520px);
  padding: 18px;
  border-radius: 28px;
}

.window-dots {
  display: flex;
  gap: 8px;
  margin-bottom: 18px;
}

.window-dots span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
}

.board-section {
  border-radius: 22px;
  background: rgba(8, 15, 27, 0.62);
}

.board-header,
.trace-panel,
.evidence-panel {
  padding: 18px;
}

.board-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
}

.board-header h2 {
  margin-top: 6px;
  font-size: 28px;
}

.status-badge {
  padding: 6px 10px;
  border-radius: 999px;
  background: rgba(83, 167, 114, 0.18);
  color: #9fe0b2;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.stat-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin-top: 14px;
  background: transparent;
}

.stat-item {
  padding: 16px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.04);
}

.stat-item strong {
  display: block;
  margin-top: 10px;
  font-size: 26px;
}

.stat-item.amber strong {
  color: #e2bf7f;
}

.stat-item.blue strong {
  color: #8bb9ff;
}

.stat-item.slate strong {
  color: #d7e2f2;
}

.trace-panel {
  margin-top: 14px;
}

.trace-header {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  align-items: end;
}

.trace-header h3 {
  margin-top: 6px;
  font-size: 24px;
}

.trace-header small {
  color: rgba(231, 237, 245, 0.56);
}

.trace-flow {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  margin-top: 18px;
}

.trace-flow span {
  position: relative;
  padding: 14px 14px 14px 18px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.04);
  color: rgba(231, 237, 245, 0.86);
}

.trace-flow span::before {
  content: '';
  position: absolute;
  left: 10px;
  top: 50%;
  width: 4px;
  height: 18px;
  border-radius: 999px;
  background: linear-gradient(180deg, #d7b370 0%, #8fb2ea 100%);
  transform: translateY(-50%);
}

.evidence-panel {
  margin-top: 14px;
}

.evidence-panel ul {
  margin-top: 14px;
  padding-left: 18px;
}

.evidence-panel li {
  color: rgba(231, 237, 245, 0.76);
  line-height: 1.95;
}

.content-section {
  padding: 36px 0 88px;
}

.section-intro {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 20px;
  margin-bottom: 24px;
}

.section-intro h2 {
  max-width: 780px;
  font-size: clamp(28px, 4vw, 46px);
  line-height: 1.15;
}

.section-intro.compact {
  display: block;
}

.capability-grid,
.workflow-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}

.capability-card,
.workflow-card {
  min-height: 210px;
  padding: 24px;
  border-radius: 22px;
}

.capability-card h3,
.workflow-card h3 {
  font-size: 24px;
}

.capability-card p,
.workflow-card p {
  margin-top: 14px;
  line-height: 1.9;
  color: rgba(231, 237, 245, 0.74);
}

.workflow-step {
  display: inline-flex;
  margin-bottom: 18px;
  color: #8fb2ea;
  font-size: 13px;
  letter-spacing: 0.18em;
}

@media (max-width: 1080px) {
  .hero-grid,
  .capability-grid,
  .workflow-list,
  .metric-row,
  .stat-list,
  .trace-flow {
    grid-template-columns: 1fr;
  }

  .topbar,
  .section-intro {
    display: block;
  }

  .nav-links {
    margin-top: 16px;
    flex-wrap: wrap;
  }

  .hero-grid {
    min-height: auto;
    padding-top: 20px;
  }
}

@media (max-width: 720px) {
  .hero,
  .content-section {
    width: min(100% - 24px, 1180px);
  }

  .hero {
    padding-top: 20px;
  }

  .hero-copy h1 {
    font-size: 42px;
  }

  .summary {
    font-size: 16px;
  }

  .board-window,
  .metric-card,
  .capability-card,
  .workflow-card {
    border-radius: 18px;
  }
}
</style>
