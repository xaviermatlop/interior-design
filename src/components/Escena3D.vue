<template>
  <!-- Detectamos que el ratón pasa por encima (dragover) y cuando el usuario suelta el clic (drop) -->
  <div class="contenedor-3d" ref="contenedorLienzo" @dragover.prevent @drop.prevent="soltarMueble">
    <!-- Aquí Three.js dibujará el "<canvas>" de forma automática -->
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import * as THREE from 'three'
// Importamos OrbitControls para rotar la cámara con el ratón
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const props = defineProps({
  listaMuebles: Array,
})

// Nos permite avisar al padre de que hemos dejado un mueble en el suelo
const emit = defineEmits(['añadir-mueble'])

const contenedorLienzo = ref(null)

// Variables principales de Three.js
let escena, camara, renderizador, controles
let cubosEnEscena = [] // Para saber qué se ha dibujado y poder borrarlo luego

onMounted(() => {
  // 1. ESCENA: Nuestro mundo 3D
  escena = new THREE.Scene()
  escena.background = new THREE.Color('#dcdcdc') // Fondo gris claro

  // 2. CÁMARA y TAMAÑO PANTALLA
  const ancho = contenedorLienzo.value.clientWidth
  const alto = contenedorLienzo.value.clientHeight
  camara = new THREE.PerspectiveCamera(60, ancho / alto, 0.1, 1000)
  camara.position.set(0, 10, 15) // Miramos desde arriba y algo atrás

  // 3. RENDERIZADOR: El motor de gráficos web
  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(ancho, alto)
  contenedorLienzo.value.appendChild(renderizador.domElement)

  // 4. CONTROLES: La magia de mirar a tu alrededor con clic izquierdo y arrastrar
  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true // Hace que girar sea más suavizado

  // 5. LUCES: Para que los colores brillen
  const luzAmbiente = new THREE.AmbientLight(0xffffff, 0.6)
  escena.add(luzAmbiente)

  const luzSol = new THREE.DirectionalLight(0xffffff, 0.8)
  luzSol.position.set(5, 10, 5)
  escena.add(luzSol)

  // 6. CREAR HABITACIÓN
  crearHabitacion()

  // 7. ANIMACIÓN INFINITA: Actualiza la escena fotograma a fotograma
  const animar = () => {
    requestAnimationFrame(animar)
    controles.update() // ¡Súper importante para que rueden bien los controles!
    renderizador.render(escena, camara)
  }
  animar()

  window.addEventListener('resize', ajustarPantalla)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', ajustarPantalla)
  if (renderizador) renderizador.dispose()
})

// 8. VIGILANDO VUE: Si la lista de muebles del padre cambia (ej. le da a Limpiar Todo)
watch(
  () => props.listaMuebles,
  (nuevaLista) => {
    if (nuevaLista.length === 0) {
      // Si la lista está vacía, borramos los cubos manuales que creamos en Three.js
      cubosEnEscena.forEach((cubo) => {
        escena.remove(cubo)
        cubo.geometry.dispose()
        cubo.material.dispose()
      })
      cubosEnEscena = []
    } else {
      // Si entró un mueble, lo renderizamos
      const ultimoMueble = nuevaLista[nuevaLista.length - 1]
      dibujarMueble(ultimoMueble)
    }
  },
  { deep: true },
)

// ---------- FUNCIONES SECUNDARIAS DE LA ESCENA ----------

const crearHabitacion = () => {
  const colorPared = new THREE.MeshStandardMaterial({ color: '#f5f5dc' }) // Beige
  const colorMadera = new THREE.MeshStandardMaterial({ color: '#c19a6b' }) // Marrón maderoso

  // Suelo: Un plano plano tendido
  const geometriaSuelo = new THREE.PlaneGeometry(12, 12)
  const suelo = new THREE.Mesh(geometriaSuelo, colorMadera)
  suelo.rotation.x = -Math.PI / 2 // Tumbar el plano
  escena.add(suelo)

  // Pared Fondo (BoxGeometry muy estirada)
  const paredFondo = new THREE.Mesh(new THREE.BoxGeometry(12, 6, 0.5), colorPared)
  paredFondo.position.set(0, 3, -6)
  escena.add(paredFondo)

  // Pared Izquierda
  const paredIzq = new THREE.Mesh(new THREE.BoxGeometry(0.5, 6, 12), colorPared)
  paredIzq.position.set(-6, 3, 0)
  escena.add(paredIzq)

  // Pared Derecha
  const paredDer = new THREE.Mesh(new THREE.BoxGeometry(0.5, 6, 12), colorPared)
  paredDer.position.set(6, 3, 0)
  escena.add(paredDer)

  // Opcional: una cuadrícula superficial para apreciar mejor que esto es 3D
  const cuadricula = new THREE.GridHelper(12, 12)
  cuadricula.position.y = 0.01 // Lo despegamos 0.01 puntos hacia arriba del suelo para que no tintinee
  escena.add(cuadricula)
}

const soltarMueble = (evento) => {
  // Leer información arrastrada
  const datosTexto = evento.dataTransfer.getData('text/plain')
  if (!datosTexto) return

  const mueble = JSON.parse(datosTexto)

  // Matemáticas para ubicar nuestro ratón sobre el plano 3D
  const rect = contenedorLienzo.value.getBoundingClientRect()
  const xRaton = ((evento.clientX - rect.left) / rect.width) * 2 - 1
  const yRaton = -((evento.clientY - rect.top) / rect.height) * 2 + 1

  // Raycaster lanza un "láser virtual" de la cámara hacia nuestro ratón
  const raycaster = new THREE.Raycaster()
  raycaster.setFromCamera(new THREE.Vector2(xRaton, yRaton), camara)

  // Calculamos en qué punto el láser golpea el "Y=0" (que es donde se asienta el suelo)
  const sueloImaginario = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0)
  const interseccion = new THREE.Vector3()
  raycaster.ray.intersectPlane(sueloImaginario, interseccion)

  // Guardamos las coordenadas en nuestro mueble
  mueble.posicion = { x: interseccion.x, z: interseccion.z }

  // Enviamos esto de vuelta al Padre
  emit('añadir-mueble', mueble)
}

const dibujarMueble = (mueble) => {
  // Sacamos el tamaño: ancho, alto, profundo
  const [ancho, alto, profundo] = mueble.tamaño

  // Construir el cubo de color que lo representa
  const geometria = new THREE.BoxGeometry(ancho, alto, profundo)
  const material = new THREE.MeshStandardMaterial({ color: mueble.color })
  const cubo = new THREE.Mesh(geometria, material)

  // Lo situamos en los ejes X,Y,Z. Y vale la "mitad de su altura" para no verse hundido en el suelo
  cubo.position.set(mueble.posicion.x, alto / 2, mueble.posicion.z)

  escena.add(cubo)
  cubosEnEscena.push(cubo) // ¡Lo recordamos para el botón Limpiar Todo!
}

const ajustarPantalla = () => {
  if (!contenedorLienzo.value) return
  const ancho = contenedorLienzo.value.clientWidth
  const alto = contenedorLienzo.value.clientHeight
  camara.aspect = ancho / alto
  camara.updateProjectionMatrix()
  renderizador.setSize(ancho, alto)
}
</script>

<style scoped>
.contenedor-3d {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
