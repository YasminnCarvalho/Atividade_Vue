<script setup>
import { ref } from 'vue'

const props = defineProps({
  limite: Number,
})

const emit = defineEmits(['atingiu-limite'])

const contador = ref(0)

function aumentar() {
  contador.value++

  if (contador.value === props.limite) {
    emit('atingiu-limite', contador.value)
  }
}
</script>

<template>
  <div>
    <h3>Contador: {{ contador }}</h3>

    <button @click="aumentar">Aumentar</button>
  </div>
</template>
