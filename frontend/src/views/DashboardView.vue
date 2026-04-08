<script setup>
import { ref, onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'
import api from '@/api'

const auth = useAuthStore()

const stats = ref({ products: 0, authors: 0 })
const loading = ref(true)

onMounted(async () => {
  try {
    const [products, authors] = await Promise.all([
      api.get('/products'),
      api.get('/authors'),
    ])
    stats.value.products = products.data.length
    stats.value.authors = authors.data.length
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div>
    <div class="page-header">
      <div>
        <h2>Dashboard</h2>
        <p class="subtitle">Bem-vindo, <strong>{{ auth.username }}</strong>!</p>
      </div>
      <span class="badge" :class="auth.isAdmin ? 'badge-admin' : 'badge-user'">
        {{ auth.isAdmin ? 'Administrador' : 'Usuário' }}
      </span>
    </div>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-icon product-icon">📦</div>
        <div>
          <div class="stat-number">{{ loading ? '...' : stats.products }}</div>
          <div class="stat-label">Produtos</div>
        </div>
      </div>

      <div class="stat-card">
        <div class="stat-icon author-icon">✍️</div>
        <div>
          <div class="stat-number">{{ loading ? '...' : stats.authors }}</div>
          <div class="stat-label">Autores</div>
        </div>
      </div>
    </div>

    <div class="info-cards">
      <div class="card">
        <h3>Sua permissão</h3>
        <p v-if="auth.isAdmin">
          Você tem acesso de <strong>Administrador</strong>. Pode criar, editar e excluir
          produtos e autores.
        </p>
        <p v-else>
          Você tem acesso de <strong>Usuário</strong>. Pode visualizar produtos e autores,
          mas não pode fazer alterações.
        </p>
      </div>

      <div class="card">
        <h3>Módulos do sistema</h3>
        <ul class="module-list">
          <li>
            <span class="module-dot blue"></span>
            <strong>Produtos</strong> — Gerencie o catálogo de produtos com preço e estoque
          </li>
          <li>
            <span class="module-dot purple"></span>
            <strong>Autores</strong> — Cadastre autores com nacionalidade e biografia
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.subtitle {
  color: #64748b;
  margin-top: 0.25rem;
  font-size: 0.95rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: #fff;
  border-radius: 12px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}

.stat-icon {
  width: 56px;
  height: 56px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
}

.product-icon { background: #eff6ff; }
.author-icon  { background: #f5f3ff; }

.stat-number {
  font-size: 2rem;
  font-weight: 800;
  color: #1e293b;
  line-height: 1;
}

.stat-label {
  font-size: 0.875rem;
  color: #64748b;
  margin-top: 0.2rem;
}

.info-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1rem;
}

.card h3 {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 0.75rem;
  color: #1e293b;
}

.card p {
  color: #64748b;
  font-size: 0.9rem;
  line-height: 1.6;
}

.module-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.module-list li {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  font-size: 0.9rem;
  color: #475569;
}

.module-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.blue   { background: #2563eb; }
.purple { background: #7c3aed; }
</style>
