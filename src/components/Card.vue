<script setup>
const { symbol } = defineProps(['symbol'])

const { name, image } = symbol
</script>

<template>
  <div class="card flipped">
    <div class="card-inner">
      <div class="card-face card-back"></div>
      <div class="card-face card-front">
        <img :src="image" :title="name">
      </div>
    </div>
  </div>
</template>
