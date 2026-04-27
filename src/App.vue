<script setup>
import { ref } from 'vue'
import { useReCaptcha } from 'vue-recaptcha-v3'

const { executeRecaptcha, recaptchaLoaded } = useReCaptcha()

const loading = ref(false)
const result = ref(null)
const error = ref(null)
const token = ref(null)

async function validate() {
  loading.value = true
  result.value = null
  error.value = null
  token.value = null

  try {
    await recaptchaLoaded()
    const recaptchaToken = await executeRecaptcha('validate')
    token.value = recaptchaToken

    const response = await fetch(`${import.meta.env.VITE_API_BASE_URL}/public/recaptcha/validate`, {
      method: 'POST',
      headers: {
        'X-Recaptcha-Token': recaptchaToken,
      },
    })

    result.value = await response.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="container">
    <h1>POC — reCAPTCHA v3</h1>

    <button :disabled="loading" @click="validate">
      {{ loading ? 'Validando...' : 'Validar reCAPTCHA' }}
    </button>

    <section v-if="token" class="token-box">
      <strong>Token gerado:</strong>
      <code>{{ token }}</code>
    </section>

    <section v-if="result" :class="['result-box', result.valid ? 'valid' : 'invalid']">
      <span class="status">{{ result.valid ? 'Válido' : 'Inválido' }}</span>
      <p>{{ result.message }}</p>
    </section>

    <section v-if="error" class="error-box">
      <strong>Erro:</strong> {{ error }}
    </section>
  </div>
</template>

<style scoped>
.container {
  max-width: 640px;
  margin: 60px auto;
  font-family: sans-serif;
  padding: 0 16px;
}

h1 {
  margin-bottom: 24px;
}

button {
  padding: 10px 24px;
  font-size: 1rem;
  cursor: pointer;
  background: #1a6ef5;
  color: #fff;
  border: none;
  border-radius: 6px;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.token-box {
  margin-top: 24px;
  background: #f0f0f0;
  padding: 12px;
  border-radius: 6px;
  word-break: break-all;
}

.token-box code {
  display: block;
  margin-top: 6px;
  font-size: 0.75rem;
  color: #333;
}

.result-box {
  margin-top: 16px;
  padding: 16px;
  border-radius: 6px;
}

.result-box.valid {
  background: #d4edda;
  border: 1px solid #28a745;
  color: #155724;
}

.result-box.invalid {
  background: #f8d7da;
  border: 1px solid #dc3545;
  color: #721c24;
}

.status {
  font-size: 1.1rem;
  font-weight: bold;
}

.error-box {
  margin-top: 16px;
  padding: 16px;
  background: #fff3cd;
  border: 1px solid #ffc107;
  border-radius: 6px;
  color: #856404;
}
</style>
