<template>
  <div
    class="contenedor-3d"
    ref="contenedorLienzo"
    @dragover.prevent
    @drop.prevent="soltarMueble"
  ></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

const props = defineProps({
  listaMuebles: Array,
})

const emit = defineEmits(['añadir-mueble'])
const contenedorLienzo = ref(null)

let escena, camara, renderizador, controles
let cubosEnEscena = []

// --- NUEVO: Variables para interactuar con los muebles ya colocados ---
let objetoArrastrado = null // Guardará el mueble que estemos moviendo con el clic
const raycaster = new THREE.Raycaster() // El "láser" para detectar clics
const raton = new THREE.Vector2() // Coordenadas del ratón
const planoSuelo = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0) // El suelo imaginario para calcular posiciones

onMounted(() => {
  escena = new THREE.Scene()
  escena.background = new THREE.Color('#dcdcdc')

  const ancho = contenedorLienzo.value.clientWidth
  const alto = contenedorLienzo.value.clientHeight
  camara = new THREE.PerspectiveCamera(60, ancho / alto, 0.1, 1000)
  camara.position.set(0, 10, 15)

  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(ancho, alto)
  contenedorLienzo.value.appendChild(renderizador.domElement)

  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true
  controles.enablePan = false // NUEVO: Desactivamos el movimiento lateral de la cámara para usar el clic derecho para rotar

  const luzAmbiente = new THREE.AmbientLight(0xffffff, 0.6)
  escena.add(luzAmbiente)

  const luzSol = new THREE.DirectionalLight(0xffffff, 0.8)
  luzSol.position.set(5, 10, 5)
  escena.add(luzSol)

  crearHabitacion()

  // --- NUEVO: Escuchamos los clics del ratón en el lienzo 3D ---
  renderizador.domElement.addEventListener('pointerdown', alPresionarRaton)
  renderizador.domElement.addEventListener('pointermove', alMoverRaton)
  window.addEventListener('pointerup', alSoltarRaton)
  renderizador.domElement.addEventListener('dblclick', alDobleClic) // Doble clic para eliminar
  renderizador.domElement.addEventListener('contextmenu', alClicDerecho) // Clic derecho para rotar

  const animar = () => {
    requestAnimationFrame(animar)
    controles.update()
    renderizador.render(escena, camara)
  }
  animar()

  window.addEventListener('resize', ajustarPantalla)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', ajustarPantalla)
  window.removeEventListener('pointerup', alSoltarRaton)
  if (renderizador) renderizador.dispose()
})

watch(
  () => props.listaMuebles,
  (nuevaLista) => {
    if (nuevaLista.length === 0) {
      cubosEnEscena.forEach((cubo) => {
        escena.remove(cubo)
        cubo.geometry.dispose()
        cubo.material.dispose()
      })
      cubosEnEscena = []
    } else {
      const ultimoMueble = nuevaLista[nuevaLista.length - 1]
      dibujarMueble(ultimoMueble)
    }
  },
  { deep: true },
)

// --- FUNCIONES ORIGINALES ---

const crearHabitacion = () => {
  const colorPared = new THREE.MeshStandardMaterial({ color: '#f5f5dc' })
  const colorMadera = new THREE.MeshStandardMaterial({ color: '#c19a6b' })

  const geometriaSuelo = new THREE.PlaneGeometry(12, 12)
  const suelo = new THREE.Mesh(geometriaSuelo, colorMadera)
  suelo.rotation.x = -Math.PI / 2
  escena.add(suelo)

  const paredFondo = new THREE.Mesh(new THREE.BoxGeometry(12, 6, 0.5), colorPared)
  paredFondo.position.set(0, 3, -6)
  escena.add(paredFondo)

  const paredIzq = new THREE.Mesh(new THREE.BoxGeometry(0.5, 6, 12), colorPared)
  paredIzq.position.set(-6, 3, 0)
  escena.add(paredIzq)

  const paredDer = new THREE.Mesh(new THREE.BoxGeometry(0.5, 6, 12), colorPared)
  paredDer.position.set(6, 3, 0)
  escena.add(paredDer)

  const cuadricula = new THREE.GridHelper(12, 12)
  cuadricula.position.y = 0.01
  escena.add(cuadricula)
}

const soltarMueble = (evento) => {
  const datosTexto = evento.dataTransfer.getData('text/plain')
  if (!datosTexto) return

  const mueble = JSON.parse(datosTexto)
  const rect = contenedorLienzo.value.getBoundingClientRect()
  const xRaton = ((evento.clientX - rect.left) / rect.width) * 2 - 1
  const yRaton = -((evento.clientY - rect.top) / rect.height) * 2 + 1

  const raycaster = new THREE.Raycaster()
  raycaster.setFromCamera(new THREE.Vector2(xRaton, yRaton), camara)

  const interseccion = new THREE.Vector3()
  raycaster.ray.intersectPlane(planoSuelo, interseccion)

  mueble.posicion = { x: interseccion.x, z: interseccion.z }
  emit('añadir-mueble', mueble)
}

const dibujarMueble = (mueble) => {
  const loader = new GLTFLoader()

  loader.load(
    mueble.modeloUrl,
    (gltf) => {
      const modeloReal = gltf.scene

      modeloReal.position.set(mueble.posicion.x, 0, mueble.posicion.z)

      if (mueble.escala) {
        modeloReal.scale.set(mueble.escala, mueble.escala, mueble.escala)
      }
      //no entiendo esta parte del codigo absolutamente nada --
      // 1. Forzamos la actualización de su posición y escala en el mundo 3D
      modeloReal.updateMatrixWorld(true)

      // 2. Calculamos su "caja envolvente" (Bounding Box) para saber sus medidas exactas
      const caja = new THREE.Box3().setFromObject(modeloReal)

      // 3. caja.min.y es la parte más baja del modelo.
      // Al restarlo a la posición Y actual (que era 0), hacemos que repose exactamente en el suelo
      modeloReal.position.y -= caja.min.y

      escena.add(modeloReal)
      cubosEnEscena.push(modeloReal) // Lo guardamos para poder borrarlo o moverlo luego
    },
    undefined,
    (error) => {
      console.error('Error al cargar el mueble 3D:', error)
    },
  )
}

const ajustarPantalla = () => {
  if (!contenedorLienzo.value) return
  const ancho = contenedorLienzo.value.clientWidth
  const alto = contenedorLienzo.value.clientHeight
  camara.aspect = ancho / alto
  camara.updateProjectionMatrix()
  renderizador.setSize(ancho, alto)
}

const obtenerRayoMuebles = (evento) => {
  const rect = contenedorLienzo.value.getBoundingClientRect()
  raton.x = ((evento.clientX - rect.left) / rect.width) * 2 - 1
  raton.y = -((evento.clientY - rect.top) / rect.height) * 2 + 1
  raycaster.setFromCamera(raton, camara)
  return raycaster.intersectObjects(cubosEnEscena, true) // Buscamos también dentro del grupo del modelo
}

const encontrarRaizMueble = (objeto) => {
  // Subimos por los padres hasta encontrar el grupo principal que metimos en cubosEnEscena
  let actual = objeto
  while (actual && !cubosEnEscena.includes(actual)) {
    actual = actual.parent
  }
  return actual
}

// 1. Iniciar el movimiento al hacer clic izquierdo
const alPresionarRaton = (evento) => {
  if (evento.button !== 0) return // Solo clic izquierdo
  const tocados = obtenerRayoMuebles(evento)
  if (tocados.length > 0) {
    const raiz = encontrarRaizMueble(tocados[0].object)
    if (raiz) {
      objetoArrastrado = raiz // Guardamos todo el mueble, no solo la pieza que tocamos
      controles.enabled = false // Bloqueamos la cámara
    }
  }
}

// 2. Arrastrar el mueble por el suelo
const alMoverRaton = (evento) => {
  if (!objetoArrastrado) return // Si no estamos arrastrando nada, no hacemos nada

  // Calculamos la posición del ratón sobre el suelo
  const rect = contenedorLienzo.value.getBoundingClientRect()
  raton.x = ((evento.clientX - rect.left) / rect.width) * 2 - 1
  raton.y = -((evento.clientY - rect.top) / rect.height) * 2 + 1
  raycaster.setFromCamera(raton, camara)

  const interseccion = new THREE.Vector3()
  raycaster.ray.intersectPlane(planoSuelo, interseccion)

  if (interseccion) {
    // Actualizamos la posición del mueble
    objetoArrastrado.position.x = interseccion.x
    objetoArrastrado.position.z = interseccion.z
  }
}

// 3. Soltar el mueble
const alSoltarRaton = () => {
  objetoArrastrado = null // Dejamos de arrastrar
  controles.enabled = true // Volvemos a activar la cámara
}

// 4. Eliminar mueble con doble clic
const alDobleClic = (evento) => {
  const tocados = obtenerRayoMuebles(evento)
  if (tocados.length > 0) {
    const raiz = encontrarRaizMueble(tocados[0].object)
    if (raiz) {
      escena.remove(raiz) // Lo quitamos del 3D
      cubosEnEscena = cubosEnEscena.filter((c) => c !== raiz) // Lo quitamos de nuestra lista
      // Opcional: liberar memoria para todos los hijos
      raiz.traverse((child) => {
        if (child.isMesh) {
          child.geometry.dispose()
          if (child.material.isMaterial) {
            child.material.dispose()
          } else {
            for (const material of child.material) material.dispose()
          }
        }
      })
    }
  }
}

// 5. Rotar mueble con clic derecho (90 grados)
const alClicDerecho = (evento) => {
  evento.preventDefault() // Evita que salga el menú contextual del navegador
  const tocados = obtenerRayoMuebles(evento)
  if (tocados.length > 0) {
    const raiz = encontrarRaizMueble(tocados[0].object)
    if (raiz) {
      raiz.rotation.y += Math.PI / 2 // Math.PI / 2 son exactamente 90 grados en radianes
    }
  }
}
</script>

<style scoped>
.contenedor-3d {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
