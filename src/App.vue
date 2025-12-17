<script setup>
  import { reactive, computed } from 'vue';

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: '+'
})

const resultado = computed(() => {
  const { numero1, numero2, operacao } = estado

  switch (operacao) {
    case '+':
      return numero1 + numero2
    case '-':
      return numero1 - numero2
    case '*':
      return numero1 * numero2
    case '/':
      return numero2 !== 0 ? numero1 / numero2 : 'Erro'
    default:
      return 0
  }
})
</script>

<template>
  <div class="container mt-5">
    <h1>Calculadora VueJS</h1>

    <div class="row mt-4">
      <div class="col">
        <input
          type="number"
          class="form-control"
          v-model.number="estado.numero1"
          placeholder="Número 1"
        />
      </div>

      <div class="col">
        <select class="form-control" v-model="estado.operacao">
          <option value="+">Somar</option>
          <option value="-">Subtrair</option>
          <option value="*">Multiplicar</option>
          <option value="/">Dividir</option>
        </select>
      </div>

      <div class="col">
        <input
          type="number"
          class="form-control"
          v-model.number="estado.numero2"
          placeholder="Número 2"
        />
      </div>
    </div>

    <div class="mt-4">
      <h3>Resultado: {{ resultado }}</h3>
    </div>
  </div>
</template>
