<template>
  <q-card class="filter-card">
    <q-card-section>
      <div class="filter-title">Filtros de búsqueda</div>

      <div class="row q-col-gutter-md q-mt-sm">
        <div class="col-12 col-md-4">
          <q-input
            v-model="searchModel"
            label="Buscar producto"
            placeholder="Ejemplo: laptop, perfume, celular..."
            outlined
            dense
            clearable
          >
            <template #prepend>
              <q-icon name="search" />
            </template>
          </q-input>
        </div>

        <div class="col-12 col-md-3">
          <q-select
            v-model="categoryModel"
            :options="categoryOptions"
            label="Categoría"
            outlined
            dense
            emit-value
            map-options
          >
            <template #prepend>
              <q-icon name="category" />
            </template>
          </q-select>
        </div>

        <div class="col-12 col-md-2">
          <q-input
            v-model.number="minPriceModel"
            label="Precio mínimo"
            type="number"
            outlined
            dense
            clearable
            min="0"
          >
            <template #prepend>
              <q-icon name="payments" />
            </template>
          </q-input>
        </div>

        <div class="col-12 col-md-2">
          <q-input
            v-model.number="maxPriceModel"
            label="Precio máximo"
            type="number"
            outlined
            dense
            clearable
            min="0"
          >
            <template #prepend>
              <q-icon name="sell" />
            </template>
          </q-input>
        </div>
      </div>

      <div class="q-mt-md">
        <q-btn
          label="Limpiar filtros"
          icon="cleaning_services"
          color="green-8"
          outline
          no-caps
          @click="$emit('clear-filters')"
        />
      </div>
    </q-card-section>
  </q-card>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  searchText: {
    type: String,
    required: true,
  },
  categoryId: {
    type: Number,
    default: null,
  },
  minPrice: {
    type: [Number, String],
    default: null,
  },
  maxPrice: {
    type: [Number, String],
    default: null,
  },
  categories: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits([
  'update:searchText',
  'update:categoryId',
  'update:minPrice',
  'update:maxPrice',
  'clear-filters',
])

const searchModel = computed({
  get: () => props.searchText,
  set: (value) => emit('update:searchText', value || ''),
})

const categoryModel = computed({
  get: () => props.categoryId,
  set: (value) => {
    if (value === null || value === '') {
      emit('update:categoryId', null)
    } else {
      emit('update:categoryId', Number(value))
    }
  },
})

const minPriceModel = computed({
  get: () => props.minPrice,
  set: (value) => emit('update:minPrice', value === '' ? null : value),
})

const maxPriceModel = computed({
  get: () => props.maxPrice,
  set: (value) => emit('update:maxPrice', value === '' ? null : value),
})

const categoryOptions = computed(() => {
  const options = props.categories.map((category) => ({
    label: category.description,
    value: Number(category.id),
  }))

  return [{ label: 'Todas las categorías', value: null }, ...options]
})
</script>

<style scoped>
.filter-card {
  border-radius: 20px;
  margin-bottom: 20px;
  box-shadow: 0 8px 22px rgba(15, 81, 50, 0.12);
  border: 1px solid #c8e6c9;
}

.filter-title {
  font-size: 18px;
  font-weight: 800;
  color: #0f5132;
}
</style>
