<script setup>
import HeaderComponent from './components/HeaderComponent.vue';

  let mensaje = 'Bienvenido al proyecto variete'
</script>

<template>
  <HeaderComponent></HeaderComponent>
  <h1 class="title">{{mensaje}}</h1>
  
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
