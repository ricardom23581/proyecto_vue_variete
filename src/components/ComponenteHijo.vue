<script setup>
defineProps({
    mensaje: String,
    persona: {
        sexo: String,
        edad: Number
    }
})
</script>

<template>
    <h2 class="centerTemplate">Componente Hijo</h2>
    <p  class="centerTemplate">{{ mensaje }}</p>
    <p class="centerTemplate">Sexo: {{ persona?.sexo }}</p>
    <p class="centerTemplate">Edad: {{ persona?.edad }}</p>
</template>

<style>
    .centerTemplate {
      text-align: center;
    }
</style>