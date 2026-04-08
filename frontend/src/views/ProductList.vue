<template>
  <div class="product-list">
    <h1>Product List</h1>
    <button @click="fetchProducts">Refresh Products</button>
    <p v-if="loading">Loading products...</p>
    <p v-if="error">{{ error }}</p>
    <ul v-if="products.length">
      <li v-for="product in products" :key="product.id">
        {{ product.name }} - {{ product.price }} - Stock: {{ product.stock }}
      </li>
    </ul>
    <p v-else-if="!loading && !error">No products found.</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const products = ref([]);
const loading = ref(false);
const error = ref(null);

const fetchProducts = async () => {
  loading.value = true;
  error.value = null;
  try {
    const response = await axios.get('http://localhost:8081/api/products');
    products.value = response.data;
  } catch (err) {
    error.value = 'Failed to fetch products: ' + err.message;
    console.error('Error fetching products:', err);
  } finally {
    loading.value = false;
  }
};

onMounted(fetchProducts);
</script>

<style scoped>
.product-list {
  padding: 20px;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  background: #f0f0f0;
  margin-bottom: 10px;
  padding: 10px;
  border-radius: 5px;
}
</style>
