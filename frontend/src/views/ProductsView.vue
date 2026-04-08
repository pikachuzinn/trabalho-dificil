<script setup>
import { ref, reactive, onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'
import api from '@/api'

const auth = useAuthStore()

const products = ref([])
const loading = ref(true)
const error = ref('')
const showModal = ref(false)
const editingId = ref(null)
const deleteConfirm = ref(null)

const form = reactive({ name: '', description: '', price: '', stock: '' })

onMounted(fetchProducts)

async function fetchProducts() {
  loading.value = true
  try {
    const { data } = await api.get('/products')
    products.value = data
  } catch {
    error.value = 'Erro ao carregar produtos.'
  } finally {
    loading.value = false
  }
}

function openCreate() {
  editingId.value = null
  form.name = ''
  form.description = ''
  form.price = ''
  form.stock = ''
  error.value = ''
  showModal.value = true
}

function openEdit(p) {
  editingId.value = p.id
  form.name = p.name
  form.description = p.description
  form.price = p.price
  form.stock = p.stock
  error.value = ''
  showModal.value = true
}

async function saveProduct() {
  error.value = ''
  const payload = {
    name: form.name,
    description: form.description,
    price: parseFloat(form.price),
    stock: parseInt(form.stock),
  }
  try {
    if (editingId.value) {
      await api.put(`/products/${editingId.value}`, payload)
    } else {
      await api.post('/products', payload)
    }
    showModal.value = false
    await fetchProducts()
  } catch (e) {
    error.value = e.response?.data?.message || 'Erro ao salvar produto.'
  }
}

async function deleteProduct(id) {
  try {
    await api.delete(`/products/${id}`)
    deleteConfirm.value = null
    await fetchProducts()
  } catch {
    error.value = 'Erro ao excluir produto.'
  }
}

function formatCurrency(value) {
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(value)
}
</script>

<template>
  <div>
    <div class="page-header">
      <h2>Produtos</h2>
      <button v-if="auth.isAdmin" class="btn btn-primary" @click="openCreate">
        + Novo Produto
      </button>
    </div>

    <div v-if="error" class="alert alert-error">{{ error }}</div>

    <div class="card">
      <div v-if="loading" class="loading">Carregando...</div>
      <div v-else-if="products.length === 0" class="empty">Nenhum produto cadastrado.</div>
      <table v-else>
        <thead>
          <tr>
            <th>#</th>
            <th>Nome</th>
            <th>Descrição</th>
            <th>Preço</th>
            <th>Estoque</th>
            <th v-if="auth.isAdmin">Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="p in products" :key="p.id">
            <td>{{ p.id }}</td>
            <td><strong>{{ p.name }}</strong></td>
            <td>{{ p.description }}</td>
            <td>{{ formatCurrency(p.price) }}</td>
            <td>
              <span :class="['stock-badge', p.stock > 0 ? 'in-stock' : 'out-stock']">
                {{ p.stock }} un.
              </span>
            </td>
            <td v-if="auth.isAdmin">
              <div class="action-btns">
                <button class="btn btn-secondary btn-sm" @click="openEdit(p)">Editar</button>
                <button class="btn btn-danger btn-sm" @click="deleteConfirm = p.id">Excluir</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Modal Create/Edit -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal">
        <div class="modal-header">
          <h3>{{ editingId ? 'Editar Produto' : 'Novo Produto' }}</h3>
          <button class="modal-close" @click="showModal = false">&times;</button>
        </div>
        <div v-if="error" class="alert alert-error">{{ error }}</div>
        <form @submit.prevent="saveProduct">
          <div class="form-group">
            <label>Nome</label>
            <input v-model="form.name" type="text" placeholder="Nome do produto" required />
          </div>
          <div class="form-group">
            <label>Descrição</label>
            <input v-model="form.description" type="text" placeholder="Descrição" />
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>Preço (R$)</label>
              <input v-model="form.price" type="number" step="0.01" min="0" placeholder="0,00" required />
            </div>
            <div class="form-group">
              <label>Estoque</label>
              <input v-model="form.stock" type="number" min="0" placeholder="0" required />
            </div>
          </div>
          <div class="modal-actions">
            <button type="button" class="btn btn-secondary" @click="showModal = false">Cancelar</button>
            <button type="submit" class="btn btn-primary">Salvar</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Confirm Delete -->
    <div v-if="deleteConfirm" class="modal-overlay" @click.self="deleteConfirm = null">
      <div class="modal confirm-modal">
        <h3>Confirmar exclusão</h3>
        <p>Tem certeza que deseja excluir este produto?</p>
        <div class="modal-actions">
          <button class="btn btn-secondary" @click="deleteConfirm = null">Cancelar</button>
          <button class="btn btn-danger" @click="deleteProduct(deleteConfirm)">Excluir</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.loading, .empty {
  text-align: center;
  padding: 3rem;
  color: #94a3b8;
}

.action-btns {
  display: flex;
  gap: 0.5rem;
}

.stock-badge {
  padding: 0.2rem 0.6rem;
  border-radius: 99px;
  font-size: 0.8rem;
  font-weight: 600;
}

.in-stock  { background: #dcfce7; color: #16a34a; }
.out-stock { background: #fee2e2; color: #dc2626; }

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.confirm-modal {
  max-width: 380px;
}

.confirm-modal h3 {
  margin-bottom: 0.75rem;
}

.confirm-modal p {
  color: #64748b;
  font-size: 0.9rem;
}
</style>
