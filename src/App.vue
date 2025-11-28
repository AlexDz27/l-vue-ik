<script setup>
// TODO: emit; несколько ф-ций в onclick
import { ref } from 'vue';
import Number from './components/Number.vue';

const count = ref(0)
</script>

<template @gotTwelve="console.log(1212)">
  <main class="main cont">
    <Number :number="count" />
    <p class="panel">
      <button @click="count++" type="button">+</button>
      &nbsp;
      <button @click="count--" type="button">-</button>
    </p>
  </main>
</template>
