<script setup>

</script>

<template>
    <div class="hijo">
        <slot name="top"></slot>
        
        <h2>Este es un componente hijo</h2>
        
        <slot name="bottom"></slot>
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