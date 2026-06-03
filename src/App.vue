<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'
import Contador from './components/Contador.vue'

const nome = ref('Yasminn')
const mensagem = ref('')

function mudarNome() {
  nome.value = 'nimsaY'
}

function avisarValor(valor) {
  mensagem.value = `O contador chegou no valor ${valor}!`
}
</script>

<template>
  <div>
    <h1>Atividade Vue</h1>

    <Saudacao :nome="nome" />

    <button @click="mudarNome">Mudar nome</button>

    <Contador :limite="5" @atingiu-limite="avisarValor" />

    <p>{{ mensagem }}</p>
  </div>
</template>
