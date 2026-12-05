<script setup>

</script>

<template>
    <div class="hijo">
        <h2>Este es un componente hijo</h2>

        <slot>
            <p>Componente por defecto por las dudas que desde el componente padre no se envie ningun contenido. Esto se un Slot</p>
        </slot>
    </div>
</template>

<style>
.hijo {
    border: 5px solid black;
    margin: 10px;
    padding: 10px;
    text-align: center;
}

</style>