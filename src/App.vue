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

  let myCondition = true;

</script>

<template>
  <HeaderComponent></HeaderComponent>
  <h1 class="title">{{mensaje}}</h1>

  <h2 v-bind:id="myId">{{ number }}</h2>
  <button @click="addNumber">Agregar Número</button>
  <br>

  <!-- <h3 :class="myCondition ? 'highlight' : 'red'">{{ myValue }}</h3> -->
  <h3 :class="{highlight: myCondition, red: false}">{{ myValue }}</h3>
  <!-- <input type="text" v-bind:value="myValue"> -->
  <input type="text" v-model="myValue">


</template>

<style>
.title {
  color: #d42020;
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
  color: rgb(64, 21, 219);
}

</style>
