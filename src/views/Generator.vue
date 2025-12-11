
<template>
    <div class="generator-page">
        <div class="page-header">
            <h1>Создание палитры</h1>
            <p>Генерация случайных цветовых схем</p>
        </div>

        <div class="controls-section">
            <div class="control-group">
                <label>Количество цветов:</label>
                <div class="number-buttons">
                    <button
                        v-for="count in [3, 5, 7]"
                        :key="count"
                        @click="setColorCount(count)"
                        :class="{ active: colorCount === count }"
                    >
                        {{ count }}
                    </button>
                </div>
            </div>

            <div class="control-group">
                <label>Формат отображения:</label>
                <div class="format-buttons">
                    <button
                        @click="displayFormat = 'HEX'"
                        :class="{ active: displayFormat === 'HEX' }"
                    >
                        HEX
                    </button>
                    <button
                        @click="displayFormat = 'RGB'"
                        :class="{ active: displayFormat === 'RGB' }"
                    >
                        RGB
                    </button>
                </div>
            </div>

            <button class="generate-button" @click="generatePalette">
                Сгенерировать палитру
            </button>
        </div>

        <div class="palette-section">
            <div class="palette-container">
                <ColorCard
                    v-for="(color, index) in colors"
                    :key="color.id"
                    :color="color"
                    :display-format="displayFormat"
                    :color-index="index"
                    @copy="handleCopy"
                    @toggle-lock="toggleLock"
                />
            </div>
        </div>

        <div class="preview-section">
            <PalettePreview :colors="colors" />
        </div>

        <Notification :message="notification" />
    </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';
import ColorCard from '../components/ColorCard.vue';
import PalettePreview from '../components/PalettePreview.vue';
import Notification from '../components/Notification.vue';
import { generateRandomPalette, copyToClipboard } from '../utils/colorUtils';

const colors = ref([]);
const colorCount = ref(5);
const displayFormat = ref('HEX');
const notification = ref('');

const generatePalette = () => {
    const lockedColors = colors.value.filter((c) => c.locked);
    const newColors = generateRandomPalette(colorCount.value);

    if (lockedColors.length > 0) {
        lockedColors.forEach((lockedColor) => {
            const index = colors.value.findIndex(
                (c) => c.id === lockedColor.id
            );
            if (index >= 0 && index < newColors.length) {
                newColors[index] = lockedColor;
            }
        });
    }

    colors.value = newColors;
    savePalette();
};

const setColorCount = (count) => {
    colorCount.value = count;
    generatePalette();
};

const handleCopy = async (colorValue) => {
    const success = await copyToClipboard(colorValue);
    if (success) {
        notification.value = `Скопировано: ${colorValue}`;
        setTimeout(() => {
            notification.value = '';
        }, 2500);
    }
};

const toggleLock = (colorId) => {
    const color = colors.value.find((c) => c.id === colorId);
    if (color) {
        color.locked = !color.locked;
        savePalette();
    }
};

const savePalette = () => {
    localStorage.setItem('currentPalette', JSON.stringify(colors.value));
    localStorage.setItem('colorCount', colorCount.value.toString());
};

const loadPalette = () => {
    const saved = localStorage.getItem('currentPalette');
    const savedCount = localStorage.getItem('colorCount');

    if (savedCount) {
        colorCount.value = parseInt(savedCount);
    }

    if (saved) {
        try {
            colors.value = JSON.parse(saved);
        } catch (e) {
            console.error('Ошибка загрузки:', e);
            generatePalette();
        }
    } else {
        generatePalette();
    }
};

watch(colorCount, () => {
    localStorage.setItem('colorCount', colorCount.value.toString());
});

onMounted(() => {
    loadPalette();
});
</script>

<style scoped>
.generator-page {
  max-width: 1200px;
  margin: 0 auto;
}

.page-header {
  text-align: center;
  margin-bottom: 30px;
}

.page-header h1 {
  font-size: 28px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 8px;
}

.page-header p {
  font-size: 16px;
  color: #666666;
}

.controls-section {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  align-items: center;
  justify-content: center;
  margin-bottom: 30px;
  padding: 20px;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-group label {
  font-size: 14px;
  font-weight: 500;
  color: #333333;
  text-align: center;
}

.number-buttons, .format-buttons {
  display: flex;
  gap: 8px;
}

.number-buttons button, .format-buttons button {
  padding: 8px 16px;
  border: 1px solid #ddd;
  background: #f5f5f5;
  border-radius: 4px;
  color: #333333;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.number-buttons button:hover, .format-buttons button:hover {
  background: #e0e0e0;
}

.number-buttons button.active, .format-buttons button.active {
  background: #2196f3;
  border-color: #2196f3;
  color: white;
}

.generate-button {
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.generate-button:hover {
  background: #45a049;
}

.palette-section {
  margin-bottom: 30px;
}

.palette-container {
  display: flex;
  gap: 8px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #e0e0e0;
}

@media (max-width: 768px) {
  .palette-container {
    flex-direction: column;
  }
}

.preview-section {
  margin-top: 30px;
}
</style>