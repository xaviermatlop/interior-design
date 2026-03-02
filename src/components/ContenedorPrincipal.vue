<template>
  <div class="layout-general">
    <BarraSuperior @limpiar-todo="limpiarEscena" />

    <div class="contenedor-principal">
      <div class="panel-lateral">
        <h2>Catálogo</h2>
        <div style="font-size: 0.9em; margin-bottom: 10px; color: #555">
          <p><strong>Controles:</strong></p>
          <ul style="padding-left: 20px">
            <li>Arrastra el mueble a la habitación.</li>
            <li><strong>Clic y arrastrar:</strong> Mover</li>
            <li><strong>Clic derecho:</strong> Rotar 90º</li>
            <li><strong>Doble clic:</strong> Eliminar</li>
          </ul>
        </div>

        <div
          v-for="(item, index) in catalogo"
          :key="index"
          class="mueble-arrastrable"
          draggable="true"
          @dragstart="
            iniciarArrastre($event, {
              tipo: item.nombre,
              modeloUrl: item.archivo,
              escala: item.escala,
            })
          "
        >
          {{ item.icono }} {{ item.nombre }}
        </div>
      </div>

      <div class="area-escena">
        <Escena3D :listaMuebles="listaMuebles" @añadir-mueble="añadirMueble" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Escena3D from './Escena3D.vue'
import BarraSuperior from './BarraSuperior.vue' // NUEVO: Importamos tu barra superior

const catalogo = [
  { nombre: 'Sofá', icono: '🛋️', archivo: '/modelos/Sofa.glb', escala: 1 },
  { nombre: 'Mesa', icono: '🪟', archivo: '/modelos/Table.glb', escala: 0.5 },
  { nombre: 'Silla', icono: '🪑', archivo: '/modelos/silla.glb', escala: 0.2 },
  { nombre: 'Planta', icono: '🪴', archivo: '/modelos/planta.glb', escala: 1 },
  { nombre: 'Inodoro', icono: '🚽', archivo: '/modelos/Toilet.glb', escala: 1 },
  { nombre: 'Gato', icono: '🐈', archivo: '/modelos/gato.glb', escala: 3 },
  { nombre: 'Cenicero', icono: '🚬', archivo: '/modelos/cenicero.glb', escala: 2 },
]

const listaMuebles = ref([])

const iniciarArrastre = (evento, datosMueble) => {
  evento.dataTransfer.setData('text/plain', JSON.stringify(datosMueble))
}

const añadirMueble = (nuevoMueble) => {
  listaMuebles.value.push(nuevoMueble)
}

const limpiarEscena = () => {
  listaMuebles.value = []
}
</script>

<style scoped>
/* Contenedor general para poner la barra arriba y el resto abajo */
.layout-general {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100vw;
}

.contenedor-principal {
  display: flex;
  flex-grow: 1;
  color: #000000;
  font-family: Arial, sans-serif;
  overflow: hidden;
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

.area-escena {
  flex-grow: 1;
}
</style>
