<script setup></script>

<template>
  <div class="app">
    <div class="calc-card">
      <h1>🧮 Calculadora Aritmética</h1>

      <div class="inputs">
        <input type="number" v-model.number="numero1" placeholder="Primeiro número" />
        
        <select v-model="operacao">
          <option value="+">➕ Somar</option>
          <option value="-">➖ Subtrair</option>
          <option value="*">✖️ Multiplicar</option>
          <option value="/">➗ Dividir</option>
        </select>
        
        <input type="number" v-model.number="numero2" placeholder="Segundo número" />
      </div>

      <div class="resultado">
        <h2>Resultado</h2>
        <p>{{ resultado }}</p>
      </div>
    </div>

    
    <footer class="footer">
      <p>Feito por Luiz em VueJS | {{ new Date().getFullYear() }}</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from "vue"

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref("+")

const resultado = computed(() => {
  switch (operacao.value) {
    case "+": return numero1.value + numero2.value
    case "-": return numero1.value - numero2.value
    case "*": return numero1.value * numero2.value
    case "/": return numero2.value !== 0 ? (numero1.value / numero2.value).toFixed(2) : "🚫 Divisão por 0"
    default: return 0
  }
})
</script>

<style>

.app {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  height: 100vh;
  background: linear-gradient(135deg, #667eea, #764ba2);
  font-family: "Segoe UI", sans-serif;
  padding: 20px;
}


.calc-card {
  background: #fff;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0px 8px 20px rgba(0,0,0,0.15);
  width: 350px;
  text-align: center;
  animation: fadeIn 0.6s ease-in-out;
}

.calc-card h1 {
  font-size: 1.6rem;
  margin-bottom: 20px;
  color: #333;
}


.inputs {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

input, select {
  padding: 10px;
  border: 2px solid #ccc;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: 0.3s;
}

input:focus, select:focus {
  border-color: #667eea;
  box-shadow: 0 0 5px rgba(102, 126, 234, 0.6);
}


.resultado {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 12px;
  border: 1px solid #ddd;
}

.resultado h2 {
  margin-bottom: 10px;
  font-size: 1.2rem;
  color: #444;
}

.resultado p {
  font-size: 1.6rem;
  font-weight: bold;
  color: #667eea;
}


.footer {
  margin-top: 20px;
  color: #fff;
  font-size: 0.9rem;
  text-align: center;
  opacity: 0.85;
}
.footer p {
  margin: 0;
}


@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-15px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>




