<script setup>
import { computed } from 'vue'

const { number } = defineProps({
  number: {
    type: Number,
  }
})

const numberToRender = computed(() => Math.max(number, 10))
</script>

<template>
  <p>
    <b :style="{fontSize: `${numberToRender}px`}">{{ number }}</b>
  </p>
</template>
