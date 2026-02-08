<script lang="ts" setup>
import { ref } from 'vue';

const emit = defineEmits<{
  'add-task': [taskTitle: string];
}>();

const taskTitle = ref('');
const errorMessage = ref('');

const onSubmit = () => {
  if (taskTitle.value.trim()) {
    emit('add-task', taskTitle.value);
    taskTitle.value = '';
    errorMessage.value = '';
  } else {
    errorMessage.value = 'Task cannot be empty!';
  }
};
</script>

<template>
  <form
    @submit.prevent="onSubmit"
    class="bg-beige border border-brown rounded-xl p-6 shadow-md mb-6 flex flex-col gap-4"
  >
    <label for="task" class="block text-lg font-semibold text-brown mb-2"
      >Новая задача</label
    >

    <input
      v-model="taskTitle"
      @input="errorMessage = ''"
      type="text"
      id="task"
      class="w-full px-4 py-3 border border-brown rounded-lg focus:outline-none focus:ring-2 focus:ring-brown focus:border-transparent text-brown text-lg bg-white"
      placeholder="Что нужно сделать?"
    />

    <p v-if="errorMessage" class="mt-2 text-base text-red-500">
      {{ errorMessage }}
    </p>

    <button
      type="submit"
      class="mt-2 px-6 py-3 text-lg font-bold text-beige bg-brown rounded-lg shadow hover:bg-dark-brown transition-all duration-150 self-end"
    >
      Добавить
    </button>
  </form>
</template>

<style scoped>
.bg-beige {
  background-color: #f5e9da;
}
.border-brown {
  border-color: #8b5c2b;
}
.text-brown {
  color: #8b5c2b;
}
.bg-brown {
  background-color: #8b5c2b;
}
.bg-dark-brown {
  background-color: #6c4320;
}
.text-beige {
  color: #f5e9da;
}
.rounded-xl {
  border-radius: 1rem;
}
.shadow-md {
  box-shadow: 0 4px 16px rgba(139, 92, 43, 0.12);
}
.transition-all {
  transition: all 0.2s;
}
</style>
