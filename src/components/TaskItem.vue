<template>
  <div class="task-item">
    <span class="task-bullet">-</span>
    <span class="task-content">{{ task }}</span>
  </div>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    task: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.task-item {
  background-color: white;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 0.25rem;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
}

.task-bullet {
  margin-right: 0.5rem;
  font-weight: bold;
}

.task-content {
  color: #1f2937;
}
</style>