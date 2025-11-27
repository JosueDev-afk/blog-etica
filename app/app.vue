<template>
  <div class="app-shell">
    <header class="hero">
      <p class="eyebrow">Ciudadanos del Futuro · Blog Ético</p>
      <h1>Ciudadanos del Futuro: Ética para un mundo cambiante</h1>
      <p class="lead">
        Bienvenido a mi bitácora digital donde conecto la teoría con acciones reales.
        Soy <strong>Nicholas Josue Ceballos López</strong> (Matrícula AL03088786) y este espacio
        celebra la ética aplicada a nuestra vida cotidiana y profesional.
      </p>
      <div class="author-card">
        <div>
          <p class="label">Autor</p>
          <p class="value">Nicholas Josue Ceballos López</p>
        </div>
        <div>
          <p class="label">Matrícula</p>
          <p class="value">AL03088786</p>
        </div>
        <div>
          <p class="label">Objetivo</p>
          <p class="value">Inspirar acción ética e intercultural</p>
        </div>
      </div>
    </header>

    <section class="navigator">
      <p class="nav-title">Explora por tema</p>
      <nav>
        <a v-for="topic in topics" :key="topic.key" :href="`#${topic.anchor}`">
          {{ topic.title }}
        </a>
      </nav>
    </section>

    <main class="content">
      <section
        v-for="topic in topics"
        :key="topic.key"
        :id="topic.anchor"
        class="topic-card"
      >
        <div class="topic-header">
          <p class="badge">{{ topic.subtitle }}</p>
          <h2>{{ topic.title }}</h2>
          <p class="topic-info">{{ topic.info }}</p>
          <blockquote v-if="topic.highlight">{{ topic.highlight }}</blockquote>
        </div>

        <div class="resource-grid">
          <article v-for="resource in topic.resources" :key="resource.label" class="resource-card">
            <p class="resource-type">{{ resource.type }}</p>
            <h3>{{ resource.label }}</h3>
            <p>{{ resource.detail }}</p>
            <a :href="resource.url" target="_blank" rel="noreferrer">Explorar recurso →</a>
          </article>
        </div>

        <div class="example-block">
          <h3>Ejemplo en acción</h3>
          <p>{{ topic.example }}</p>
        </div>

        <div v-if="topic.key === 'ciudadania-global'" class="interactive-card">
          <h3>Actividad lúdica: ¿Qué tan ciudadan@ digital eres?</h3>
          <label>Horas conectad@s por día: <strong>{{ digitalHours }}h</strong></label>
          <input v-model.number="digitalHours" type="range" min="0" max="12" step="1" />
          <label>¿Qué contenido consumes más?</label>
          <select v-model="contentFocus">
            <option value="activismo">Activismo / causas sociales</option>
            <option value="informativo">Información y aprendizaje</option>
            <option value="entretenimiento">Entretenimiento</option>
          </select>
          <p class="feedback">{{ digitalCitizenFeedback }}</p>
        </div>

        <div v-if="topic.key === 'empatia'" class="interactive-card">
          <h3>Prueba la pausa de 3 segundos</h3>
          <p>
            Antes de responder en una conversación, presiona el botón y espera a que el
            temporizador llegue a cero. Siente la diferencia.
          </p>
          <div class="timer-display">
            <span>{{ empathyTimer }} s</span>
            <button @click="startEmpathyTimer" :disabled="timerRunning">
              {{ timerRunning ? 'Respira...' : 'Iniciar pausa consciente' }}
            </button>
          </div>
          <p v-if="!timerRunning && empathyTimer === 0" class="feedback">
            ¡Listo! Ahora responde con empatía informada.
          </p>
        </div>

        <div class="reflection-block">
          <label :for="`reflection-${topic.key}`">Pregunta abierta</label>
          <p class="prompt">{{ topic.question }}</p>
          <textarea
            :id="`reflection-${topic.key}`"
            v-model="reflections[topic.key]"
            :placeholder="topic.prompt"
            maxlength="240"
          ></textarea>
          <small>{{ reflectionCount(topic.key) }} / 240 caracteres · ¡Déjalo en los comentarios!</small>
        </div>
      </section>
    </main>

    <section class="cta">
      <h2>Intercambiemos ideas</h2>
      <p>
        Cuéntame en los comentarios qué acción ética aplicarías esta semana y cómo la
        tecnología, la empatía o la sostenibilidad pueden potenciarla. Este blog crece con tu voz.
      </p>
      <a class="cta-button" href="#derechos-humanos">Ir al primer tema →</a>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, reactive, ref } from 'vue'
import { useHead } from '#imports'

type Resource = {
  type: string
  label: string
  detail: string
  url: string
}

type Topic = {
  key: string
  anchor: string
  subtitle: string
  title: string
  info: string
  highlight?: string
  resources: Resource[]
  example: string
  question: string
  prompt: string
}

const topics: Topic[] = [
  {
    key: 'derechos-humanos',
    anchor: 'derechos-humanos',
    subtitle: 'Subtema 11.1 · Declaración Universal de los Derechos Humanos',
    title: 'Derechos Humanos: la brújula universal',
    info:
      'La Declaración fue adoptada por la ONU en 1948 para afirmar que todas las personas nacen libres e iguales en dignidad, sin distinción alguna.',
    highlight:
      'Es la base ética moderna: ningún proyecto de vida puede ignorar la dignidad humana como principio rector.',
    resources: [
      {
        type: 'Video',
        label: 'Historia de los Derechos Humanos — Unidos por los Derechos Humanos',
        detail: 'Microdocumental animado que resume el origen y sentido de los 30 artículos.',
        url: 'https://www.youtube.com/watch?v=PPeRECua5CQ'
      },
      {
        type: 'Infografía',
        label: 'Los 30 artículos en una sola imagen',
        detail: 'Visual interactiva para repasar los derechos de manera ágil.',
        url: 'https://www.iecm.mx/www/sites/paridad/01/docs/InfografiaDDHH.pdf'
      },
      {
        type: 'Documento oficial',
        label: 'PDF completo en la ONU',
        detail: 'Consulta el documento original en español directamente desde Naciones Unidas.',
        url: 'https://www.un.org/en'
      }
    ],
    example:
      'En una empresa ética se respeta el derecho al descanso, se ofrece seguro social y se evita cualquier forma de explotación laboral.',
    question: '¿Qué compromiso concreto asumirías para promover la dignidad humana en tu entorno?',
    prompt: 'Comparte una acción (por pequeña que parezca) para proteger derechos a tu alrededor.'
  },
  {
    key: 'ciudadania-global',
    anchor: 'ciudadania-global',
    subtitle: 'Subtema 12.3 · Ciudadanía global en el siglo XXI',
    title: 'Ciudadanía global: activismo sin fronteras',
    info:
      'Nuestra identidad ya no se limita al país de nacimiento. Cada publicación, like o hashtag tiene impacto planetario y puede amplificar causas éticas.',
    highlight:
      'La tecnología potencia la acción colectiva, pero exige alfabetización digital para evitar la desinformación.',
    resources: [
      {
        type: 'TED Talk',
        label: 'El poder de las redes sociales para el cambio social',
        detail: 'Ideas para convertir tus plataformas en motores de justicia y solidaridad.',
        url: 'https://www.ted.com/talks/wael_ghonim_let_s_design_social_media_that_drives_real_change'
      },
      {
        type: 'Noticia',
        label: 'Redes que coordinan ayuda humanitaria',
        detail: 'Artículo sobre cómo voluntarios organizaron apoyo tras desastres recientes usando Twitter e Instagram.',
        url: 'https://news.un.org/es/story/2023/09/1522242'
      },
      {
        type: 'Actividad',
        label: 'Encuesta «¿Qué tan ciudadano digital eres?»',
        detail: 'Responde la dinámica interactiva para evaluar tu impacto e intencionalidad online.',
        url: '#ciudadania-global'
      }
    ],
    example:
      'Al impulsar una recaudación en redes para apoyar a otra comunidad, demostramos solidaridad sin fronteras físicas.',
    question: '¿Cómo puedes usar hoy tus redes para amplificar una causa justa?',
    prompt: 'Describe una campaña digital que lanzarías y qué métricas éticas medirías.'
  },
  {
    key: 'empatia',
    anchor: 'empatia',
    subtitle: 'Subtema 14.1 · Empatía y escucha activa',
    title: '¿Escuchas o solo oyes? El arte de la empatía',
    info:
      'La empatía conecta culturas. La escucha activa descifra lo verbal y lo no verbal para responder con respeto.',
    highlight:
      'La pausa consciente antes de responder es el puente entre simpatía superficial y empatía profunda.',
    resources: [
      {
        type: 'Video corto',
        label: 'El poder de la empatía — Brené Brown',
        detail: 'Animación imprescindible para comprender la diferencia entre simpatizar y empatizar.',
        url: 'https://www.youtube.com/watch?v=1Evwgu369Jw'
      },
      {
        type: 'Imagen',
        label: 'Simpatía vs. Empatía',
        detail: 'Diagrama comparativo para llevar a tus sesiones de trabajo.',
        url: 'https://www.scribd.com/document/830703766/EMPATIA-vs-Simpatia'
      },
      {
        type: 'Dinámica',
        label: 'Ejercicio de espera de 3 segundos',
        detail: 'Practica la escucha activa con la dinámica interactiva disponible aquí mismo.',
        url: '#empatia'
      }
    ],
    example:
      'En equipos multiculturales, escuchar y ayudar a quien enfrenta barreras de idioma crea inclusión real.',
    question: '¿Qué hábito ajustarías para escuchar mejor a las personas que te rodean?',
    prompt: 'Escribe un compromiso específico para practicar la escucha activa esta semana.'
  },
  {
    key: 'etica-planetaria',
    anchor: 'etica-planetaria',
    subtitle: 'Subtema 15.1 · Ética planetaria',
    title: 'Ética planetaria: cuidar el único hogar que tenemos',
    info:
      'Cuidar la Tierra es un deber moral con las generaciones futuras. Cada decisión de consumo tiene una huella ecológica.',
    highlight:
      'Los recursos son finitos; apostar por sostenibilidad es asegurar la vida de quienes aún no nacen.',
    resources: [
      {
        type: 'Documental',
        label: 'Tráiler «Nuestro Planeta»',
        detail: 'Imágenes que muestran la belleza y fragilidad del planeta que debemos proteger.',
        url: 'https://www.youtube.com/watch?v=aETNYyrqNYE'
      },
      {
        type: 'Calculadora',
        label: 'Calcula tu huella de carbono',
        detail: 'Descubre cuántos recursos consumes y cómo reducirlos.',
        url: 'https://www.carbonfootprint.com/calculator.aspx'
      },
      {
        type: 'Infografía',
        label: 'Las 5R del reciclaje',
        detail: 'Guía visual para rechazar, reducir, reutilizar, reciclar y reincorporar.',
        url: 'https://www.leanpio.com/es/blog/las-5r-del-reciclaje'
      }
    ],
    example:
      'Elegir marcas sustentables y rechazar empresas que contaminan ríos es un acto ético de consumo responsable.',
    question: '¿Qué producto cambiarías hoy por una alternativa sustentable?',
    prompt: 'Comparte una decisión de consumo ético que estés dispuesto a tomar.'
  },
  {
    key: 'proyecto-vida',
    anchor: 'proyecto-vida',
    subtitle: 'Subtema 15.2 · Proyecto de vida e imperativo categórico',
    title: 'Proyecto de vida con propósito (y sin culpas)',
    info:
      'El imperativo categórico de Kant invita a planear metas que puedan convertirse en ley universal sin dañar a nadie.',
    highlight:
      'Tu vocación debe sumar al bien común tanto como a tu realización personal.',
    resources: [
      {
        type: 'Podcast',
        label: 'Ikigai: propósito de vida',
        detail: 'Episodio para alinear talento, pasión y servicio.',
        url: 'https://open.spotify.com/show/3LIw7xGRYgnSUZXoqBYwyg'
      },
      {
        type: 'Plantilla',
        label: 'PDF misión y visión personal',
        detail: 'Descarga una hoja de ruta para definir tu proyecto vital.',
        url: 'http://oacampusvirtual.uadec.mx/Bachillerato_980/Orientacion_Profesiografica_980/Unidad_4/Pdf/pdfs/Mision_Vision_Personal.pdf'
      },
      {
        type: 'Video',
        label: 'Discurso de Steve Jobs en Stanford',
        detail: 'Inspiración para perseguir lo que amas con ética y valentía.',
        url: 'https://www.youtube.com/watch?v=UF8uR6Z6KLc'
      }
    ],
    example:
      'Un ingeniero civil que se especializa en construcciones ecológicas alinea ingreso, pasión y responsabilidad social.',
    question: '¿Qué principio ético guiará tus decisiones profesionales a largo plazo?',
    prompt: 'Escribe tu “imperativo personal” en una frase clara y accionable.'
  }
]

useHead({
  title: 'Ciudadanos del Futuro · Blog Ético'
})

const reflections = reactive<Record<string, string>>({})

const reflectionCount = (key: string) => reflections[key]?.length ?? 0

const digitalHours = ref(4)
const contentFocus = ref<'activismo' | 'informativo' | 'entretenimiento'>('activismo')

const digitalCitizenFeedback = computed(() => {
  if (digitalHours.value >= 6 && contentFocus.value === 'activismo') {
    return '¡Nivel pro! Usa esa energía para coordinar campañas y verificar fuentes antes de compartir.'
  }
  if (digitalHours.value <= 2 && contentFocus.value === 'informativo') {
    return 'Vas por buen camino: calidad sobre cantidad. Considera amplificar voces locales.'
  }
  if (contentFocus.value === 'entretenimiento') {
    return 'Balancea diversión con contenido que eduque y construya ciudadanía global.'
  }
  return 'Incluye chequeos de datos, cuida tu bienestar digital y amplifica causas empáticas.'
})

const empathyTimer = ref(3)
const timerRunning = ref(false)
let timerId: ReturnType<typeof setInterval> | null = null

const startEmpathyTimer = () => {
  if (timerRunning.value) return
  empathyTimer.value = 3
  timerRunning.value = true
  timerId = setInterval(() => {
    empathyTimer.value -= 1
    if (empathyTimer.value === 0 && timerId) {
      clearInterval(timerId)
      timerId = null
      timerRunning.value = false
    }
  }, 1000)
}

onBeforeUnmount(() => {
  if (timerId) {
    clearInterval(timerId)
  }
})
</script>

<style scoped>
:global(body) {
  margin: 0;
  font-family: 'Inter', 'Space Grotesk', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: #05060a;
}

.app-shell {
  min-height: 100vh;
  color: #e2e8f0;
  background: radial-gradient(circle at top, rgba(14, 165, 233, 0.15), transparent 45%),
    radial-gradient(circle at 20% 20%, rgba(236, 72, 153, 0.2), transparent 45%), #05060a;
  padding-bottom: 4rem;
}

.hero {
  padding: 4rem clamp(1.5rem, 4vw, 5rem);
  text-align: left;
  max-width: 1100px;
  margin: 0 auto;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.8rem;
  color: #38bdf8;
}

.hero h1 {
  font-size: clamp(2.5rem, 5vw, 3.8rem);
  margin: 0.8rem 0 1rem;
}

.lead {
  max-width: 720px;
  font-size: 1.1rem;
  line-height: 1.6;
  color: #cbd5f5;
}

.author-card {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  background: rgba(15, 23, 42, 0.8);
  border: 1px solid rgba(56, 189, 248, 0.3);
  border-radius: 1rem;
  padding: 1.5rem;
  margin-top: 2rem;
  backdrop-filter: blur(12px);
}

.label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #94a3b8;
}

.value {
  font-size: 1rem;
  margin: 0.2rem 0 0;
}

.navigator {
  max-width: 1100px;
  margin: 0 auto 2rem;
  padding: 0 1.5rem;
}

.nav-title {
  margin-bottom: 0.5rem;
  color: #94a3b8;
  font-size: 0.9rem;
}

.navigator nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.navigator a {
  text-decoration: none;
  color: #e0f2fe;
  border: 1px solid rgba(14, 165, 233, 0.4);
  padding: 0.6rem 1rem;
  border-radius: 999px;
  font-size: 0.9rem;
  transition: background 0.3s ease, transform 0.3s ease;
}

.navigator a:hover {
  background: rgba(14, 165, 233, 0.15);
  transform: translateY(-2px);
}

.content {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

.topic-card {
  background: rgba(15, 23, 42, 0.85);
  border-radius: 1.5rem;
  border: 1px solid rgba(59, 130, 246, 0.2);
  padding: clamp(1.5rem, 2vw, 2.5rem);
  box-shadow: 0 20px 50px rgba(2, 6, 23, 0.7);
}

.topic-header {
  margin-bottom: 1.5rem;
}

.badge {
  display: inline-block;
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  background: rgba(59, 130, 246, 0.15);
  color: #93c5fd;
  font-size: 0.85rem;
}

.topic-header h2 {
  font-size: clamp(1.8rem, 3vw, 2.6rem);
  margin: 0.8rem 0;
}

.topic-info {
  color: #cdd5f5;
  line-height: 1.6;
}

blockquote {
  margin: 1rem 0 0;
  padding-left: 1rem;
  border-left: 3px solid rgba(248, 250, 252, 0.4);
  color: #f1f5f9;
  font-style: italic;
}

.resource-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.resource-card {
  background: rgba(148, 163, 184, 0.08);
  border-radius: 1rem;
  padding: 1rem;
  border: 1px solid rgba(148, 163, 184, 0.3);
}

.resource-type {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #c084fc;
}

.resource-card h3 {
  margin: 0.3rem 0 0.5rem;
  font-size: 1.1rem;
}

.resource-card a {
  display: inline-block;
  margin-top: 0.7rem;
  color: #38bdf8;
  text-decoration: none;
}

.example-block,
.reflection-block,
.interactive-card {
  margin-top: 1.5rem;
  background: rgba(148, 163, 184, 0.08);
  border-radius: 1rem;
  padding: 1.2rem;
  border: 1px solid rgba(56, 189, 248, 0.25);
}

.interactive-card h3 {
  margin-top: 0;
}

.interactive-card select,
.interactive-card input[type='range'],
.reflection-block textarea {
  width: 100%;
  margin-top: 0.8rem;
  border-radius: 0.8rem;
  border: 1px solid rgba(226, 232, 240, 0.3);
  padding: 0.8rem;
  background: rgba(15, 23, 42, 0.7);
  color: #e2e8f0;
  font-size: 1rem;
}

.interactive-card input[type='range'] {
  padding: 0;
}

.feedback {
  margin-top: 0.8rem;
  color: #fcd34d;
}

.timer-display {
  margin-top: 1rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.timer-display span {
  font-size: 2rem;
  font-weight: 600;
}

.timer-display button {
  padding: 0.8rem 1.2rem;
  border-radius: 999px;
  border: none;
  background: linear-gradient(120deg, #6366f1, #ec4899);
  color: white;
  cursor: pointer;
  transition: opacity 0.3s ease;
}

.timer-display button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.reflection-block label {
  font-weight: 600;
}

.prompt {
  color: #cbd5f5;
  margin: 0.4rem 0 0.6rem;
}

.cta {
  max-width: 900px;
  margin: 3rem auto 0;
  text-align: center;
  padding: 0 1.5rem;
}

.cta h2 {
  font-size: clamp(2rem, 4vw, 2.8rem);
}

.cta-button {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.9rem 1.6rem;
  border-radius: 999px;
  background: linear-gradient(120deg, #0ea5e9, #6366f1);
  color: white;
  text-decoration: none;
  font-weight: 600;
}

@media (max-width: 640px) {
  .hero {
    padding: 3rem 1rem;
  }

  .topic-card {
    padding: 1.2rem;
  }
}
</style>
