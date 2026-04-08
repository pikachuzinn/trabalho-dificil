<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
const router = useRouter()

const tab = ref('login')
const error = ref('')
const loading = ref(false)

const loginForm = reactive({ username: '', password: '' })
const registerForm = reactive({ username: '', password: '', confirm: '' })

async function handleLogin() {
  error.value = ''
  loading.value = true
  try {
    await auth.login({ username: loginForm.username, password: loginForm.password })
    router.push({ name: 'dashboard' })
  } catch (e) {
    error.value = e.response?.data?.message || 'Credenciais inválidas. Tente novamente.'
  } finally {
    loading.value = false
  }
}

async function handleRegister() {
  error.value = ''
  if (registerForm.password !== registerForm.confirm) {
    error.value = 'As senhas não coincidem.'
    return
  }
  loading.value = true
  try {
    await auth.register({ username: registerForm.username, password: registerForm.password })
    router.push({ name: 'dashboard' })
  } catch (e) {
    error.value = e.response?.data?.message || 'Erro ao criar conta. Tente outro nome de usuário.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="login-page">
    <div class="login-card">
      <div class="login-brand">
        <span class="login-icon">📦</span>
        <h1>Basques</h1>
        <p>Sistema de Gerenciamento</p>
      </div>

      <div class="tabs">
        <button :class="['tab-btn', { active: tab === 'login' }]" @click="tab = 'login'">
          Entrar
        </button>
        <button :class="['tab-btn', { active: tab === 'register' }]" @click="tab = 'register'">
          Criar Conta
        </button>
      </div>

      <div v-if="error" class="alert alert-error">{{ error }}</div>

      <!-- Login -->
      <form v-if="tab === 'login'" @submit.prevent="handleLogin">
        <div class="form-group">
          <label>Usuário</label>
          <input v-model="loginForm.username" type="text" placeholder="admin ou user" required />
        </div>
        <div class="form-group">
          <label>Senha</label>
          <input v-model="loginForm.password" type="password" placeholder="••••••••" required />
        </div>
        <button type="submit" class="btn btn-primary btn-full" :disabled="loading">
          {{ loading ? 'Entrando...' : 'Entrar' }}
        </button>
        <p class="hint">
          Contas padrão: <strong>admin / admin123</strong> (Admin) &nbsp;|&nbsp;
          <strong>user / user123</strong> (Usuário)
        </p>
      </form>

      <!-- Register -->
      <form v-else @submit.prevent="handleRegister">
        <div class="form-group">
          <label>Usuário</label>
          <input v-model="registerForm.username" type="text" placeholder="Escolha um nome de usuário" required />
        </div>
        <div class="form-group">
          <label>Senha</label>
          <input v-model="registerForm.password" type="password" placeholder="••••••••" required />
        </div>
        <div class="form-group">
          <label>Confirmar Senha</label>
          <input v-model="registerForm.confirm" type="password" placeholder="••••••••" required />
        </div>
        <button type="submit" class="btn btn-primary btn-full" :disabled="loading">
          {{ loading ? 'Criando...' : 'Criar Conta' }}
        </button>
        <p class="hint">Novas contas são criadas como Usuário (apenas leitura).</p>
      </form>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 100%);
  padding: 1rem;
}

.login-card {
  background: #fff;
  border-radius: 16px;
  padding: 2.5rem;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.25);
}

.login-brand {
  text-align: center;
  margin-bottom: 2rem;
}

.login-icon {
  font-size: 2.5rem;
  display: block;
  margin-bottom: 0.5rem;
}

.login-brand h1 {
  font-size: 1.75rem;
  font-weight: 800;
  color: #1e293b;
}

.login-brand p {
  color: #64748b;
  font-size: 0.9rem;
  margin-top: 0.25rem;
}

.tabs {
  display: flex;
  background: #f1f5f9;
  border-radius: 10px;
  padding: 4px;
  margin-bottom: 1.5rem;
}

.tab-btn {
  flex: 1;
  padding: 0.55rem;
  border: none;
  background: transparent;
  border-radius: 7px;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
  color: #64748b;
  transition: background 0.15s, color 0.15s;
}

.tab-btn.active {
  background: #fff;
  color: #1e293b;
  font-weight: 600;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1);
}

.btn-full {
  width: 100%;
  justify-content: center;
  padding: 0.75rem;
  font-size: 1rem;
}

.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.hint {
  text-align: center;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 1rem;
}
</style>
