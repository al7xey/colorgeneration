
<template>
  <Transition name="notification">
    <div v-if="show" class="notification" :class="`notification-${type}`">
      <span class="notification-text">{{ message }}</span>
    </div>
  </Transition>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  message: {
    type: String,
    default: ''
  },
  duration: {
    type: Number,
    default: 3000
  },
  type: {
    type: String,
    default: 'info'
  }
});

const show = ref(false);

watch(() => props.message, (newMessage) => {
  if (newMessage) {
    show.value = true;
    setTimeout(() => {
      show.value = false;
    }, props.duration);
  }
});
</script>

<style scoped>
.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 12px 16px;
  border-radius: 6px;
  background: #333;
  color: white;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
  z-index: 1000;
  font-size: 14px;
  max-width: 300px;
}

.notification-success {
  background: #4caf50;
}

.notification-error {
  background: #f44336;
}

.notification-info {
  background: #2196f3;
}

.notification-text {
  display: block;
}

.notification-enter-active,
.notification-leave-active {
  transition: opacity 0.3s, transform 0.3s;
}

.notification-enter-from {
  opacity: 0;
  transform: translateX(100px);
}

.notification-leave-to {
  opacity: 0;
  transform: translateX(100px);
}
</style>