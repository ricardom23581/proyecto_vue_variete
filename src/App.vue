<script setup>
import HeaderComponent from './components/HeaderComponent.vue';
import { ref } from 'vue';

  let mensaje = 'Bienvenido al proyecto variete'

  let number = ref(0);

  // setInterval(() => {
  //   number.value++;
  // }, 1000);
  
  let addNumber = () => {
    number.value++;
  }
  
  const myId = "sopa";

  const myValue = ref("some value");

  let myCondition = false;

  const condition  = false;
  const condition2  = condition;
  
  const peliculas = ["Lord of the rings", "Star Wars", "Dune"];

</script>

<template>
  <HeaderComponent></HeaderComponent>
  <h1 class="title">{{mensaje}}</h1>

  <h2 v-bind:id="myId">{{ number }}</h2>
  <button @click="addNumber">Agregar Número</button>
  <br>

  <!-- <h3 :class="myCondition ? 'highlight' : 'red'">{{ myValue }}</h3> -->
  <h3 :class="{highlight: myCondition, red: true}">{{ myValue }}</h3>
  <!-- <input type="text" v-bind:value="myValue"> -->
  <input type="text" v-model="myValue">

  <h1>Directiva v-if</h1>
  <h2 v-if="condition">La condicion se cumple.</h2>
  <h2 v-else-if="condition2">Se cumple la condicion 2.</h2>
  <h3 v-else>Las condiciones no se cumple.</h3>

  <h2>Lista de peliculas</h2>
  <ul>
    <li v-for="(pelicula, index) in peliculas" :key="index">{{ pelicula }}</li>
  </ul>

</template>

<style>
.title {
  color: red;
  background-color: rgb(228, 230, 230);
  font-size: 2rem;
  margin-bottom: 1rem;
  justify-content: center;
}

.highlight {
  color: yellow;
  background-color: rgb(150, 151, 151);
}

.red {
  color: rgb(219, 77, 21);
}

</style>
