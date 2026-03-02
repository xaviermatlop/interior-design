<template>
  <div class="contenedor-principal">
    <!-- Panel Izquierdo: Lista de muebles y botón -->
    <div class="panel-lateral">
      <h2>Catálogo</h2>
      <p>Arrastra un mueble a la habitación:</p>

      <!-- Elementos que podemos arrastrar -->
      <!-- Pasamos un objeto JSON con la información básica (tamaño en ancho, alto, profundo) -->
      <div
        class="mueble-arrastrable"
        draggable="true"
        @dragstart="
          iniciarArrastre($event, { tipo: 'Silla', color: '#ff4c4c', tamaño: [1, 1.5, 1] })
        "
      >
        Silla Roja
      </div>
      <div
        class="mueble-arrastrable"
        draggable="true"
        @dragstart="iniciarArrastre($event, { tipo: 'Mesa', color: '#4caf50', tamaño: [3, 1, 2] })"
      >
        Mesa Verde
      </div>
      <div
        class="mueble-arrastrable"
        draggable="true"
        @dragstart="
          iniciarArrastre($event, { tipo: 'Sofá', color: '#2196f3', tamaño: [4, 1.5, 2] })
        "
      >
        Sofá Azul
      </div>

      <!-- Botón para limpiar todo -->
      <button class="boton-limpiar" @click="limpiarEscena">🗑️ Limpiar Todo</button>
    </div>

    <!-- Panel Derecho: El Visor 3D -->
    <div class="area-escena">
      <!-- Inyectamos nuestra escena 3D -->
      <Escena3D :listaMuebles="listaMuebles" @añadir-mueble="añadirMueble" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Escena3D from './Escena3D.vue'

// Esta es la lista que Vue comparte con la escena 3D
const listaMuebles = ref([])

// 1. Cuando empezamos a arrastrar un mueble, guardamos su información como texto
const iniciarArrastre = (evento, datosMueble) => {
  evento.dataTransfer.setData('text/plain', JSON.stringify(datosMueble))
}

// 2. Cuando soltamos el mueble en el 3D, la escena nos avisa y lo guardamos aquí
const añadirMueble = (nuevoMueble) => {
  listaMuebles.value.push(nuevoMueble)
}

// 3. Al limpiar, vaciamos la lista. La escena detectará el cambio y vaciará los cubos.
const limpiarEscena = () => {
  listaMuebles.value = []
}
</script>

<style scoped>
/* Todo el texto de la interfaz será obligatoriamente negro */
.contenedor-principal {
  display: flex;
  height: 100vh;
  width: 100vw;
  color: #000000;
  font-family: Arial, sans-serif;
}

.panel-lateral {
  width: 250px;
  padding: 20px;
  background-color: #f5f5f5;
  border-right: 2px solid #ccc;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.mueble-arrastrable {
  padding: 15px;
  background-color: #ffffff;
  border: 1px solid #000000;
  cursor: grab;
  text-align: center;
  border-radius: 5px;
  font-weight: bold;
}

.mueble-arrastrable:active {
  cursor: grabbing;
}

.boton-limpiar {
  margin-top: 30px;
  padding: 10px;
  background-color: #e0e0e0;
  color: #000000; /* Texto siempre negro */
  border: 2px solid #000000;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

.boton-limpiar:hover {
  background-color: #d0d0d0;
}

.area-escena {
  flex-grow: 1;
}
</style>
