<script setup lang="ts">
defineProps<{ left: number }>()
</script>

<template>
  <footer class="footer">
    <span class="todo-count">{{ left }} items left</span>
    <ul class="filters">
      <li>
        <a href="#/" class="selected">All</a>
      </li>
      <li>
        <a href="#/active">Active</a>
      </li>
      <li>
        <a href="#/completed">Completed</a>
      </li>
    </ul>
    <button class="clear-completed">Clear completed</button>
  </footer>
</template>

<style scoped></style>
