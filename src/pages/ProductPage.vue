<template>
  <q-page class="product-page q-pa-md">
    <div class="page-header">
      <div>
        <h1>Productos</h1>
        <p>Catálogo de productos disponibles desde SQL Server</p>
      </div>

      <q-badge class="total-badge"> {{ filteredProducts.length }} productos </q-badge>
    </div>

    <ProductFilter
      v-model:search-text="searchText"
      v-model:category-id="selectedCategoryId"
      v-model:only-offers="onlyOffers"
      v-model:min-price="minPrice"
      v-model:max-price="maxPrice"
      :categories="categories"
      @clear-filters="clearFilters"
    />

    <div v-if="loading" class="loading-box">
      <q-spinner color="green" size="50px" />
      <p>Cargando productos desde la API...</p>
    </div>

    <q-banner v-else-if="errorMessage" class="error-box">
      {{ errorMessage }}
    </q-banner>

    <ProductList v-else :products="filteredProducts" :get-category-name="getCategoryName" />
  </q-page>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import axios from 'axios'
import ProductFilter from '../components/product/ProductFilter.vue'
import ProductList from '../components/product/ProductList.vue'

const searchText = ref('')
const selectedCategoryId = ref(null)
const onlyOffers = ref(false)
const minPrice = ref(null)
const maxPrice = ref(null)

const loading = ref(false)
const errorMessage = ref('')

const categories = ref([])
const products = ref([])

const api = axios.create({
  baseURL: 'http://localhost:5072',
})

onMounted(async () => {
  await loadCategories()
  await loadProducts()
})

async function loadCategories() {
  try {
    const response = await api.get('/api/Category')

    categories.value = response.data.map((category) => ({
      id: category.id ?? category.Id,
      description: category.description ?? category.Description,
    }))

    console.log('Categorías cargadas:', categories.value)
  } catch (error) {
    console.error('Error cargando categorías:', error)
    errorMessage.value = 'No se pudieron cargar las categorías desde la API.'
  }
}

async function loadProducts() {
  try {
    loading.value = true
    errorMessage.value = ''

    const response = await api.get('/api/Product')

    products.value = response.data.map((product) => ({
      id: product.id ?? product.Id,
      description: product.description ?? product.Description,
      imageUrl: product.imageUrl ?? product.ImageUrl,
      stock: Number(product.stock ?? product.Stock ?? 0),
      price: Number(product.price ?? product.Price ?? 0),
      discount: Number(product.discount ?? product.Discount ?? 0),
      categoryId: Number(product.categoryId ?? product.CategoryId ?? 0),
      isActive: product.isActive ?? product.IsActive ?? true,
    }))

    console.log('Productos cargados:', products.value)
  } catch (error) {
    console.error('Error cargando productos:', error)
    errorMessage.value =
      'No se pudieron cargar los productos desde la API. Revisa que el backend esté corriendo.'
  } finally {
    loading.value = false
  }
}

const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    const productCategoryId = Number(product.categoryId)
    const selectedId = selectedCategoryId.value === null ? null : Number(selectedCategoryId.value)

    const productPrice = Number(product.price)

    const matchesSearch = product.description.toLowerCase().includes(searchText.value.toLowerCase())

    const matchesCategory = selectedId === null || productCategoryId === selectedId

    const matchesOffer = !onlyOffers.value || product.discount > 0

    const matchesMinPrice =
      minPrice.value === null || minPrice.value === '' || productPrice >= Number(minPrice.value)

    const matchesMaxPrice =
      maxPrice.value === null || maxPrice.value === '' || productPrice <= Number(maxPrice.value)

    return (
      product.isActive &&
      matchesSearch &&
      matchesCategory &&
      matchesOffer &&
      matchesMinPrice &&
      matchesMaxPrice
    )
  })
})

function getCategoryName(categoryId) {
  const category = categories.value.find((item) => item.id === categoryId)
  return category ? category.description : 'Sin categoría'
}

function clearFilters() {
  searchText.value = ''
  selectedCategoryId.value = null
  onlyOffers.value = false
  minPrice.value = null
  maxPrice.value = null
}
</script>

<style scoped>
.product-page {
  background: linear-gradient(180deg, #e8f5e9 0%, #f1f8f4 45%, #ffffff 100%);
  min-height: 100vh;
}

.page-header {
  background: linear-gradient(135deg, #0f5132, #198754);
  color: white;
  border-radius: 22px;
  padding: 28px;
  margin-bottom: 20px;
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: center;
  box-shadow: 0 10px 25px rgba(15, 81, 50, 0.25);
}

.page-header h1 {
  margin: 0;
  font-size: 34px;
  font-weight: 900;
}

.page-header p {
  margin: 8px 0 0;
  color: #d1fae5;
}

.total-badge {
  background: white;
  color: #0f5132;
  font-size: 14px;
  font-weight: 800;
  padding: 10px 16px;
  border-radius: 999px;
}

.loading-box {
  background: white;
  border-radius: 20px;
  padding: 40px;
  text-align: center;
  color: #0f5132;
  font-weight: 700;
}

.error-box {
  background: #ffebee;
  color: #b71c1c;
  border-radius: 14px;
  padding: 18px;
  font-weight: 700;
}
</style>
