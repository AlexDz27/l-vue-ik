<script setup>
const { card } = defineProps(['card'])

const { name, image } = card
</script>

<template>
  <div class="card">
    <div class="card-inner">
      <div class="card-face card-back"></div>
      <div class="card-face card-front">
        <img :src="image" :title="name">
      </div>
    </div>
  </div>
</template>
