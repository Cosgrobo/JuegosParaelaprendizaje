<template>

  <div class="memory-container">
<BackToMenu />
    <div v-if="resultadoGuardado" class="completion-overlay">
      <section class="completion-card" role="dialog" aria-modal="true" aria-label="Resultados de MemoTIC">
        <div class="completion-icon"></div>
        <h2>¡Memorama completado!</h2>
        <p class="completion-copy">Encontraste todas las parejas.</p>
        <div class="completion-stats">
          <div><strong>{{ puntos }}</strong><span>Puntos</span></div>
          <div><strong>{{ formattedTime }}</strong><span>Tiempo</span></div>
          <div><strong>{{ parejas }}</strong><span>Parejas</span></div>
          <div><strong>{{ intentos }}</strong><span>Intentos</span></div>
        </div>
        <div class="completion-actions">
          <button class="completion-primary" @click="reiniciarJuego"> Jugar otra vez</button>
          <button class="completion-secondary" @click="router.push('/home')"> Volver al inicio</button>
        </div>
      </section>
    </div>
    <!-- BARRA SUPERIOR Y CONMUTADOR DE ROL -->
    <header class="memory-header">
      <div class="brand">
        <span class="icon"></span>
        <span class="title">MemoTIC</span>
      </div>

      
    </header>

    <!-- TÍTULO PRINCIPAL -->
    <div class="hero">
      <h1>Memorama - {{ nombreJuego || 'Memorama Educativo' }}</h1>

      <p>
        Encuentra las parejas asociando cada concepto de TICs
        con su definición correspondiente.
      </p>
    </div>

    <!-- PANEL DE MÉTRICAS -->
    <div class="metrics-grid">

      <div class="metric-card">
        <div class="metric-label">Puntos</div>
        <div class="metric-value">{{ puntos }}</div>
      </div>

      <div class="metric-card">
        <div class="metric-label">Intentos</div>
        <div class="metric-value">{{ intentos }}</div>
      </div>

      <div class="metric-card">
        <div class="metric-label">Parejas</div>

        <div class="metric-value">
          {{ parejas }} / {{ conceptos.length }}
        </div>
      </div>

      <div class="metric-card">
        <div class="metric-label">Progreso</div>

        <div class="metric-value">
          {{ progressPercentage }}%
        </div>
      </div>

      <div class="metric-card col-span-mobile">
        <div class="metric-label">Tiempo</div>
        <div class="metric-value">{{ formattedTime }}</div>
      </div>

    </div>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="main-content">

      <!-- CARGANDO -->
      <div v-if="cargando" class="status-banner">
        <p>Cargando parejas desde la base de datos...</p>
      </div>

      <!-- ERROR -->
      <div v-else-if="errorCarga" class="status-banner error-banner">
        <p>{{ errorCarga }}</p>
      </div>

      <template v-else>

        <!-- VISTA ESTUDIANTE -->
        <transition name="fade" mode="out-in">

          <div v-if="!isTeacher">

            <!-- MENSAJE -->
            <div
              class="status-banner"
              :class="{
                'success-banner': mensajeEstado.includes('¡Correcto!') || mensajeEstado.includes('🏆'),
                'mismatch-banner': mensajeEstado.includes('No coinciden')
              }"
            >
              <p>{{ mensajeEstado }}</p>
            </div>

            <!-- SIN DATOS -->
            <div
              v-if="conceptos.length === 0"
              class="status-banner"
            >
              <p>
                No existen parejas registradas para este juego.
              </p>
            </div>

            <!-- TABLERO -->
            <div v-else class="tablero">

              <div
                v-for="carta in cartas"
                :key="carta.uid"
                class="carta"
                :class="{
                  volteada: carta.volteada,
                  encontrada: carta.encontrada,
                  inactiva: carta.encontrada
                }"
                @click="seleccionarCarta(carta)"
              >

                <div class="interior">

                  <div class="frente">
                    
                  </div>

                  <div
                    class="reverso"
                    :class="{
                      'es-concepto':
                        carta.tipo === 'concepto'
                    }"
                  >

                    <span class="tipo-badge">
                      {{
                        carta.tipo === 'concepto'
                          ? 'Concepto'
                          : 'Definición'
                      }}
                    </span>

                    <p class="texto-carta">
                      {{ carta.texto }}
                    </p>

                  </div>

                </div>

              </div>

            </div>

          </div>

        </transition>


      </template>

    </main>

    <!-- REINICIAR -->
    <div class="footer-actions">

      <button
        @click="reiniciarJuego"
        class="btn-secondary"
      >
         Nuevo Juego
      </button>

    </div>



  </div>
</template>


<script setup>

import {
  ref,
  computed,
  onMounted,
  onUnmounted
} from 'vue'
import { useRoute } from 'vue-router'
import BackToMenu from '../../components/BackToMenu.vue'
import { guardarResultadoPartida } from '../../utils/guardarResultadoPartida.js'
import { useRouter } from 'vue-router'
const router = useRouter()

const route = useRoute()
const idJuego = computed(() => Number(route.params.id || 4))

// ========================================
// API DEL MEMORAMA
// ========================================

const API_URL = computed(
  () => `http://localhost:3000/api/juegos/${idJuego.value}/memorama`
)


// ========================================
// DATOS
// ========================================

// IMPORTANTE:
// Ya no existen conceptos escritos manualmente.
// Todo se obtiene de MySQL.

const nombreJuego = ref('')

const conceptos = ref([])

const cargando = ref(true)

const errorCarga = ref('')


// ========================================
// ESTADO GENERAL
// ========================================



const cartas = ref([])

const primeraCarta = ref(null)

const segundaCarta = ref(null)

const bloqueado = ref(false)


// ========================================
// MÉTRICAS
// ========================================

const puntos = ref(0)

const intentos = ref(0)

const parejas = ref(0)

const segundos = ref(0)
const horaInicio = ref(null)
const resultadoGuardado = ref(false)

let intervalo = null

const juegoIniciado = ref(false)

const mensajeEstado = ref(
  'Encuentra cada concepto con su definición.'
)


// ========================================
// MODAL
// ========================================

const showAddModal = ref(false)

const newForm = ref({
  nombre: '',
  definicion: ''
})


// ========================================
// CARGAR PAREJAS DESDE MYSQL
// ========================================

const fetchConceptos = async () => {

  try {

    cargando.value = true

    errorCarga.value = ''

    const res = await fetch(API_URL.value)

    if (!res.ok) {

      throw new Error(
        'No se pudieron obtener las parejas'
      )

    }

    const data = await res.json()

    try {
      const respuestaJuego = await fetch(
        `http://localhost:3000/api/juegos/${idJuego.value}`
      )
      if (respuestaJuego.ok) {
        const juego = await respuestaJuego.json()
        nombreJuego.value = juego.nombre || ''
      }
    } catch (errorNombre) {
      console.warn('No se pudo cargar el nombre del juego:', errorNombre)
    }

    // ====================================
    // CONVERSIÓN
    //
    // MySQL:
    // id_pareja
    // elemento_1
    // elemento_2
    //
    // Vue:
    // id
    // nombre
    // definicion
    // ====================================

    conceptos.value = data.map(item => ({

      id: item.id_pareja,

      nombre: item.elemento_1,

      definicion: item.elemento_2

    }))

    console.log(
      'Parejas cargadas desde MySQL:',
      conceptos.value
    )

    reiniciarJuego()

  } catch (error) {

    console.error(
      'Error cargando el memorama:',
      error
    )

    conceptos.value = []

    errorCarga.value =
      'No se pudieron cargar las parejas del memorama.'

  } finally {

    cargando.value = false

  }

}


// ========================================
// MEZCLAR CARTAS
// ========================================

const mezclar = (array) => {

  const copia = [...array]

  for (
    let i = copia.length - 1;
    i > 0;
    i--
  ) {

    const j = Math.floor(
      Math.random() * (i + 1)
    )

    const temporal = copia[i]

    copia[i] = copia[j]

    copia[j] = temporal

  }

  return copia
}


// ========================================
// CREAR CARTAS
// ========================================

const crearCartas = () => {

  const conceptosCartas =
    conceptos.value.map(item => ({

      uid: `concepto-${item.id}`,

      id: item.id,

      tipo: 'concepto',

      texto: item.nombre,

      volteada: false,

      encontrada: false

    }))


  const definicionesCartas =
    conceptos.value.map(item => ({

      uid: `definicion-${item.id}`,

      id: item.id,

      tipo: 'definicion',

      texto: item.definicion,

      volteada: false,

      encontrada: false

    }))


  cartas.value = mezclar([
    ...conceptosCartas,
    ...definicionesCartas
  ])

}


// ========================================
// TEMPORIZADOR
// ========================================

const iniciarTemporizador = () => {

  if (intervalo) {
    return
  }

  intervalo = setInterval(() => {

    segundos.value++

  }, 1000)

}


const formattedTime = computed(() => {

  const mins = Math
    .floor(segundos.value / 60)
    .toString()
    .padStart(2, '0')

  const secs = (
    segundos.value % 60
  )
    .toString()
    .padStart(2, '0')

  return `${mins}:${secs}`

})


// ========================================
// PROGRESO
// ========================================

const progressPercentage = computed(() => {

  if (conceptos.value.length === 0) {
    return 0
  }

  return Math.round(
    (
      parejas.value /
      conceptos.value.length
    ) * 100
  )

})


// ========================================
// SELECCIONAR CARTA
// ========================================

const seleccionarCarta = (carta) => {

  if (
    bloqueado.value ||
    carta.volteada ||
    carta.encontrada
  ) {

    return

  }


  // Iniciar reloj con la primera jugada

  if (!juegoIniciado.value) {

    juegoIniciado.value = true
    horaInicio.value = new Date()

    iniciarTemporizador()

  }


  carta.volteada = true


  // Primera carta

  if (!primeraCarta.value) {

    primeraCarta.value = carta

    return

  }


  // Segunda carta

  segundaCarta.value = carta

  intentos.value++

  comprobarPareja()

}


// ========================================
// COMPROBAR PAREJA
// ========================================

const comprobarPareja = () => {

  const c1 = primeraCarta.value

  const c2 = segundaCarta.value


  if (!c1 || !c2) {
    return
  }


  const mismaPareja =

    c1.id === c2.id &&

    c1.tipo !== c2.tipo


  bloqueado.value = true


  // ======================================
  // CORRECTA
  // ======================================

  if (mismaPareja) {

    puntos.value += 100

    parejas.value++


    c1.encontrada = true

    c2.encontrada = true


    mensajeEstado.value =
      '¡Correcto! Encontraste una pareja. 🎉'


    limpiarSeleccion()


    // ¿Terminó el juego?

    if (
      parejas.value ===
      conceptos.value.length
    ) {

      if (intervalo) {

        clearInterval(intervalo)

        intervalo = null

      }


      mensajeEstado.value =
        `🏆 ¡Felicidades! Completaste MemoTIC en ${formattedTime.value} con ${puntos.value} puntos.`

      if (!resultadoGuardado.value) {
        const horaFin = new Date()
        resultadoGuardado.value = true

        void guardarResultadoPartida({
          idJuego: idJuego.value,
          horaInicio: horaInicio.value || horaFin,
          horaFin,
          tiempoTranscurrido: segundos.value,
          aciertos: parejas.value,
          errores: Math.max(0, intentos.value - parejas.value),
          puntuacion: puntos.value
        })
      }

    }

  }

  // ======================================
  // INCORRECTA
  // ======================================

  else {

    puntos.value =
      Math.max(
        0,
        puntos.value - 10
      )


    mensajeEstado.value =
      'No coinciden. Intenta de nuevo. '


    setTimeout(() => {

      c1.volteada = false

      c2.volteada = false

      limpiarSeleccion()

    }, 850)

  }

}


// ========================================
// LIMPIAR SELECCIÓN
// ========================================

const limpiarSeleccion = () => {

  primeraCarta.value = null

  segundaCarta.value = null

  bloqueado.value = false

}


// ========================================
// REINICIAR JUEGO
// ========================================

const reiniciarJuego = () => {

  if (intervalo) {

    clearInterval(intervalo)

  }

  intervalo = null


  puntos.value = 0

  intentos.value = 0

  parejas.value = 0

  segundos.value = 0

  horaInicio.value = null

  resultadoGuardado.value = false


  primeraCarta.value = null

  segundaCarta.value = null

  bloqueado.value = false


  juegoIniciado.value = false


  mensajeEstado.value =
    'Encuentra cada concepto con su definición.'


  crearCartas()

}





// ========================================
// AGREGAR LOCALMENTE
// ========================================
//
// Por ahora NO guarda en MySQL.
// Lo conectaremos cuando hagamos POST.
// ========================================

const saveNewConcepto = () => {

  const nuevoId =
    `local-${Date.now()}`


  conceptos.value.push({

    id: nuevoId,

    nombre:
      newForm.value.nombre.trim(),

    definicion:
      newForm.value.definicion.trim()

  })


  newForm.value = {

    nombre: '',

    definicion: ''

  }


  showAddModal.value = false


  reiniciarJuego()

}


// ========================================
// ELIMINAR LOCALMENTE
// ========================================
//
// Tampoco elimina todavía de MySQL.
// ========================================

const deleteConcepto = (item) => {

  conceptos.value =
    conceptos.value.filter(
      concepto =>
        concepto.id !== item.id
    )


  reiniciarJuego()

}


// ========================================
// TABLA DE PUNTUACIONES
// ========================================

const leaderboard = ref([

  {
    name: 'Estudiante Actual',

    score: computed(
      () => puntos.value
    ),

    time: computed(
      () => formattedTime.value
    )
  },

  {
    name: 'Agente Lucía',

    score: 800,

    time: '01:20'
  },

  {
    name: 'Inspector Carlos',

    score: 750,

    time: '01:45'
  }

])


// ========================================
// AL CARGAR LA VISTA
// ========================================

onMounted(() => {

  fetchConceptos()

})


// ========================================
// AL SALIR
// ========================================

onUnmounted(() => {

  if (intervalo) {

    clearInterval(intervalo)

  }

})

</script>


<style scoped>

.memory-container {
  max-width: 950px;
  margin: 0 auto;
  padding: 24px 16px;

  font-family:
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    'Segoe UI',
    Roboto,
    sans-serif;

  color: #111827;
}


/* ========================================
   HEADER
======================================== */

.memory-header {
  display: flex;
  justify-content: space-between;
  align-items: center;

  padding-bottom: 16px;

  border-bottom: 1px solid #e5e7eb;

  margin-bottom: 24px;
}


.brand {
  display: flex;
  align-items: center;

  gap: 8px;

  font-weight: 700;

  font-size: 1.25rem;
}


/* ========================================
   HERO
======================================== */

.hero {
  text-align: center;

  margin-bottom: 24px;
}


.hero h1 {
  font-size: 2rem;

  font-weight: 800;

  margin: 0 0 8px 0;
}


.hero p {
  color: #6b7280;

  font-size: 0.9rem;

  margin: 0;
}


/* ========================================
   MÉTRICAS
======================================== */

.metrics-grid {
  display: grid;

  grid-template-columns:
    repeat(
      auto-fit,
      minmax(120px, 1fr)
    );

  gap: 12px;

  margin-bottom: 24px;
}


.metric-card {
  background: #f9fafb;

  border: 1px solid #e5e7eb;

  border-radius: 12px;

  padding: 12px;

  text-align: center;
}


.metric-label {
  font-size: 0.75rem;

  font-weight: 600;

  color: #4b5563;
}


.metric-value {
  font-size: 1.5rem;

  font-weight: 800;

  margin-top: 4px;
}


/* ========================================
   MENSAJE DE ESTADO
======================================== */

.status-banner {
  margin-bottom: 20px;
  padding: 12px;
  border: 1px solid #c7d2fe;
  border-radius: 12px;
  background: rgba(99, 102, 241, 0.12);
  color: #312e81;
  text-align: center;
  font-size: 1rem;
  font-weight: 700;
}

.error-banner,
.mismatch-banner {
  border-color: #f5c2c7;
  background: #f8d7da;
  color: #842029;
}

.success-banner {
  border-color: #86efac;
  background: #dcfce7;
  color: #166534;
}


/* ========================================
   TABLERO
======================================== */

.tablero {
  display: grid;

  grid-template-columns:
    repeat(4, 1fr);

  gap: 14px;

  margin-bottom: 24px;
}


/* ========================================
   CARTAS
======================================== */

.carta {
  height: 145px;

  perspective: 1000px;

  cursor: pointer;
}


.carta.inactiva {
  cursor: default;
}


.interior {
  position: relative;

  width: 100%;

  height: 100%;

  transition: transform 0.45s;

  transform-style: preserve-3d;
}


.carta.volteada .interior,
.carta.encontrada .interior {

  transform: rotateY(180deg);

}


.frente,
.reverso {

  position: absolute;

  width: 100%;

  height: 100%;

  border-radius: 14px;

  backface-visibility: hidden;

  display: flex;

  flex-direction: column;

  align-items: center;

  justify-content: center;

  text-align: center;

  padding: 12px;

  box-sizing: border-box;

  box-shadow:
    0 4px 6px -1px
    rgba(0, 0, 0, 0.05);
}


.frente {

  background: #111827;

  color: white;

  font-size: 2rem;

  border: 1px solid #1f2937;

}


.reverso {

  background: #ffffff;

  color: #111827;

  transform: rotateY(180deg);

  border: 2px solid #3b82f6;

}


.reverso.es-concepto {

  border-color: #8b5cf6;

}


.tipo-badge {

  font-size: 0.65rem;

  font-weight: 800;

  text-transform: uppercase;

  background: #f3f4f6;

  color: #4b5563;

  padding: 2px 6px;

  border-radius: 4px;

  margin-bottom: 6px;
}


.texto-carta {

  font-size: 0.85rem;

  font-weight: 600;

  margin: 0;

  line-height: 1.25;
}


.carta.encontrada .reverso {

  border-color: #10b981;

  background: #ecfdf5;

}


/* ========================================
   BOTONES
======================================== */

.btn-primary {

  background: #111827;

  color: #fff;

  border: none;

  padding: 10px 18px;

  border-radius: 10px;

  font-weight: 600;

  cursor: pointer;
}


.btn-secondary {

  background: #f3f4f6;

  color: #111827;

  border: 1px solid #e5e7eb;

  padding: 8px 14px;

  border-radius: 10px;

  font-weight: 600;

  cursor: pointer;
}


.footer-actions {

  text-align: center;

  margin-top: 32px;
}


/* ========================================
   PANEL MAESTRO
======================================== */

.case-card {

  background: #ffffff;

  border: 1px solid #e5e7eb;

  border-radius: 16px;

  padding: 24px;

  box-shadow:
    0 4px 6px -1px
    rgba(0, 0, 0, 0.05);
}


.panel-header {

  display: flex;

  justify-content: space-between;

  align-items: center;

  margin-bottom: 20px;

  gap: 16px;
}


.data-table {

  width: 100%;

  border-collapse: collapse;

  margin-top: 12px;

  font-size: 0.85rem;
}


.data-table th,
.data-table td {

  padding: 10px;

  border-bottom:
    1px solid #e5e7eb;

  text-align: left;
}


.text-right {

  text-align: right !important;

}


.conceptos-list-section {

  margin-top: 28px;

}


.conceptos-grid {

  display: grid;

  grid-template-columns:
    repeat(
      auto-fit,
      minmax(220px, 1fr)
    );

  gap: 12px;

  margin-top: 12px;
}


.concepto-card {

  background: #f9fafb;

  border: 1px solid #e5e7eb;

  padding: 12px;

  border-radius: 10px;

  display: flex;

  justify-content: space-between;

  align-items: flex-start;

  gap: 10px;
}


.def-text {

  font-size: 0.8rem;

  color: #4b5563;

  margin-top: 4px;
}


.badge {

  background: #e5e7eb;

  color: #111827;

  font-size: 0.75rem;

  font-weight: 700;

  padding: 2px 8px;

  border-radius: 6px;
}


.btn-danger {

  background: none;

  border: none;

  cursor: pointer;
}


/* ========================================
   MODAL
======================================== */

.modal-overlay {

  position: fixed;

  inset: 0;

  background:
    rgba(0, 0, 0, 0.4);

  backdrop-filter: blur(2px);

  display: flex;

  align-items: center;

  justify-content: center;

  padding: 16px;

  z-index: 50;
}


.modal-card.large {

  background: #fff;

  border-radius: 16px;

  padding: 24px;

  width: 100%;

  max-width: 500px;
}


.modal-header {

  display: flex;

  justify-content: space-between;

  align-items: center;

  margin-bottom: 16px;
}


.btn-close {

  background: none;

  border: none;

  font-size: 1.2rem;

  cursor: pointer;
}


.form-grid {

  display: flex;

  flex-direction: column;

  gap: 12px;
}


.form-group {

  display: flex;

  flex-direction: column;

  gap: 4px;
}


.form-group label {

  font-size: 0.8rem;

  font-weight: 700;
}


.form-group input,
.form-group textarea {

  padding: 8px 12px;

  border:
    1px solid #d1d5db;

  border-radius: 8px;

  font-size: 0.9rem;
}


.form-actions {

  display: flex;

  justify-content: flex-end;

  gap: 8px;

  margin-top: 12px;
}


/* ========================================
   RESPONSIVE
======================================== */

@media (max-width: 700px) {

  .tablero {

    grid-template-columns:
      repeat(2, 1fr);

  }


  .panel-header {

    flex-direction: column;

    align-items: stretch;

  }

}


.fade-enter-active,
.fade-leave-active {

  transition:
    opacity 0.2s ease;

}


.fade-enter-from,
.fade-leave-to {

  opacity: 0;

}

</style>


<style scoped>
.completion-overlay{position:fixed;inset:0;z-index:1100;display:grid;place-items:center;padding:18px;background:rgba(15,23,42,.42);backdrop-filter:blur(8px)}
.completion-card{width:min(560px,100%);padding:34px;border:1px solid rgba(255,255,255,.8);border-radius:28px;background:#fff;box-shadow:0 30px 90px rgba(15,23,42,.4);text-align:center}
.completion-icon{display:grid;width:72px;height:72px;margin:0 auto 14px;place-items:center;border-radius:50%;background:#fef3c7;font-size:40px}
.completion-card h2{margin:0;color:#172033;font-size:clamp(30px,7vw,42px)}.completion-copy{margin:10px 0 24px;color:#64748b}
.completion-stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.completion-stats div{display:grid;gap:4px;padding:14px 10px;border-radius:16px;background:#f1f5f9}
.completion-stats strong{color:#312e81;font-size:22px}.completion-stats span{color:#64748b;font-size:13px}
.completion-actions{display:grid;gap:10px;margin-top:22px}.completion-actions button{padding:13px;border:0;border-radius:12px;font-weight:700;cursor:pointer}
.completion-primary{background:#4f46e5;color:#fff}.completion-secondary{background:#e2e8f0;color:#334155}
@media(max-width:500px){.completion-card{padding:24px 18px}}
</style>
<style scoped>
.completion-card{background:#16a34a;color:#000;border-color:rgba(255,255,255,.55)}
.completion-card h2,.completion-card .completion-copy{color:#fff}
.completion-card strong,.completion-card span,.completion-primary,.completion-secondary{color:#000}
.final-stats p{background:rgba(255,255,255,.17)}
</style>

<style scoped>
/* Propuesta visual aplicada: panel suave e índigo, con aciertos verdes. */
.memory-container {
  width: min(1080px, calc(100% - 32px));
  max-width: 1080px;
  margin: 24px auto;
  padding: clamp(20px, 4vw, 42px);
  overflow: hidden;
  border: 1px solid rgba(199, 210, 254, 0.8);
  border-radius: 30px;
  background:
    radial-gradient(ellipse at 8% 0%, rgba(199, 210, 254, 0.46), transparent 34%),
    linear-gradient(145deg, #ffffff 0%, #f8faff 55%, #f2f4ff 100%);
  box-shadow: 0 24px 70px rgba(49, 46, 129, 0.12);
}

.memory-header {
  border-color: rgba(199, 210, 254, 0.72);
}

.brand .icon {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border-radius: 13px;
  background: linear-gradient(145deg, #6366f1, #4338ca);
  box-shadow: 0 6px 16px rgba(79, 70, 229, 0.24);
}

.brand .icon::before {
  content: '✦';
  color: #fff;
  font-size: 20px;
}

.brand .title,
.hero h1 {
  color: #312e81;
}

.hero {
  padding: 10px 0 6px;
}

.hero h1 {
  letter-spacing: -0.04em;
  font-size: clamp(1.8rem, 4vw, 2.65rem);
}

.hero p {
  color: #626b88;
  font-size: 1rem;
}

.metrics-grid {
  gap: 14px;
}

.metric-card {
  border: 1px solid rgba(199, 210, 254, 0.72);
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.82);
  box-shadow: 0 8px 22px rgba(49, 46, 129, 0.06);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.metric-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(49, 46, 129, 0.1);
}

.metric-label {
  color: #656b8c;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.metric-value {
  color: #4338ca;
}

.status-banner {
  border-radius: 16px;
  box-shadow: 0 7px 18px rgba(49, 46, 129, 0.06);
}

.tablero {
  max-width: 880px;
  margin: 0 auto 28px;
  gap: clamp(10px, 2vw, 18px);
}

.carta {
  min-width: 0;
  height: clamp(132px, 16vw, 168px);
  border-radius: 20px;
  transition: transform 180ms ease, filter 180ms ease;
}

.carta:not(.inactiva):hover {
  transform: none;
}

.tablero {
  position: relative;
  isolation: isolate;
  row-gap: 32px;
}

.carta {
  position: relative;
  z-index: 0;
  transform: none !important;
}

.carta.volteada,
.carta.encontrada {
  z-index: 2;
}

.interior {
  transform: rotateY(0deg);
  transform-origin: center center;
  transform-style: preserve-3d;
  transition: transform 450ms ease;
}

.carta.volteada .interior,
.carta.encontrada .interior {
  transform: rotateY(180deg);
}

.frente,
.reverso {
  inset: 0;
  backface-visibility: hidden;
}

.frente {
  transform: rotateY(0deg);
}

.reverso {
  transform: rotateY(180deg);
}

.frente,
.reverso {
  border-radius: 20px;
  box-shadow: 0 12px 25px rgba(49, 46, 129, 0.12);
}

.frente {
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.3);
  background:
    radial-gradient(circle at 20% 20%, rgba(255, 255, 255, 0.22), transparent 28%),
    linear-gradient(145deg, #6366f1, #4338ca 72%, #3730a3);
}

.frente::before,
.frente::after {
  position: absolute;
  display: grid;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 14px;
  color: rgba(255, 255, 255, 0.88);
  content: '✦';
}

.frente::before {
  width: 54px;
  height: 54px;
  font-size: 28px;
}

.frente::after {
  right: 12px;
  bottom: 12px;
  width: 24px;
  height: 24px;
  border-radius: 9px;
  font-size: 13px;
  opacity: 0.65;
}

.reverso {
  border: 2px solid #a5b4fc;
  background: rgba(255, 255, 255, 0.96);
  color: #27235f;
  box-shadow: 0 12px 25px rgba(49, 46, 129, 0.1);
}

.reverso.es-concepto {
  border-color: #818cf8;
  background: linear-gradient(155deg, #fff, #f3f2ff);
}

.tipo-badge {
  border: 1px solid #c7d2fe;
  border-radius: 999px;
  background: #eef2ff;
  color: #4338ca;
  padding: 4px 9px;
  letter-spacing: 0.06em;
}

.texto-carta {
  overflow-wrap: anywhere;
  font-size: clamp(0.82rem, 1.5vw, 1rem);
  line-height: 1.35;
}

.carta.encontrada .reverso {
  border-color: #4ade80;
  background: linear-gradient(150deg, #f0fdf4, #dcfce7);
  color: #166534;
  box-shadow: 0 10px 24px rgba(34, 197, 94, 0.17);
}

.btn-secondary {
  border: 1px solid #c7d2fe;
  border-radius: 12px;
  background: #eef2ff;
  color: #3730a3;
  padding: 10px 18px;
  transition: background 160ms ease, transform 160ms ease;
}

.btn-secondary:hover {
  transform: translateY(-1px);
  background: #e0e7ff;
}

.completion-card {
  border-radius: 30px;
  box-shadow: 0 30px 90px rgba(15, 23, 42, 0.35), 0 0 0 100vmax rgba(15, 23, 42, 0.42);
}

@media (max-width: 700px) {
  .memory-container {
    width: min(100% - 20px, 600px);
    padding: 18px 14px;
    border-radius: 24px;
  }

  .tablero {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    column-gap: 11px;
    row-gap: 26px;
  }

  .carta {
    height: clamp(128px, 31vw, 158px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .metric-card,
  .carta,
  .btn-secondary {
    transition: none;
  }
}
</style>
