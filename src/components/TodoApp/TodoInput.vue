<script setup lang="ts">
import { ref, type Ref } from 'vue'

const text: Ref<string> = ref<string>('')
</script>

<template>
  <header class="header">
    <h1>todos</h1>
    <input
      class="new-todo"
      placeholder="What needs to be done?"
      autofocus
      v-model="text"
      @keyup.enter="
        $emit('add-todo', text)
        text = ''
      "
    />
  </header>
</template>
