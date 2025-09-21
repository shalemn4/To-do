<template>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <label :class="{ completed: todo.completed }">
        <input
          type="checkbox"
          :checked="todo.completed"
          @change="toggle(todo.id)"
        />
        {{ todo.text }}
      </label>
      <button @click="remove(todo.id)">Delete</button>
    </li>
  </ul>
</template>


<script lang="ts">
import { defineComponent } from 'vue';
import type { PropType } from 'vue';
import type { Todo } from '../types/todo';

export default defineComponent({
  name: 'TodoList',
  props: {
    todos: {
      type: Array as PropType<Todo[]>,
      required: true
    }
  },
  emits: ['toggle', 'remove'],
  setup(_, { emit }) {
    const toggle = (id: number) => {
      emit('toggle', id);
    };

    const remove = (id: number) => {
      emit('remove', id);
    };

    return { toggle, remove };
  }
});
</script>

<style scoped>
ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 10px;
  padding: 12px;
  background-color: #000000;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

label {
  flex-grow: 1;
  cursor: pointer;
  font-size: 16px;
}

.completed {
  text-decoration: line-through;
  color: #999;
}

input[type="checkbox"] {
  margin-right: 10px;
  width: 18px;
  height: 18px;
  cursor: pointer;
}

button {
  background-color: #ff4d4f;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

button:hover {
  background-color: #d9363e;
}
</style>

