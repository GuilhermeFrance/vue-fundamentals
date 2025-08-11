<script setup>
import { defineProps } from 'vue'
const props = defineProps(['title', 'content'])
</script>

<template>
  <div class="card-container">
    <h4>{{ title }}</h4>

    <p>
      {{ content }}
    </p>
  </div>
</template>


<style scoped>
.card-container {
  border: 1px solid black;
  border-radius: 10px;
  padding: 5px;
}
</style>