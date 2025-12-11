
<template>
    <div class="export-panel">
        <div class="panel-header">
            <h3>Экспорт цветов</h3>
            <p>Выберите формат и скопируйте код</p>
        </div>

        <div class="format-selector">
            <div class="format-options">
                <label class="format-option" v-for="option in exportOptions" :key="option.id">
                    <input 
                        type="radio" 
                        :value="option.id" 
                        v-model="selectedFormat"
                        class="format-input"
                    />
                    <span class="format-label">{{ option.name }}</span>
                </label>
            </div>
        </div>

        <div class="code-section">
            <div class="code-header">
                <span>Код:</span>
                <button class="copy-button" @click="copyExportCode">
                    Копировать
                </button>
            </div>
            <div class="code-container">
                <pre class="code"><code>{{ exportCode }}</code></pre>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { copyToClipboard } from '../utils/colorUtils';

const props = defineProps({
    colors: {
        type: Array,
        required: true,
    },
});

const emit = defineEmits(['notify']);

const selectedFormat = ref('css');

const exportOptions = [
    { id: 'css', name: 'CSS' },
    { id: 'scss', name: 'SCSS' },
    { id: 'tailwind', name: 'Tailwind' },
    { id: 'json', name: 'JSON' },
];

const exportCode = computed(() => {
    if (!props.colors || props.colors.length === 0) return '// Нет данных для экспорта';

    switch (selectedFormat.value) {
        case 'css':
            return generateCSSVariables();
        case 'scss':
            return generateSCSSVariables();
        case 'tailwind':
            return generateTailwindConfig();
        case 'json':
            return generateJSON();
        default:
            return '';
    }
});

const generateCSSVariables = () => {
    let code = ':root {\n';
    props.colors.forEach((color, index) => {
        code += `  --color-${index + 1}: ${color.hex};\n`;
    });
    code += '}';
    return code;
};

const generateSCSSVariables = () => {
    let code = '';
    props.colors.forEach((color, index) => {
        code += `$color-${index + 1}: ${color.hex};\n`;
    });
    return code;
};

const generateTailwindConfig = () => {
    let code = 'module.exports = {\n  theme: {\n    extend: {\n      colors: {\n';
    props.colors.forEach((color, index) => {
        code += `        'color-${index + 1}': '${color.hex}',\n`;
    });
    code += '      }\n    }\n  }\n}';
    return code;
};

const generateJSON = () => {
    const palette = {
        colors: props.colors.map((color, index) => ({
            id: index + 1,
            hex: color.hex,
            locked: color.locked
        }))
    };
    return JSON.stringify(palette, null, 2);
};

const copyExportCode = async () => {
    const success = await copyToClipboard(exportCode.value);
    if (success) {
        emit('notify', 'Код скопирован');
    } else {
        emit('notify', 'Ошибка при копировании');
    }
};
</script>

<style scoped>
.export-panel {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.panel-header h3 {
  font-size: 18px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 4px;
}

.panel-header p {
  font-size: 14px;
  color: #666666;
  margin-bottom: 20px;
}

.format-selector {
  margin-bottom: 20px;
}

.format-options {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.format-option {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.format-input {
  margin-right: 8px;
}

.format-label {
  font-size: 14px;
  color: #333333;
}

.code-section {
  border-top: 1px solid #e0e0e0;
  padding-top: 20px;
}

.code-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  font-size: 14px;
  color: #333333;
}

.copy-button {
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 8px 16px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.2s;
}

.copy-button:hover {
  background: #45a049;
}

.code-container {
  background: #f9f9f9;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  padding: 16px;
  max-height: 200px;
  overflow-y: auto;
}

.code {
  margin: 0;
  font-family: 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.4;
  color: #333333;
  white-space: pre-wrap;
  word-wrap: break-word;
}
</style>