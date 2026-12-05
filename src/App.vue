<script setup>
import HeaderComponent from './components/HeaderComponent.vue';
import ComponenteHijo from './components/ComponenteHijo.vue';
import ComponenteHijo2 from './components/ComponenteHijo2.vue';
import ComponenteHijo3 from './components/ComponenteHijo3.vue';
import ComponenteHijo4 from './components/ComponenteHijo4.vue';
import { computed, reactive, ref, watch, watchEffect } from 'vue';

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
  const condition2  = !condition;
  
  const peliculas = ["Lord of the rings", "Star Wars", "Dune"];

  const animals = [
    {
        id: 1,
        name: 'Perro',
        image: 'https://images.unsplash.com/photo-1558788353-f76d92427f16?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1170&q=80',
    },
    {
        id: 2,
        name: 'Gato',
        image: 'https://images.unsplash.com/photo-1592194996308-7b43878e84a6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1170&q=80',
    },      
    {
        id: 3,
        name: 'Pajaro',
        image: 'data:image/jpeg;base64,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',
     } 
  ];

const mensajeOtro = "Otro dia perdido!!!"

const persona = {
  sexo: "Masculino",
  edad: 28,
}

const nombreEnPantalla = ref("");

const setName = (e) => {
  nombreEnPantalla.value = e;
}

const usuario2 = ref("Maria");
// const largoUsuario2 = ref(usuario2.value.length);
const largoUsuario2 = computed(() => {
  return usuario2.value.length;
});
// comando Watch
const nombreUsuario = ref({ name:"Gabriela"});
const setNombre = () => {
  nombreUsuario.value.name = "Esteban";
}
watch(
  nombreUsuario,
  (newValue, oldValue) => {
  console.log("El nombreUsuario a cambiado.", newValue, oldValue);
  },
  {
  immediate: true,
  deep: true
  }
);
// watchEffect, nuevo comando
const nombreUsuario2 = ref("Sardina");
const setNombre2 = () => {
  nombreUsuario2.value = "Cereza";
}
watchEffect(
  () => {
  console.log("El nombreUsuario a cambiado.", nombreUsuario2.value);
  }
);

// formularios
const pelicula = reactive({
  titulo: "",
  duracion: "",
  director: "",
});
// formulario
const handleSubmit = () => {
  // if (pelicula.titulo === "" || pelicula.duracion === "" || pelicula.director === "") {
    if (!pelicula.titulo || !pelicula.duracion || !pelicula.director) {
    alert("Por favor, complete todos los campos del formulario.");
    return;
  }
  console.log("Formulario enviado", pelicula);
}

</script>

<template>
  <HeaderComponent>{{mensaje}}</HeaderComponent>
  <h1 class="title">{{mensaje}}</h1>

  <h2 v-bind:id="myId">{{ number }}</h2>
  <button @click="addNumber">Agregar Número</button>
  <br>

  <!-- <h3 :class="myCondition ? 'highlight' : 'red'">{{ myValue }}</h3> -->
  <h3 :class="{highlight: myCondition, red: true}">{{ myValue }}</h3>
  <!-- <input type="text" v-bind:value="myValue"> -->
  <input type="text" v-model="myValue">

  <h1 class="centerTemplate">Directiva v-if</h1>
  <h2 class="centerTemplate" v-if="condition">La condicion se cumple.</h2>
  <h2 class="centerTemplate" v-else-if="condition2">Se cumple la condicion 2.</h2>
  <h3 class="centerTemplate" v-else>Las condiciones no se cumple.</h3>

  <h2>Lista de peliculas</h2>
  <div v-for="(pelicula, index) in peliculas" :key="index">{{index + 1}} - {{ pelicula }}</div>

  <ul>
    <li class="centerTemplate" v-for="animal in animals" :key="animal.id">
      {{ animal.id }} - {{ animal.name }} 
      <img :src="animal.image" alt="" width="200">
    </li>
  </ul>

  <h1>Props | Comunicacion Padre-Hijo</h1>
  <ComponenteHijo :mensaje="mensajeOtro" :persona="persona"></ComponenteHijo>
  <ComponenteHijo mensaje="Esto es otro mensaje desde el padre."></ComponenteHijo>

  <h1>Emits | Comunicacion Hijo-Padre</h1>
  <h2>Hola {{ nombreEnPantalla }}</h2>
  <ComponenteHijo2 @login="setName"></ComponenteHijo2>

  <h1>Slots</h1>
  <h2>Este es el comoponente padre</h2>
  <ComponenteHijo3>
    <h3>Contenido desde el componente padre como Slot</h3>
  </ComponenteHijo3>
  <ComponenteHijo3>
    <p>
      Lorem ipsum dolor sit amet.
    </p>
    <p>
      Lorem, ipsum dolor.
    </p>
  </ComponenteHijo3>
  <ComponenteHijo3></ComponenteHijo3>

  <h2>Este es el componente padre y vamos a utilizar los Slots predeterminados</h2>
  <ComponenteHijo4>
    <template v-slot:top>
      <h3>Contenido para el slot top.</h3>
      <img src="https://images.unsplash.com/photo-1592194996308-7b43878e84a6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdl
      fHx8fGVufDB8fHx8&auto=format&fit=crop&w=1170&q=80" alt="Imagen" width="250">
    </template>
    <template v-slot:bottom>
      <h3>Aqui enviamos informacion para el slot bottom.</h3>
    </template>
  </ComponenteHijo4>

  <h1>Computed | Propiedades computadas</h1>
  <div class="centerTemplate">
    <input type="text" v-model="usuario2">
  </div>
  <h2 class="centerTemplate">Hola {{ usuario2 }}</h2>
  <h3 class="centerTemplate">Tu nombre tiene {{ largoUsuario2 }} letras.</h3>
  
  <h1>Watch | Vigilancia de cambios.</h1>
  <h2 class="centerTemplate">Hola {{ nombreUsuario.name }}</h2>
  <div class="centerTemplate">
    <button @click="setNombre">Cambiar usuario</button>
  </div>

  <h1>Watcheffect | Vigilancia de cambios.</h1>
  <h2 class="centerTemplate">Hola {{ nombreUsuario2 }}</h2>
  <div class="centerTemplate">
    <button @click="setNombre2">Cambiar usuario para watcheffect</button>
  </div>

  <!-- Formulario -->
   <h1>Formulario de Peliculas | Form</h1>
   <form class="form" @submit.prevent="handleSubmit">
     <label for="titulo">Titulo </label> 
    <input type="text" id="titulo" v-model="pelicula.titulo" placeholder="Titulo de la pelicula">
    <br>
    <label for="duracion">Duracion </label>
    <input type="text" id="duracion" v-model="pelicula.duracion" placeholder="Duracion de la pelicula">
    <br>
    <label for="director">Director </label>
    <input type="text" id="director" v-model="pelicula.director" placeholder="Director de la pelicula">
    <br>
    <button>Enviar</button>;
   </form>
  
  <br>  <br>
</template>

<style>
.form {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.centerTemplate {
  text-align: center;
}

.title {
  color: red;
  background-color: rgb(228, 230, 230);
  font-size: 2rem;
  margin-bottom: 1rem;
  justify-content: center;
  text-align: center;
}

.highlight {
  color: yellow;
  background-color: rgb(150, 151, 151);
}

.red {
  color: rgb(219, 77, 21);
}

</style>
