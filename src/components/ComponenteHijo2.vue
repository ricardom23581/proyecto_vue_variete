<script setup>
import { ref } from 'vue';
const emit = defineEmits(['login'])

const usuario = ref("Adrian")

const contrasenia = () => {
    emit('login', usuario.value)
}
</script>

<template>
    <div class="hijo">
        <h2>Este es un componente hijo</h2>

        <p>Nombre de usuario: {{ usuario }}</p>

        <button @click="contrasenia">Login</button>
    </div>
    <br>


</template>

<style>
    .hijo {
        border: 5px solid black;
        text-align: center;
    }
</style>