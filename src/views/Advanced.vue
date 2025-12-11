[file name]: Advanced.vue
<template>
    <div class="advanced-page">
        <div class="page-header">
            <h1>Анализ цветов</h1>
            <p>Продвинутые инструменты для работы с цветовыми схемами</p>
        </div>

        <div class="controls-section">
            <div class="controls-panel">
                <div class="section">
                    <h3>Основные настройки</h3>
                    
                    <div class="control-group">
                        <label>Базовый цвет</label>
                        <div class="color-input">
                            <input
                                type="color"
                                v-model="baseColor"
                                class="color-picker"
                            />
                            <input
                                type="text"
                                v-model="baseColor"
                                placeholder="#000000"
                                class="color-text"
                            />
                        </div>
                    </div>

                    <div class="control-group">
                        <label>Тип схемы</label>
                        <div class="scheme-buttons">
                            <button
                                v-for="scheme in colorSchemes"
                                :key="scheme.id"
                                @click="selectScheme(scheme.id)"
                                :class="{ active: selectedScheme === scheme.id }"
                                class="scheme-button"
                            >
                                {{ scheme.name }}
                            </button>
                        </div>
                    </div>

                    <button @click="generateScheme" class="generate-button">
                        Создать схему
                    </button>
                </div>

                <div class="palette-section">
                    <div class="section-header">
                        <h3>Цветовая палитра</h3>
                        <div class="format-switch">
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
            </div>
        </div>

        <div class="tools-section">
            <div class="tools-grid">
                <AccessibilityChecker :colors="colors" />
                <ExportPanel :colors="colors" @notify="showNotification" />
            </div>
        </div>

        <div class="library-section">
            <SavedPalettes
                :current-colors="colors"
                @load="loadPalette"
                @notify="showNotification"
            />
        </div>

        <Notification :message="notification" />
    </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import ColorCard from '../components/ColorCard.vue';
import AccessibilityChecker from '../components/AccessibilityChecker.vue';
import ExportPanel from '../components/ExportPanel.vue';
import SavedPalettes from '../components/SavedPalettes.vue';
import Notification from '../components/Notification.vue';
import {
    generateAnalogousPalette,
    generateMonochromaticPalette,
    generateTriadicPalette,
    generateComplementaryPalette,
    generateRandomPalette,
    copyToClipboard,
} from '../utils/colorUtils';

const colors = ref(generateRandomPalette(5));
const baseColor = ref('#2196f3');
const selectedScheme = ref('analogous');
const displayFormat = ref('HEX');
const notification = ref('');

const colorSchemes = [
    { id: 'analogous', name: 'Смежные' },
    { id: 'monochromatic', name: 'Монохром' },
    { id: 'triadic', name: 'Триада' },
    { id: 'complementary', name: 'Контраст' },
];

const STORAGE_KEY = 'advancedPalette';

const saveCurrentPalette = () => {
    const payload = {
        colors: colors.value,
        baseColor: baseColor.value,
        selectedScheme: selectedScheme.value,
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
};

const loadSavedPalette = () => {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (!saved) {
        colors.value = generateRandomPalette(5);
        saveCurrentPalette();
        return;
    }
    try {
        const parsed = JSON.parse(saved);
        if (parsed.colors && Array.isArray(parsed.colors)) {
            colors.value = parsed.colors;
        }
        if (parsed.baseColor) baseColor.value = parsed.baseColor;
        if (parsed.selectedScheme) selectedScheme.value = parsed.selectedScheme;
    } catch (err) {
        console.error('Ошибка загрузки:', err);
        colors.value = generateRandomPalette(5);
    }
};

const selectScheme = (schemeId) => {
    selectedScheme.value = schemeId;
};

const generateScheme = () => {
    let newPalette;

    switch (selectedScheme.value) {
        case 'analogous':
            newPalette = generateAnalogousPalette(baseColor.value, 5);
            break;
        case 'monochromatic':
            newPalette = generateMonochromaticPalette(baseColor.value, 5);
            break;
        case 'triadic':
            newPalette = generateTriadicPalette(baseColor.value);
            break;
        case 'complementary':
            newPalette = generateComplementaryPalette(baseColor.value);
            break;
        default:
            newPalette = generateRandomPalette(5);
    }

    colors.value = newPalette;
    showNotification('Схема создана');
    saveCurrentPalette();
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
        saveCurrentPalette();
    }
};

const loadPalette = (paletteColors) => {
    colors.value = JSON.parse(JSON.stringify(paletteColors));
    saveCurrentPalette();
};

const showNotification = (message) => {
    notification.value = message;
    setTimeout(() => {
        notification.value = '';
    }, 2500);
};

watch(baseColor, saveCurrentPalette);
watch(selectedScheme, saveCurrentPalette);
watch(colors, saveCurrentPalette, { deep: true });

onMounted(() => {
    loadSavedPalette();
});
</script>

<style scoped>
.advanced-page {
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
  margin-bottom: 30px;
}

.controls-panel {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 30px;
}

@media (max-width: 1024px) {
  .controls-panel {
    grid-template-columns: 1fr;
  }
}

.section {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.section h3 {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 20px;
}

.control-group {
  margin-bottom: 20px;
}

.control-group label {
  display: block;
  font-size: 14px;
  color: #333333;
  margin-bottom: 8px;
  font-weight: 500;
}

.color-input {
  display: flex;
  gap: 12px;
}

.color-picker {
  width: 50px;
  height: 50px;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
}

.color-text {
  flex: 1;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 12px;
  font-family: 'Courier New', monospace;
  font-size: 14px;
}

.scheme-buttons {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.scheme-button {
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  color: #333333;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.scheme-button:hover {
  background: #e0e0e0;
}

.scheme-button.active {
  background: #2196f3;
  border-color: #2196f3;
  color: white;
}

.generate-button {
  width: 100%;
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 12px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  margin-top: 10px;
  transition: background 0.2s;
}

.generate-button:hover {
  background: #45a049;
}

.palette-section {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.section-header h3 {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin: 0;
}

.format-switch {
  display: flex;
  background: #f5f5f5;
  border-radius: 4px;
  padding: 2px;
}

.format-switch button {
  background: transparent;
  border: none;
  padding: 6px 12px;
  font-size: 14px;
  color: #666666;
  cursor: pointer;
  border-radius: 2px;
  transition: all 0.2s;
}

.format-switch button.active {
  background: white;
  color: #000000;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.format-switch button:hover:not(.active) {
  background: #e0e0e0;
}

.palette-container {
  display: flex;
  gap: 8px;
  border-radius: 4px;
  overflow: hidden;
}

@media (max-width: 768px) {
  .palette-container {
    flex-direction: column;
  }
}

.tools-section {
  margin-bottom: 30px;
}

.tools-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
}

@media (max-width: 768px) {
  .tools-grid {
    grid-template-columns: 1fr;
  }
}

.library-section {
  margin-top: 30px;
}
</style>