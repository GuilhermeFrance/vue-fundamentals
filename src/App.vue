<script setup lang="ts">
import Card from './components/Card.vue'
import Notification from './components/Notification.vue'
import { ref } from 'vue'

// Fundamento do Vue3
/* 1 - Utilizando Máscaras */
const name = 'Guilherme'
const age = '22'
const job = 'Software Developer'
function mostrar() {
  return 'Texto exibido por uma função'
}

/* 2 - Eventos */
function mostrarConsole() {
  return console.log('Olá')
}

/* 3 - Reatividade */
const framework = ref('Vue')
function alterarFr() {
  framework.value = 'Angular'
  console.log(framework)
}

const cont = ref(0)
function add() {
  cont.value++
}

/* 4 - Atributos dinâmicos com V-BIND */

const url =
  'data:image/jpeg;base64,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'
const initialValue = 'input começa com esse valor'

/* 5 - Ligação Bicondicional com V-MODEL */

const InputValue = ref('Valor')

const numero = ref(0)
const mul = ref(0)
const dolar = ref(0)

/* 7 - IF e ELSE */

const mostre = ref(true)

/* 7 - Estruturas de Repetição */

const linguagens = ref(['Java', 'JavaScript', 'Php', 'Python'])

const cards = [
  {
    titulo: 'Titulo 1',
    conteudo: 'BLA BLA BLA 1',
  },
  {
    titulo: 'Titulo 2',
    conteudo: 'BLA BLA BLA 2',
  },
  {
    titulo: 'Titulo 3',
    conteudo: 'BLA BLA BLA 3',
  },
]
</script>

<template>
  <main>
    <h1>Estudos Vue</h1>
    <!-- 1 - Utilizando Máscaras -->
    <hr />

    <h2>1. Máscaras</h2>
    <h4>texto roxo = máscara</h4>
    <p>
      Hello, my name is <span>{{ name }}</span
      >, i'm <span>{{ age }}</span> years old and i am a <span>{{ job }}</span>
    </p>
    <span> {{ mostrar() }}</span>

    <!-- 2 - Eventos -->
    <hr />
    <h2>2. Eventos</h2>
    <button @click="mostrarConsole()">Clique aqui</button>

    <hr />

    <!-- 3 - Reatividade -->
    <h2>3. Reatividade</h2>
    <p>O framework utilizado é o {{ framework }}</p>
    <button @click="alterarFr()">Alterar framework</button>

    <hr />

    <p>Contador: {{ cont }}</p>
    <button @click="add">Adicionar</button>

    <hr />

    <!-- 4 - Atributos dinâmicos / V-BIND -->
    <h2>4. Atributos dinâmicos com V-BIND</h2>
    <img width="100px" v-bind:src="url" alt="imagem do vuejs" />
    <input :value="initialValue" type="text" />

    <hr />
    <!-- 5 - Ligação Bicondional / V-MODEL -->
    <h2>5. Ligação Bicondional</h2>
    <input v-model="InputValue" type="text" />
    <p>{{ InputValue }}</p>
    <hr />
    <h3>Tabuada com V-model</h3>
    <input v-model="numero" type="number" />
    <input v-model="mul" type="number" />
    <p>{{ numero }} x {{ mul }} = {{ numero * mul }}</p>
    <hr />
    <h3>Digite um valor em dólar</h3>
    <input v-model="dolar" type="number" />
    <p>Esse valor em dólar é: R$ {{ (dolar * 5.43).toFixed(0) }}</p>

    <hr />
    <h2>6. Components</h2>
    <Card title="Primeiro card" content="Card VueJs" />
    <Card title="Segundo card" content="Card ReactJs" />
    <Card title="Terceiro card" content="Card AngularJs" />

    <hr />

    <h2>7. IF e ELSE</h2>
    <button @click="mostre = !mostre">Esconde/Mostra</button>
    <p v-if="mostre">Esse texto aparece?</p>
    <p v-else>Texto surpresa</p>

    <hr />
    <h2>8. Estruturas de repetição</h2>
    <p v-for="item in linguagens">{{ item }}</p>
    <hr />
    <div v-for="item in cards">
      <Card :title="item.titulo" :content="item.conteudo" />
    </div>

    <hr />
    <h2>9. Classes dinâmicas</h2>

    <h3>Notificações</h3>

    <h4>Sucesso</h4>
    <Notification tipo="sucesso" />
    <h4>Falha</h4>
    <Notification tipo="falha" />
    <h4>Nenhum</h4>
    <Notification />
  </main>
</template>


<style scoped>
main {
  padding-bottom: 120px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
hr {
  align-self: stretch;
  border: none;
  height: 2px;
  background: black;
  margin: 20px 0;
}
span {
  color: blueviolet;
}
</style>

