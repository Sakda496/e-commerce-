<template>
  <div class="promotion-card" :style="{ backgroundColor: color }">
    <img :src="image" :alt="title" class="promo-img" />
    <h3>{{ title }}</h3>

    <!-- The button that triggers the click -->
    <button class="promo-button" :style="{ backgroundColor: buttonColor }" @click="shopNow">
      Shop Now
    </button>
  </div>
</template>

<script>
export default {
  name: 'PromotionComponent',
  props: {
    title: String,
    color: String,
    image: String,
    buttonColor: String,
    url: String,
  },
  methods: {
    shopNow() {
      alert("Let's shop: " + this.title)
    },
  },
}
</script>

<style scoped>
.promotion-card {
  padding: 16px;
  border-radius: 10px;
  width: 260px;
  text-align: center;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}
.promo-img {
  width: 100%;
  height: 140px;
  object-fit: cover;
  border-radius: 6px;
  margin-bottom: 8px;
}
.promo-button {
  display: inline-block;
  padding: 8px 16px;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>
