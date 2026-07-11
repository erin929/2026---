<template>
  <Transition name="slide-fade">
    <div
      v-if="show"
      class="error-notification-wrapper"
      @click.self="handleClose"
    >
      <div
        class="error-notification"
        :class="{ expanded: isHovered }"
        @mouseenter="handleMouseEnter"
        @mouseleave="handleMouseLeave"
      >
        <div class="error-accent"></div>
        <div class="error-content">
          <span class="error-label">SYSTEM ALERT</span>
          <div class="error-text">{{ message }}</div>
        </div>
        <button class="close-btn" @click="handleClose">×</button>
        <div
          class="progress-bar"
          :style="{ animationPlayState: isHovered ? 'paused' : 'running' }"
        ></div>
      </div>
    </div>
  </Transition>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

const props = defineProps({
  message: {
    type: String,
    required: true
  },
  show: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['close'])

const isHovered = ref(false)
let timer: number | null = null

const handleMouseEnter = () => {
  isHovered.value = true
  stopTimer()
}

const handleMouseLeave = () => {
  isHovered.value = false
  startTimer()
}

const handleClose = () => {
  isHovered.value = false
  emit('close')
}

const startTimer = () => {
  if (timer) clearTimeout(timer)
  timer = setTimeout(() => {
    handleClose()
  }, 5000)
}

const stopTimer = () => {
  if (timer) {
    clearTimeout(timer)
    timer = null
  }
}

watch(() => props.show, (newVal) => {
  if (newVal) {
    startTimer()
  } else {
    stopTimer()
  }
})
</script>

<style scoped>
.error-notification-wrapper {
  position: fixed;
  inset: 0;
  display: flex;
  justify-content: flex-end;
  align-items: flex-start;
  padding: 24px;
  pointer-events: none;
  z-index: 9999;
}

.error-notification {
  position: relative;
  display: flex;
  align-items: flex-start;
  gap: 14px;
  width: min(380px, calc(100vw - 32px));
  padding: 16px 18px 18px;
  border: 1px solid rgba(248, 113, 113, 0.18);
  border-radius: 18px;
  background: linear-gradient(180deg, rgba(58, 14, 20, 0.96), rgba(29, 9, 13, 0.94));
  box-shadow: 0 18px 44px rgba(0, 0, 0, 0.34);
  backdrop-filter: blur(18px);
  pointer-events: auto;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease, max-height 0.25s ease;
  max-height: 84px;
}

.error-notification.expanded {
  max-height: 220px;
}

.error-accent {
  width: 10px;
  align-self: stretch;
  border-radius: 999px;
  background: linear-gradient(180deg, #ff7a7a 0%, #ff4242 100%);
  box-shadow: 0 0 18px rgba(255, 99, 99, 0.35);
}

.error-content {
  flex: 1;
  padding-right: 20px;
}

.error-label {
  display: inline-block;
  margin-bottom: 6px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.22em;
  color: rgba(255, 195, 195, 0.76);
}

.error-text {
  color: #ffe6e6;
  line-height: 1.55;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.error-notification.expanded .error-text {
  white-space: normal;
}

.close-btn {
  width: 32px;
  height: 32px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.06);
  color: #ffdede;
  font-size: 20px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.close-btn:hover {
  background-color: rgba(255, 255, 255, 0.12);
  transform: scale(1.03);
}

.progress-bar {
  position: absolute;
  left: 0;
  bottom: 0;
  height: 3px;
  width: 100%;
  background: linear-gradient(90deg, rgba(255, 184, 184, 0.9), rgba(255, 91, 91, 0.8));
  animation: progress 5s linear forwards;
}

@keyframes progress {
  from { width: 100%; }
  to { width: 0; }
}

.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.28s ease;
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateY(-12px) translateX(12px);
  opacity: 0;
}
</style>
