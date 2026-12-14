<script setup>
import { ref } from 'vue'

// variáveis reativas para armazenar os dados digitados pelo usuário
const peso = ref(null)
const altura = ref(null)

// variáveis reativas para armazenar o resultado do cálculo
const imc = ref(null)
const classificacao = ref('')

// função acionada pelo botão para calcular o IMC
function calcularIMC() {
  const p = parseFloat(peso.value)
  let a = parseFloat(altura.value)

  // validação 
  if (!p || !a || p <= 0 || a <= 0) {
    alert('Por favor, informe valores válidos para peso e altura.')
    return
  }

  // se o usuário digitar a altura em centímetros (ex: 175), converte para metros (1.75)
  if (a > 3) {
    a = a / 100
  }

  // cálculo da fórmula do IMC: peso / (altura * altura)
  const valorImc = p / (a * a)
  imc.value = valorImc.toFixed(2)

  // classificação 
  if (valorImc < 18.5) {
    classificacao.value = 'Abaixo do peso'
  } else if (valorImc < 24.9) {
    classificacao.value = 'Peso normal'
  } else if (valorImc < 29.9) {
    classificacao.value = 'Sobrepeso'
  } else if (valorImc < 34.9) {
    classificacao.value = 'Obesidade grau I'
  } else if (valorImc < 39.9) {
    classificacao.value = 'Obesidade grau II'
  } else {
    classificacao.value = 'Obesidade grau III (mórbida)'
  }
}
</script>

<template>
  <div class="calculadora-container">
    <h2>Calculadora de IMC</h2>

    <!-- entrada do Peso com binding reativo (v-model) -->
    <div class="form-group">
      <label for="peso">Peso (kg):</label>
      <input
        id="peso"
        v-model.number="peso"
        type="number"
        step="0.1"
        placeholder="Ex: 70.5"
      />
    </div>

    <!-- entrada da altura com binding reativo (v-model) -->
    <div class="form-group">
      <label for="altura">Altura (m):</label>
      <input
        id="altura"
        v-model.number="altura"
        type="number"
        step="0.01"
        placeholder="Ex: 1.75"
      />
    </div>

    <!-- botão que aciona a função de cálculo -->
    <button @click="calcularIMC">Calcular IMC</button>

    <!-- exibição reativa do resultado (atualiza automaticamente) -->
    <div v-if="imc !== null" class="resultado">
      <h3>Resultado:</h3>
      <p>Seu IMC é: <strong>{{ imc }}</strong></p>
      <p>Classificação: <strong>{{ classificacao }}</strong></p>
    </div>
  </div>
</template>

<style scoped>
.calculadora-container {
  max-width: 380px;
  margin: 30px auto;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
  background-color: #ffffff;
}

h2 {
  text-align: center;
  color: #333333;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 6px;
  font-weight: bold;
  color: #555555;
}

input {
  padding: 10px;
  border: 1px solid #cccccc;
  border-radius: 4px;
  font-size: 15px;
}

input:focus {
  outline: none;
  border-color: #42b883;
}

button {
  width: 100%;
  padding: 12px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #33a06f;
}

.resultado {
  margin-top: 24px;
  padding: 16px;
  background-color: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: 6px;
  text-align: center;
}

.resultado h3 {
  margin: 0 0 8px 0;
  color: #166534;
}

.resultado p {
  margin: 6px 0;
  color: #1f2937;
}
</style>

