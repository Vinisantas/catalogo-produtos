<template>
  <div>
    <h1>Produtos</h1>

    <ProductCard 
      v-for="item in products" 
      :key="item.id" 
      :product="item" 
    />
  </div>
</template>

<script setup>
import ProductCard from '@/components/ProductCard.vue'

const products = [
  { id: 1, name: 'Produto 1', image: 'https://via.placeholder.com/150' },
  { id: 2, name: 'Produto 2', image: 'https://via.placeholder.com/150' },
  { id: 3, name: 'Produto 3', image: 'https://via.placeholder.com/150' }
]
</script>