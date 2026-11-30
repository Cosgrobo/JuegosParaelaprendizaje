<script setup>
import { computed } from 'vue'
import AppIcon from './AppIcon.vue'

const props = defineProps({
  id: Number,
  title: String,
  description: String,
  icon: String,
  route: String,
  unit: String,

  kind: {
    type: String,
    default: ''
  }
})

const claseTema = computed(() => {
  const tipo =
    String(props.kind || '')
      .toLowerCase()

  if (
    tipo.includes('crucigrama')
  ) {
    return 'theme-violet'
  }

  if (
    tipo.includes('sopa')
  ) {
    return 'theme-blue'
  }

  if (
    tipo.includes('memorama')
  ) {
    return 'theme-green'
  }

  if (
    tipo.includes('detective')
  ) {
    return 'theme-gold'
  }

  if (
    tipo.includes('ruleta')
  ) {
    return 'theme-cyan'
  }

  if (
    tipo.includes('quiz') ||
    tipo.includes('preguntas')
  ) {
    return 'theme-pink'
  }

  return 'theme-blue'
})


const desactivarJuego = async () => {

  const confirmar =
    confirm(
      `¿Seguro que quieres eliminar el juego "${props.title}"?`
    )

  if (!confirmar) {
    return
  }

  try {

    const respuesta =
      await fetch(
        `http://localhost:3000/api/juegos/${props.id}/desactivar`,
        {
          method: 'PATCH'
        }
      )


    const datos =
      await respuesta.json()


    if (!respuesta.ok) {

      alert(datos.mensaje)

      return

    }


    alert(datos.mensaje)


    window.location.reload()


  } catch (error) {

    console.error(
      'Error al desactivar el juego:',
      error
    )


    alert(
      'No se pudo desactivar el juego'
    )

  }

}
</script>


<template>

  <article
    class="game-card"
    :class="claseTema"
  >

    <div class="card-glow"></div>


    <div class="card-tools">

      <button
        type="button"
        class="icon-action edit-action"
        :aria-label="`Editar ${title}`"
        title="Editar juego"
        @click="$router.push(`/juegos/editar/${id}`)"
      >

        <svg
          viewBox="0 0 24 24"
          aria-hidden="true"
        >

          <path
            d="m14 5 5 5M4 20l4.5-1 11-11a2.12 2.12 0 0 0-3-3l-11 11L4 20Z"
          />

        </svg>

      </button>


      <button
        type="button"
        class="icon-action delete-action"
        :aria-label="`Desactivar ${title}`"
        title="Desactivar juego"
        @click="desactivarJuego"
      >

        <svg
          viewBox="0 0 24 24"
          aria-hidden="true"
        >

          <path
            d="M4 7h16M10 11v6m4-6v6M5 7l1 14h12l1-14M9 7V4h6v3"
          />

        </svg>

      </button>

    </div>


    <div class="game-icon">

      <AppIcon
        :name="icon"
        :size="34"
      />

    </div>


    <div class="game-content">

      <div class="meta-line">

        <span
          v-if="unit"
          class="game-unit"
        >
          {{ unit }}
        </span>


        <span
          v-if="kind"
          class="game-type"
        >
          {{ kind }}
        </span>

      </div>


      <h3>
        {{ title }}
      </h3>


      <p>
        {{ description }}
      </p>

    </div>


    <div class="game-actions">

      <button
        class="play-button"
        @click="$router.push(route)"
      >

        <span class="play-arrow">
          ▶
        </span>

        <span>
          Jugar
        </span>

      </button>

      <button
        class="multiplayer-button"
        type="button"
        @click="$router.push({ path: '/multijugador', query: { juego: String(id), modo: 'crear' } })"
      >
        Jugar en multijugador
      </button>

    </div>

  </article>

</template>


<style scoped>
.game-card {
  --accent-a: #2563eb;
  --accent-b: #4f46e5;
  --accent-soft: #eff6ff;
  position: relative;
  display: grid;
  grid-template-columns: 96px minmax(0, 1fr);
  grid-template-rows: minmax(0, 1fr) auto;
  gap: 14px 18px;
  min-height: 250px;
  padding: 24px;
  overflow: hidden;
  border: 1px solid #e0e6f5;
  border-radius: 24px;
  background: #fff;
  box-shadow: 0 12px 28px rgba(37, 48, 91, 0.08);
  transition: transform 180ms ease, box-shadow 180ms ease, border-color 180ms ease;
}

.game-card::before {
  position: absolute;
  inset: 0 0 auto;
  height: 5px;
  background: linear-gradient(90deg, var(--accent-a), var(--accent-b));
  content: '';
}

.game-card:hover {
  transform: translateY(-4px);
  border-color: color-mix(in srgb, var(--accent-b) 35%, white);
  box-shadow: 0 18px 35px rgba(37, 48, 91, 0.13);
}

.card-glow {
  position: absolute;
  right: -48px;
  bottom: -72px;
  width: 185px;
  height: 185px;
  border-radius: 50%;
  background: radial-gradient(circle, var(--accent-soft), transparent 70%);
  pointer-events: none;
}

.card-tools {
  position: absolute;
  z-index: 2;
  top: 15px;
  right: 15px;
  display: flex;
  gap: 7px;
}

.icon-action {
  display: grid;
  width: 34px;
  height: 34px;
  padding: 7px;
  place-items: center;
  border: 1px solid #e1e6f3;
  border-radius: 11px;
  background: #fff;
  cursor: pointer;
  transition: background 150ms ease, transform 150ms ease, border-color 150ms ease;
}

.icon-action:hover {
  transform: translateY(-1px);
}

.icon-action svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.edit-action {
  color: var(--accent-b);
}

.edit-action:hover {
  border-color: #c7d2fe;
  background: #eef2ff;
}

.delete-action {
  color: #be123c;
}

.delete-action:hover {
  border-color: #fecdd3;
  background: #fff1f2;
}

.game-icon {
  grid-column: 1;
  grid-row: 1;
  display: grid;
  width: 82px;
  height: 82px;
  margin: 18px auto 0;
  place-items: center;
  align-self: center;
  border: 1px solid color-mix(in srgb, var(--accent-b) 24%, white);
  border-radius: 23px;
  background: var(--accent-soft);
  color: var(--accent-b);
}

.game-content {
  z-index: 1;
  grid-column: 2;
  grid-row: 1;
  align-self: center;
  min-width: 0;
  padding-right: 35px;
}

.meta-line {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  justify-content: flex-start;
  margin-bottom: 10px;
}

.game-unit,
.game-type {
  display: inline-flex;
  width: fit-content;
  align-items: center;
  justify-content: center;
  padding: 5px 9px;
  border: 1px solid color-mix(in srgb, var(--accent-b) 20%, white);
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent-b);
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.04em;
  line-height: 1.2;
  text-transform: uppercase;
}

.game-content h3 {
  margin: 0 0 7px;
  color: #20284f;
  font-size: clamp(1.15rem, 1rem + 0.45vw, 1.45rem);
  font-weight: 850;
  letter-spacing: -0.025em;
  line-height: 1.18;
  text-align: left;
}

.game-content p {
  display: -webkit-box;
  min-height: 0;
  margin: 0;
  overflow: hidden;
  color: #58627f;
  font-size: 13px;
  line-height: 1.5;
  text-align: left;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

.game-actions {
  z-index: 1;
  grid-column: 1 / -1;
  grid-row: 2;
  display: grid;
  grid-template-columns: 0.8fr 1.2fr;
  gap: 9px;
  margin: 0;
}

.play-button,
.multiplayer-button {
  display: inline-flex;
  min-width: 0;
  min-height: 44px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 12px;
  border: 1px solid var(--accent-a);
  border-radius: 13px;
  font-size: 13px;
  font-weight: 800;
  line-height: 1.2;
  cursor: pointer;
  transition: transform 150ms ease, background 150ms ease, box-shadow 150ms ease;
}

.play-button {
  background: var(--accent-a);
  color: #fff;
  box-shadow: 0 6px 14px color-mix(in srgb, var(--accent-a) 22%, transparent);
}

.play-button:hover,
.multiplayer-button:hover {
  transform: translateY(-1px);
}

.play-button:hover {
  background: var(--accent-b);
  border-color: var(--accent-b);
  box-shadow: 0 9px 18px color-mix(in srgb, var(--accent-a) 26%, transparent);
}

.multiplayer-button {
  border-color: color-mix(in srgb, var(--accent-b) 30%, white);
  background: #fff;
  color: var(--accent-b);
}

.multiplayer-button:hover {
  background: var(--accent-soft);
}

.play-arrow {
  font-size: 11px;
}

.theme-blue {
  --accent-a: #1d4ed8;
  --accent-b: #2563eb;
  --accent-soft: #eff6ff;
}

.theme-violet {
  --accent-a: #6d28d9;
  --accent-b: #7c3aed;
  --accent-soft: #f5f3ff;
}

.theme-green {
  --accent-a: #047857;
  --accent-b: #059669;
  --accent-soft: #ecfdf5;
}

.theme-gold {
  --accent-a: #a16207;
  --accent-b: #ca8a04;
  --accent-soft: #fefce8;
}

.theme-cyan {
  --accent-a: #0e7490;
  --accent-b: #0891b2;
  --accent-soft: #ecfeff;
}

.theme-pink {
  --accent-a: #be185d;
  --accent-b: #db2777;
  --accent-soft: #fdf2f8;
}

@media (max-width: 520px) {
  .game-card {
    grid-template-columns: 66px minmax(0, 1fr);
    gap: 12px;
    min-height: 235px;
    padding: 20px 16px 16px;
    border-radius: 20px;
  }

  .game-icon {
    width: 60px;
    height: 60px;
    margin-top: 23px;
    border-radius: 18px;
  }

  .game-content {
    padding-right: 30px;
  }

  .game-content h3 {
    font-size: 1.1rem;
  }

  .game-content p {
    font-size: 12px;
    -webkit-line-clamp: 3;
  }

  .game-actions {
    grid-template-columns: 1fr;
    gap: 8px;
  }

  .play-button,
  .multiplayer-button {
    min-height: 40px;
    font-size: 12px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .game-card,
  .icon-action,
  .play-button,
  .multiplayer-button {
    transition: none;
  }
}
</style>
