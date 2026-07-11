<script setup lang="ts">
defineProps<{
  text?: string
}>()
</script>

<template>
  <button class="cancel-btn">
    {{ text || '取消' }}
  </button>
</template>

<style scoped>
.cancel-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 42px;
  padding: 0 18px;
  border-radius: 999px;
  cursor: pointer;
  border: 1px solid rgba(146, 170, 202, 0.16);
  background: rgba(255, 255, 255, 0.04);
  color: #d9e7f5;
  font-weight: 600;
  letter-spacing: 0.02em;
  transition: transform 0.22s ease, background-color 0.22s ease, border-color 0.22s ease;
}

.cancel-btn:hover {
  transform: translateY(-1px);
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(146, 170, 202, 0.26);
}

.cancel-btn:active {
  transform: translateY(0);
}
</style>
