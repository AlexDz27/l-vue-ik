<script setup>
// TODO: emit; несколько ф-ций в onclick
import { ref } from 'vue';
import Number from './components/Number.vue';

const count = ref(0)
const showNewComponent = ref(false)
</script>

<template>
  <main class="main cont">
    <Number @gotTwelve="showNewComponent = true" :number="count" />
    <p class="panel">
      <button @click="count++" type="button">+</button>
      &nbsp;
      <button @click="count--" type="button">-</button>
    </p>
    <p v-if="showNewComponent">Some new component</p>
  </main>
</template>
