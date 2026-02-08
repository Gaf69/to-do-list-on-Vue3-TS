<script lang="ts" setup>
defineProps<{
  tasks: Task[];
}>();

const emit = defineEmits<{
  'remove-task': [taskId: string];
  'toggle-done': [taskId: string];
}>();
</script>
<template>
  <div class="tasks-list">
    <div
      v-for="task in tasks"
      :key="task.id"
      class="task-item"
    >
      <div class="task-main">
        <input
          @change="emit('toggle-done', task.id)"
          :checked="task.done"
          type="checkbox"
          class="task-checkbox"
        />
        <span class="task-title" :class="{ 'done': task.done }">{{ task.title }}</span>
      </div>
      <button
        @click="emit('remove-task', task.id)"
        type="button"
        class="remove-btn"
      >
        Удалить
      </button>
    </div>
  </div>
</template>
<style scoped>
.tasks-list {
  margin-top: 32px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #e7d3bc;
  border: 1.5px solid #8b5c2b;
  border-radius: 18px;
  padding: 18px 28px;
  box-shadow: 0 2px 8px rgba(139, 92, 43, 0.08);
  transition: box-shadow 0.2s;
}
.task-item:hover {
  box-shadow: 0 6px 24px rgba(139, 92, 43, 0.16);
}
.task-main {
  display: flex;
  align-items: center;
  gap: 14px;
}
.task-checkbox {
  width: 24px;
  height: 24px;
  accent-color: #8b5c2b;
  cursor: pointer;
}
.task-title {
  font-size: 1.15rem;
  color: #8b5c2b;
  font-weight: 500;
  transition: opacity 0.2s;
}
.task-title.done {
  text-decoration: line-through;
  opacity: 0.6;
}
.remove-btn {
  padding: 10px 24px;
  font-size: 1rem;
  font-weight: 600;
  color: #f5e9da;
  background: #8b5c2b;
  border: none;
  border-radius: 10px;
  box-shadow: 0 1px 4px rgba(139, 92, 43, 0.12);
  cursor: pointer;
  transition: background 0.2s, box-shadow 0.2s;
}
.remove-btn:hover {
  background: #6c4320;
  box-shadow: 0 4px 16px rgba(139, 92, 43, 0.18);
}
</style>
