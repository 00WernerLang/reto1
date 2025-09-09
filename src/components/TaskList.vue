<template>
  <main class="task-list-container">
    <h2 class="task-list-title">Lista de Tareas</h2>
    <div class="task-list">
      <TaskItem
          v-for="(task, index) in tasks"
          :key="index"
          :task="task"
      />
    </div>
  </main>
</template>

<script>
import TaskItem from './TaskItem.vue'

export default {
  name: 'TaskList',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        'TaskItem 1: Devolver libro "Cien años de soledad"',
        'TaskItem 2: Renovar préstamo de "El Quijote"',
        'TaskItem 3: Catalogar nuevos libros de ciencia ficción'
      ]
    }
  }
}
</script>

<style scoped>
.task-list-container {
  flex: 1;
  padding: 1rem;
}

.task-list-title {
  font-size: 1.125rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: #1f2937;
}

.task-list {
  display: flex;
  flex-direction: column;
}
</style>