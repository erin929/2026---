<script setup lang="ts">
defineProps<{
  text?: string
}>()
</script>

<template>
  <button class="confirm-btn">
    {{ text || '确定' }}
  </button>
</template>

<style scoped>
.confirm-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 42px;
  padding: 0 18px;
  border-radius: 999px;
  cursor: pointer;
  border: 1px solid rgba(116, 193, 255, 0.2);
  background: linear-gradient(135deg, #2b8de0 0%, #7fd2ff 100%);
  color: #04111f;
  font-weight: 700;
  letter-spacing: 0.02em;
  box-shadow: 0 14px 34px rgba(39, 125, 204, 0.24);
  transition: transform 0.22s ease, box-shadow 0.22s ease, filter 0.22s ease;
}

.confirm-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 18px 40px rgba(39, 125, 204, 0.3);
  filter: brightness(1.02);
}

.confirm-btn:active {
  transform: translateY(0);
}
</style>
