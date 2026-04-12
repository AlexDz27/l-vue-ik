<script setup>
import { ref } from 'vue'

const { card } = defineProps(['card'])
const { name, image } = card

const isFlipped = ref(false)
</script>

<template>
  <div @click="isFlipped = !isFlipped" class="card" :class="{flipped: isFlipped}" :title="isFlipped">
    <div class="card-inner">
      <div class="card-face card-back">
        <img :src="image" :title="name">
      </div>
      <div class="card-face card-front">
        <img :src="image" :title="name">
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-back img {
  width: 30%;
}
</style>