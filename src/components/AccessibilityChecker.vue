[file name]: AccessibilityChecker.vue
<template>
    <div class="accessibility-checker">
        <h3>Проверка контраста</h3>
        
        <div class="controls">
            <div class="color-select">
                <label>Цвет текста:</label>
                <select v-model="foregroundIndex">
                    <option
                        v-for="(color, index) in colors"
                        :key="color.id"
                        :value="index"
                    >
                        Цвет {{ index + 1 }}: {{ color.hex }}
                    </option>
                </select>
            </div>
            
            <div class="color-select">
                <label>Цвет фона:</label>
                <select v-model="backgroundIndex">
                    <option
                        v-for="(color, index) in colors"
                        :key="color.id"
                        :value="index"
                    >
                        Цвет {{ index + 1 }}: {{ color.hex }}
                    </option>
                </select>
            </div>
        </div>

        <div v-if="foregroundColor && backgroundColor" class="results">
            <div class="preview" :style="previewStyle">
                <div class="preview-text">
                    <p>Пример обычного текста</p>
                    <h4>Пример крупного текста</h4>
                </div>
            </div>
            
            <div class="metrics">
                <div class="metric">
                    <span>Коэффициент контраста:</span>
                    <strong>{{ contrastRatio.toFixed(2) }}:1</strong>
                </div>
                
                <div class="metric">
                    <span>Обычный текст:</span>
                    <span :class="`rating rating-${normalTextLevel.toLowerCase()}`">
                        {{ localizedNormalLevel }}
                    </span>
                </div>
                
                <div class="metric">
                    <span>Крупный текст:</span>
                    <span :class="`rating rating-${largeTextLevel.toLowerCase()}`">
                        {{ localizedLargeLevel }}
                    </span>
                </div>
            </div>
            
            <div v-if="normalTextLevel === 'Fail'" class="warning">
                <p>⚠️ Цвета не соответствуют стандартам доступности для обычного текста</p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { getContrastRatio, getAccessibilityLevel } from '../utils/colorUtils';

const props = defineProps({
    colors: {
        type: Array,
        required: true,
    },
});

const foregroundIndex = ref(0);
const backgroundIndex = ref(1);

const foregroundColor = computed(() => props.colors[foregroundIndex.value]);
const backgroundColor = computed(() => props.colors[backgroundIndex.value]);

const contrastRatio = computed(() => {
    if (!foregroundColor.value || !backgroundColor.value) return 0;
    return getContrastRatio(
        foregroundColor.value.hex,
        backgroundColor.value.hex
    );
});

const normalTextLevel = computed(() => {
    return getAccessibilityLevel(contrastRatio.value, false);
});

const largeTextLevel = computed(() => {
    return getAccessibilityLevel(contrastRatio.value, true);
});

const previewStyle = computed(() => ({
    color: foregroundColor.value?.hex,
    backgroundColor: backgroundColor.value?.hex,
}));

const levelLabels = {
    Fail: 'Не проходит',
    AA: 'AA',
    AAA: 'AAA',
};

const localizedNormalLevel = computed(
    () => levelLabels[normalTextLevel.value] || normalTextLevel.value
);
const localizedLargeLevel = computed(
    () => levelLabels[largeTextLevel.value] || largeTextLevel.value
);
</script>

<style scoped>
.accessibility-checker {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.accessibility-checker h3 {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 20px;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 20px;
}

.color-select {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.color-select label {
  font-size: 14px;
  color: #333333;
  font-weight: 500;
}

.color-select select {
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  font-size: 14px;
  background: white;
  color: #333333;
}

.results {
  margin-top: 20px;
  border-top: 1px solid #e0e0e0;
  padding-top: 20px;
}

.preview {
  padding: 30px;
  border-radius: 6px;
  margin-bottom: 20px;
  border: 1px solid #e0e0e0;
}

.preview-text p {
  font-size: 16px;
  margin-bottom: 20px;
}

.preview-text h4 {
  font-size: 24px;
  margin: 0;
}

.metrics {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.metric {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
}

.metric:last-child {
  border-bottom: none;
}

.metric span:first-child {
  font-size: 14px;
  color: #666666;
}

.metric strong {
  font-size: 16px;
  color: #000000;
}

.rating {
  padding: 4px 12px;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 600;
}

.rating-aaa {
  background: #4caf50;
  color: white;
}

.rating-aa {
  background: #ff9800;
  color: white;
}

.rating-fail {
  background: #f44336;
  color: white;
}

.warning {
  background: #fff8e1;
  border: 1px solid #ffd54f;
  border-radius: 4px;
  padding: 12px;
  color: #ff6f00;
}

.warning p {
  margin: 0;
  font-size: 14px;
}
</style>