<script setup></script>

<template>
    <header>
        <nav class="navegador">
            <ul>
                <li><a href="/">Home</a></li>
                <li><a href="/">Blog</a></li>
                <li><a href="/">Contact</a></li>
            </ul>
        </nav>
    </header>
</template>

<style>
    .navegador {
        background-color: #4bd5f8;
        color: rgb(255, 255, 255);
        padding: 1rem;
    }

    .navegador ul {
        list-style: none;
        display: flex;
        justify-content: right;
        margin: 0;
        padding: 0;
    }

    .navegador li {
        margin: 0 2rem;
    }

    .navegador a {
        color: rgb(7, 0, 0);
        text-decoration: none;
        font-weight: bold;
    }
</style>