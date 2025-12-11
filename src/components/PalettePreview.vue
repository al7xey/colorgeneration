
<template>
    <div class="preview-panel" :class="{ 'dark-mode': isDark }">
        <div class="preview-header">
            <h3>Предпросмотр в интерфейсе</h3>
            <button class="mode-toggle" @click="toggleMode">
                {{ isDark ? 'Светлый режим' : 'Темный режим' }}
            </button>
        </div>
        
        <div class="preview-content">
            <div class="preview-block">
                <h4 :style="{ color: colors[0]?.hex }">Заголовок страницы</h4>
                <p>Это пример текста, который показывает, как будут выглядеть цвета в реальном интерфейсе.</p>
            </div>
            
            <div class="preview-block">
                <button class="primary-btn" :style="buttonStyle">
                    Основная кнопка
                </button>
                <button class="secondary-btn" :style="secondaryButtonStyle">
                    Второстепенная кнопка
                </button>
            </div>
            
            <div class="preview-block">
                <div class="card" :style="cardStyle">
                    <h5 :style="{ color: colors[1]?.hex }">Карточка</h5>
                    <p>Содержимое карточки с примерами использования цветов из палитры.</p>
                    <a href="#" :style="{ color: colors[2]?.hex }">Ссылка</a>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
    colors: {
        type: Array,
        required: true,
    },
});

const isDark = ref(false);

const buttonStyle = computed(() => ({
    backgroundColor: props.colors[0]?.hex || '#2196f3',
    color: '#ffffff',
}));

const secondaryButtonStyle = computed(() => ({
    borderColor: props.colors[1]?.hex || '#666666',
    color: props.colors[1]?.hex || '#666666',
}));

const cardStyle = computed(() => ({
    backgroundColor: isDark.value ? '#333333' : '#ffffff',
    borderColor: props.colors[2]?.hex || '#dddddd',
}));

const toggleMode = () => {
    isDark.value = !isDark.value;
};
</script>

<style scoped>
.preview-panel {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.preview-panel.dark-mode {
  background: #1a1a1a;
  color: #ffffff;
}

.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.preview-header h3 {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin: 0;
}

.preview-panel.dark-mode .preview-header h3 {
  color: #ffffff;
}

.mode-toggle {
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 8px 16px;
  font-size: 14px;
  color: #333333;
  cursor: pointer;
  transition: all 0.2s;
}

.preview-panel.dark-mode .mode-toggle {
  background: #333333;
  border-color: #555555;
  color: #ffffff;
}

.mode-toggle:hover {
  background: #e0e0e0;
}

.preview-panel.dark-mode .mode-toggle:hover {
  background: #444444;
}

.preview-content {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.preview-block {
  padding: 16px;
  border: 1px solid #f0f0f0;
  border-radius: 6px;
}

.preview-panel.dark-mode .preview-block {
  border-color: #444444;
}

.preview-block h4 {
  font-size: 20px;
  margin-bottom: 12px;
  font-weight: 600;
}

.preview-block h5 {
  font-size: 18px;
  margin-bottom: 10px;
  font-weight: 600;
}

.preview-block p {
  font-size: 14px;
  line-height: 1.5;
  color: #666666;
  margin-bottom: 16px;
}

.preview-panel.dark-mode .preview-block p {
  color: #cccccc;
}

.primary-btn, .secondary-btn {
  padding: 10px 20px;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border: none;
  margin-right: 12px;
  transition: opacity 0.2s;
}

.primary-btn:hover, .secondary-btn:hover {
  opacity: 0.9;
}

.secondary-btn {
  background: transparent;
  border: 2px solid;
}

.card {
  padding: 20px;
  border: 2px solid;
  border-radius: 8px;
}

.preview-panel.dark-mode .card {
  background: #2a2a2a;
}

.card a {
  text-decoration: none;
  font-weight: 500;
  font-size: 14px;
}

.card a:hover {
  text-decoration: underline;
}
</style>