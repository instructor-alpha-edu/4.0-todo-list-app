<script setup>
  import { ref } from "vue";
  import TaskItem from "./components/TaskItem.vue";
  import CreateTaskForm from "./components/CreateTaskForm.vue";

  const taskList = ref([
    {
      id: 1,
      title: "Написать эссе",
      isCompleted: false,
    },
    {
      id: 2,
      title: "Покормить кота",
      isCompleted: true,
    },
  ]);

  // Добавление задачи
  const inputValue = ref("");

  function handleInput(newValue) {
    inputValue.value = newValue;
  }

  function addTask() {
    if (inputValue.value.trim() === "") {
      alert("Заполните название задачи!");
      return;
    }

    taskList.value.push({
      id: taskList.value.length + 1,
      title: inputValue.value,
      isCompleted: false,
    });

    inputValue.value = "";
  }

  // Удаление задачи
  function deleteTask(task) {
    const index = taskList.value.indexOf(task);

    if (index !== -1) {
      taskList.value.splice(index, 1);
    }
  }

  // Изменение состояния задачи
  function toggleTask(task) {
    task.isCompleted = !task.isCompleted;
  }
</script>

<template>
  <div class="container">
    <header class="header">
      <h1 class="header-title">ToDoApp</h1>
    </header>

    <CreateTaskForm v-bind:task-name="inputValue" :handle-input="handleInput" :add-task="addTask" />

    <ul class="list">
      <TaskItem
        v-for="task in taskList"
        :task="task"
        :toggle-task="toggleTask"
        :delete-task="deleteTask"
        :key="task.id"
      />
    </ul>
    <div class="nf" v-if="taskList.length === 0">Нет задач</div>
  </div>
</template>

<style scoped>
  .container {
    width: 960px;
    margin: 100px auto;
    border: 1px solid var(--border);
    border-radius: 36px;
    padding: 32px 48px;
    background: var(--white);
  }

  .header-title {
    font-size: 32px;
    line-height: 40px;
    font-weight: 700;
    text-align: center;
  }

  .list {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .nf {
    text-align: center;
    margin: 8px 0;
    font-weight: 700;
  }
</style>
