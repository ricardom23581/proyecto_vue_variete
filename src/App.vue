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

</script>

<template>
  <HeaderComponent></HeaderComponent>
  <h1 class="title">{{mensaje}}</h1>

  <h2 v-bind:id="myId">{{ number }}</h2>
  <button @click="addNumber">Agregar Número</button>
  <br>

  <h3>{{ myValue }}</h3>
  <input type="text" :value="myValue">


</template>

<style>
.title {
  color: #d42020;
  background-color: rgb(228, 230, 230);
  font-size: 2rem;
  margin-bottom: 1rem;
  justify-content: center;
}
</style>
