<script setup>
import { RouterLink, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
const router = useRouter()

function logout() {
  auth.logout()
  router.push({ name: 'login' })
}
</script>

<template>
  <nav class="navbar">
    <div class="navbar-brand">
      <span class="brand-icon">📦</span>
      <span class="brand-name">Basques</span>
    </div>

    <div class="navbar-links">
      <RouterLink :to="{ name: 'dashboard' }" class="nav-link">Dashboard</RouterLink>
      <RouterLink :to="{ name: 'products' }" class="nav-link">Produtos</RouterLink>
      <RouterLink :to="{ name: 'authors' }" class="nav-link">Autores</RouterLink>
    </div>

    <div class="navbar-user">
      <span class="user-info">
        <span class="username">{{ auth.username }}</span>
        <span class="badge" :class="auth.isAdmin ? 'badge-admin' : 'badge-user'">
          {{ auth.role }}
        </span>
      </span>
      <button class="btn btn-secondary btn-sm" @click="logout">Sair</button>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  background: #fff;
  border-bottom: 1px solid #e2e8f0;
  padding: 0 2rem;
  height: 60px;
  display: flex;
  align-items: center;
  gap: 2rem;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
}

.navbar-brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 700;
  font-size: 1.1rem;
  color: #1e293b;
  text-decoration: none;
  min-width: 120px;
}

.brand-icon {
  font-size: 1.3rem;
}

.navbar-links {
  display: flex;
  gap: 0.25rem;
  flex: 1;
}

.nav-link {
  padding: 0.4rem 0.85rem;
  border-radius: 8px;
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 500;
  color: #64748b;
  transition: background 0.15s, color 0.15s;
}

.nav-link:hover {
  background: #f1f5f9;
  color: #1e293b;
}

.nav-link.router-link-active {
  background: #eff6ff;
  color: #2563eb;
  font-weight: 600;
}

.navbar-user {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.username {
  font-size: 0.875rem;
  font-weight: 600;
  color: #1e293b;
}

.btn-sm {
  padding: 0.35rem 0.85rem;
  font-size: 0.8rem;
}
</style>
