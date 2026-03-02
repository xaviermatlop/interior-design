<template>
  <aside class="lista-muebles">
    <h2>Catálogo</h2>
    <p class="instrucciones">Arrastra los muebles a la escena</p>

    <div class="contenedor-muebles">
      <div
        v-for="mueble in catalogoMuebles"
        :key="mueble.id"
        class="tarjeta-mueble"
        draggable="true"
        @dragstart="iniciarArrastre($event, mueble)"
      >
        <div class="icono-mueble" :style="{ backgroundColor: mueble.color }"></div>
        <span class="nombre-mueble">{{ mueble.nombre }}</span>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { ref } from 'vue'

// Definimos los tipos de muebles disponibles
const catalogoMuebles = ref([
  { id: 'silla', nombre: 'Silla', color: '#3b82f6', dimensiones: { x: 0.5, y: 1, z: 0.5 } },
  { id: 'mesa', nombre: 'Mesa', color: '#10b981', dimensiones: { x: 2, y: 0.8, z: 1 } },
  { id: 'sofa', nombre: 'Sofá', color: '#f59e0b', dimensiones: { x: 2.5, y: 0.9, z: 1 } },
])

// Función que se ejecuta cuando empezamos a arrastrar un mueble
const iniciarArrastre = (evento, mueble) => {
  // Guardamos la información del mueble en formato JSON en el objeto drag de HTML5
  evento.dataTransfer.setData('application/json', JSON.stringify(mueble))
  // Efecto visual durante el arrastre
  evento.dataTransfer.effectAllowed = 'copy'
}
</script>

<style scoped>
.lista-muebles {
  background-color: var(--color-fondo-secundario);
  border-right: 1px solid var(--color-borde);
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  grid-area: sidebar;
  overflow-y: auto;
}

h2 {
  font-size: 1.25rem;
  color: var(--color-texto-principal);
  margin: 0;
}

.instrucciones {
  font-size: 0.875rem;
  color: var(--color-texto-secundario);
  margin: 0 0 1rem 0;
}

.contenedor-muebles {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.tarjeta-mueble {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background-color: var(--color-fondo-principal);
  border: 1px solid var(--color-borde);
  border-radius: 8px;
  cursor: grab;
  transition: all 0.2s ease;
  user-select: none;
}

.tarjeta-mueble:hover {
  transform: translateY(-2px);
  border-color: var(--color-acento);
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.1);
}

.tarjeta-mueble:active {
  cursor: grabbing;
}

.icono-mueble {
  width: 32px;
  height: 32px;
  border-radius: 4px;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.2);
}

.nombre-mueble {
  font-weight: 500;
  color: var(--color-texto-principal);
}
</style>
