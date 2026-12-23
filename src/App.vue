<script setup>
import { ref } from 'vue'
import TodoItem from './components/TodoItem.vue'

const newTask = ref('')
const tasks = ref([
  { id: 1, text: 'I will wake up at 8 in the morning' },
  { id: 2, text: 'I will practice html for 1 hour' },
  { id: 3, text: 'I will give time for 2 hours css' },
  { id: 4, text: 'Then I will have breakfast' }
])
let nextId = 5

function addTask() {
  const text = newTask.value.trim()
  if (!text) return // bo'sh input qo'shilmaydi

  tasks.value.unshift({ id: nextId++, text }) // ro'yxat yuqorisiga qo'shiladi
  newTask.value = '' // input tozalanadi
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}
</script>

<template>
  <main class="card">
    <form class="form" @submit.prevent="addTask">
      <input v-model="newTask" class="input" type="text" aria-label="New task" />
      <button class="add" type="submit">Add</button>
    </form>

    <ul class="list">
      <TodoItem
        v-for="task in tasks"
        :key="task.id"
        :text="task.text"
        @delete="deleteTask(task.id)"
      />
    </ul>
  </main>
</template>

<style scoped>
.card {
  background: #fff;
  border-radius: 10px;
  padding: 30px 20px 38px;
}

.form {
  display: flex;
  gap: 20px;
  margin-bottom: 70px;
}

.input {
  flex: 1;
  min-width: 0;
  height: 45px;
  padding: 0 12px;
  border: 2px solid #486de8;
  border-radius: 5px;
  outline: none;
}

.input:focus {
  box-shadow: 0 0 0 3px #486de833;
}

.add {
  width: 82px;
  border: none;
  border-radius: 5px;
  background: #486de8;
  color: #fff;
  font-weight: 500;
  cursor: pointer;
}

.add:hover {
  background: #3556c9;
}

.list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
</style>
