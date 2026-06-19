<template>
  <div>
    <div v-if="products.length > 0" class="row q-col-gutter-lg">
      <div v-for="product in products" :key="product.id" class="col-12 col-sm-6 col-md-4 col-lg-3">
        <ProductItem :product="product" :get-category-name="getCategoryName" />
      </div>
    </div>

    <q-card v-else class="empty-card">
      <q-card-section class="text-center">
        <q-icon name="inventory_2" size="64px" color="grey-6" />
        <h3>No se encontraron productos</h3>
        <p>Prueba cambiando los filtros de búsqueda.</p>
      </q-card-section>
    </q-card>
  </div>
</template>

<script setup>
import ProductItem from './ProductItem.vue'

defineProps({
  products: {
    type: Array,
    required: true,
  },
  getCategoryName: {
    type: Function,
    required: true,
  },
})
</script>

<style scoped>
.empty-card {
  border-radius: 18px;
  padding: 30px;
  color: #6b7280;
}

.empty-card h3 {
  margin-bottom: 8px;
  color: #374151;
}
</style>
