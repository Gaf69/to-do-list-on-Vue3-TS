<script lang="ts" setup>
import { computed, ref, watch } from 'vue';
import TaskForm from './components/TaskForm.vue';
import TasksList from './components/TasksList.vue';

const storedTasks = localStorage.getItem('tasks');
const tasks = ref<Task[]>(storedTasks ? JSON.parse(storedTasks) : []);

const completedTasksCount = computed(() =>
  tasks.value.reduce((total, task) => (task.done ? total + 1 : total), 0),
);

function addTask(taskTitle: string) {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: taskTitle,
    done: false,
  });
}

function removeTask(taskId: string) {
  tasks.value = tasks.value.filter((task) => task.id !== taskId);
}

function toggleTaskDone(taskId: string) {
  const task = tasks.value.find((task) => task.id === taskId);
  if (task) task.done = !task.done;
}
watch(tasks, () => localStorage.setItem('tasks', JSON.stringify(tasks.value)), {
  deep: true,
});
</script>

<template>
  <main class="max-w-2xl mx-auto px-4 py-8 bg-beige rounded-2xl shadow-lg border border-brown">
    <h1 class="text-3xl font-bold text-brown mb-8 text-center tracking-wide">Tasks App</h1>

    <TaskForm @add-task="addTask" />
    <h3 class="text-lg text-brown mb-4 text-center">{{ completedTasksCount }}/{{ tasks.length }} задач выполнено</h3>
    <TasksList @toggle-done="toggleTaskDone" @remove-task="removeTask" :tasks />
  </main>
</template>

<style scoped>
.bg-beige {
  background-color: #f5e9da;
}
.text-brown {
  color: #8b5c2b;
}
.border-brown {
  border-color: #8b5c2b;
}
.rounded-2xl {
  border-radius: 1.5rem;
}
.shadow-lg {
  box-shadow: 0 8px 32px rgba(139, 92, 43, 0.18);
}
</style>
