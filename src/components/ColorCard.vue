
<template>
    <div class="color-card" :style="{ backgroundColor: color.hex }">
        <div class="card-content">
            <div class="color-info" @click="copyColor">
                <div class="color-code">
                    {{ displayFormat === 'HEX' ? color.hex : rgbString }}
                </div>
                <div class="color-number">
                    #{{ (colorIndex + 1).toString().padStart(2, '0') }}
                </div>
            </div>
            
            <button 
                class="lock-button" 
                @click.stop="toggleLock"
                :class="{ locked: color.locked }"
                :title="color.locked ? 'Разблокировать' : 'Заблокировать'"
            >
                <span class="lock-icon">{{ color.locked ? '📍' : '📌' }}</span>
                <span class="lock-text">{{ color.locked ? 'Закреплен' : 'Закрепить' }}</span>
            </button>
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue';
import { hexToRgb } from '../utils/colorUtils';

const props = defineProps({
    color: {
        type: Object,
        required: true,
    },
    displayFormat: {
        type: String,
        default: 'HEX',
    },
    colorIndex: {
        type: Number,
        default: 0,
    }
});

const emit = defineEmits(['copy', 'toggleLock']);

const rgbString = computed(() => {
    const rgb = hexToRgb(props.color.hex);
    return rgb ? `${rgb.r}, ${rgb.g}, ${rgb.b}` : props.color.hex;
});

const copyColor = () => {
    emit(
        'copy',
        props.displayFormat === 'HEX' ? props.color.hex : `rgb(${rgbString.value})`
    );
};

const toggleLock = () => {
    emit('toggleLock', props.color.id);
};
</script>

<style scoped>
.color-card {
  flex: 1;
  min-height: 180px;
  position: relative;
  display: flex;
  align-items: flex-end;
  cursor: pointer;
}

.card-content {
  width: 100%;
  padding: 12px;
  background: #000000;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}

.color-info {
  flex: 1;
}

.color-code {
  font-family: 'Courier New', monospace;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 4px;
  color: #ffffff;
}

.color-number {
  font-size: 12px;
  color: #cccccc;
}

.lock-button {
  background: #333333;
  border: none;
  color: white;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: background 0.2s;
  white-space: nowrap;
}

.lock-button:hover {
  background: #444444;
}

.lock-button.locked {
  background: #666666;
}

.lock-icon {
  font-size: 14px;
}

.lock-text {
  font-size: 12px;
  font-weight: 500;
}
</style>