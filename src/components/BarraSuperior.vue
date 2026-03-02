<template>
  <header class="barra-superior">
    <h1>Diseñador de Habitaciones 3D</h1>
    <button class="btn-limpiar" @click="emitirLimpiar">
      <span class="icono-limpiar">🗑️</span> Limpiar Todo
    </button>
  </header>
</template>

<script setup>
const emit = defineEmits(['limpiar-todo'])

const emitirLimpiar = () => {
  emit('limpiar-todo')
}
</script>

<style scoped>
.barra-superior {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: var(--color-fondo-secundario);
  border-bottom: 1px solid var(--color-borde);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  grid-area: header;
}

h1 {
  font-size: 1.5rem;
  color: var(--color-texto-principal);
  margin: 0;
  font-weight: 600;
  letter-spacing: -0.025em;
  background: linear-gradient(135deg, var(--color-acento), #84cc16);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.btn-limpiar {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: transparent;
  color: var(--color-peligro);
  border: 1px solid var(--color-peligro);
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-limpiar:hover {
  background-color: var(--color-peligro);
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.2);
}

.icono-limpiar {
  font-size: 1.1rem;
}
</style>
