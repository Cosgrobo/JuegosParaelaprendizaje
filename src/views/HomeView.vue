<script setup>
import {
  computed,
  ref,
  onMounted
} from 'vue'

import GameCard from '../components/GameCard.vue'
import AppIcon from '../components/AppIcon.vue'


const juegos = ref([])
const cargando = ref(true)
const mensaje = ref('')


const iconosPorTipo = {
  'Sopa de letras': 'search',
  Crucigrama: 'grid',
  Ruleta: 'wheel',
  Memorama: 'cards',
  Quiz: 'question',
  Preguntas: 'question',
  Detective: 'detective'
}


const obtenerIcono = (tipo) => {
  return iconosPorTipo[tipo] || 'controller'
}


const definicionCategorias = [
  {
    id: 'palabras',

    titulo: 'Palabras y letras',

    descripcion:
      'Sopas de letras, crucigramas y actividades de vocabulario.',

    tipos: [
      'Sopa de letras',
      'Crucigrama'
    ]
  },

  {
    id: 'observacion',

    titulo: 'Memoria y observación',

    descripcion:
      'Entrena memoria, atención y capacidad de deducción.',

    tipos: [
      'Memorama',
      'Detective'
    ]
  },

  {
    id: 'retos',

    titulo: 'Preguntas y azar',

    descripcion:
      'Responde preguntas y pon a prueba tus conocimientos.',

    tipos: [
      'Quiz',
      'Preguntas',
      'Ruleta'
    ]
  }
]


const carruseles = ref({})


const categorias = computed(() => {

  const agrupadas =
    definicionCategorias
      .map((categoria) => ({
        ...categoria,

        juegos:
          juegos.value.filter(
            (juego) =>
              categoria.tipos.includes(
                juego.tipo
              )
          )
      }))
      .filter(
        (categoria) =>
          categoria.juegos.length
      )


  const tiposConCategoria =
    definicionCategorias.flatMap(
      (categoria) =>
        categoria.tipos
    )


  const otros =
    juegos.value.filter(
      (juego) =>
        !tiposConCategoria.includes(
          juego.tipo
        )
    )


  if (otros.length) {
    agrupadas.push({
      id: 'otros',
      titulo: 'Otros juegos',
      descripcion: 'Más actividades disponibles.',
      juegos: otros
    })
  }


  return agrupadas
})


const totalJuegos = computed(
  () => juegos.value.length
)


const desplazarCarrusel = (
  id,
  direccion
) => {

  carruseles.value[id]
    ?.scrollBy({
      left: direccion * 320,
      behavior: 'smooth'
    })
}


const rutaJuego = (juego) => {

  if (
    juego.tipo ===
    'Sopa de letras'
  ) {
    return `/juegos/sopa/${juego.id_juego}`
  }


  if (
    juego.tipo ===
    'Crucigrama'
  ) {
    return `/juegos/crucigrama/${juego.id_juego}`
  }


  if (
    juego.tipo ===
    'Ruleta'
  ) {
    return `/juegos/ruleta/${juego.id_juego}`
  }


  if (
    juego.tipo ===
    'Memorama'
  ) {
    return `/juegos/memorama/${juego.id_juego}`
  }


  if (
    [
      'Quiz',
      'Preguntas'
    ].includes(
      juego.tipo
    )
  ) {
    return `/juegos/preguntas/${juego.id_juego}`
  }


  if (
    juego.tipo ===
    'Detective'
  ) {
    return `/juegos/detective/${juego.id_juego}`
  }


  return '#'
}


const obtenerJuegos = async () => {

  try {

    const respuesta =
      await fetch(
        '/api/juegos'
      )


    if (!respuesta.ok) {

      throw new Error(
        'No se pudieron obtener los juegos'
      )

    }


    juegos.value =
      await respuesta.json()


  } catch (error) {

    console.error(error)

    mensaje.value =
      'No se pudieron cargar los juegos'


  } finally {

    cargando.value =
      false
  }
}


onMounted(() => {
  obtenerJuegos()
})
</script>


<template>

  <div class="home">

    <!-- HEADER -->

    <header class="topbar">

      <div class="brand">

        <div class="brand-symbol">

          <AppIcon
            name="controller"
            :size="25"
          />

        </div>


        <div>

          <strong>
            Juegos Educativos
          </strong>

          <span>
            Aprende mientras juegas
          </span>

        </div>

      </div>


      <div class="top-actions">

        <button class="create-button top-create" @click="$router.push('/multijugador?modo=unirse')">
          <span>♟</span> Multijugador
        </button>

        <button
          class="create-button top-create"
          @click="
            $router.push(
              '/juegos/crear'
            )
          "
        >

          <span>＋</span>

          Crear juego

        </button>


        <button
          class="profile-button"
          aria-label="Mi perfil"
          title="Mi perfil"
          @click="
            $router.push(
              '/perfil'
            )
          "
        >

          <AppIcon
            name="user"
            :size="20"
          />

        </button>

      </div>

    </header>


    <main>

      <!-- PRESENTACIÓN -->

      <section class="hero">

        <div class="hero-content">

          <span class="eyebrow">
            PLATAFORMA INTERACTIVA
          </span>


          <h1>
            ¿Qué quieres
            practicar hoy?
          </h1>


          <p>
            Elige una actividad,
            juega y aprende
            a tu propio ritmo.
          </p>


          <div class="hero-footer">

            <div class="hero-stat">

              <strong>
                {{ totalJuegos }}
              </strong>

              <span>
                juegos disponibles
              </span>

            </div>


            <div class="hero-stat">

              <strong>
                {{ categorias.length }}
              </strong>

              <span>
                categorías
              </span>

            </div>


            <button
              class="create-button hero-create"
              @click="
                $router.push(
                  '/juegos/crear'
                )
              "
            >

              ＋ Crear juego

            </button>

          </div>

        </div>

      </section>


      <div
        v-if="cargando"
        class="status-card"
      >
        Cargando juegos...
      </div>


      <div
        v-else-if="mensaje"
        class="status-card error"
      >
        {{ mensaje }}
      </div>


      <!-- CATEGORÍAS -->

      <div
        v-else
        class="categories"
      >

        <section
          v-for="
            categoria
            in categorias
          "
          :key="
            categoria.id
          "
          class="category"
        >

          <header
            class="category-header"
          >

            <div>

              <div
                class="category-title"
              >

                <span
                  class="category-line"
                ></span>


                <h2>
                  {{ categoria.titulo }}
                </h2>


                <span
                  class="count"
                >
                  {{
                    categoria
                      .juegos
                      .length
                  }}
                </span>

              </div>


              <p>
                {{
                  categoria.descripcion
                }}
              </p>

            </div>


            <div
              class="carousel-buttons"
            >

              <button
                type="button"
                aria-label="Anterior"
                @click="
                  desplazarCarrusel(
                    categoria.id,
                    -1
                  )
                "
              >
                ‹
              </button>


              <button
                type="button"
                aria-label="Siguiente"
                @click="
                  desplazarCarrusel(
                    categoria.id,
                    1
                  )
                "
              >
                ›
              </button>

            </div>

          </header>


          <div class="carousel-window">

            <div
              :ref="
                (element) => {

                  if (element) {

                    carruseles[
                      categoria.id
                    ] = element

                  }

                }
              "
              class="carousel"
            >

              <GameCard
                v-for="
                  juego
                  in categoria.juegos
                "

                :key="
                  juego.id_juego
                "

                :id="
                  juego.id_juego
                "

                :title="
                  juego.nombre
                "

                :description="
                  juego.descripcion
                "

                :icon="
                  obtenerIcono(
                    juego.tipo
                  )
                "

                :unit="
                  juego.unidad
                "

                :kind="
                  juego.tipo
                "

                :route="
                  rutaJuego(juego)
                "
              />

            </div>

          </div>

        </section>

      </div>

    </main>

  </div>

</template>


<style scoped>
.home {
  min-height: 100vh;
  padding: 22px clamp(14px, 3vw, 34px) 64px;
  color: #20284f;
  background:
    radial-gradient(ellipse at 8% 5%, rgba(199, 210, 254, 0.46), transparent 30%),
    radial-gradient(ellipse at 95% 26%, rgba(254, 215, 170, 0.28), transparent 25%),
    linear-gradient(145deg, #f7f9ff 0%, #f9fbff 48%, #fffdf8 100%);
}

.topbar {
  position: sticky;
  top: 12px;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  width: min(1180px, 100%);
  min-height: 76px;
  margin: 0 auto 28px;
  padding: 12px 16px;
  border: 1px solid rgba(205, 213, 245, 0.9);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.94);
  box-shadow: 0 10px 30px rgba(57, 67, 129, 0.09);
  backdrop-filter: blur(16px);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.brand-symbol {
  display: grid;
  width: 46px;
  height: 46px;
  flex: 0 0 auto;
  place-items: center;
  border: 1px solid #c7d2fe;
  border-radius: 15px;
  background: linear-gradient(145deg, #eef2ff, #e0e7ff);
  color: #4338ca;
}

.brand strong,
.brand span {
  display: block;
}

.brand strong {
  color: #252b5b;
  font-size: 16px;
  font-weight: 800;
}

.brand span {
  margin-top: 3px;
  color: #68708d;
  font-size: 13px;
}

.top-actions {
  display: flex;
  align-items: center;
  gap: 9px;
}

.create-button,
.profile-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 42px;
  padding: 10px 15px;
  border: 1px solid #c7d2fe;
  border-radius: 13px;
  background: #eef2ff;
  color: #3730a3;
  font: inherit;
  font-size: 14px;
  font-weight: 750;
  cursor: pointer;
  transition: transform 160ms ease, background 160ms ease, box-shadow 160ms ease;
}

.create-button:hover,
.profile-button:hover {
  transform: translateY(-1px);
  background: #e0e7ff;
  box-shadow: 0 6px 15px rgba(79, 70, 229, 0.12);
}

.top-create:first-child {
  border-color: #bae6fd;
  background: #ecfeff;
  color: #155e75;
}

.top-create:first-child:hover {
  background: #cffafe;
}

.profile-button {
  width: 44px;
  padding: 0;
  border-radius: 14px;
  background: #fff;
  color: #4338ca;
}

.hero {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  width: min(1180px, 100%);
  min-height: 330px;
  margin: 0 auto 28px;
  padding: clamp(28px, 5vw, 58px);
  border: 1px solid #d8defb;
  border-radius: 30px;
  background:
    radial-gradient(circle at 88% 18%, rgba(255, 255, 255, 0.95), transparent 23%),
    linear-gradient(115deg, #e7edff 0%, #f0efff 48%, #fff5e8 100%);
  box-shadow: 0 18px 42px rgba(57, 67, 129, 0.1);
}

.hero::before,
.hero::after {
  position: absolute;
  z-index: -1;
  border: 1px solid rgba(129, 140, 248, 0.22);
  border-radius: 50%;
  content: '';
  pointer-events: none;
}

.hero::before {
  top: -115px;
  right: 4%;
  width: 300px;
  height: 300px;
  background: rgba(255, 255, 255, 0.22);
}

.hero::after {
  right: 13%;
  bottom: -185px;
  width: 340px;
  height: 340px;
  background: rgba(255, 255, 255, 0.18);
}

.hero-content {
  max-width: 750px;
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  margin-bottom: 16px;
  padding: 7px 12px;
  border: 1px solid #c7d2fe;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.72);
  color: #4338ca;
  font-size: 11px;
  font-weight: 850;
  letter-spacing: 0.12em;
}

.hero h1 {
  max-width: 680px;
  margin: 0;
  color: #202653;
  font-size: clamp(2.35rem, 5.4vw, 4.2rem);
  font-weight: 850;
  letter-spacing: -0.055em;
  line-height: 1.02;
}

.hero p {
  max-width: 510px;
  margin: 17px 0 25px;
  color: #525d7d;
  font-size: clamp(1rem, 1.5vw, 1.15rem);
  line-height: 1.6;
}

.hero-footer {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.hero-stat {
  display: grid;
  min-width: 145px;
  gap: 2px;
  padding: 10px 14px;
  border: 1px solid rgba(199, 210, 254, 0.84);
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.78);
}

.hero-stat strong {
  color: #3730a3;
  font-size: 21px;
  line-height: 1;
}

.hero-stat span {
  color: #596381;
  font-size: 12px;
  font-weight: 650;
}

.hero-create {
  min-height: 48px;
  margin-left: 4px;
  padding-inline: 19px;
  border-color: #4f46e5;
  background: #4f46e5;
  color: #fff;
  box-shadow: 0 8px 18px rgba(79, 70, 229, 0.2);
}

.hero-create:hover {
  border-color: #4338ca;
  background: #4338ca;
}

.categories {
  display: grid;
  gap: 22px;
  width: min(1180px, 100%);
  margin: 0 auto;
}

.category {
  position: relative;
  overflow: hidden;
  padding: clamp(18px, 3vw, 28px);
  border: 1px solid #e1e6f7;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 12px 30px rgba(57, 67, 129, 0.07);
}

.category::before {
  position: absolute;
  inset: 0 auto 0 0;
  width: 5px;
  border-radius: 24px 0 0 24px;
  background: linear-gradient(180deg, #818cf8, #38bdf8);
  content: '';
}

.category-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
}

.category-header > div:first-child {
  min-width: 0;
}

.category-title {
  display: flex;
  align-items: center;
  gap: 10px;
}

.category-title h2 {
  margin: 0;
  color: #252b5b;
  font-size: clamp(1.15rem, 2vw, 1.45rem);
  font-weight: 800;
  letter-spacing: -0.025em;
}

.category-line {
  display: none;
}

.count {
  display: inline-grid;
  min-width: 27px;
  height: 27px;
  padding: 0 7px;
  place-items: center;
  border: 1px solid #c7d2fe;
  border-radius: 999px;
  background: #eef2ff;
  color: #4338ca;
  font-size: 12px;
  font-weight: 800;
}

.category-header p {
  margin: 6px 0 0;
  color: #65708e;
  font-size: 14px;
  line-height: 1.45;
}

.carousel-buttons {
  display: flex;
  flex: 0 0 auto;
  gap: 8px;
}

.carousel-buttons button {
  display: grid;
  width: 40px;
  height: 40px;
  place-items: center;
  border: 1px solid #d6ddf4;
  border-radius: 13px;
  background: #f8faff;
  color: #3730a3;
  font-size: 26px;
  line-height: 1;
  cursor: pointer;
  transition: background 150ms ease, transform 150ms ease, box-shadow 150ms ease;
}

.carousel-buttons button:hover {
  transform: translateY(-1px);
  background: #eef2ff;
  box-shadow: 0 5px 12px rgba(79, 70, 229, 0.12);
}

.carousel-window {
  position: relative;
  overflow: hidden;
  border-radius: 18px;
}

.carousel-window::after {
  position: absolute;
  z-index: 1;
  inset: 0 0 0 auto;
  width: 28px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.55));
  content: '';
  pointer-events: none;
}

.carousel {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(360px, 470px);
  gap: 16px;
  overflow-x: auto;
  padding: 4px 8px 18px 2px;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  scrollbar-color: #a5b4fc #eef2ff;
  scrollbar-width: thin;
}

.carousel > * {
  min-width: 0;
  scroll-snap-align: start;
}

.carousel::-webkit-scrollbar {
  height: 8px;
}

.carousel::-webkit-scrollbar-track {
  border-radius: 999px;
  background: #eef2ff;
}

.carousel::-webkit-scrollbar-thumb {
  border: 2px solid #eef2ff;
  border-radius: 999px;
  background: #a5b4fc;
}

.carousel :deep(.game-card) {
  min-height: 260px;
  border-color: #e1e7f7;
  background: linear-gradient(160deg, #fff, #f8faff);
  box-shadow: 0 12px 28px rgba(49, 46, 129, 0.08);
  backdrop-filter: none;
}

.carousel :deep(.game-card:hover) {
  box-shadow: 0 18px 34px rgba(49, 46, 129, 0.14);
}

.carousel :deep(.game-content h3) {
  color: #252b5b;
}

.carousel :deep(.game-content p) {
  color: #58627f;
}

.carousel :deep(.game-type),
.carousel :deep(.game-unit) {
  line-height: 1.25;
}

.status-card {
  width: min(1180px, 100%);
  margin: 0 auto 22px;
  padding: 20px;
  border: 1px solid #c7d2fe;
  border-radius: 17px;
  background: #eef2ff;
  color: #3730a3;
  font-weight: 750;
  text-align: center;
}

.status-card.error {
  border-color: #f5c2c7;
  background: #fff1f2;
  color: #9f1239;
}

.top-create,
.hero-create,
.profile-button,
.carousel-buttons button {
  -webkit-tap-highlight-color: transparent;
}

@media (max-width: 760px) {
  .home {
    padding: 12px 10px 38px;
  }

  .topbar {
    top: 8px;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 17px;
    padding: 10px 12px;
    border-radius: 18px;
  }

  .brand {
    flex: 1 1 auto;
  }

  .brand span {
    display: none;
  }

  .top-actions {
    width: 100%;
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) 44px;
  }

  .top-create {
    display: inline-flex;
    min-width: 0;
    padding-inline: 8px;
    font-size: 12px;
  }

  .hero {
    min-height: auto;
    margin-bottom: 18px;
    padding: 26px 21px;
    border-radius: 24px;
  }

  .hero h1 {
    font-size: clamp(2.05rem, 9vw, 3.1rem);
  }

  .hero p {
    margin: 13px 0 20px;
  }

  .hero-footer {
    gap: 9px;
  }

  .hero-stat {
    min-width: 0;
    flex: 1 1 115px;
  }

  .hero-create {
    display: inline-flex;
    flex: 1 1 100%;
    justify-content: center;
    margin: 2px 0 0;
  }

  .categories {
    gap: 15px;
  }

  .category {
    padding: 18px 13px 17px 17px;
    border-radius: 20px;
  }

  .category-header {
    align-items: flex-start;
    gap: 10px;
  }

  .category-header p {
    max-width: 38ch;
    font-size: 13px;
  }

  .carousel-buttons {
    align-self: flex-end;
  }

  .carousel-buttons button {
    width: 36px;
    height: 36px;
  }

  .carousel {
    grid-auto-columns: min(420px, 88vw);
    gap: 12px;
  }

  .carousel :deep(.game-card) {
    min-height: 245px;
    padding: 20px 16px 16px;
  }
}

@media (max-width: 400px) {
  .brand strong {
    font-size: 14px;
  }

  .top-create {
    gap: 4px;
    padding-inline: 5px;
    font-size: 11px;
  }

  .category-title {
    gap: 7px;
  }

  .category-title h2 {
    font-size: 1rem;
  }

  .count {
    min-width: 24px;
    height: 24px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
