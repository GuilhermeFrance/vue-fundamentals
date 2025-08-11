<script setup>
import { defineProps } from 'vue';
const props = defineProps({
  texto :{
    type: String
  },
  tipo :{
    type: String,
    default: "nenhum"
  }
})
</script>

<template>
<p :class="tipo">
  Lorem ipsum dolor sit amet consectetur adipisicing elit. Ex corporis labore ipsa dolor iure blanditiis in, dolore commodi adipisci odit ad tempore quod atque harum error quam consectetur laboriosam doloremque!
</p>
</template>

<style scoped>
.sucesso {
  background-color: rgb(95, 243, 26);
  padding: 10px;
  border-radius: 5px;
}
.falha {
  background-color: rgb(221, 61, 55);
  padding: 10px;

  border-radius: 5px;
}
.nenhum {
  background-color: rgb(88, 88, 88);
  padding: 10px;
  color: white;
  border-radius: 5px;
}
</style>
:class="tipo"
