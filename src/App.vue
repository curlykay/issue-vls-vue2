<script setup lang="ts">
import { ref } from 'vue';

const h1Text = ref('Rsbuild with Vue');
const pText = ref('Start building amazing things with Rsbuild.');
</script>
<template>
  <div class="content">
    <h1>{{ h1Text }}</h1>
    <p>{{ pText }}</p>
  </div>
</template>

<style scoped>
.content {
  display: flex;
  min-height: 100vh;
  line-height: 1.1;
  text-align: center;
  flex-direction: column;
  justify-content: center;
}

.content h1 {
  font-size: 3.6rem;
  font-weight: 700;
}

.content p {
  font-size: 1.2rem;
  font-weight: 400;
  opacity: 0.5;
}
</style>
