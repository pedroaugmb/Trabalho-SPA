<script setup>
import { ref, nextTick } from 'vue'

// Estado reativo
const userInput = ref('')
const isLoading = ref(false)
const messagesContainer = ref(null)

const messages = ref([
  { role: 'assistant', text: 'Olá! Sou seu assistente virtual. Como posso ajudar você hoje?' }
])

// Rola o chat suavemente até a mensagem mais recente
function scrollToBottom() {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTo({
        top: messagesContainer.value.scrollHeight,
        behavior: 'smooth'
      })
    }
  })
}

// Função para enviar mensagem
async function sendMessage() {
  if (!userInput.value.trim() || isLoading.value) return

  // Salva a pergunta do usuário e limpa o input
  const query = userInput.value.trim()
  messages.value.push({ role: 'user', text: query })
  userInput.value = ''
  isLoading.value = true
  scrollToBottom()

  try {
    // 1. Puxa as variáveis de ambiente do Vite
    const apiKey = import.meta.env.VITE_GROQ_API_KEY
    const model = import.meta.env.VITE_GROQ_MODEL || 'openai/gpt-oss-20b'
    const url = 'https://api.groq.com/openai/v1/chat/completions'

    // Validação de segurança básica
    if (!apiKey) {
      throw new Error('Chave de API não encontrada no arquivo .env')
    }

    // 2. Faz a requisição usando a variável `model` e a chave `apiKey`
    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${apiKey}` 
      },
      body: JSON.stringify({
        model: model,
        messages: [
          { role: 'user', content: query }
        ],
        temperature: 0.7 
      })
    })

    if (!response.ok) {
      const errData = await response.json().catch(() => null)
      const detail = errData?.error?.message || 'Falha na resposta da API'
      throw new Error(detail)
    }

    const data = await response.json()
    
    // 3. Extrai a resposta
    const botText = data.choices[0].message.content
    messages.value.push({ role: 'assistant', text: botText })

  } catch (error) {
    console.error(error)
    messages.value.push({ role: 'assistant', text: `Erro: ${error.message}` })
  } finally {
    isLoading.value = false
    scrollToBottom()
  }
}
</script>

<template>
  <div class="flex flex-col h-[85vh] max-w-3xl mx-auto bg-white border border-gray-200/80 rounded-2xl shadow-xl overflow-hidden font-sans">
    
    <!-- 1. Cabeçalho com Avatar e Status Online -->
    <header class="bg-white border-b border-gray-100 px-6 py-4 flex items-center gap-3.5 shadow-xs">
      <div class="relative flex items-center justify-center w-11 h-11 rounded-full bg-emerald-100 text-emerald-800 text-xl shadow-xs">
        🤖
        <span class="absolute bottom-0 right-0 w-3 h-3 bg-emerald-500 border-2 border-white rounded-full"></span>
      </div>
      <div class="flex flex-col">
        <div class="flex items-center gap-2">
          <h1 class="text-base font-bold text-gray-800">Assistente Virtual</h1>
          <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
            🟢 Online
          </span>
        </div>
        <p class="text-xs text-gray-500">Alimentado por Groq AI</p>
      </div>
    </header>

    <!-- 2. Área de Mensagens com Auto-scroll e Balões Estilizados -->
    <div 
      ref="messagesContainer"
      class="flex-1 p-5 overflow-y-auto bg-gray-50/70 flex flex-col space-y-4"
    >
      <div 
        v-for="(msg, index) in messages" 
        :key="index"
        :class="msg.role === 'user' ? 'justify-end' : 'justify-start'"
        class="flex items-end gap-2.5"
      >
        <!-- Avatar do Assistente -->
        <div 
          v-if="msg.role === 'assistant'" 
          class="w-8 h-8 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center text-sm shadow-xs shrink-0"
        >
          🤖
        </div>

        <!-- Balão de Mensagem -->
        <div 
          :class="msg.role === 'user' 
            ? 'bg-emerald-600 text-white rounded-2xl rounded-br-xs shadow-xs' 
            : 'bg-white text-gray-800 border border-gray-200/70 rounded-2xl rounded-bl-xs shadow-xs'"
          class="max-w-[78%] px-4 py-3 text-sm leading-relaxed break-words whitespace-pre-wrap"
        >
          {{ msg.text }}
        </div>

        <!-- Avatar do Usuário -->
        <div 
          v-if="msg.role === 'user'" 
          class="w-8 h-8 rounded-full bg-emerald-800 text-white flex items-center justify-center text-xs shadow-xs shrink-0"
        >
          👤
        </div>
      </div>
      
      <!-- 3. Indicador de Digitação Animado (3 pontinhos) -->
      <div v-if="isLoading" class="flex items-end gap-2.5">
        <div class="w-8 h-8 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center text-sm shadow-xs shrink-0">
          🤖
        </div>
        <div class="bg-white border border-gray-200/70 rounded-2xl rounded-bl-xs px-4 py-3 shadow-xs flex items-center gap-1.5">
          <span class="w-2 h-2 bg-emerald-500 rounded-full animate-bounce [animation-delay:-0.3s]"></span>
          <span class="w-2 h-2 bg-emerald-500 rounded-full animate-bounce [animation-delay:-0.15s]"></span>
          <span class="w-2 h-2 bg-emerald-500 rounded-full animate-bounce"></span>
        </div>
      </div>
    </div>

    <!-- 5. Área de Entrada e Botão com Ícone e Legenda -->
    <div class="p-4 bg-white border-t border-gray-100">
      <div class="flex gap-2.5">
        <input 
          v-model="userInput" 
          @keyup.enter="sendMessage"
          type="text" 
          placeholder="Digite sua mensagem..." 
          class="flex-1 px-4 py-3 bg-gray-50 border border-gray-300 rounded-xl text-gray-800 placeholder-gray-400 text-sm focus:outline-none focus:bg-white focus:border-emerald-500 focus:ring-2 focus:ring-emerald-100 transition duration-150"
          :disabled="isLoading"
        />
        <button 
          @click="sendMessage" 
          :disabled="isLoading || !userInput.trim()"
          class="bg-emerald-600 hover:bg-emerald-700 text-white px-5 py-3 rounded-xl font-medium text-sm transition duration-150 flex items-center justify-center gap-2 shadow-xs disabled:opacity-40 disabled:cursor-not-allowed active:scale-95 cursor-pointer"
        >
          <span>Enviar</span>
          <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="22" y1="2" x2="11" y2="13"></line>
            <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
          </svg>
        </button>
      </div>
      <p class="text-[11px] text-gray-400 text-center mt-2 select-none">
        Pressione <kbd class="px-1.5 py-0.5 bg-gray-100 border border-gray-200 rounded text-gray-600 font-sans">Enter</kbd> para enviar
      </p>
    </div>

  </div>
</template>