
<template>
    <div class="palette-library">
        <h3>Библиотека палитр</h3>
        
        <div class="save-section">
            <div class="input-group">
                <input
                    v-model="paletteName"
                    type="text"
                    placeholder="Название палитры"
                    @keyup.enter="savePalette"
                />
                <input
                    v-model="paletteTags"
                    type="text"
                    placeholder="Теги (через запятую)"
                />
            </div>
            <button @click="savePalette" class="save-button">
                Сохранить текущую палитру
            </button>
        </div>
        
        <div class="search-section">
            <input
                v-model="searchQuery"
                type="text"
                placeholder="Поиск по названию или тегам..."
            />
        </div>
        
        <div class="palette-list">
            <div
                v-for="palette in filteredPalettes"
                :key="palette.id"
                class="palette-item"
                :class="{ favorite: palette.favorite }"
            >
                <div class="palette-colors">
                    <div
                        v-for="color in palette.colors"
                        :key="color.id"
                        class="color-swatch"
                        :style="{ backgroundColor: color.hex }"
                    ></div>
                </div>
                
                <div class="palette-info">
                    <h4>{{ palette.name }}</h4>
                    <div class="palette-tags" v-if="palette.tags && palette.tags.length">
                        <span v-for="tag in palette.tags" :key="tag" class="tag">
                            {{ tag }}
                        </span>
                    </div>
                    <div class="palette-date">
                        {{ formatDate(palette.createdAt) }}
                    </div>
                </div>
                
                <div class="palette-actions">
                    <button
                        @click="toggleFavorite(palette.id)"
                        class="action-button"
                        :class="{ 'favorite-btn': palette.favorite }"
                    >
                        {{ palette.favorite ? '★' : '☆' }}
                    </button>
                    <button
                        @click="loadPalette(palette)"
                        class="action-button load-btn"
                    >
                        Загрузить
                    </button>
                    <button
                        @click="deletePalette(palette.id)"
                        class="action-button delete-btn"
                    >
                        Удалить
                    </button>
                </div>
            </div>
            
            <div v-if="filteredPalettes.length === 0" class="empty-state">
                <p>Сохраненных палитр пока нет</p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
    currentColors: {
        type: Array,
        required: true,
    },
});

const emit = defineEmits(['load', 'notify']);

const paletteName = ref('');
const paletteTags = ref('');
const searchQuery = ref('');
const savedPalettes = ref([]);

const loadSavedPalettes = () => {
    const saved = localStorage.getItem('savedPalettes');
    if (saved) {
        try {
            savedPalettes.value = JSON.parse(saved);
        } catch (e) {
            console.error('Ошибка загрузки:', e);
        }
    }
};

loadSavedPalettes();

const filteredPalettes = computed(() => {
    if (!searchQuery.value) {
        return savedPalettes.value;
    }

    const query = searchQuery.value.toLowerCase();
    return savedPalettes.value.filter((palette) => {
        const nameMatch = palette.name.toLowerCase().includes(query);
        const tagsMatch =
            palette.tags &&
            palette.tags.some((tag) => tag.toLowerCase().includes(query));
        return nameMatch || tagsMatch;
    });
});

const formatDate = (dateString) => {
    const date = new Date(dateString);
    return date.toLocaleDateString('ru-RU');
};

const savePalette = () => {
    if (!paletteName.value.trim()) {
        emit('notify', 'Введите название палитры');
        return;
    }

    const tags = paletteTags.value
        .split(',')
        .map((tag) => tag.trim())
        .filter((tag) => tag);

    const newPalette = {
        id: Date.now(),
        name: paletteName.value.trim(),
        tags,
        colors: JSON.parse(JSON.stringify(props.currentColors)),
        createdAt: new Date().toISOString(),
        favorite: false,
    };

    savedPalettes.value.unshift(newPalette);
    localStorage.setItem('savedPalettes', JSON.stringify(savedPalettes.value));

    paletteName.value = '';
    paletteTags.value = '';

    emit('notify', 'Палитра сохранена');
};

const loadPalette = (palette) => {
    emit('load', palette.colors);
    emit('notify', `Загружена палитра: ${palette.name}`);
};

const deletePalette = (id) => {
    if (confirm('Удалить эту палитру?')) {
        savedPalettes.value = savedPalettes.value.filter((p) => p.id !== id);
        localStorage.setItem(
            'savedPalettes',
            JSON.stringify(savedPalettes.value)
        );
        emit('notify', 'Палитра удалена');
    }
};

const toggleFavorite = (id) => {
    const palette = savedPalettes.value.find((p) => p.id === id);
    if (palette) {
        palette.favorite = !palette.favorite;
        localStorage.setItem(
            'savedPalettes',
            JSON.stringify(savedPalettes.value)
        );
    }
};
</script>

<style scoped>
.palette-library {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
}

.palette-library h3 {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 20px;
}

.save-section {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  gap: 12px;
}

.input-group input {
  flex: 1;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  font-size: 14px;
}

.save-button {
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 12px;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.save-button:hover {
  background: #45a049;
}

.search-section {
  margin-bottom: 20px;
}

.search-section input {
  width: 100%;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  font-size: 14px;
}

.palette-list {
  max-height: 400px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.palette-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  transition: border-color 0.2s;
}

.palette-item:hover {
  border-color: #2196f3;
}

.palette-item.favorite {
  border-color: #ff9800;
  background: #fff8e1;
}

.palette-colors {
  display: flex;
  gap: 4px;
  min-width: 80px;
}

.color-swatch {
  width: 20px;
  height: 40px;
  border-radius: 2px;
}

.palette-info {
  flex: 1;
  min-width: 0;
}

.palette-info h4 {
  font-size: 15px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 6px;
  word-wrap: break-word;
}

.palette-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  margin-bottom: 4px;
}

.tag {
  background: #f0f0f0;
  color: #666666;
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 10px;
}

.palette-date {
  font-size: 12px;
  color: #999999;
}

.palette-actions {
  display: flex;
  gap: 8px;
  flex-shrink: 0;
}

.action-button {
  padding: 6px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  color: #333333;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.action-button:hover {
  background: #f5f5f5;
}

.favorite-btn {
  background: #ffeb3b;
  border-color: #ffeb3b;
}

.load-btn {
  background: #2196f3;
  color: white;
  border-color: #2196f3;
}

.load-btn:hover {
  background: #1976d2;
}

.delete-btn {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.delete-btn:hover {
  background: #d32f2f;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #999999;
  font-size: 14px;
}
</style>