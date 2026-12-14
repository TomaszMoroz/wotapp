<template>
  <q-page class="q-pa-md" style="max-width: 800px; margin: auto;">
    <BackNav color="black" parentPath="/tools" />
    <div class="text-h5 text-weight-bold q-mb-md">Pogoda (Visual Crossing)</div>
    <div class="text-subtitle2 q-mb-lg">Prognoza i historia pogody dla wybranego obszaru (do 15 dni w przód, 7+ dni wstecz)</div>
    <q-card class="q-pa-md">
      <q-card-section>
        <q-option-group
          v-model="mode"
          :options="[
            { label: 'Prognoza standardowa', value: 'std' },
            { label: 'Ocena lotów BSP (dron)', value: 'bsp' }
          ]"
          type="radio"
          :inline="!$q.screen.xs"
          :dense="$q.screen.xs"
          class="q-mb-md"
        />
        <q-input
          v-model="area"
          label="Lokalizacja lub koordynaty MGRS"
          hint="np. Kraków albo MGRS: 34U DA, 34U DA 1234 5678, 34UDA1234567890"
          filled
          class="q-mb-md"
        />
        <q-input
          label="Wybierz datę"
          v-model="dateRange.from"
          readonly
          filled
          :hint="mode === 'bsp' ? `Ocena BSP: do ${BSP_MAX_DAYS} dni naprzód (zasięg modeli z profilem wysokościowym)` : undefined"
          class="q-mb-md"
        >
          <template v-slot:append>
            <q-icon name="event" class="cursor-pointer" @click.stop="showDateFrom = true" />
          </template>
          <q-menu v-model="showDateFrom" anchor="bottom left" self="top left">
            <q-date
              v-model="dateRange.from"
              mask="YYYY-MM-DD"
              :options="isValidWeatherDate"
              @update:model-value="showDateFrom = false"
            />
          </q-menu>
        </q-input>
        <div v-if="mode === 'std'" class="row items-center q-gutter-sm q-mb-md">
          <q-btn
            :loading="loadingWeather"
            label="Pobierz dane Visual Crossing"
            color="primary"
            no-caps
            @click="fetchWeatherData"
          />
          <q-btn
            v-if="weatherData" flat round dense icon="refresh" color="primary"
            :loading="loadingWeather" @click="fetchWeatherData" aria-label="Odśwież dane"
          >
            <q-tooltip>Odśwież dane dla tego samego zestawu</q-tooltip>
          </q-btn>
        </div>
      </q-card-section>
      <q-card-section v-if="mode === 'bsp'">
        <WeatherBspCard :location="area" :date="dateRange.from" />
      </q-card-section>
      <q-card-section v-if="mode === 'std' && weatherData">
        <div v-if="weatherData.resolvedAddress" class="text-caption loc-label q-mb-sm">
          Lokalizacja: {{ weatherData.resolvedAddress }} ({{ weatherData.latitude?.toFixed(4) }}, {{ weatherData.longitude?.toFixed(4) }})
        </div>
        <q-list bordered class="weather-list q-mb-md">
          <q-item-label header>Prognoza / Historia pogody</q-item-label>
          <q-item v-for="(data, index) in weatherData.days" :key="index">
            <q-item-section>
              <div class="column q-gutter-y-sm q-mb-md">
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Data:</div>
                  <div>{{ data.datetime }}</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Warunki:</div>
                  <div>{{ data.conditions }}</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Maks. temp:</div>
                  <div>{{ data.tempmax }}°C</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Min. temp:</div>
                  <div>{{ data.tempmin }}°C</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Odczuwalna temp.:</div>
                  <div>{{ data.feelslike }}°C</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Wilgotność:</div>
                  <div>{{ data.humidity }}%</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Ciśnienie:</div>
                  <div>{{ data.pressure }} hPa</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Punkt rosy:</div>
                  <div>{{ data.dew }}°C</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Zachmurzenie:</div>
                  <div>{{ data.cloudcover }}%</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Widzialność:</div>
                  <div>{{ data.visibility }} km</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">UV:</div>
                  <div>{{ data.uvindex }}</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Opady:</div>
                  <div>{{ data.precip }} mm</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Śnieg:</div>
                  <div>{{ data.snow }} mm</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Pokrywa śnieżna:</div>
                  <div>{{ data.snowdepth }} cm</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Wiatr:</div>
                  <div>{{ data.windspeed }} km/h ({{ data.winddir }}°)</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Promieniowanie słoneczne:</div>
                  <div>{{ data.solarradiation }} W/m²</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Wschód słońca:</div>
                  <div>{{ data.sunrise }}</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Zachód słońca:</div>
                  <div>{{ data.sunset }}</div>
                </div>
                <div class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Faza księżyca:</div>
                  <div>{{ data.moonphase }}</div>
                </div>
                <div v-if="data.moonrise" class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Wschód księżyca:</div>
                  <div>{{ data.moonrise }}</div>
                </div>
                <div v-if="data.moonset" class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Zachód księżyca:</div>
                  <div>{{ data.moonset }}</div>
                </div>
                <div v-if="data.severerisk !== undefined && data.severerisk !== null" class="row items-center q-gutter-x-sm">
                  <div class="text-weight-bold">Ryzyko ekstremalnych zjawisk:</div>
                  <div>{{ formatSevereRisk(data.severerisk) }}</div>
                </div>
                <q-btn
                  dense
                  flat
                  color="primary"
                  @click="toggleHourlyData(index)"
                  class="q-mt-md"
                >
                  {{ showHourly[index] ? 'Ukryj dane godzinowe' : 'Pokaż dane godzinowe' }}
                </q-btn>
                <q-slide-transition>
                  <div v-if="showHourly[index]" class="q-mt-md">
                    <div class="column q-gutter-y-sm">
                      <div v-for="(hour, hourIndex) in data.hours" :key="hourIndex">
                        <q-card flat bordered class="q-pa-sm q-mb-sm" style="background:#f7f8fa;">
                          <div class="row items-center q-gutter-x-md">
                            <div class="text-weight-bold">{{ hour.datetime }}</div>
                            <div>{{ hour.temp }}°C</div>
                            <div>Odczuwalna: {{ hour.feelslike }}°C</div>
                            <div>{{ hour.conditions }}</div>
                            <div>Wiatr: {{ hour.windspeed }} km/h</div>
                            <div>Kierunek: {{ hour.winddir }}°</div>
                            <div>Wilg.: {{ hour.humidity }}%</div>
                          </div>
                        </q-card>
                      </div>
                    </div>
                  </div>
                </q-slide-transition>
              </div>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'
import { useQuasar, date } from 'quasar'
import axios from 'axios'
import BackNav from 'components/BackNav.vue'
import WeatherBspCard from 'components/WeatherBspCard.vue'
import * as mgrs from 'mgrs'

const $q = useQuasar()
const mode = ref('std')
const today = date.formatDate(Date.now(), 'YYYY-MM-DD')
const area = ref('')
const weatherData = ref(null)
const loadingWeather = ref(false)
const showHourly = ref([])
const dateRange = reactive({ from: today })
const showDateFrom = ref(false)

const BSP_MAX_DAYS = 7

// Po przełączeniu na tryb BSP data spoza zasięgu modeli wysokościowych wraca na dzisiaj
watch(mode, m => {
  if (m === 'bsp' && !isValidWeatherDate(dateRange.from)) {
    dateRange.from = today
    $q.notify({ type: 'info', message: `Ocena BSP obejmuje maks. ${BSP_MAX_DAYS} dni naprzód — ustawiono dzisiejszą datę.` })
  }
})

const VC_API_KEY = 'MWXSN4NYNQBKTY7PWCA5XR5TJ'

const fetchWeatherData = async () => {
  if (!area.value) {
    $q.notify({ type: 'negative', message: 'Podaj lokalizację lub koordynaty MGRS.' })
    return
  }
  loadingWeather.value = true
  try {
    let query = area.value.trim()
    // Wpisano MGRS? (np. 34UDA, 34U DA 12 34, 34UDA1234567890 — dowolne spacje,
    // precyzja 0/2/4/6/8/10 cyfr). Kształt rozpoznajemy luźno, waliduje biblioteka mgrs.
    const compact = query.replace(/\s+/g, '')
    if (/^\d{1,2}[A-Z]{3}\d*$/i.test(compact)) {
      try {
        const coords = mgrs.toPoint(compact.toUpperCase())
        query = coords[1] + ',' + coords[0] // lat,lon — Visual Crossing przyjmuje współrzędne w ścieżce
      } catch (e) {
        $q.notify({
          type: 'negative',
          message: 'Nieprawidłowy MGRS — sprawdź strefę, litery i parzystą liczbę cyfr (0–10).'
        })
        loadingWeather.value = false
        return
      }
    }
    const dateStr = dateRange.from
    const url = `https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/timeline/${encodeURIComponent(query)}/${dateStr}?unitGroup=metric&key=${VC_API_KEY}&lang=pl&include=hours`
    const response = await axios.get(url)
    weatherData.value = response.data
    showHourly.value = Array(weatherData.value.days?.length || 1).fill(false)
  } catch (error) {
    console.error('Błąd pobierania pogody:', error)
    $q.notify({ type: 'negative', message: 'Nie udało się pobrać danych Visual Crossing.' })
  } finally {
    loadingWeather.value = false
  }
}

const toggleHourlyData = (index) => {
  showHourly.value[index] = !showHourly.value[index]
}

const isValidWeatherDate = dateObj => {
  let picked
  if (typeof dateObj === 'string') {
    picked = date.extractDate(dateObj.replace(/\//g, '-'), 'YYYY-MM-DD')
  } else {
    picked = dateObj
  }
  const todayDate = date.extractDate(today, 'YYYY-MM-DD')
  const diff = date.getDateDiff(picked, todayDate, 'days')
  // Visual Crossing: historia i prognoza do 15 dni w przód, 7+ dni wstecz (darmowy plan).
  // Ocena BSP: profil pionowy (ARPEGE/ICON) sięga ok. 7 dni naprzód.
  return diff >= -7 && diff <= (mode.value === 'bsp' ? BSP_MAX_DAYS : 15)
}

function formatSevereRisk (val) {
  // Visual Crossing: 10 = brak ryzyka, 0 = najwyższe ryzyko
  if (val === 10) return 'Brak ryzyka'
  if (val === 9) return 'Bardzo niskie'
  if (val === 8) return 'Niskie'
  if (val === 7) return 'Umiarkowane'
  if (val === 6) return 'Podwyższone'
  if (val === 5) return 'Wysokie'
  if (val <= 4) return 'Bardzo wysokie'
  return val
}
</script>

<style scoped>
.loc-label {
  color: var(--app-text-muted, #617080);
}
.text-h5 {
  color: var(--military-primary, #2D3E2F);
}
body.body--dark .text-h5 {
  color: var(--g-dark-text, #e8eaed) !important;
}
.weather-list {
  max-height: 300px;
  overflow-y: auto;
}
body.body--dark .q-tab--active,
body.body--dark .q-tabs__tab--active {
  color: var(--g-dark-text, #e8eaed) !important;
  background: color-mix(in srgb, var(--g-dark-accent, #a8c7fa) 22%, transparent) !important;
}
</style>
