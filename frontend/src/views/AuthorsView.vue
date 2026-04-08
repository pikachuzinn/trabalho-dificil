<script setup>
import { ref, reactive, onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'
import api from '@/api'

const auth = useAuthStore()

const authors = ref([])
const loading = ref(true)
const error = ref('')
const showModal = ref(false)
const editingId = ref(null)
const deleteConfirm = ref(null)

const form = reactive({ name: '', nationality: '', bio: '', birthDate: '' })

onMounted(fetchAuthors)

async function fetchAuthors() {
  loading.value = true
  try {
    const { data } = await api.get('/authors')
    authors.value = data
  } catch {
    error.value = 'Erro ao carregar autores.'
  } finally {
    loading.value = false
  }
}

function openCreate() {
  editingId.value = null
  form.name = ''
  form.nationality = ''
  form.bio = ''
  form.birthDate = ''
  error.value = ''
  showModal.value = true
}

function openEdit(a) {
  editingId.value = a.id
  form.name = a.name
  form.nationality = a.nationality
  form.bio = a.bio
  form.birthDate = a.birthDate
  error.value = ''
  showModal.value = true
}

async function saveAuthor() {
  error.value = ''
  const payload = { ...form }
  try {
    if (editingId.value) {
      await api.put(`/authors/${editingId.value}`, payload)
    } else {
      await api.post('/authors', payload)
    }
    showModal.value = false
    await fetchAuthors()
  } catch (e) {
    error.value = e.response?.data?.message || 'Erro ao salvar autor.'
  }
}

async function deleteAuthor(id) {
  try {
    await api.delete(`/authors/${id}`)
    deleteConfirm.value = null
    await fetchAuthors()
  } catch {
    error.value = 'Erro ao excluir autor.'
  }
}
</script>

<template>
  <div>
    <div class="page-header">
      <h2>Autores</h2>
      <button v-if="auth.isAdmin" class="btn btn-primary" @click="openCreate">
        + Novo Autor
      </button>
    </div>

    <div v-if="error" class="alert alert-error">{{ error }}</div>

    <div class="card">
      <div v-if="loading" class="loading">Carregando...</div>
      <div v-else-if="authors.length === 0" class="empty">Nenhum autor cadastrado.</div>
      <table v-else>
        <thead>
          <tr>
            <th>#</th>
            <th>Nome</th>
            <th>Nacionalidade</th>
            <th>Nascimento</th>
            <th>Bio</th>
            <th v-if="auth.isAdmin">Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="a in authors" :key="a.id">
            <td>{{ a.id }}</td>
            <td><strong>{{ a.name }}</strong></td>
            <td>{{ a.nationality }}</td>
            <td>{{ a.birthDate }}</td>
            <td class="bio-cell">{{ a.bio }}</td>
            <td v-if="auth.isAdmin">
              <div class="action-btns">
                <button class="btn btn-secondary btn-sm" @click="openEdit(a)">Editar</button>
                <button class="btn btn-danger btn-sm" @click="deleteConfirm = a.id">Excluir</button>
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
          <h3>{{ editingId ? 'Editar Autor' : 'Novo Autor' }}</h3>
          <button class="modal-close" @click="showModal = false">&times;</button>
        </div>
        <div v-if="error" class="alert alert-error">{{ error }}</div>
        <form @submit.prevent="saveAuthor">
          <div class="form-group">
            <label>Nome</label>
            <input v-model="form.name" type="text" placeholder="Nome completo" required />
          </div>
          <div class="form-group">
            <label>Nacionalidade</label>
            <input v-model="form.nationality" type="text" placeholder="Ex: Brasileiro" />
          </div>
          <div class="form-group">
            <label>Data de Nascimento</label>
            <input v-model="form.birthDate" type="text" placeholder="Ex: 1950-06-15" />
          </div>
          <div class="form-group">
            <label>Biografia</label>
            <textarea v-model="form.bio" rows="3" placeholder="Breve biografia..."></textarea>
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
        <p>Tem certeza que deseja excluir este autor?</p>
        <div class="modal-actions">
          <button class="btn btn-secondary" @click="deleteConfirm = null">Cancelar</button>
          <button class="btn btn-danger" @click="deleteAuthor(deleteConfirm)">Excluir</button>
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

.bio-cell {
  max-width: 220px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #64748b;
  font-size: 0.875rem;
}

.confirm-modal {
  max-width: 380px;
}

.confirm-modal h3 { margin-bottom: 0.75rem; }

.confirm-modal p {
  color: #64748b;
  font-size: 0.9rem;
}

textarea {
  resize: vertical;
}
</style>
