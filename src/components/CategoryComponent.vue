<template>
  <div class="category-card" :style="{ backgroundColor: color }">
    <img :src="imageSrc" :alt="name" class="category-img" />
    <h3>{{ name }}</h3>
    <p>{{ productCount }} products</p>
  </div>
</template>

<script>
export default {
  name: 'CategoryComponent',
  props: {
    name: String,
    productCount: Number,
    color: String,
    image: String,
  },
  computed: {
    // convert relative path strings to actual imported URL if needed by bundler
    imageSrc() {
      // If image is already a URL, return it; otherwise try require (works with webpack/vue-cli)
      try {
        return require(`${this.image}`)
      } catch (e) {
        return this.image
      }
    },
  },
}
</script>

<style scoped>
.category-card {
  padding: 12px;
  border-radius: 8px;
  width: 180px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  text-align: center;
}
.category-img {
  width: 100%;
  height: 100px;
  object-fit: cover;
  border-radius: 6px;
}
</style>
