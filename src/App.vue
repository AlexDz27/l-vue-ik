<script setup>
// TODO: why not on 12 here?; несколько ф-ций в onclick
import { nextTick, ref } from 'vue';
import Number from './components/Number.vue';

const count = ref(0)
let showNewComponent = ref(false)
function theHandler1() {
  showNewComponent = true
  nextTick()
}
</script>

<template>
  <main class="main cont">
    <Number @onTwelve="theHandler1" :number="count" />
    <p class="panel">
      <button @click="count++" type="button">+</button>
      &nbsp;
      <button @click="count--" type="button">-</button>
    </p>
    <p v-if="showNewComponent">Some new component</p>
  </main>
</template>
