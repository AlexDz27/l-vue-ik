<script setup>
import { ref } from 'vue';
import Number from './components/Number.vue';

const count = ref(0)
</script>

<template>
  <main class="main cont">
    <Number :number="count" />
    <p class="panel">
      <button @click="count++" type="button">+</button>
      &nbsp;
      <button @click="count--" type="button">-</button>
    </p>
  </main>
</template>
