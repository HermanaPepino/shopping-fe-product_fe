<template>
  <q-card class="product-card">
    <q-img :src="product.imageUrl" height="180px" fit="cover" class="product-image">
      <div v-if="hasDiscount" class="absolute-top-left badge-container">
        <q-badge color="red" class="discount-badge"> -{{ product.discount }}% </q-badge>
      </div>
    </q-img>

    <q-card-section>
      <div class="product-category">
        {{ getCategoryName(product.categoryId) }}
      </div>

      <div class="product-title">
        {{ product.description }}
      </div>

      <div class="price-section">
        <span v-if="hasDiscount" class="old-price"> S/ {{ product.price.toFixed(2) }} </span>

        <span class="final-price"> S/ {{ finalPrice.toFixed(2) }} </span>
      </div>

      <div class="stock-row">
        <q-icon name="inventory" size="18px" />
        <span>Stock: {{ product.stock }}</span>
      </div>
    </q-card-section>

    <q-separator />

    <q-card-actions align="between">
      <q-chip :color="product.stock > 0 ? 'green' : 'red'" text-color="white" size="sm">
        {{ product.stock > 0 ? 'Disponible' : 'Agotado' }}
      </q-chip>

      <q-btn label="Ver producto" color="primary" no-caps unelevated icon="visibility" />
    </q-card-actions>
  </q-card>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true,
  },
  getCategoryName: {
    type: Function,
    required: true,
  },
})

const hasDiscount = computed(() => {
  return props.product.discount && props.product.discount > 0
})

const finalPrice = computed(() => {
  const discount = props.product.discount || 0
  return props.product.price - (props.product.price * discount) / 100
})
</script>

<style scoped>
.product-card {
  border-radius: 20px;
  overflow: hidden;
  height: 100%;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
  box-shadow: 0 8px 22px rgba(15, 81, 50, 0.12);
  border: 1px solid #c8e6c9;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 14px 28px rgba(15, 81, 50, 0.22);
}

.product-image {
  background: #e8f5e9;
}

.badge-container {
  padding: 10px;
}

.discount-badge {
  font-size: 13px;
  padding: 6px 10px;
  border-radius: 999px;
}

.product-category {
  font-size: 12px;
  font-weight: 800;
  color: #198754;
  text-transform: uppercase;
  margin-bottom: 6px;
}

.product-title {
  font-size: 17px;
  font-weight: 900;
  color: #123524;
  min-height: 48px;
  line-height: 1.25;
}

.price-section {
  margin-top: 14px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.old-price {
  color: #9ca3af;
  text-decoration: line-through;
  font-size: 14px;
}

.final-price {
  color: #0f5132;
  font-weight: 900;
  font-size: 22px;
}

.stock-row {
  margin-top: 10px;
  color: #31572c;
  display: flex;
  align-items: center;
  gap: 6px;
}
</style>
