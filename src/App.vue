<script setup>
import { ref } from 'vue';


const newTask = ref('');//Stores input
//Create Reaactive task data
const tasks = ref([
  { id: 1, text: 'Learn Vue', completed: false },
  { id: 2, text: 'Build a project', completed: false },
  { id: 3, text: 'Deploy app', completed: true }  
])

//Function to add a new task
const addTask = ( ) => {
  if (newTask.value.trim() === '') return //Stops if empty
   
  tasks.value.push({
    id: Date.now(),//unique ID
    text: newTask.value,
    completed: false
  });
  newTask.value = '';//Clear input
};

//Remove tasks by filtering list
const removeTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id);
};

//Toggle done
const toggleTask = (task) => {
  task.completed = !task.completed;
};
</script>

<template>
  <main>
    <h1>Task Tracker</h1>

    <form @submit.prevent="addTask" class="input-group">
      <input v-model="newTask" placeholder="Add a new task..." />
      <button class="add-btn">Add</button>
    </form>

    <ul>
      <li v-for="task in tasks" :key="task.id" class="task-item">
        <span 
          :class="{ completed: task.completed }" 
          @click="toggleTask(task)"
        >
          {{ task.text }}
        </span>
        
        <button @click="removeTask(task.id)" class="delete-btn">x</button>
      </li>
    </ul>
  </main>
</template>

<style scoped>
  /* CSS goes here */
  main { max-width: 400px; margin: 30px auto; font-family: sans-serif; }
  h1 { text-align: center; }
  
  /* Greys out completed tasks */
  .completed { 
    text-decoration: line-through; 
    color: gray;
  }
</style>