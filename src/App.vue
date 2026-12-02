
<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'


type Language = 'en' | 'es'

const language = ref<Language>(
  localStorage.getItem('nexspringfield-language') === 'es'
    ? 'es'
    : 'en'
)

const translations = {
  "en": {
    "eyebrow": "THE SIMPSONS EXPLORER",
    "title": "Explore Springfield.",
    "subtitle": "Meet your favorite characters and discover their stories.",
    "placeholder": "Search all Springfield characters...",
    "gender": "Gender",
    "status": "Status",
    "allGenders": "All genders",
    "allStatuses": "All statuses",
    "reset": "Reset filters",
    "random": "🎲 Random Character",
    "loadingCatalog": "Loading catalog...",
    "discover": "characters to discover",
    "matches": "matching characters",
    "loading": "🍩 Loading Springfield...",
    "preparing": "🍩 Preparing search catalog...",
    "retry": "Try again",
    "noResults": "No characters found.",
    "profile": "View profile →",
    "previous": "← Previous",
    "next": "Next →",
    "age": "Age",
    "occupation": "Occupation",
    "quotes": "Famous quotes",
    "unknown": "Unknown",
    "unknownOccupation": "Unknown occupation",
    "male": "Male",
    "female": "Female",
    "alive": "Alive",
    "deceased": "Deceased",
    "close": "Close profile",
    "searchLabel": "Search characters",
    "pagination": "Pagination",
    "built": "Built with Vue & TypeScript",
    "powered": "Powered by",
    "disclaimer": "Unofficial fan project · For educational purposes",
    "connectionError": "Unable to load characters. Please try again.",
    "catalogError": "Search failed. Please try again."
  },
  "es": {
    "eyebrow": "EXPLORADOR DE LOS SIMPSONS",
    "title": "Explora Springfield.",
    "subtitle": "Conoce a tus personajes favoritos y descubre sus historias.",
    "placeholder": "Busca personajes de Springfield...",
    "gender": "Género",
    "status": "Estado",
    "allGenders": "Todos los géneros",
    "allStatuses": "Todos los estados",
    "reset": "Restablecer filtros",
    "random": "🎲 Personaje aleatorio",
    "loadingCatalog": "Cargando catálogo...",
    "discover": "personajes por descubrir",
    "matches": "personajes encontrados",
    "loading": "🍩 Cargando Springfield...",
    "preparing": "🍩 Preparando catálogo...",
    "retry": "Intentar nuevamente",
    "noResults": "No se encontraron personajes.",
    "profile": "Ver perfil →",
    "previous": "← Anterior",
    "next": "Siguiente →",
    "age": "Edad",
    "occupation": "Ocupación",
    "quotes": "Frases famosas",
    "unknown": "Desconocido",
    "unknownOccupation": "Ocupación desconocida",
    "male": "Masculino",
    "female": "Femenino",
    "alive": "Vivo",
    "deceased": "Fallecido",
    "close": "Cerrar perfil",
    "searchLabel": "Buscar personajes",
    "pagination": "Paginación",
    "built": "Creado con Vue y TypeScript",
    "powered": "Datos proporcionados por",
    "disclaimer": "Proyecto no oficial · Con fines educativos",
    "connectionError": "No se pudieron cargar los personajes.",
    "catalogError": "Error de búsqueda. Intenta nuevamente."
  }
}

const t = computed(() => translations[language.value])

watch(language, value => {
  localStorage.setItem('nexspringfield-language', value)
  document.documentElement.lang = value
}, { immediate: true })

function translateValue(value: string | null) {
  const key = (value || 'Unknown').toLowerCase()

  if (key === 'male') return t.value.male
  if (key === 'female') return t.value.female
  if (key === 'alive') return t.value.alive
  if (key === 'deceased') return t.value.deceased
  if (key === 'unknown') return t.value.unknown

  return value
}

interface Character {
  id: number
  name: string
  age: number | null
  gender: string | null
  occupation: string | null
  status: string | null
  portrait_path: string | null
  phrases: string[]
}

const API = 'https://thesimpsonsapi.com/api/characters'
const CDN = 'https://cdn.thesimpsonsapi.com/500'

const characters = ref<Character[]>([])
const selected = ref<Character | null>(null)
const search = ref('')
const loading = ref(false)
const error = ref('')
const page = ref(1)
const totalPages = ref(1)
const total = ref(0)

const allCharacters = ref<Character[]>([])
const searching = ref(false)
const searchError = ref('')
const searchProgress = ref(0)

const genderFilter = ref('')
const statusFilter = ref('')

const filtersActive = computed(() =>
  Boolean(search.value.trim() ||
          genderFilter.value ||
          statusFilter.value)
)

const genders = computed(() =>
  [...new Set(allCharacters.value.map(
    c => c.gender || 'Unknown'
  ))].sort()
)

const statuses = computed(() =>
  [...new Set(allCharacters.value.map(
    c => c.status || 'Unknown'
  ))].sort()
)

const filteredCharacters = computed(() => {
  if (!filtersActive.value) return characters.value

  const query = search.value.trim().toLowerCase()

  return allCharacters.value.filter(c =>
    c.name.toLowerCase().includes(query) &&
    (!genderFilter.value ||
      (c.gender || 'Unknown') === genderFilter.value) &&
    (!statusFilter.value ||
      (c.status || 'Unknown') === statusFilter.value)
  )
})

function resetFilters() {
  search.value = ''
  genderFilter.value = ''
  statusFilter.value = ''
}

async function loadSearchCatalog() {
  if (allCharacters.value.length || searching.value) return

  searching.value = true
  searchError.value = ''
  searchProgress.value = 0

  try {
    const catalog: Character[] = []
    let currentPage = 1
    let pages = 1

    do {
      const response = await fetch(
        `${API}?page=${currentPage}`
      )

      if (!response.ok) {
        throw new Error('Catalog request failed')
      }

      const data = await response.json()

      catalog.push(...data.results)
      pages = data.pages

      searchProgress.value = Math.round(
        currentPage / pages * 100
      )

      currentPage++

      if (currentPage <= pages) {
        await new Promise(resolve => setTimeout(resolve, 150))
      }
    } while (currentPage <= pages)

    allCharacters.value = catalog
  } catch {
    searchError.value = 'Search failed. Please try again.'
  } finally {
    searching.value = false
  }
}

watch([search, genderFilter, statusFilter], () => {
  if (filtersActive.value) loadSearchCatalog()
})

async function loadCharacters() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(`${API}?page=${page.value}`)

    if (!response.ok) {
      throw new Error('Connection failed')
    }

    const data = await response.json()

    characters.value = data.results
    totalPages.value = data.pages
    total.value = data.count
  } catch {
    error.value = 'Unable to load characters. Please try again.'
  } finally {
    loading.value = false
  }
}

function changePage(direction: number) {
  const next = page.value + direction

  if (next >= 1 && next <= totalPages.value) {
    page.value = next
    search.value = ''
    loadCharacters()
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

async function randomCharacter() {
  if (searching.value) return

  await loadSearchCatalog()

  if (!allCharacters.value.length) return

  const index = Math.floor(
    Math.random() * allCharacters.value.length
  )

  selected.value = allCharacters.value[index] ?? null
}

onMounted(loadCharacters)
</script>

<template>
  <div class="app">
    <header class="header">
      <div class="brand">🍩 NexSpringfield</div>
      <div class="header-actions">
        <div class="language-switch">
          <button
            :class="{ active: language === 'en' }"
            :aria-pressed="language === 'en'"
            @click="language = 'en'"
          >EN</button>
          <button
            :class="{ active: language === 'es' }"
            :aria-pressed="language === 'es'"
            @click="language = 'es'"
          >ES</button>
        </div>
        <span class="version">v0.1.0</span>
      </div>
    </header>

    <main>
      <section class="hero">
        <span class="eyebrow">{{ t.eyebrow }}</span>
        <h1>{{ t.title }}</h1>
        <p>{{ t.subtitle }}</p>

        <input
          v-model="search"
          type="search"
          :placeholder="t.placeholder"
          :aria-label="t.searchLabel"
        />

        <div class="filters">
          <div class="filter-field">
            <label for="gender-filter">
              {{ t.gender }}
            </label>
            <select
              id="gender-filter"
              v-model="genderFilter"
              @focus="loadSearchCatalog"
            >
              <option value="">{{ t.allGenders }}</option>
              <option
                v-for="gender in genders"
                :key="gender"
                :value="gender"
              >
                {{ translateValue(gender) }}
              </option>
            </select>
          </div>

          <div class="filter-field">
            <label for="status-filter">
              {{ t.status }}
            </label>
            <select
              id="status-filter"
              v-model="statusFilter"
              @focus="loadSearchCatalog"
            >
              <option value="">{{ t.allStatuses }}</option>
              <option
                v-for="status in statuses"
                :key="status"
                :value="status"
              >
                {{ translateValue(status) }}
              </option>
            </select>
          </div>

          <button
            class="reset-filters"
            @click="resetFilters"
          >
            {{ t.reset }}
          </button>
        </div>

        <div class="random-action">
          <button
            class="random-button"
            :disabled="searching"
            @click="randomCharacter"
          >
            {{ searching ? t.loadingCatalog : t.random }}
          </button>
          <p v-if="searchError && !filtersActive" role="alert">
            {{ searchError ? t.catalogError : '' }}
          </p>
        </div>

        <p class="counter">
          {{ total }} {{ t.discover }}
        </p>
      </section>

      <div v-if="loading" class="message">
        {{ t.loading }}
      </div>

      <div v-else-if="filtersActive && searching" class="message">
        {{ t.preparing }}
        <p>{{ searchProgress }}%</p>
      </div>

      <div v-else-if="filtersActive && searchError" class="message">
        <p>{{ searchError ? t.catalogError : '' }}</p>
        <button @click="loadSearchCatalog">{{ t.retry }}</button>
      </div>

      <div v-else-if="error" class="message">
        <p>{{ error ? t.connectionError : '' }}</p>
        <button @click="loadCharacters">{{ t.retry }}</button>
      </div>

      <template v-else>
        <div v-if="!filteredCharacters.length" class="message">
          {{ t.noResults }}
        </div>

        <p v-if="filtersActive" class="results-count">
          {{ filteredCharacters.length }} {{ t.matches }}
        </p>

        <section class="character-grid">
          <button
            v-for="character in filteredCharacters"
            :key="character.id"
            class="character-card"
            @click="selected = character"
          >
            <div class="portrait">
              <img
                v-if="character.portrait_path"
                :src="CDN + character.portrait_path"
                :alt="character.name"
                loading="lazy"
              />
              <span v-else>🍩</span>
            </div>

            <div class="card-content">
              <span class="character-id">
                #{{ character.id }}
              </span>

              <h2>{{ character.name }}</h2>

              <p>
                {{ character.occupation || t.unknownOccupation }}
              </p>

              <span class="view-profile">{{ t.profile }}</span>
            </div>
          </button>
        </section>

        <nav v-if="!filtersActive" class="pagination" :aria-label="t.pagination">
          <button
            :disabled="page === 1"
            @click="changePage(-1)"
          >
            {{ t.previous }}
          </button>

          <span>{{ page }} / {{ totalPages }}</span>

          <button
            :disabled="page === totalPages"
            @click="changePage(1)"
          >
            {{ t.next }}
          </button>
        </nav>
      </template>
    </main>

    <div
      v-if="selected"
      class="modal-overlay"
      @click.self="selected = null"
      @keydown.esc="selected = null"
    >
      <section
        class="modal"
        role="dialog"
        aria-modal="true"
        :aria-label="selected.name"
      >
        <button
          class="close"
          :aria-label="t.close"
          @click="selected = null"
        >
          ✕
        </button>

        <img
          v-if="selected.portrait_path"
          class="modal-portrait"
          :src="CDN + selected.portrait_path"
          :alt="selected.name"
        />

        <h2>{{ selected.name }}</h2>

        <div class="details">
          <p><strong>{{ t.age }}:</strong> {{ selected.age ?? t.unknown }}</p>
          <p><strong>{{ t.gender }}:</strong> {{ translateValue(selected.gender) }}</p>
          <p><strong>{{ t.status }}:</strong> {{ translateValue(selected.status) }}</p>
          <p><strong>{{ t.occupation }}:</strong> {{ selected.occupation || t.unknown }}</p>
        </div>

        <h3 v-if="selected.phrases?.length">
          {{ t.quotes }}
        </h3>

        <blockquote
          v-for="(phrase, index) in selected.phrases"
          :key="index"
        >
          “{{ phrase }}”
        </blockquote>
      </section>
    </div>

    <footer>
      <p>NexSpringfield · {{ t.built }}</p>
      <p>
        {{ t.powered }}
        <a href="https://thesimpsonsapi.com/" target="_blank" rel="noopener noreferrer">
          The Simpsons API
        </a>
      </p>
      <p>{{ t.disclaimer }}</p>
    </footer>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #eaf6fc;
  color: #172b45;
  font-family: Arial, Helvetica, sans-serif;
}

#app {
  width: 100%;
  max-width: none;
  padding: 0;
  margin: 0;
  display: block;
}

button, input {
  font: inherit;
}

button {
  cursor: pointer;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #ffda32;
  padding: 22px 5%;
  border-bottom: 3px solid #e8bd15;
}

.brand {
  font-size: 25px;
  font-weight: 900;
}

.version {
  font-size: 12px;
  font-weight: bold;
  background: #172b45;
  color: white;
  border-radius: 20px;
  padding: 7px 12px;
}

main {
  max-width: 1280px;
  margin: auto;
  padding: 24px;
}

.hero {
  padding: 55px 20px;
  text-align: center;
}

.eyebrow {
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 3px;
  color: #27648c;
}

.hero h1 {
  font-size: clamp(36px, 6vw, 64px);
  margin: 14px 0;
  font-weight: 900;
  letter-spacing: -2px;
}

.hero p {
  color: #526a80;
}

.hero input {
  width: 100%;
  max-width: 500px;
  padding: 18px 22px;
  margin: 20px 0 5px;
  border: 2px solid #c7deec;
  border-radius: 14px;
  background: white;
  color: #172b45;
  outline-color: #379ed0;
}

.counter {
  font-size: 13px;
}

.character-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 24px;
}

.character-card {
  text-align: left;
  background: white;
  color: #172b45;
  border: 1px solid #d5e5ee;
  border-radius: 20px;
  padding: 0;
  overflow: hidden;
  box-shadow: 0 5px 15px #172b450b;
  transition: transform .25s, box-shadow .25s;
}

.character-card:hover {
  transform: translateY(-7px);
  box-shadow: 0 12px 25px #172b4520;
}

.portrait {
  height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(145deg, #fff7ce, #d8f0ff);
  padding: 18px;
}

.portrait img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.card-content {
  padding: 20px;
}

.character-id {
  font-size: 12px;
  color: #526a80;
}

.card-content h2 {
  font-size: 20px;
  margin: 8px 0;
  font-weight: bold;
}

.card-content p {
  font-size: 14px;
  color: #526a80;
  min-height: 40px;
}

.view-profile {
  display: block;
  background: #ffda32;
  padding: 12px;
  border-radius: 9px;
  text-align: center;
  font-weight: bold;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  margin: 40px 0;
}

.pagination button,
.message button {
  background: #172b45;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 10px;
}

button:disabled {
  opacity: .35;
  cursor: not-allowed;
}

.message {
  text-align: center;
  padding: 60px 10px;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: #101d30bb;
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  z-index: 100;
}

.modal {
  position: relative;
  background: white;
  border-radius: 24px;
  padding: 30px;
  width: 100%;
  max-width: 550px;
  max-height: 88vh;
  overflow-y: auto;
}

.close {
  position: absolute;
  top: 15px;
  right: 15px;
  border: none;
  border-radius: 50%;
  width: 38px;
  height: 38px;
  background: #ffda32;
  color: #172b45;
}

.modal-portrait {
  display: block;
  width: 100%;
  height: 220px;
  object-fit: contain;
}

.modal h2 {
  text-align: center;
  font-size: 28px;
}

.details {
  background: #eaf6fc;
  border-radius: 12px;
  padding: 14px 20px;
  margin: 20px 0;
}

blockquote {
  background: #fff9df;
  border-left: 4px solid #ffda32;
  padding: 14px;
  margin: 10px 0;
  border-radius: 5px;
}

footer {
  background: #172b45;
  color: #c3d6e8;
  text-align: center;
  padding: 30px 15px;
  font-size: 13px;
}

footer a {
  color: #ffda32;
}

@media (max-width: 500px) {
  main {
    padding: 15px;
  }

  .brand {
    font-size: 19px;
  }

  .hero {
    padding: 35px 5px;
  }

  .character-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .portrait {
    height: 160px;
  }

  .card-content {
    padding: 12px;
  }

  .card-content h2 {
    font-size: 16px;
  }

  .pagination button {
    padding: 10px;
  }
}
</style>

<style>
body {
  font-weight: 400;
}

.character-card {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: flex-start;
  height: 100%;
}

.portrait {
  width: 100%;
  flex-shrink: 0;
}

.card-content {
  display: flex;
  flex-direction: column;
  flex: 1;
  width: 100%;
}

.view-profile {
  margin-top: auto;
}

.details p {
  margin: 8px 0;
}

.modal {
  line-height: 1.6;
}
</style>

<style>
.results-count {
  color: #526a80;
  font-size: 14px;
  text-align: center;
  margin-bottom: 24px;
}
</style>

<style>
.random-action {
  margin: 15px 0;
}

.random-button {
  background: #ffda32;
  color: #172b45;
  border: 2px solid #e8bd15;
  border-radius: 12px;
  padding: 14px 25px;
  font-weight: 700;
  transition: transform .2s, background .2s;
}

.random-button:hover:not(:disabled) {
  background: #ffc928;
  transform: translateY(-3px);
}

.random-button:active {
  transform: scale(.97);
}
</style>

<style>
.header-actions {
  display: flex;
  align-items: center;
  gap: 14px;
}

.language-switch {
  display: flex;
  padding: 4px;
  background: #fff5bd;
  border-radius: 10px;
  gap: 4px;
}

.language-switch button {
  background: transparent;
  color: #172b45;
  border: none;
  border-radius: 7px;
  padding: 7px 12px;
  font-size: 12px;
  font-weight: 700;
}

.language-switch button.active {
  background: #172b45;
  color: white;
}

@media (max-width: 500px) {
  .header-actions {
    gap: 6px;
  }

  .language-switch button {
    padding: 6px 8px;
  }
}
</style>

<style>
.filters {
  display: flex;
  justify-content: center;
  align-items: flex-end;
  flex-wrap: wrap;
  gap: 14px;
  max-width: 650px;
  margin: 20px auto;
}

.filter-field {
  display: flex;
  flex-direction: column;
  text-align: left;
  gap: 7px;
  flex: 1;
  min-width: 140px;
}

.filter-field label {
  font-size: 13px;
  font-weight: 700;
  color: #526a80;
}

.filter-field select {
  width: 100%;
  font: inherit;
  color: #172b45;
  background: white;
  border: 2px solid #c7deec;
  border-radius: 12px;
  padding: 12px;
  cursor: pointer;
}

.reset-filters {
  background: #172b45;
  color: white;
  border: none;
  border-radius: 12px;
  padding: 14px 18px;
  font-weight: 700;
}

.reset-filters:hover {
  background: #27648c;
}

@media (max-width: 500px) {
  .reset-filters {
    width: 100%;
  }
}
</style>
