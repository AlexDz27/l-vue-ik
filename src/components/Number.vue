<script setup>
const { number } = defineProps({
  number: {
    type: Number,
    default: 0,
  }
})

const numberToRender = Math.max(number, 10)
</script>

<template>
  <p>
    <b :style="{fontSize: `${numberToRender}px`}">{{ number }}</b>
  </p>
</template>
