<template>
  <div class="location-search">
    <q-input
      v-model="text"
      :label="label"
      filled
      clearable
      :loading="searching"
      hide-bottom-space
      @keyup.enter="search"
      @clear="clearPoint"
    >
      <template #prepend>
        <q-btn
          flat round dense icon="my_location" color="primary" :loading="locating"
          aria-label="Użyj mojej lokalizacji" @click="useMyLocation"
        />
      </template>
      <template #append>
        <q-btn flat round dense icon="search" color="primary" aria-label="Wyszukaj" :disable="!text?.trim()" @click="search" />
      </template>
    </q-input>
    <div v-if="!point && !results.length" class="text-caption sig-muted q-mt-xs q-px-sm">
      Adres (ulica i numer, kod pocztowy, miejscowość), współrzędne „52.23, 21.01” albo MGRS — Enter lub
      <q-icon name="search" size="14px" />. Ikona <q-icon name="my_location" size="14px" /> = moja lokalizacja (GPS).
    </div>

    <!-- Kilka wyników: wybór z listy -->
    <q-card v-if="results.length" flat bordered class="q-mt-sm results-card">
      <q-card-section class="row items-center q-py-xs">
        <div class="text-caption text-weight-medium">Wybierz lokalizację ({{ results.length }})</div>
        <q-space />
        <q-btn flat round dense size="sm" icon="close" aria-label="Zamknij listę" @click="results = []" />
      </q-card-section>
      <q-separator />
      <q-list separator dense>
        <q-item v-for="r in results" :key="r.key" clickable @click="select(r)">
          <q-item-section avatar><q-icon :name="r.icon" color="primary" /></q-item-section>
          <q-item-section>
            <q-item-label>{{ r.label }}</q-item-label>
            <q-item-label caption>{{ r.kind }} · {{ fmtCoords(r.lat, r.lon) }}</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
      <div class="text-caption sig-muted q-px-md q-py-xs">Adresy: © OpenStreetMap (Nominatim)</div>
    </q-card>

    <!-- Wybrany punkt -->
    <q-card v-else-if="point" flat bordered class="q-mt-sm point-card">
      <q-item dense>
        <q-item-section avatar>
          <q-avatar color="primary" text-color="white" size="36px" :icon="SOURCE[point.source]?.icon || 'place'" />
        </q-item-section>
        <q-item-section>
          <q-item-label class="text-weight-bold">{{ point.label }}</q-item-label>
          <q-item-label caption>
            {{ fmtCoords(point.lat, point.lon) }} · MGRS {{ toMgrs(point.lat, point.lon) }}
          </q-item-label>
          <q-item-label caption>
            {{ SOURCE[point.source]?.label }}<template v-if="point.accuracy"> · dokładność ±{{ Math.round(point.accuracy) }} m</template>
            <template v-if="point.source === 'address' || point.source === 'gps'"> · © OpenStreetMap</template>
          </q-item-label>
        </q-item-section>
        <q-item-section side>
          <q-btn flat round dense icon="close" aria-label="Wyczyść lokalizację" @click="clearPoint(true)" />
        </q-item-section>
      </q-item>
    </q-card>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useQuasar } from 'quasar'
import axios from 'axios'
import * as mgrs from 'mgrs'

const props = defineProps({
  modelValue: { type: Object, default: null },
  label: { type: String, default: 'Lokalizacja' }
})
const emit = defineEmits(['update:modelValue'])
const $q = useQuasar()

const STORAGE_KEY = 'wot.weather.lastPoint'
const SOURCE = {
  address: { icon: 'place', label: 'adres' },
  coords: { icon: 'pin_drop', label: 'współrzędne' },
  mgrs: { icon: 'grid_on', label: 'MGRS' },
  gps: { icon: 'my_location', label: 'moja lokalizacja (GPS)' }
}
const KIND = {
  building: 'budynek',
  house: 'adres',
  place: 'adres',
  road: 'ulica',
  postcode: 'kod pocztowy',
  city: 'miasto',
  town: 'miasto',
  village: 'wieś',
  hamlet: 'osada',
  suburb: 'dzielnica',
  quarter: 'osiedle',
  neighbourhood: 'osiedle',
  municipality: 'gmina',
  county: 'powiat',
  state: 'województwo',
  amenity: 'obiekt',
  military: 'obiekt wojskowy',
  peak: 'szczyt'
}

const point = ref(props.modelValue || loadStored())
const text = ref(point.value?.label || '')
const results = ref([])
const searching = ref(false)
const locating = ref(false)

if (point.value && !props.modelValue) emit('update:modelValue', point.value)
watch(() => props.modelValue, v => {
  point.value = v
  if (v && text.value !== v.label) text.value = v.label
})
// Zmiana tekstu po wybraniu punktu = nowe wyszukiwanie; stary punkt przestaje obowiązywać.
watch(text, v => {
  if (point.value && v !== point.value.label) setPoint(null)
})

function loadStored () {
  try {
    const p = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null')
    return p && Number.isFinite(p.lat) && Number.isFinite(p.lon) ? p : null
  } catch {
    return null
  }
}

function setPoint (p) {
  point.value = p
  if (p) localStorage.setItem(STORAGE_KEY, JSON.stringify(p))
  emit('update:modelValue', p)
}

function select (r) {
  results.value = []
  const p = { lat: r.lat, lon: r.lon, label: r.label, source: 'address' }
  text.value = p.label
  setPoint(p)
}

function clearPoint (resetText) {
  results.value = []
  if (resetText === true) text.value = ''
  setPoint(null)
}

const fmtCoords = (lat, lon) =>
  `${Math.abs(lat).toFixed(5)}° ${lat >= 0 ? 'N' : 'S'}, ${Math.abs(lon).toFixed(5)}° ${lon >= 0 ? 'E' : 'W'}`

function toMgrs (lat, lon) {
  try {
    // dokładność 10 m (4 cyfry na oś), zapis z odstępami: 34U DC 1234 5678
    const m = mgrs.forward([lon, lat], 4)
    const g = m.match(/^(\d{1,2}[A-Z])([A-Z]{2})(\d+)$/)
    if (!g) return m
    const half = g[3].length / 2
    return `${g[1]} ${g[2]} ${g[3].slice(0, half)} ${g[3].slice(half)}`
  } catch {
    return '—'
  }
}

// --- Rozpoznawanie wpisu: MGRS / współrzędne / adres ---
const MGRS_RE = /^\d{1,2}[A-Z]{3}\d*$/i
const COORDS_DOT_RE = /^\s*(-?\d{1,2}(?:\.\d+)?)\s*[,;\s]\s*(-?\d{1,3}(?:\.\d+)?)\s*$/
const COORDS_COMMA_RE = /^\s*(-?\d{1,2},\d+)\s*[;\s]\s*(-?\d{1,3},\d+)\s*$/

function parseCoords (raw) {
  const m = raw.match(COORDS_DOT_RE) || raw.match(COORDS_COMMA_RE)
  if (!m) return null
  const lat = Number(m[1].replace(',', '.'))
  const lon = Number(m[2].replace(',', '.'))
  if (!(lat >= -90 && lat <= 90 && lon >= -180 && lon <= 180)) return null
  return { lat, lon }
}

// --- Nominatim (OpenStreetMap): maks. 1 zapytanie/s wg zasad usługi, bez podpowiedzi „na żywo” ---
let lastCall = 0
async function nominatim (path, params) {
  const wait = lastCall + 1100 - Date.now()
  if (wait > 0) await new Promise(resolve => setTimeout(resolve, wait))
  lastCall = Date.now()
  const { data } = await axios.get(`https://nominatim.openstreetmap.org/${path}`, {
    params: { format: 'jsonv2', addressdetails: 1, 'accept-language': 'pl', ...params },
    timeout: 15000
  })
  return data
}

function formatAddress (hit) {
  const a = hit.address || {}
  const place = a.city || a.town || a.village || a.hamlet || a.municipality || ''
  const street = [a.road || a.pedestrian || a.square, a.house_number].filter(Boolean).join(' ')
  const local = [a.postcode, place].filter(Boolean).join(' ')
  // Nazwa obiektu (np. „Pałac Kultury”) tylko gdy niesie informację: ma litery i nie powtarza ulicy, miejscowości ani kodu.
  const name = hit.name && /\p{L}/u.test(hit.name) &&
    ![a.road, place, a.postcode, a.house_number].includes(hit.name) && !street.startsWith(hit.name)
    ? hit.name
    : null
  const parts = [name, street, local].filter(Boolean)
  if (a.suburb && place && !parts.some(p => p.includes(a.suburb)) && (a.city || a.town)) parts.splice(parts.length - 1, 0, a.suburb)
  if (a.state) parts.push(a.state.replace(/^województwo /, ''))
  if (a.country_code && a.country_code !== 'pl' && a.country) parts.push(a.country)
  const label = [...new Set(parts)].join(', ')
  return label || hit.display_name.replace(/, Polska$/, '')
}

function toResult (hit) {
  const type = hit.addresstype || hit.type
  return {
    key: hit.place_id,
    lat: Number(hit.lat),
    lon: Number(hit.lon),
    label: formatAddress(hit),
    kind: KIND[type] || 'miejsce',
    icon: ['building', 'house', 'place'].includes(type) ? 'home' : type === 'road' ? 'add_road' : type === 'postcode' ? 'markunread_mailbox' : 'place'
  }
}

async function search () {
  const raw = (text.value || '').trim()
  results.value = []
  if (!raw) return null

  const compact = raw.replace(/\s+/g, '')
  if (MGRS_RE.test(compact)) {
    try {
      const [lon, lat] = mgrs.toPoint(compact.toUpperCase())
      const p = { lat, lon, label: 'MGRS ' + raw.toUpperCase(), source: 'mgrs' }
      text.value = p.label
      setPoint(p)
      return p
    } catch {
      $q.notify({ type: 'negative', message: 'Nieprawidłowy MGRS — sprawdź strefę, litery i parzystą liczbę cyfr (0–10).' })
      return null
    }
  }

  const c = parseCoords(raw)
  if (c) {
    const p = { ...c, label: `${c.lat.toFixed(5)}, ${c.lon.toFixed(5)}`, source: 'coords' }
    text.value = p.label
    setPoint(p)
    return p
  }

  searching.value = true
  try {
    let hits = await nominatim('search', { q: raw, countrycodes: 'pl', limit: 8 })
    if (!hits.length) hits = await nominatim('search', { q: raw, limit: 8 })
    const list = hits.map(toResult)
    if (!list.length) {
      $q.notify({ type: 'warning', message: 'Nie znaleziono lokalizacji. Sprawdź pisownię albo dodaj miejscowość lub kod pocztowy.' })
      return null
    }
    if (list.length === 1) {
      select(list[0])
      return point.value
    }
    results.value = list
    return null
  } catch (e) {
    console.error(e)
    $q.notify({ type: 'negative', message: 'Nie udało się wyszukać adresu (OpenStreetMap). Spróbuj ponownie za chwilę.' })
    return null
  } finally {
    searching.value = false
  }
}

function useMyLocation () {
  if (!('geolocation' in navigator) || !window.isSecureContext) {
    $q.notify({ type: 'negative', message: 'Lokalizacja GPS jest niedostępna w tej przeglądarce.' })
    return
  }
  locating.value = true
  results.value = []
  navigator.geolocation.getCurrentPosition(async pos => {
    const { latitude: lat, longitude: lon, accuracy } = pos.coords
    let label = 'Moja lokalizacja'
    try {
      const hit = await nominatim('reverse', { lat, lon, zoom: 18 })
      if (hit && !hit.error) label = `Moja lokalizacja — ${formatAddress(hit)}`
    } catch { /* bez adresu — zostają współrzędne */ }
    const p = { lat, lon, label, source: 'gps', accuracy }
    text.value = p.label
    setPoint(p)
    locating.value = false
  }, err => {
    locating.value = false
    const msg = err.code === 1
      ? 'Brak zgody na lokalizację — zezwól na nią w ustawieniach przeglądarki/telefonu.'
      : err.code === 3 ? 'Nie udało się ustalić pozycji w czasie 20 s — spróbuj na otwartej przestrzeni.' : 'Nie udało się ustalić pozycji.'
    $q.notify({ type: 'negative', message: msg })
  }, { enableHighAccuracy: true, timeout: 20000, maximumAge: 60000 })
}

// Dla rodzica: zwraca wybrany punkt albo próbuje go wyszukać z wpisanego tekstu.
async function ensurePoint () {
  if (point.value) return point.value
  if (!(text.value || '').trim()) {
    $q.notify({ type: 'negative', message: 'Podaj lokalizację: adres, współrzędne, MGRS albo użyj GPS.' })
    return null
  }
  const p = await search()
  if (!p && results.value.length) $q.notify({ type: 'info', message: 'Znaleziono kilka miejsc — wybierz właściwe z listy.' })
  return p
}

defineExpose({ ensurePoint })
</script>

<style scoped>
.sig-muted {
  color: var(--app-text-muted, #617080);
}
.results-card,
.point-card {
  border-radius: 10px;
  border-color: var(--app-border, rgba(0, 0, 0, 0.1));
  background: var(--app-surface-2, rgba(0, 0, 0, 0.02));
}
.results-card .q-list {
  max-height: 320px;
  overflow-y: auto;
}
</style>
