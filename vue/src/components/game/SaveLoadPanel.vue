<template>
  <Teleport to="body">
    <div v-if="visible" class="save-load-overlay" @click.self="$emit('close')">
      <div class="save-load-panel">
        <h3>Сохранение / Загрузка</h3>

        <div class="slots">
          <div
            v-for="(slot, index) in slots"
            :key="index"
            class="slot"
            :class="{ empty: !slot }"
          >
            <div class="slot-info">
              <strong>Слот {{ index + 1 }}</strong>
              <span v-if="slot" class="slot-date">
                {{ formatDate(slot.savedAt) }}
              </span>
              <span v-if="slot" class="slot-time">
                Время игры: {{ formatTime(slot.gameTime) }}
              </span>
              <span v-if="!slot" class="slot-empty">Пусто</span>
            </div>

            <div class="slot-actions">
              <button class="btn-save" @click="saveToSlot(index)" :disabled="isSaving">
                Сохранить
              </button>
              <button class="btn-load" @click="loadFromSlot(index)" :disabled="!slot || isLoading">
                Загрузить
              </button>
              <button class="btn-delete" @click="deleteSlot(index)" :disabled="!slot">
                Удалить
              </button>
            </div>
          </div>
        </div>

        <button class="close-btn" @click="$emit('close')">Закрыть</button>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { computed, ref } from "vue";
import { useStore } from "vuex";

defineProps({
  visible: { type: Boolean, default: false },
});

const emit = defineEmits(["close"]);

const store = useStore();
const isSaving = ref(false);
const isLoading = ref(false);

const slots = computed(() => store.getters["save/getAllSlots"] || []);

// убрал async/await, добавил catch
const saveToSlot = (index) => {
  isSaving.value = true;
  store.dispatch("save/saveGame", index)
    .catch((error) => {
      console.error("Ошибка сохранения:", error);
    })
    .finally(() => {
      isSaving.value = false;
    });
};


// убрал async/await, заменил на .catch и .then
const loadFromSlot = (index) => {
  isLoading.value = true;
  store.dispatch("save/loadGame", index)
    .then((success) => {
      if (success) {
        emit('close'); // теперь просто закрываю панель после успешной загрузки без таймаута
      }
    })
    .catch((error) => {
      console.error("Ошибка загрузки:", error);
    })
    .finally(() => {
      isLoading.value = false;
    });
};

// удалил async/await, добавил .catch, чтобы ловить ошибки 
const deleteSlot = (index) => {
  if (confirm(`Удалить сохранение в слоте ${index + 1}?`)) {
    store.dispatch("save/deleteSave", index)
      .catch((error) => {
        console.error("Ошибка удаления:", error);
      });
  }
};

const formatDate = (dateString) => {
  return new Date(dateString).toLocaleString("ru-RU");
};

const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);
  return `${mins}:${secs.toString().padStart(2, "0")}`;
};
</script>

<style scoped>
.save-load-overlay {
  position: fixed;
  inset: 0;
  z-index: 10002;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.7);
}

.save-load-panel {
  background: rgba(30, 30, 30, 0.98);
  border: 2px solid #444;
  border-radius: 12px;
  padding: 24px;
  min-width: 420px;
  color: #fff;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.6);
}

.save-load-panel h3 {
  margin: 0 0 16px;
  text-align: center;
  font-size: 20px;
}

.slots {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 16px;
}

.slot {
  background: rgba(50, 50, 50, 0.8);
  border: 1px solid #555;
  border-radius: 6px;
  padding: 12px;
}

.slot.empty {
  opacity: 0.6;
}

.slot-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-bottom: 8px;
}

.slot-date,
.slot-time {
  font-size: 12px;
  color: #aaa;
}

.slot-empty {
  font-size: 12px;
  color: #888;
  font-style: italic;
}

.slot-actions {
  display: flex;
  gap: 8px;
}

.slot-actions button {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  color: #fff;
}

.btn-save {
  background: #2a5;
}
.btn-save:hover:not(:disabled) {
  background: #3b6;
}

.btn-load {
  background: #315779;
}
.btn-load:hover:not(:disabled) {
  background: #3d719e;
}

.btn-delete {
  background: #a33;
}
.btn-delete:hover:not(:disabled) {
  background: #b44;
}

.slot-actions button:disabled {
  background: #555;
  cursor: not-allowed;
}

.close-btn {
  width: 100%;
  padding: 10px;
  background: #444;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}

.close-btn:hover {
  background: #555;
}
</style>