<script setup lang="ts">
import { ref, watch, onMounted } from 'vue';
import TodoList from './components/TodoList.vue';
import type { Todo } from './types/todo';

const STORAGE_KEY = 'vue_todos';

const newTodoText = ref('');
const todos = ref<Todo[]>([]);

// Load todos from localStorage when the app starts
onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    todos.value = JSON.parse(saved);
  }
});

// Save todos to localStorage whenever they change
watch(todos, (newTodos) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(newTodos));
}, { deep: true });

const addTodo = () => {
  if (newTodoText.value.trim() === '') return;
  todos.value.push({
    id: Date.now(),
    text: newTodoText.value.trim(),
    completed: false
  });
  newTodoText.value = '';
};

const toggleTodo = (id: number) => {
  const todo = todos.value.find(t => t.id === id);
  if (todo) {
    todo.completed = !todo.completed;
  }
};

const removeTodo = (id: number) => {
  todos.value = todos.value.filter(t => t.id !== id);
};
</script>


<template>
  <div class="app">
    <h1>To-Do List</h1>
    <input v-model="newTodoText" @keyup.enter="addTodo" placeholder="Add new todo"/>
    <button @click="addTodo">Add</button>
    <TodoList :todos="todos" @toggle="toggleTodo" @remove="removeTodo"/>
  </div>
</template>

<style scoped>
.app {
  max-width: 800px;
  margin: 80px auto;
  padding: 20px;
  background-color: #000000;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  text-align: center;
}

h1 {
  font-family: 'Arial', sans-serif;
  color: #333;
}

input {
  padding: 10px;
  width: 70%;
  margin-right: 8px;
  border: 1px solid #000000;
  border-radius: 5px;
  font-size: 16px;
}

input:focus {
  border-color: #b88342;
  outline: none;
}

button {
  padding: 10px 16px;
  border: none;
  background-color: #ff7979;
  margin-top: 20px;
  color: white;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s ease;
}

button:hover {
  background-color: #fc0202;
}
</style>

