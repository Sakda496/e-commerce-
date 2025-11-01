<template>
  <div class="app-container">
    <section class="categories">
      <h2>Categories</h2>
      <div class="category-list">
        <!-- Render CategoryComponent for each category -->
        <CategoryComponent
          v-for="category in categories"
          :key="category.name"
          :name="category.name"
          :productCount="category.productCount"
          :color="category.color"
          :image="category.image"
        />
      </div>
    </section>

    <section class="promotions">
      <h2>Promotions</h2>
      <div class="promotion-list">
        <!-- Render PromotionComponent for each promotion -->
        <PromotionComponent
          v-for="promotion in promotions"
          :key="promotion.title"
          :title="promotion.title"
          :color="promotion.color"
          :image="promotion.image"
          :buttonColor="promotion.buttonColor"
          :url="promotion.url"
        />
      </div>
    </section>
  </div>
</template>

<script>
import CategoryComponent from './components/CategoryComponent.vue'
import PromotionComponent from './components/PromotionComponent.vue'

export default {
  name: 'App',
  // --- local variables for components (registered locally) ---
  components: {
    CategoryComponent,
    PromotionComponent,
  },
  data() {
    return {
      categories: [
        {
          name: 'Peach',
          productCount: 17,
          color: '#FEFBE8',
          image: '../assets/images/peach.jpg',
        },
        {
          name: 'Red Apple',
          productCount: 68,
          color: '#FFF0E9',
          image: '../assets/images/red_apple.jpg',
        },
        {
          name: 'Snack',
          productCount: 34,
          color: '#FEF4EB',
          image: '../assets/images/snack.jpg',
        },
        // ...more
      ],
      promotions: [
        {
          title: 'Everyday Fresh and Clean with Our Products',
          color: '#F0E9D7',
          image: '../assets/images/onion.jpg',
          buttonColor: '#42B678',
          url: '/promotions/1',
        },
        {
          title: 'Make your Breakfast Healthy and Easy',
          color: '#F2E8E9',
          image: '../assets/images/strawberry_juice.jpg',
          buttonColor: '#42B678',
          url: '/promotions/2',
        },
        {
          title: 'The best Organic Products Online',
          color: '#E6EAF3',
          image: '../assets/images/vegetable.jpg',
          buttonColor: '#FBC040',
          url: '/promotions/3',
        },
      ],
    }
  },
}
</script>

<style scoped>
.app-container {
  padding: 24px;
}
.category-list,
.promotion-list {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}
</style>
