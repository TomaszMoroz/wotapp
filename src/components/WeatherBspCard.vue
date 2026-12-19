<template>
  <div>
    <!-- Parametry oceny -->
    <div class="row q-col-gutter-sm q-mb-sm">
      <div class="col-6 col-md-3">
        <q-select v-model="hourFrom" :options="HOURS" label="Godzina od" outlined dense emit-value map-options />
      </div>
      <div class="col-6 col-md-3">
        <q-select v-model="hourTo" :options="HOURS" label="Godzina do" outlined dense emit-value map-options />
      </div>
      <div class="col-6 col-md-3">
        <q-input v-model.number="droneWeight" type="number" min="50" max="25000" label="Masa drona [g]" outlined dense />
      </div>
      <div class="col-6 col-md-3">
        <q-input
          v-model.number="customWind" type="number" min="1" max="30" step="0.5"
          label="Limit wiatru [m/s]" outlined dense clearable
        />
      </div>
    </div>
    <q-select
      :model-value="pickedModel"
      :options="DRONE_MODELS"
      :option-label="m => `${m.name} · ${m.g} g · ${fmt1(m.wind)} m/s`"
      label="Model BSP — limit wg specyfikacji DJI"
      outlined dense clearable
      class="q-mb-sm"
      @update:model-value="onPickModel"
    />
    <div class="text-caption sig-muted q-mb-xs">lub klasa UE (analiza dla górnej granicy masy klasy — szacunek):</div>
    <div class="row q-gutter-xs q-mb-sm">
      <q-chip
        v-for="c in DRONE_CLASSES" :key="c.label"
        clickable dense outline :color="!pickedModel && droneWeight === c.g ? 'primary' : 'grey-6'"
        @click="droneWeight = c.g; pickedModel = null; customWind = null"
      >{{ c.label }}</q-chip>
    </div>
    <div class="text-caption sig-muted q-mb-md">
      <q-icon name="flight" size="xs" class="q-mr-xs" />
      Analiza dla: <b>{{ droneTier.label }}</b> — limit wiatru średniego {{ fmt1(droneTier.wind) }} m/s,
      porywów {{ fmt1(droneTier.gust) }} m/s ({{ droneTier.src }}). Limit z instrukcji BSP nadpisuje model/klasę.
    </div>

    <div class="row items-center q-gutter-sm q-mb-xs">
      <span class="text-caption sig-muted">Model prognozy:</span>
      <q-btn-toggle
        v-model="modelPref" :options="MODEL_CHOICES.map(c => ({ label: c.label, value: c.value }))"
        no-caps unelevated dense rounded toggle-color="primary" color="grey-3" text-color="grey-9" class="model-toggle"
      />
      <q-icon name="info" color="primary" size="18px" class="cursor-pointer">
        <q-tooltip max-width="300px">
          <div v-for="c in MODEL_CHOICES" :key="c.value" class="q-mb-xs"><b>{{ c.label }}</b> — {{ c.hint }}</div>
          Gdy model nie obejmuje całego okna, używany jest kolejny (HARMONIE → ARPEGE → ICON).
        </q-tooltip>
      </q-icon>
    </div>
    <div class="text-caption sig-muted q-mb-md">{{ modelChoice.hint }}</div>

    <div class="row items-center q-gutter-sm q-mb-md">
      <q-btn color="primary" icon="flight_takeoff" label="Oceń warunki lotu" no-caps unelevated :loading="loading" @click="assess" />
      <q-btn
        v-if="result" flat round dense icon="refresh" color="primary"
        :loading="loading" @click="assess" aria-label="Odśwież dane"
      >
        <q-tooltip>Odśwież dane dla tego samego zestawu</q-tooltip>
      </q-btn>
      <q-btn
        v-if="result" flat round dense icon="picture_as_pdf" color="primary"
        @click="openPdfDialog" aria-label="Zapisz do PDF"
      >
        <q-tooltip>Zapisz ocenę do PDF</q-tooltip>
      </q-btn>
      <span v-if="result && lastUpdate" class="text-caption sig-muted">aktualizacja: {{ lastUpdate }}</span>
    </div>

    <template v-if="result">
      <!-- Punkt i źródło danych -->
      <q-card flat bordered class="soft-card q-mb-md">
        <q-item>
          <q-item-section avatar>
            <q-avatar color="primary" text-color="white" icon="place" />
          </q-item-section>
          <q-item-section>
            <q-item-label class="text-weight-bold">{{ result.placeLabel }}</q-item-label>
            <q-item-label caption>
              {{ result.lat.toFixed(4) }}°N, {{ result.lon.toFixed(4) }}°E · teren węzła modelu {{ Math.round(result.elevation) }} m n.p.m.
            </q-item-label>
          </q-item-section>
        </q-item>
        <q-separator inset />
        <q-card-section class="q-py-sm">
          <div class="row q-gutter-xs items-center">
            <q-chip dense square color="blue-grey-7" text-color="white" icon="hub">
              {{ result.model.name }} ({{ result.model.provider }})
            </q-chip>
            <q-chip dense square outline color="blue-grey-7" icon="grid_on">siatka {{ result.model.grid }}</q-chip>
            <q-chip dense square outline color="blue-grey-7" icon="schedule">krok 1 h</q-chip>
            <q-chip dense square outline color="blue-grey-7" icon="height">
              poziomy natywne: {{ result.model.wind.join(', ') }} m
            </q-chip>
          </div>
          <div v-if="result.compareNames.length" class="text-caption sig-muted q-mt-xs">
            <q-icon name="compare_arrows" size="14px" /> Porównanie przy wysokościach (wartości natywne): {{ result.compareNames.join(', ') }}
          </div>
          <div v-if="result.modelNote" class="text-caption sig-muted q-mt-xs">{{ result.modelNote }}</div>
        </q-card-section>
      </q-card>

      <!-- Werdykt -->
      <q-banner :class="['verdict', 'q-mb-md', result.verdict.cls]" rounded>
        <template #avatar><q-icon :name="result.verdict.icon" size="md" /></template>
        <div class="text-h6 text-weight-bold">{{ result.verdict.label }}</div>
        <div
          v-for="(r, i) in result.verdict.reasons" :key="i"
          class="text-body2" :class="r.level === 'no' ? 'text-weight-bold' : 'sig-muted'"
        >• {{ r.text }}</div>
        <div v-if="!result.verdict.reasons.length" class="text-body2">Brak istotnych zagrożeń w wybranym oknie.</div>
      </q-banner>

      <!-- Profil pionowy -->
      <div class="row items-end q-col-gutter-sm q-mb-sm">
        <div class="col-12 col-sm">
          <div class="text-subtitle1 text-weight-bold">
            Profil pionowy — {{ profileHour ? `godz. ${profileHour}` : `całe okno ${hourFrom}:00–${hourTo}:00` }}
          </div>
          <div class="text-caption sig-muted">
            Wysokość nad terenem (m AGL), od góry jak na wysokościomierzu.
            {{ profileHour ? `Wartości o ${profileHour}.` : 'Średnia i maksimum z całego okna; w nawiasie godzina maksimum.' }}
          </div>
        </div>
        <div class="col-12 col-sm-auto row items-center no-wrap hour-picker">
          <q-btn
            flat round dense icon="chevron_left" color="primary" :disable="!canStepHour(-1)"
            aria-label="Poprzednia godzina" @click="stepHour(-1)"
          />
          <q-select
            v-model="profileHour" :options="profileHourOptions" emit-value map-options
            outlined dense options-dense label="Pokaż profil dla" class="col hour-select"
          >
            <template #prepend><q-icon name="schedule" /></template>
          </q-select>
          <q-btn
            flat round dense icon="chevron_right" color="primary" :disable="!canStepHour(1)"
            aria-label="Następna godzina" @click="stepHour(1)"
          />
        </div>
      </div>

      <q-expansion-item
        dense dense-toggle icon="help_outline" :label="$q.screen.xs ? 'Jak czytać profil' : 'Jak czytać profil — jednostki, źródło, metoda'"
        header-class="text-primary" class="help-exp q-mb-sm"
      >
        <q-card flat class="q-pa-sm text-body2">
          <ul class="help-list">
            <li><b>Wiatr</b> — prędkość średnia i maksymalna w oknie, w <b>m/s</b> (1 m/s ≈ 3,6 km/h). Kierunek = <b>skąd wieje</b> (róża 16 kierunków + stopnie); strzałka pokazuje, dokąd wieje.</li>
            <li><b>Temperatura</b> powietrza na danej wysokości w <b>°C</b> — średnia, w nawiasie min…maks.</li>
            <li><b>Gradient temperatury</b> w <b>°C/100 m</b>. Atmosfera standardowa: −0,65 °C/100 m. Wzrost temperatury w warstwie o ≥ 0,3 °C = <b>inwersja</b> (cieplej wyżej): stabilna warstwa, ryzyko mgły, smogu i nagłej zmiany wiatru na jej granicy.</li>
            <li><b>Uskok wiatru</b> — największa w oknie zmiana wektora wiatru w warstwie między sąsiednimi natywnymi poziomami modelu, w <b>m/s</b>. ≥ {{ SHEAR_WARN }} m/s = umiarkowany, ≥ {{ SHEAR_STRONG }} m/s = silny (progi praktyczne dla małych BSP). <b>Skręt</b> = zmiana kierunku w tej warstwie, w stopniach.</li>
            <li><b>Chmury / mgła</b> — szacunek: podstawa chmur ≈ 125 m × (T − Td) przy gruncie (formuła Espy'ego), liczony tylko gdy zachmurzenie niskie ≥ {{ LOW_CLOUD_MIN }}%. Oznacza ryzyko utraty VLOS.</li>
            <li><b>Oblodzenie</b> — lód osadza się z przechłodzonej wody. <b>Ryzyko</b>: temperatura ≤ +1 °C i chmura (szacunek), mgła, opad lub marznący opad. <b>Możliwe</b>: mróz i wilgotność ≥ {{ RIME_RH }} % (szadź). <b>Niskie</b>: mróz w suchym powietrzu. <b>Brak</b>: temperatura powyżej +1 °C.</li>
            <li><b>Porównanie modeli</b> — przy każdej wysokości wartości wiatru z modeli, które liczą ją <b>natywnie</b> (ARPEGE, HARMONIE, ICON, GEM). Modeli nie sklejamy w jeden profil, bo różnią się między sobą średnio o 1–2 m/s. <b>Rozrzut</b> = różnica między najsilniejszym a najsłabszym modelem; ≥ {{ SPREAD_WARN }} m/s oznacza niepewną prognozę. Ocena limitu (procent, kolor) bierze <b>najwyższą</b> wartość z wybranego modelu i porównania.</li>
            <li><b>Poryw</b> — najsilniejszy krótki (kilkusekundowy) podmuch w ciągu <b>poprzedzającej godziny</b>, w m/s. Modele liczą go <b>tylko na wysokości 10 m nad gruntem</b>. Wyżej porywy są zwykle silniejsze — nie są szacowane.</li>
            <li><b>Krok czasowy</b> — dane są <b>godzinowe</b>. Wiatr i temperatura = wartość o pełnej godzinie; poryw i opad = maksimum/suma z godziny poprzedzającej. Modele obejmujące Polskę nie podają danych 10–20-minutowych (dane 15-min są liczone tylko dla Francji i Niemiec).</li>
          </ul>
          <q-separator class="q-my-sm" />
          <div class="text-weight-medium q-mb-xs">Skąd są wartości</div>
          <div class="row q-gutter-xs q-mb-xs">
            <q-chip dense square color="positive" text-color="white" icon="verified">dane modelu</q-chip>
            <span class="sig-muted self-center">— poziom liczony bezpośrednio przez model {{ result.model.name }}.</span>
          </div>
          <div class="row q-gutter-xs q-mb-xs">
            <q-chip dense square color="amber-8" text-color="white" icon="functions">interpolacja log.</q-chip>
            <span class="sig-muted self-center">— poziomu brak w modelu; wartość wyliczona z dwóch sąsiednich poziomów natywnych tego samego modelu i tej samej godziny, w skali logarytmicznej wysokości (profil wiatru przy gruncie). Kierunek z interpolacji składowych wektora, temperatura liniowo. Nigdy nie ekstrapolujemy.</span>
          </div>
          <div class="row q-gutter-xs">
            <q-chip dense square color="grey-6" text-color="white" icon="block">brak danych</q-chip>
            <span class="sig-muted self-center">— poziom poza zakresem modelu; nie zgadujemy wartości.</span>
          </div>
          <div class="text-caption sig-muted q-mt-sm">
            Interpolacja jest najmniej pewna w nocy i przy inwersji (możliwy niskopoziomowy prąd strumieniowy) — wtedy
            uwzględniaj wyższą z wartości sąsiednich poziomów, podaną przy danej wysokości.
          </div>
        </q-card>
      </q-expansion-item>

      <q-list bordered separator class="profile-list q-mb-md">
        <q-item v-for="row in profileDesc" :key="row.height" class="profile-item" :class="'pi--' + row.state">
          <q-item-section avatar top class="pi-avatar">
            <q-avatar rounded :size="$q.screen.xs ? '44px' : '52px'" :color="stateColor(row.state)" text-color="white" class="height-avatar">
              <div class="column items-center">
                <span class="ha-num">{{ row.height }}</span>
                <span class="ha-unit">m AGL</span>
              </div>
            </q-avatar>
          </q-item-section>

          <q-item-section class="pi-main">
            <template v-if="row.avg != null">
              <div class="pi-head">
                <span class="pi-speed">{{ fmt1(row.avg) }} m/s</span>
                <span v-if="profileHour" class="sig-muted">o {{ profileHour }}</span>
                <span v-else class="sig-muted">śr. · maks. <b>{{ fmt1(row.max) }}</b> (o {{ row.maxTime }})</span>
                <q-badge
                  v-if="$q.screen.xs" class="pi-badge" :color="stateColor(row.state)"
                  :label="`${row.pct}% · ${stateLabel(row.state)}`"
                />
              </div>
              <div class="pi-readings">
                <span class="pi-reading">
                  <q-icon
                    name="navigation" size="16px" color="primary"
                    :style="{ transform: `rotate(${(row.dirDeg ?? 0) + 180}deg)` }"
                  />
                  z <b>{{ row.dir }}</b>
                  <span v-if="row.dirDeg != null" class="sig-muted">{{ row.dirDeg }}°</span>
                  <q-tooltip>Kierunek, z którego wieje{{ profileHour ? '' : ' (średnia wektorowa w oknie)' }}. Strzałka pokazuje, dokąd wieje.</q-tooltip>
                </span>
                <span v-if="row.tempAvg != null" class="pi-reading">
                  <q-icon name="device_thermostat" size="16px" color="deep-orange-5" />
                  <b>{{ fmt1(row.tempAvg) }} °C</b>
                  <span v-if="!profileHour" class="sig-muted">{{ fmt1(row.tempMin) }}…{{ fmt1(row.tempMax) }}</span>
                </span>
                <span v-if="row.lapse != null" class="pi-reading sig-muted">
                  <q-icon name="trending_up" size="16px" />
                  {{ fmtSigned(row.lapse) }} °C/100 m
                  <q-tooltip>{{ profileHour ? 'Gradient' : 'Średni gradient' }} temperatury w warstwie {{ row.tempLayer }} m. Wartość dodatnia = cieplej wyżej (inwersja).</q-tooltip>
                </span>
              </div>
              <div v-if="row.cmpModels.length" class="pi-models">
                <span class="sig-muted">Modele{{ profileHour ? '' : ' (maks.)' }}:</span>
                <span
                  v-for="m in row.cmpModels" :key="m.name" class="pi-model"
                  :class="{ 'pi-model--top': row.cmpModels.length > 1 && m.name === row.effModel }"
                >{{ m.name }} <b>{{ fmt1(m.max) }}</b></span>
                <span v-if="row.spreadMax != null && row.cmpModels.length > 1" class="sig-muted text-no-wrap">· rozrzut {{ fmt1(row.spreadMax) }} m/s</span>
              </div>
              <div v-else class="pi-models sig-muted">Żaden model nie liczy {{ row.height }} m natywnie — tylko interpolacja.</div>
              <div v-if="row.src.kind === 'interp'" class="pi-neighbours sig-muted">
                Poziomy modelu{{ profileHour ? '' : ' (maks.)' }}:
                <span class="text-no-wrap">{{ row.src.lo }} m → {{ fmt1(row.neighbourMax.lo) }} m/s</span>,
                <span class="text-no-wrap">{{ row.src.hi }} m → {{ fmt1(row.neighbourMax.hi) }} m/s</span>
              </div>
            </template>
            <div v-else class="sig-muted">
              Model {{ result.model.name }} nie liczy wiatru na tej wysokości (najwyższy poziom: {{ Math.max(...result.model.wind) }} m).
              Wartość nie jest szacowana.
            </div>

            <div class="pi-chips">
              <q-chip
                dense square text-color="white" :color="srcColor(row.src.kind)" :icon="srcIcon(row.src.kind)" class="pi-chip"
              >
                {{ srcLabel(row.src) }}
                <q-tooltip v-if="row.src.kind === 'interp'">
                  Wartość wyliczona z poziomów {{ row.src.lo }} m i {{ row.src.hi }} m modelu {{ result.model.name }}
                </q-tooltip>
              </q-chip>
              <q-chip
                v-for="f in row.flags" :key="f.key" dense square
                :color="f.color" text-color="white" :icon="f.icon" class="pi-chip"
              >
                {{ f.label }}
                <q-tooltip max-width="280px">{{ f.tip }}</q-tooltip>
              </q-chip>
            </div>
          </q-item-section>

          <q-item-section v-if="!$q.screen.xs" side top class="items-center">
            <q-circular-progress
              v-if="row.max != null"
              show-value
              :value="Math.min(row.pct, 100)"
              size="54px" :thickness="0.18"
              :color="stateColor(row.state)" track-color="grey-3"
              class="text-weight-bold"
            >
              <span class="pct-label">{{ row.pct }}%</span>
            </q-circular-progress>
            <q-tooltip v-if="row.max != null">
              {{ profileHour ? `Wiatr o ${profileHour}` : 'Maks. wiatr w oknie' }} {{ fmt1(row.max) }} m/s = {{ row.pct }}% limitu {{ fmt1(result.tierWind) }} m/s
            </q-tooltip>
            <q-badge v-if="row.max != null" class="q-mt-xs" :color="stateColor(row.state)" :label="stateLabel(row.state)" />
          </q-item-section>
        </q-item>
      </q-list>

      <!-- Porywy i warstwa przyziemna -->
      <div class="row q-col-gutter-sm q-mb-md">
        <div class="col-12 col-sm-6">
          <q-card flat bordered class="soft-card full-height">
            <q-item>
              <q-item-section avatar>
                <q-avatar :color="stateColor(result.gust.state)" text-color="white" icon="air" />
              </q-item-section>
              <q-item-section>
                <q-item-label caption>Najsilniejszy poryw w oknie (wys. 10 m AGL)</q-item-label>
                <q-item-label class="text-h6 text-weight-bold">{{ fmt1(result.gust.max) }} m/s</q-item-label>
                <q-item-label caption>
                  limit {{ fmt1(result.tierGust) }} m/s<template v-if="result.gust.time"> · najsilniejszy o {{ result.gust.time }}</template>
                </q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-badge :color="stateColor(result.gust.state)" :label="stateLabel(result.gust.state)" />
              </q-item-section>
            </q-item>
          </q-card>
        </div>
        <div class="col-12 col-sm-6">
          <q-card flat bordered class="soft-card full-height">
            <q-item>
              <q-item-section avatar>
                <q-avatar color="blue-grey-6" text-color="white" icon="cloud" />
              </q-item-section>
              <q-item-section>
                <q-item-label caption>Podstawa chmur (szacunek) — najniższa w oknie</q-item-label>
                <q-item-label class="text-h6 text-weight-bold">
                  {{ result.cloudBaseMin != null ? `~${result.cloudBaseMin} m AGL` : 'brak niskich chmur' }}
                </q-item-label>
                <q-item-label caption>125 m × (T − Td), gdy zachmurzenie niskie ≥ {{ LOW_CLOUD_MIN }}%</q-item-label>
              </q-item-section>
            </q-item>
          </q-card>
        </div>
      </div>

      <!-- Siatka godzina × wysokość -->
      <div class="text-subtitle1 text-weight-bold">Wiatr godzina po godzinie</div>
      <div class="text-caption sig-muted q-mb-xs">
        Wartości w <b>m/s</b> o pełnej godzinie (poryw = maks. z poprzedzającej godziny), strzałka = dokąd wieje. Tło: <span class="legend-warn">bursztyn</span> &gt; 80% limitu,
        <span class="legend-no">czerwone</span> &gt; limit. Kolumny pochylone (<i>kursywa</i>) = interpolacja,
        „—” = brak danych modelu. Kliknij wiersz, aby zobaczyć szczegóły.
      </div>
      <q-markup-table flat bordered dense separator="cell" class="hour-table q-mb-md">
        <thead>
          <tr>
            <th class="text-left">Godz.</th>
            <th v-for="(z, zi) in DISPLAY_HEIGHTS" :key="z" :class="{ 'th-interp': result.srcByHeight[zi].kind !== 'native' }">
              {{ z }} m
            </th>
            <th>Poryw<div class="th-sub">wys. 10 m</div></th>
            <th>Pogoda</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in result.hourGrid" :key="row.time" class="cursor-pointer" @click="slotDetail = row">
            <td class="text-weight-bold">{{ row.time }}</td>
            <td
              v-for="(c, ci) in row.cells" :key="ci"
              class="text-center" :class="[c.cls, { 'td-interp': result.srcByHeight[ci].kind === 'interp' }]"
            >
              <template v-if="c.s != null">
                <span class="cell-val">{{ fmt1(c.s) }}</span>
                <q-icon
                  name="navigation" size="12px" class="q-ml-xs"
                  :style="{ transform: `rotate(${(c.d ?? 0) + 180}deg)` }"
                />
              </template>
              <span v-else class="sig-muted">—</span>
            </td>
            <td class="text-center" :class="row.gustCls">{{ fmt1(row.gust) }}</td>
            <td class="text-center">
              <q-icon :name="wxIcon(row)" size="18px" :color="wxIconColor(row)">
                <q-tooltip>{{ wxDesc(row.code) }}<template v-if="row.pr > 0"> · opad {{ fmt1(row.pr) }} mm</template></q-tooltip>
              </q-icon>
            </td>
          </tr>
        </tbody>
      </q-markup-table>

      <!-- Kluczowe parametry -->
      <div class="text-subtitle1 text-weight-bold q-mb-xs">Parametry przy gruncie i ogólne</div>
      <div class="stat-grid q-mb-md">
        <q-card v-for="s in result.stats" :key="s.label" flat bordered class="soft-card stat-card">
          <div class="stat-head">
            <q-icon :name="s.icon" size="18px" color="primary" />
            <span class="stat-label">{{ s.label }}</span>
            <q-btn
              v-if="s.note" flat round dense size="xs" icon="info" color="primary" class="stat-info"
              :aria-label="`Wyjaśnienie: ${s.label}`"
            >
              <q-popup-proxy :breakpoint="600">
                <q-banner dense class="stat-note-pop">
                  <div class="text-weight-bold q-mb-xs">{{ s.label }}</div>
                  {{ s.note }}
                </q-banner>
              </q-popup-proxy>
            </q-btn>
          </div>
          <div class="stat-value">{{ s.value }}</div>
          <div class="stat-src sig-muted">{{ s.src || '' }}</div>
        </q-card>
      </div>

      <!-- Rady praktyczne -->
      <q-card flat bordered class="soft-card q-mb-md">
        <q-card-section class="q-pb-none">
          <div class="text-subtitle1 text-weight-bold text-primary">Rady praktyczne</div>
        </q-card-section>
        <q-card-section class="row q-col-gutter-md">
          <div class="col-12 col-sm-6">
            <div class="text-caption sig-muted q-mb-xs">Dla pilota</div>
            <q-list dense>
              <q-item v-for="(a, i) in result.advice.pilot" :key="'p' + i" class="q-px-none">
                <q-item-section avatar class="advice-ico"><q-icon name="person" size="16px" color="primary" /></q-item-section>
                <q-item-section>{{ a }}</q-item-section>
              </q-item>
            </q-list>
          </div>
          <div class="col-12 col-sm-6">
            <div class="text-caption sig-muted q-mb-xs">Sprzęt</div>
            <q-list dense>
              <q-item v-for="(a, i) in result.advice.gear" :key="'g' + i" class="q-px-none">
                <q-item-section avatar class="advice-ico"><q-icon name="build" size="16px" color="primary" /></q-item-section>
                <q-item-section>{{ a }}</q-item-section>
              </q-item>
            </q-list>
          </div>
        </q-card-section>
      </q-card>
      <div class="text-caption sig-muted q-mb-md">Okno: {{ result.wxSummary }}</div>
    </template>

    <!-- Szczegóły godziny -->
    <q-dialog :model-value="!!slotDetail" @update:model-value="slotDetail = null">
      <q-card v-if="slotDetail" class="detail-card">
        <q-card-section class="row items-center q-pb-sm">
          <q-icon name="schedule" color="primary" size="sm" class="q-mr-sm" />
          <div class="text-subtitle1 text-weight-bold">Godzina {{ slotDetail.time }}</div>
          <q-space />
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>
        <q-card-section class="q-pt-none">
          <q-btn
            outline dense no-caps color="primary" icon="vertical_align_top" class="q-mb-sm full-width-xs"
            :label="`Pokaż profil dla ${slotDetail.time}`"
            @click="showHourProfile(slotDetail.time)"
          />
          <div class="text-caption sig-muted q-mb-xs">
            Wartości o {{ slotDetail.time }}. <b>Dotknij wiersza</b>, aby zobaczyć szczegóły dla tej wysokości.
          </div>
          <q-markup-table flat dense bordered class="detail-table">
            <thead>
              <tr>
                <th class="text-left">Wys.</th>
                <th>Wiatr<div class="th-sub">m/s</div></th>
                <th>Skąd</th>
                <th>Temp.<div class="th-sub">°C</div></th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="c in [...slotDetail.cells].reverse()" :key="c.z"
                class="cursor-pointer"
                :class="{ 'tr-interp': c.src.kind === 'interp', 'tr-active': c.z === detailHeight }"
                :aria-selected="c.z === detailHeight"
                @click="detailHeight = c.z"
              >
                <td class="text-left text-no-wrap">
                  {{ c.z }} m
                  <q-icon v-if="c.src.kind === 'interp'" name="functions" color="amber-8" size="14px">
                    <q-tooltip>{{ srcLabel(c.src) }}</q-tooltip>
                  </q-icon>
                  <q-icon v-else-if="c.src.kind === 'native'" name="verified" color="positive" size="14px">
                    <q-tooltip>dane modelu</q-tooltip>
                  </q-icon>
                </td>
                <td class="text-center" :class="c.cls">{{ fmt1(c.s) }}</td>
                <td class="text-center text-no-wrap">
                  <template v-if="c.d != null">{{ dirName(c.d) }} <span class="sig-muted">{{ Math.round(c.d) }}°</span></template>
                  <template v-else>—</template>
                </td>
                <td class="text-center">{{ fmt1(c.t) }}</td>
              </tr>
            </tbody>
          </q-markup-table>
          <div class="row items-center q-gutter-x-md text-caption sig-muted q-mt-xs">
            <span class="row items-center no-wrap"><q-icon name="verified" color="positive" size="14px" class="q-mr-xs" />dane modelu</span>
            <span class="row items-center no-wrap"><q-icon name="functions" color="amber-8" size="14px" class="q-mr-xs" />interpolacja log. (kursywa)</span>
          </div>
          <q-card v-if="detailSel" flat bordered class="height-detail q-mt-sm">
            <q-card-section class="row items-center no-wrap q-py-sm">
              <q-avatar rounded size="40px" :color="stateColor(detailSel.p.state)" text-color="white" class="height-avatar q-mr-sm">
                <div class="column items-center">
                  <span class="ha-num">{{ detailSel.z }}</span>
                  <span class="ha-unit">m AGL</span>
                </div>
              </q-avatar>
              <div class="col">
                <div class="text-subtitle2 text-weight-bold">Szczegóły dla {{ detailSel.z }} m</div>
                <div class="text-caption sig-muted">godz. {{ slotDetail.time }} · {{ srcLabel(detailSel.p.src) }}</div>
              </div>
              <q-badge
                v-if="detailSel.p.avg != null" :color="stateColor(detailSel.p.state)"
                :label="`${detailSel.p.pct}% limitu`"
              />
            </q-card-section>
            <q-separator />
            <div v-if="detailSel.p.avg == null" class="q-pa-md sig-muted">
              Model {{ result.model.name }} nie liczy wiatru na tej wysokości — brak danych, wartości nie są szacowane.
            </div>
            <q-list v-else dense class="q-py-xs">
              <q-item>
                <q-item-section avatar><q-icon name="air" color="primary" /></q-item-section>
                <q-item-section>
                  <q-item-label>Wiatr</q-item-label>
                  <q-item-label caption>z {{ detailSel.p.dir }} ({{ detailSel.p.dirDeg }}°) · {{ fmt1(detailSel.p.avg * 3.6) }} km/h</q-item-label>
                </q-item-section>
                <q-item-section side class="text-weight-bold">{{ fmt1(detailSel.p.avg) }} m/s</q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar><q-icon name="storm" :color="detailSel.gustModel ? stateColor(detailSel.gustState) : 'grey-5'" /></q-item-section>
                <q-item-section>
                  <q-item-label>Poryw</q-item-label>
                  <q-item-label caption>
                    <template v-if="detailSel.gustModel">dane modelu · najsilniejszy podmuch {{ prevHour(slotDetail.time) }}–{{ slotDetail.time }}</template>
                    <template v-else>model podaje porywy tylko dla 10 m — na tej wysokości brak danych</template>
                  </q-item-label>
                </q-item-section>
                <q-item-section side :class="{ 'text-weight-bold': detailSel.gustModel }">
                  {{ detailSel.gustModel && detailSel.gust != null ? `${fmt1(detailSel.gust)} m/s` : '—' }}
                </q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar><q-icon name="device_thermostat" color="deep-orange-5" /></q-item-section>
                <q-item-section>
                  <q-item-label>Temperatura</q-item-label>
                  <q-item-label v-if="detailSel.p.lapse != null" caption>
                    gradient {{ fmtSigned(detailSel.p.lapse) }} °C/100 m w warstwie {{ detailSel.p.tempLayer }} m
                    <template v-if="detailSel.p.flags.some(f => f.key === 'inv')"> — inwersja</template>
                  </q-item-label>
                </q-item-section>
                <q-item-section side class="text-weight-bold">{{ fmt1(detailSel.p.tempAvg) }} °C</q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar><q-icon name="compare_arrows" color="primary" /></q-item-section>
                <q-item-section>
                  <q-item-label>Porównanie modeli</q-item-label>
                  <q-item-label caption>
                    <template v-if="detailSel.p.cmpModels.length">
                      <span
                        v-for="m in detailSel.p.cmpModels" :key="m.name" class="pi-model q-mr-xs"
                        :class="{ 'pi-model--top': detailSel.p.cmpModels.length > 1 && m.name === detailSel.p.effModel }"
                      >{{ m.name }} <b>{{ fmt1(m.max) }}</b></span>
                    </template>
                    <template v-else>żaden model nie liczy tej wysokości natywnie</template>
                  </q-item-label>
                </q-item-section>
                <q-item-section v-if="detailSel.p.spreadMax != null && detailSel.p.cmpModels.length > 1" side>
                  <q-badge :color="detailSel.p.spreadMax >= SPREAD_WARN ? 'warning' : 'blue-grey-5'" :label="`rozrzut ${fmt1(detailSel.p.spreadMax)}`" />
                </q-item-section>
              </q-item>
              <q-item v-if="detailSel.p.shearMax != null">
                <q-item-section avatar><q-icon name="swap_vert" color="blue-grey-6" /></q-item-section>
                <q-item-section>
                  <q-item-label>Uskok wiatru</q-item-label>
                  <q-item-label caption>
                    zmiana wektora wiatru w warstwie {{ detailSel.p.shearLayer }} m<template v-if="detailSel.p.turnMax != null">, skręt {{ Math.round(detailSel.p.turnMax) }}°</template>
                  </q-item-label>
                </q-item-section>
                <q-item-section side class="text-weight-bold">{{ fmt1(detailSel.p.shearMax) }} m/s</q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar><q-icon name="cloud" color="blue-grey-6" /></q-item-section>
                <q-item-section>
                  <q-item-label>Chmury (szacunek)</q-item-label>
                  <q-item-label caption>podstawa chmur {{ slotDetail.cloudBase != null ? `~${slotDetail.cloudBase} m AGL` : '— brak niskich chmur' }}</q-item-label>
                </q-item-section>
                <q-item-section side>
                  <q-badge :color="detailSel.inCloud ? 'deep-orange-6' : 'positive'" :label="detailSel.inCloud ? 'możliwa chmura' : 'poniżej chmur'" />
                </q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar><q-icon name="ac_unit" :color="detailSel.icing.color" /></q-item-section>
                <q-item-section>
                  <q-item-label>Oblodzenie</q-item-label>
                  <q-item-label caption>{{ detailSel.icing.why }}</q-item-label>
                </q-item-section>
                <q-item-section side>
                  <q-badge :color="detailSel.icing.color" :label="detailSel.icing.label" />
                </q-item-section>
              </q-item>
            </q-list>
            <div v-if="detailSel.p.flags.length" class="pi-chips q-px-md q-pb-sm">
              <q-chip
                v-for="f in detailSel.p.flags" :key="f.key" dense square
                :color="f.color" text-color="white" :icon="f.icon" class="pi-chip"
              >
                {{ f.label }}
                <q-tooltip max-width="280px">{{ f.tip }}</q-tooltip>
              </q-chip>
            </div>
          </q-card>

          <div class="text-caption text-weight-medium sig-muted q-mt-md q-mb-xs">Cała godzina (niezależnie od wysokości)</div>
          <q-list dense bordered separator class="rounded-borders">
            <q-item>
              <q-item-section avatar><q-icon name="umbrella" color="blue-6" /></q-item-section>
              <q-item-section>
                <q-item-label>Opad</q-item-label>
                <q-item-label caption>suma {{ prevHour(slotDetail.time) }}–{{ slotDetail.time }}</q-item-label>
              </q-item-section>
              <q-item-section side>{{ fmt1(slotDetail.pr) }} mm</q-item-section>
            </q-item>
            <q-item>
              <q-item-section avatar><q-icon name="visibility" color="blue-grey-6" /></q-item-section>
              <q-item-section>Widzialność</q-item-section>
              <q-item-section side>{{ slotDetail.vis != null ? fmtVis(slotDetail.vis) + (slotDetail.vis < 1000 ? ' — mgła' : '') : '—' }}</q-item-section>
            </q-item>
            <q-item>
              <q-item-section avatar><q-icon :name="wxIcon(slotDetail)" :color="wxIconColor(slotDetail)" /></q-item-section>
              <q-item-section>Warunki</q-item-section>
              <q-item-section side>{{ wxDesc(slotDetail.code) }}</q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- PDF -->
    <q-dialog v-model="pdfDlg">
      <q-card style="min-width: 300px; max-width: 92vw">
        <q-card-section class="row items-center q-pb-sm">
          <div class="text-subtitle1 text-weight-bold">Zapisz ocenę do PDF</div>
          <q-space />
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>
        <q-card-section class="q-pt-none">
          <q-option-group v-model="pdfSections" :options="PDF_SECTIONS" type="checkbox" dense class="q-mb-sm" />
          <div v-if="pdfSections.includes('grid') && result">
            <div class="text-caption sig-muted q-mb-xs">Godziny w tabeli:</div>
            <div class="row q-gutter-xs">
              <q-chip
                v-for="h in pdfHourList" :key="h" clickable dense outline
                :color="pdfHours.includes(h) ? 'primary' : 'grey-6'"
                @click="togglePdfHour(h)"
              >{{ h }}</q-chip>
            </div>
            <div class="row q-gutter-xs q-mt-xs">
              <q-btn flat dense no-caps size="sm" label="wszystkie" @click="pdfHours = [...pdfHourList]" />
              <q-btn flat dense no-caps size="sm" label="żadna" @click="pdfHours = []" />
            </div>
          </div>
        </q-card-section>
        <q-card-actions align="right">
          <q-btn color="primary" icon="picture_as_pdf" label="Generuj PDF" no-caps unelevated @click="generatePdf" />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useQuasar } from 'quasar'
import axios from 'axios'
import JsPDF from 'jspdf'
import autoTable from 'jspdf-autotable'
import { robotoRegularB64, robotoBoldB64 } from 'src/assets/fonts/roboto-pdf'

const props = defineProps({
  // Punkt wybrany w LocationSearch: { lat, lon, label, source }
  point: { type: Object, default: null },
  // Funkcja rodzica: wyszukuje punkt z wpisanego tekstu, gdy nie został jeszcze wybrany
  ensurePoint: { type: Function, default: null },
  date: { type: String, required: true }
})

const $q = useQuasar()
const HOURS = Array.from({ length: 25 }, (_, i) => ({ label: `${i}:00`, value: i }))
// Rzeczywiste masy startowe i oficjalne limity wiatru (m/s) wg specyfikacji DJI (dji.com, stan 12.2026),
// posortowane wg masy. Dla serii Enterprise (Mavic 3E/3T, Matrice) DJI podaje limit
// „podczas startu i lądowania”. Masy z akumulatorem standardowym (bez Plus / akcesoriów).
const DRONE_MODELS = [
  { g: 135, name: 'DJI Neo', wind: 8 },
  { g: 151, name: 'DJI Neo 2', wind: 10.7 },
  { g: 249, name: 'DJI Flip', wind: 10.7 },
  { g: 249, name: 'DJI Lito 1', wind: 10.7 },
  { g: 249, name: 'DJI Lito X1', wind: 10.7 },
  { g: 249, name: 'DJI Mini 4 Pro', wind: 10.7 },
  { g: 249.9, name: 'DJI Mini 5 Pro', wind: 12 },
  { g: 377, name: 'DJI Avata 2', wind: 10.7 },
  { g: 455, name: 'DJI Avata 360', wind: 10.7 },
  { g: 720, name: 'DJI Air 3', wind: 12 },
  { g: 724, name: 'DJI Air 3S', wind: 12 },
  { g: 895, name: 'DJI Mavic 3', wind: 12 },
  { g: 920, name: 'DJI Mavic 3T (Enterprise)', wind: 12 },
  { g: 963, name: 'DJI Mavic 3 Pro', wind: 12 },
  { g: 1063, name: 'DJI Mavic 4 Pro', wind: 12 },
  { g: 1219, name: 'DJI Matrice 4T / 4E', wind: 12 },
  { g: 2239, name: 'DJI Matrice 5T', wind: 12 },
  { g: 3770, name: 'DJI Matrice 30T', wind: 12 },
  { g: 4310, name: 'DJI Inspire 3', wind: 12 },
  { g: 6470, name: 'DJI Matrice 350 RTK', wind: 12 },
  { g: 9740, name: 'DJI Matrice 400', wind: 12 }
]
// Klasy UE (kategorie otwarte): C0 <250 g, C1 <900 g, C2 <4 kg, C3/C4 <25 kg
const DRONE_CLASSES = [
  { g: 249, label: 'C0 <250 g' },
  { g: 899, label: 'C1 <900 g' },
  { g: 3999, label: 'C2 <4 kg' },
  { g: 24999, label: 'C3/C4 <25 kg' }
]

// ---------------------------------------------------------------------------
// Źródło profilu pionowego.
// Używamy JEDNEGO modelu dla całego profilu (bez `best_match`, który potrafi
// składać różne wysokości z różnych modeli) i pobieramy wyłącznie poziomy,
// które model liczy natywnie wg dokumentacji Open-Meteo (zasięg sprawdzony dla całej Polski):
//  - HARMONIE-AROME DINI (DMI, 2 km): wiatr 10/50/100/150/250 m, temp. 2/50/100/150/250 m, ~2,5 dnia,
//  - ARPEGE Europe (Météo-France, 0,1°): wiatr i temp. 10/20/50/100/150/200 m, ~4 dni,
//  - ICON (DWD; ICON-EU 6,5 km, dalej Global 13 km): 10/80/120/180 m, ~7 dni.
// Poziomy pośrednie (Open-Meteo zwraca np. 80 m dla ARPEGE) NIE są natywne —
// nie pobieramy ich; liczymy własną, jawnie oznaczoną interpolację.
// ---------------------------------------------------------------------------
const DISPLAY_HEIGHTS = [10, 20, 40, 60, 80, 100, 120, 200]
const MODELS = {
  harmonie: {
    id: 'dmi_harmonie_arome_europe',
    name: 'HARMONIE-AROME',
    short: 'HARMONIE',
    provider: 'DMI',
    grid: '2 km',
    range: '~2,5 dnia',
    wind: [10, 50, 100, 150, 250],
    temp: [2, 50, 100, 150, 250],
    extraVars: ['visibility']
  },
  arpege: {
    id: 'meteofrance_arpege_europe',
    name: 'ARPEGE Europe',
    short: 'ARPEGE',
    provider: 'Météo-France',
    grid: '~11 km',
    range: '~4 dni',
    wind: [10, 20, 50, 100, 150, 200],
    temp: [2, 20, 50, 100, 150, 200]
  },
  icon: {
    id: 'icon_seamless',
    name: 'ICON',
    short: 'ICON',
    provider: 'DWD',
    grid: '6,5 km (ICON-EU), dalej 13 km',
    range: '~7 dni',
    wind: [10, 80, 120, 180],
    temp: [2, 80, 120, 180]
  },
  // GEM (Kanada) — tylko do porównania: natywny wiatr na 40/80/120 m, których brakuje w ARPEGE/HARMONIE
  gem: {
    id: 'gem_seamless',
    name: 'GEM',
    short: 'GEM',
    provider: 'ECCC (Kanada)',
    grid: '~15 km',
    range: '~10 dni',
    wind: [10, 40, 80, 120],
    temp: [2, 40, 80, 120]
  }
}
// Porównanie modeli przy wysokościach: tylko wartości NATYWNE każdego modelu (bez interpolacji).
// Modeli nie sklejamy w jeden profil — różnią się systematycznie o 1–2 m/s (test 12.2026:
// śr. |Δ| 1,4–1,8 m/s vs błąd interpolacji 0,3–0,4 m/s); pokazujemy je obok siebie, a ocena
// limitu bierze najwyższą wartość (ostrożnie).
const COMPARE_KEYS = ['arpege', 'harmonie', 'icon', 'gem']
const SPREAD_WARN = 3 // m/s — duży rozrzut między modelami = niepewna prognoza
// Wybór użytkownika = model preferowany; gdy nie obejmuje całego okna, kolejne z łańcucha.
const MODEL_CHOICES = [
  {
    value: 'arpege',
    label: 'ARPEGE 11 km',
    hint: 'Więcej poziomów natywnych (10/20/50/100/150/200 m), prognoza do ~4 dni. Siatka 11 km uśrednia teren.',
    chain: ['arpege', 'icon']
  },
  {
    value: 'harmonie',
    label: 'HARMONIE 2 km',
    hint: 'Siatka 2 km — lepiej oddaje lokalny teren (góry, doliny, wybrzeże). Mniej poziomów natywnych (10/50/100/150/250 m), prognoza do ~2,5 dnia.',
    chain: ['harmonie', 'arpege', 'icon']
  }
]
const MODEL_PREF_KEY = 'wot.bsp.modelPref'
const SURFACE_VARS = ['wind_gusts_10m', 'precipitation', 'weather_code', 'cloud_cover_low', 'cape', 'dew_point_2m', 'relative_humidity_2m']

const SHEAR_WARN = 4 // m/s zmiany wektora w warstwie — umiarkowany uskok
const SHEAR_STRONG = 7 // m/s — silny uskok
const TURN_WARN = 45 // ° skrętu w warstwie (przy wietrze ≥ 3 m/s)
const LOW_CLOUD_MIN = 50 // % zachmurzenia niskiego, od którego liczymy podstawę chmur
const ICING_TEMP = 1 // °C
// Inwersja: wzrost temperatury w warstwie o co najmniej tyle °C (dane mają rozdzielczość 0,1 °C,
// więc mniejsze różnice w cienkich warstwach to szum zaokrągleń).
const INVERSION_MIN_DT = 0.3

const modelPref = ref(localStorage.getItem(MODEL_PREF_KEY) === 'harmonie' ? 'harmonie' : 'arpege')
watch(modelPref, v => localStorage.setItem(MODEL_PREF_KEY, v))
const modelChoice = computed(() => MODEL_CHOICES.find(c => c.value === modelPref.value))
const hourFrom = ref(6)
const hourTo = ref(18)
const droneWeight = ref(895)
const customWind = ref(null)
const pickedModel = ref(DRONE_MODELS.find(m => m.g === 895))
const loading = ref(false)
const result = ref(null)
const lastUpdate = ref('')
const slotDetail = ref(null)
const pdfDlg = ref(false)
const pdfSections = ref(['verdict', 'wind', 'stats', 'grid', 'advice', 'summary'])
const pdfHours = ref([])
const PDF_SECTIONS = [
  { label: 'Werdykt i uzasadnienie', value: 'verdict' },
  { label: 'Profil pionowy (wiatr, temperatura, zjawiska)', value: 'wind' },
  { label: 'Parametry przy gruncie (temp., opady, VLOS)', value: 'stats' },
  { label: 'Wiatr godzina po godzinie', value: 'grid' },
  { label: 'Rady praktyczne', value: 'advice' },
  { label: 'Podsumowanie okna', value: 'summary' }
]

const fmt1 = v => (v != null && !isNaN(v)) ? Number(v).toFixed(1).replace('.', ',') : '—'
const fmtSigned = v => v == null ? '—' : (v > 0 ? '+' : v < 0 ? '−' : '') + fmt1(Math.abs(v))
const DIR16 = ['N', 'NNE', 'NE', 'ENE', 'E', 'ESE', 'SE', 'SSE', 'S', 'SSW', 'SW', 'WSW', 'W', 'WNW', 'NW', 'NNW']
const dirName = deg => DIR16[Math.round(deg / 22.5) % 16]
const fmtVis = v => v >= 1000 ? `${(v / 1000).toFixed(1).replace('.', ',')} km` : `${Math.round(v)} m`
const prevHour = t => `${String((+t.slice(0, 2) + 23) % 24).padStart(2, '0')}:00`
const fmtFreeze0 = v => v <= 0 ? 'gruntu' : `~${Math.round(v / 10) * 10} m`
const span = times => times.length ? (times.length === 1 ? times[0] : `${times[0]}–${times[times.length - 1]}`) : ''

// ---------- Geometria profilu ----------
// Skąd pochodzi wartość dla wysokości z: natywnie / interpolacja między lo i hi / brak.
function sourceOf (levels, z) {
  if (levels.includes(z)) return { kind: 'native' }
  const lo = [...levels].reverse().find(l => l < z)
  const hi = levels.find(l => l > z)
  return lo != null && hi != null ? { kind: 'interp', lo, hi } : { kind: 'none' }
}
// Warstwa natywna, w której leży z (dla poziomu natywnego — warstwa poniżej niego).
function layerOf (levels, z) {
  const src = sourceOf(levels, z)
  if (src.kind === 'interp') return { lo: src.lo, hi: src.hi }
  if (src.kind === 'native') {
    const lo = [...levels].reverse().find(l => l < z)
    return lo != null ? { lo, hi: z } : null
  }
  return null
}
const toUV = (s, d) => {
  const r = d * Math.PI / 180
  return { u: -s * Math.sin(r), v: -s * Math.cos(r) }
}
const uvDir = (u, v) => (Math.atan2(-u, -v) * 180 / Math.PI + 360) % 360
const angleDiff = (a, b) => Math.abs(((b - a + 540) % 360) - 180)

function nativeWind (h, i, z) {
  const s = h[`wind_speed_${z}m`]?.[i]
  const d = h[`wind_direction_${z}m`]?.[i]
  return s != null && d != null ? { s, d } : null
}
function nativeTemp (h, i, z) {
  const t = h[`temperature_${z}m`]?.[i]
  return t != null ? t : null
}

// Wiatr na wysokości z: natywny lub interpolacja w skali ln(z) (profil logarytmiczny),
// kierunek przez składowe u/v. Poza zakresem modelu — null (bez ekstrapolacji).
function windAt (h, i, model, z) {
  const src = sourceOf(model.wind, z)
  if (src.kind === 'native') return nativeWind(h, i, z)
  if (src.kind !== 'interp') return null
  const a = nativeWind(h, i, src.lo)
  const b = nativeWind(h, i, src.hi)
  if (!a || !b) return null
  const f = Math.log(z / src.lo) / Math.log(src.hi / src.lo)
  const ua = toUV(a.s, a.d)
  const ub = toUV(b.s, b.d)
  return {
    s: Math.max(0, a.s + (b.s - a.s) * f),
    d: uvDir(ua.u + (ub.u - ua.u) * f, ua.v + (ub.v - ua.v) * f)
  }
}
// Temperatura: liniowo w wysokości (gradient pionowy jest w przybliżeniu stały w warstwie).
function tempAt (h, i, model, z) {
  const src = sourceOf(model.temp, z)
  if (src.kind === 'native') return nativeTemp(h, i, z)
  if (src.kind !== 'interp') return null
  const a = nativeTemp(h, i, src.lo)
  const b = nativeTemp(h, i, src.hi)
  if (a == null || b == null) return null
  return a + (b - a) * (z - src.lo) / (src.hi - src.lo)
}
function cloudBaseAt (h, i) {
  const t = h.temperature_2m?.[i]
  const td = h.dew_point_2m?.[i]
  const cl = h.cloud_cover_low?.[i]
  if (t == null || td == null || cl == null || cl < LOW_CLOUD_MIN) return null
  return Math.max(0, Math.round(125 * (t - td) / 10) * 10)
}
const FREEZING_PRECIP = [56, 57, 66, 67]
const FOG_CODES = [45, 48]
const RIME_RH = 90 // % wilgotności przy gruncie, od której przy mrozie możliwa jest szadź

// Oblodzenie śmigieł wymaga przechłodzonej wody (chmura, mgła, opad). Sam mróz w suchym
// powietrzu lodu nie osadza — dlatego rozróżniamy 4 poziomy zamiast „jest / brak”.
function icingLevel ({ t, inCloud, pr, code, vis, rh }) {
  if (FREEZING_PRECIP.includes(code)) {
    return { level: 'risk', label: 'ryzyko', color: 'negative', why: 'marznący opad — lód osadza się na każdej powierzchni' }
  }
  if (t == null) return { level: 'unknown', label: 'brak danych', color: 'grey-6', why: 'brak temperatury dla tej wysokości' }
  if (t > ICING_TEMP) {
    return { level: 'none', label: 'brak', color: 'positive', why: `temperatura ${fmt1(t)} °C — powyżej +${ICING_TEMP} °C` }
  }
  const fog = FOG_CODES.includes(code) || (vis != null && vis < 1000)
  const sources = [inCloud && 'chmura (szacunek)', pr > 0 && 'opad', fog && 'mgła'].filter(Boolean)
  if (sources.length) {
    return { level: 'risk', label: 'ryzyko', color: 'negative', why: `${fmt1(t)} °C + ${sources.join(', ')} — przechłodzone krople osadzają lód na śmigłach` }
  }
  if (rh != null && rh >= RIME_RH) {
    return { level: 'possible', label: 'możliwe', color: 'warning', why: `${fmt1(t)} °C i wilgotność ${Math.round(rh)} % — możliwa szadź; kontroluj śmigła po locie` }
  }
  return { level: 'low', label: 'niskie', color: 'blue-grey-6', why: `mróz (${fmt1(t)} °C), ale bez chmur, mgły i opadu — lód nie ma się z czego osadzić` }
}

// ---------- Oznaczenia UI ----------
const stateColor = s => ({ over: 'negative', near: 'warning', ok: 'positive', none: 'grey-6' }[s] || 'grey-6')
const stateLabel = s => ({ over: 'ponad limit', near: 'blisko limitu', ok: 'w normie', none: 'brak danych' }[s] || '—')
const srcColor = k => ({ native: 'positive', interp: 'amber-8', none: 'grey-6' }[k])
const srcIcon = k => ({ native: 'verified', interp: 'functions', none: 'block' }[k])
const srcLabel = src => src.kind === 'native'
  ? 'dane modelu'
  : src.kind === 'interp' ? `interpolacja log. ${src.lo}–${src.hi} m` : 'brak danych'

function onPickModel (m) {
  pickedModel.value = m
  if (m) {
    droneWeight.value = m.g
    customWind.value = null
  }
}

watch(droneWeight, w => {
  if (pickedModel.value && w !== pickedModel.value.g) pickedModel.value = null
})

// Limit wiatru, w kolejności: 1) limit z instrukcji wpisany przez użytkownika,
// 2) oficjalna specyfikacja DJI dla wybranego modelu, 3) szacunek dla klasy EU.
// Limit porywów ≈ limit ×1,2 (szacunek praktyczny — producenci nie podają limitu porywów).
const droneTier = computed(() => {
  const cw = Number(customWind.value)
  if (cw > 0) {
    return { label: 'limit własny', wind: cw, gust: Math.round(cw * 1.2 * 10) / 10, src: 'z instrukcji BSP' }
  }
  const m = pickedModel.value
  if (m) {
    return { label: m.name, wind: m.wind, gust: Math.round(m.wind * 1.2 * 10) / 10, src: 'specyfikacja DJI' }
  }
  const w = Number(droneWeight.value) || 0
  const src = 'szacunek dla klasy — zweryfikuj z instrukcją BSP'
  if (w < 250) return { label: 'C0 <250 g', wind: 8, gust: 9.6, src }
  if (w < 900) return { label: 'C1 <900 g', wind: 10.7, gust: 12.8, src }
  if (w < 4000) return { label: 'C2 <4 kg', wind: 12, gust: 14.4, src }
  return { label: 'C3/C4 <25 kg', wind: 12, gust: 14.4, src }
})

// Kody WMO weather_code -> opis PL
const WX_DESC = {
  0: 'bezchmurnie',
  1: 'przeważnie pogodnie',
  2: 'częściowe zachmurzenie',
  3: 'pochmurno',
  45: 'mgła',
  48: 'mgła osadzająca szadź',
  51: 'słaba mżawka',
  53: 'mżawka',
  55: 'gęsta mżawka',
  56: 'marznąca mżawka',
  57: 'gęsta marznąca mżawka',
  61: 'słaby deszcz',
  63: 'deszcz',
  65: 'intensywny deszcz',
  66: 'marznący deszcz',
  67: 'intensywny marznący deszcz',
  71: 'słaby śnieg',
  73: 'śnieg',
  75: 'intensywny śnieg',
  77: 'ziarna śniegu',
  80: 'przelotny deszcz',
  81: 'przelotny deszcz',
  82: 'silny przelotny deszcz',
  85: 'przelotny śnieg',
  86: 'silny przelotny śnieg',
  95: 'burza',
  96: 'burza z gradem',
  99: 'burza z silnym gradem'
}
const wxDesc = c => c == null ? '—' : (WX_DESC[c] || `kod ${c}`)
function wxIcon (row) {
  const c = row.code
  if (c >= 95) return 'thunderstorm'
  if ([71, 73, 75, 77, 85, 86].includes(c)) return 'ac_unit'
  if (FREEZING_PRECIP.includes(c)) return 'severe_cold'
  if (row.pr > 0) return 'water_drop'
  if (c === 45 || c === 48 || (row.vis != null && row.vis < 1000)) return 'blur_on'
  if (c === 3) return 'cloud'
  if (c === 2 || c === 1) return 'wb_cloudy'
  return 'wb_sunny'
}
function wxIconColor (row) {
  const c = row.code
  if (c >= 95 || FREEZING_PRECIP.includes(c)) return 'negative'
  if (row.pr > 0) return 'blue-6'
  if (c === 0 || c === 1) return 'amber-7'
  return 'blue-grey-5'
}

function summarize (vals) {
  const v = vals.filter(x => x != null && !isNaN(x))
  if (!v.length) return null
  const avg = v.reduce((a, b) => a + b, 0) / v.length
  return { avg: +avg.toFixed(1), min: +Math.min(...v).toFixed(1), max: +Math.max(...v).toFixed(1) }
}

function vectorMeanDir (dirs) {
  if (!dirs.length) return null
  const s = dirs.reduce((a, d) => a + Math.sin(d * Math.PI / 180), 0) / dirs.length
  const c = dirs.reduce((a, d) => a + Math.cos(d * Math.PI / 180), 0) / dirs.length
  return { dir: (Math.atan2(s, c) * 180 / Math.PI + 360) % 360, coherence: Math.hypot(s, c) }
}

const windowIdx = times => times
  .map((t, i) => ({ t, i }))
  .filter(({ t }) => t.slice(0, 10) === props.date)
  .filter(({ t }) => {
    const hr = +t.slice(11, 13)
    return hr >= hourFrom.value && hr < hourTo.value
  })
  .map(({ i }) => i)

async function fetchProfile (model, pt) {
  const hourly = [
    ...model.wind.flatMap(z => [`wind_speed_${z}m`, `wind_direction_${z}m`]),
    ...model.temp.map(z => `temperature_${z}m`),
    ...SURFACE_VARS,
    ...(model.extraVars || [])
  ].join(',')
  const { data } = await axios.get('https://api.open-meteo.com/v1/forecast', {
    params: {
      latitude: pt.lat,
      longitude: pt.lon,
      hourly,
      models: model.id,
      wind_speed_unit: 'ms',
      timezone: 'Europe/Warsaw',
      start_date: props.date,
      end_date: props.date
    },
    timeout: 20000
  })
  const h = data.hourly
  if (!h?.time?.length) return null
  const idx = windowIdx(h.time)
  // Model nadaje się tylko, gdy ma komplet poziomów natywnych dla KAŻDEJ godziny okna.
  const complete = idx.length && idx.every(i =>
    model.wind.every(z => nativeWind(h, i, z)) && model.temp.every(z => nativeTemp(h, i, z) != null)
  )
  return complete ? { data, h, idx } : null
}

async function fetchCompareModel (key, pt) {
  const m = MODELS[key]
  const levels = m.wind.filter(z => DISPLAY_HEIGHTS.includes(z))
  const { data } = await axios.get('https://api.open-meteo.com/v1/forecast', {
    params: {
      latitude: pt.lat,
      longitude: pt.lon,
      hourly: levels.map(z => `wind_speed_${z}m`).join(','),
      models: m.id,
      wind_speed_unit: 'ms',
      timezone: 'Europe/Warsaw',
      start_date: props.date,
      end_date: props.date
    },
    timeout: 20000
  })
  const h = data.hourly || {}
  return { key, name: m.short, levels, h, byTime: new Map((h.time || []).map((t, i) => [t, i])) }
}

async function fetchCompare (pt) {
  const settled = await Promise.allSettled(COMPARE_KEYS.map(k => fetchCompareModel(k, pt)))
  return settled.filter(x => x.status === 'fulfilled').map(x => x.value)
}

async function fetchSurfaceExtras (pt) {
  // Widzialność i poziom zamarzania — ARPEGE ich nie udostępnia, więc bierzemy
  // z domyślnego zestawu Open-Meteo (oznaczone w UI jako inne źródło).
  try {
    const { data } = await axios.get('https://api.open-meteo.com/v1/forecast', {
      params: {
        latitude: pt.lat,
        longitude: pt.lon,
        hourly: 'visibility,freezing_level_height',
        daily: 'sunrise,sunset',
        timezone: 'Europe/Warsaw',
        start_date: props.date,
        end_date: props.date
      },
      timeout: 20000
    })
    const byTime = new Map((data.hourly?.time || []).map((t, i) => [t, i]))
    return { h: data.hourly || {}, byTime, daily: data.daily || {}, elevation: data.elevation }
  } catch {
    return { h: {}, byTime: new Map(), daily: {} }
  }
}

async function fetchKp () {
  // Kp (aktywność geomagnetyczna) z NOAA SWPC — wpływa na GNSS/RTH drona
  try {
    const kr = await axios.get('https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json', { timeout: 8000 })
    const entries = (kr.data || [])
      .map(({ time_tag: t, kp, observed: kind }) => ({ d: new Date(t + 'Z'), kp: +kp, kind }))
      .filter(x => !isNaN(x.kp))
      .filter(x => x.d.toLocaleDateString('sv-SE') === props.date)
      .filter(x => x.d.getHours() < hourTo.value && x.d.getHours() + 3 > hourFrom.value)
    if (!entries.length) return { kpMax: null, kpPredicted: false }
    const top = entries.reduce((a, b) => (b.kp > a.kp ? b : a))
    return { kpMax: top.kp, kpPredicted: top.kind === 'predicted' }
  } catch {
    return { kpMax: null, kpPredicted: false }
  }
}

async function assess () {
  if (hourTo.value <= hourFrom.value) {
    $q.notify({ type: 'negative', message: 'Godzina „do” musi być późniejsza niż „od”.' })
    return
  }
  const pt = props.point || (props.ensurePoint ? await props.ensurePoint() : null)
  if (!pt) {
    if (!props.ensurePoint) $q.notify({ type: 'negative', message: 'Podaj lokalizację: adres, współrzędne, MGRS albo użyj GPS.' })
    return
  }
  loading.value = true
  result.value = null
  profileHour.value = null
  try {
    const [extras, kp, compareAll] = await Promise.all([fetchSurfaceExtras(pt), fetchKp(), fetchCompare(pt)])

    let model = null
    let prof = null
    const skipped = []
    for (const key of modelChoice.value.chain) {
      const m = MODELS[key]
      try {
        prof = await fetchProfile(m, pt)
      } catch {
        prof = null
      }
      if (prof) {
        model = m
        break
      }
      skipped.push(m.name)
    }
    if (!prof) {
      throw new Error('Brak pełnego profilu pionowego dla tej daty/okna. Modele wysokościowe sięgają ok. 2,5 dnia (HARMONIE), 4 dni (ARPEGE) i 7 dni (ICON) naprzód.')
    }
    const modelNote = skipped.length
      ? `${skipped.join(', ')} nie obejmuje całego wybranego okna (zasięg ${skipped.map(n => Object.values(MODELS).find(m => m.name === n).range).join(', ')}) — użyto modelu ${model.name}.`
      : ''

    result.value = buildResult({ pt, model, prof, extras, kp, modelNote, compareAll })
    lastUpdate.value = new Date().toLocaleTimeString('pl-PL', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
  } catch (e) {
    console.error(e)
    $q.notify({ type: 'negative', message: (e.response || e.request) && !e.message?.startsWith('Brak') ? 'Nie udało się pobrać danych Open-Meteo.' : e.message })
  } finally {
    loading.value = false
  }
}

function buildResult ({ pt, model, prof, extras, kp, modelNote, compareAll = [] }) {
  const { data, h, idx } = prof
  const tier = droneTier.value
  const hhmm = i => h.time[i].slice(11, 16)
  const visFromModel = (h.visibility || []).some(v => v != null)
  const visAt = i => {
    if (visFromModel) return h.visibility[i] ?? null
    const j = extras.byTime.get(h.time[i])
    return j != null ? (extras.h.visibility?.[j] ?? null) : null
  }

  // --- Siatka godzina × wysokość ---
  const srcByHeight = DISPLAY_HEIGHTS.map(z => sourceOf(model.wind, z))
  const cellCls = s => s == null ? '' : s > tier.wind ? 'q-no' : s > tier.wind * 0.8 ? 'q-warn' : ''
  const hourGrid = idx.map(i => {
    const gust = h.wind_gusts_10m?.[i] ?? null
    return {
      i,
      time: hhmm(i),
      cells: DISPLAY_HEIGHTS.map((z, zi) => {
        const w = windAt(h, i, model, z)
        const cmp = compareAll
          .filter(c => c.levels.includes(z))
          .map(c => {
            const j = c.byTime.get(h.time[i])
            const v = j != null ? c.h[`wind_speed_${z}m`]?.[j] : null
            return v != null ? { name: c.name, s: v } : null
          })
          .filter(Boolean)
        return { z, s: w?.s ?? null, d: w?.d ?? null, t: tempAt(h, i, model, z), src: srcByHeight[zi], cls: cellCls(w?.s), cmp }
      }),
      gust,
      gustCls: gust == null ? '' : gust > tier.gust ? 'q-no' : gust > tier.gust * 0.8 ? 'q-warn' : '',
      pr: h.precipitation?.[i] ?? 0,
      code: h.weather_code?.[i] ?? null,
      vis: visAt(i),
      cloudBase: cloudBaseAt(h, i),
      rh: h.relative_humidity_2m?.[i] ?? null
    }
  })

  // --- Profil: agregacja dla każdej wysokości po wybranych godzinach ---
  // (całe okno albo pojedyncza godzina — ta sama logika, te same flagi)
  const buildProfile = rows => DISPLAY_HEIGHTS.map((z, zi) => {
    const sub = rows.map(r => r.i)
    const src = srcByHeight[zi]
    const cells = rows.map(r => ({ ...r.cells[zi], time: r.time, i: r.i }))
    const speeds = cells.map(c => c.s)
    const ws = summarize(speeds)
    const ts = summarize(cells.map(c => c.t))
    const md = vectorMeanDir(cells.filter(c => c.d != null && c.s > 0.5).map(c => c.d))
    const maxCell = ws ? cells.find(c => c.s != null && +c.s.toFixed(1) === ws.max) : null

    // Gradient temperatury w natywnej warstwie zawierającej z
    const tl = layerOf(model.temp, z)
    let lapse = null
    const invTimes = []
    if (tl) {
      const lapses = sub.map(i => {
        const a = nativeTemp(h, i, tl.lo)
        const b = nativeTemp(h, i, tl.hi)
        return a != null && b != null ? (b - a) / (tl.hi - tl.lo) * 100 : null
      })
      const ls = summarize(lapses)
      lapse = ls?.avg ?? null
      sub.forEach((i, k) => {
        if (lapses[k] != null && lapses[k] * (tl.hi - tl.lo) / 100 >= INVERSION_MIN_DT) invTimes.push(hhmm(i))
      })
    }

    // Uskok/skręt wiatru w natywnej warstwie zawierającej z
    const wl = layerOf(model.wind, z)
    let shearMax = null
    let shearTime = null
    let turnMax = null
    if (wl) {
      sub.forEach(i => {
        const a = nativeWind(h, i, wl.lo)
        const b = nativeWind(h, i, wl.hi)
        if (!a || !b) return
        const ua = toUV(a.s, a.d)
        const ub = toUV(b.s, b.d)
        const sh = Math.hypot(ub.u - ua.u, ub.v - ua.v)
        if (shearMax == null || sh > shearMax) {
          shearMax = sh
          shearTime = hhmm(i)
        }
        if (a.s >= 3 && b.s >= 3) {
          const t = angleDiff(a.d, b.d)
          if (turnMax == null || t > turnMax) turnMax = t
        }
      })
    }

    // Chmura (szacunek) i oblodzenie
    const cloudTimes = []
    const icingTimes = []
    const rimeTimes = []
    rows.forEach((r, k) => {
      const inCloud = r.cloudBase != null && z >= r.cloudBase
      if (inCloud) cloudTimes.push(r.time)
      const ice = icingLevel({ t: cells[k].t, inCloud, pr: r.pr, code: r.code, vis: r.vis, rh: r.rh })
      if (ice.level === 'risk') icingTimes.push(r.time)
      else if (ice.level === 'possible') rimeTimes.push(r.time)
    })

    const flags = []
    if (icingTimes.length) {
      flags.push({
        key: 'ice',
        color: 'negative',
        icon: 'ac_unit',
        label: `oblodzenie ${span(icingTimes)}`,
        tip: `Temperatura na ${z} m ≤ +${ICING_TEMP} °C przy chmurze, mgle lub opadzie — ryzyko oblodzenia śmigieł i utraty ciągu.`
      })
    }
    if (rimeTimes.length) {
      flags.push({
        key: 'rime',
        color: 'warning',
        icon: 'ac_unit',
        label: `możliwa szadź ${span(rimeTimes)}`,
        tip: `Mróz i wilgotność przy gruncie ≥ ${RIME_RH} % — możliwy osad szadzi na śmigłach. Kontroluj śmigła po locie.`
      })
    }
    if (cloudTimes.length) {
      flags.push({
        key: 'cloud',
        color: 'deep-orange-6',
        icon: 'cloud',
        label: `możliwa chmura ${span(cloudTimes)}`,
        tip: `Szacowana podstawa chmur poniżej ${z} m AGL — ryzyko utraty VLOS. Szacunek z temperatury i punktu rosy przy gruncie.`
      })
    }
    if (shearMax != null && shearMax >= SHEAR_WARN) {
      const strong = shearMax >= SHEAR_STRONG
      flags.push({
        key: 'shear',
        color: strong ? 'negative' : 'warning',
        icon: 'swap_vert',
        label: `${strong ? 'silny ' : ''}uskok ${fmt1(shearMax)} m/s`,
        tip: `Zmiana wektora wiatru o ${fmt1(shearMax)} m/s w warstwie ${wl.lo}–${wl.hi} m (najwięcej o ${shearTime}). Spodziewaj się szarpnięć przy przechodzeniu przez warstwę.`
      })
    }
    if (turnMax != null && turnMax >= TURN_WARN) {
      flags.push({
        key: 'turn',
        color: 'warning',
        icon: 'rotate_right',
        label: `skręt ${Math.round(turnMax)}°`,
        tip: `Kierunek wiatru zmienia się o ${Math.round(turnMax)}° w warstwie ${wl.lo}–${wl.hi} m.`
      })
    }
    if (invTimes.length) {
      flags.push({
        key: 'inv',
        color: 'indigo-5',
        icon: 'thermostat',
        label: `inwersja ${span(invTimes)}`,
        tip: `Temperatura rośnie z wysokością w warstwie ${tl.lo}–${tl.hi} m. Stabilna warstwa: możliwa mgła/smog pod nią i nagła zmiana wiatru na jej górnej granicy.`
      })
    }
    if (md && md.coherence < 0.35 && ws && ws.avg >= 2) {
      flags.push({
        key: 'var',
        color: 'warning',
        icon: 'explore',
        label: 'zmienny kierunek',
        tip: 'Kierunek wiatru mocno zmienia się w oknie — możliwa turbulencja.'
      })
    }

    const neighbourMax = src.kind === 'interp'
      ? {
          lo: summarize(sub.map(i => nativeWind(h, i, src.lo)?.s))?.max ?? null,
          hi: summarize(sub.map(i => nativeWind(h, i, src.hi)?.s))?.max ?? null
        }
      : null

    // Porównanie modeli (wartości natywne) — maksimum na model w wybranych godzinach
    const cmpByModel = new Map()
    let spreadMax = null
    let spreadTime = ''
    cells.forEach(c => {
      c.cmp.forEach(v => {
        if (!cmpByModel.has(v.name) || v.s > cmpByModel.get(v.name)) cmpByModel.set(v.name, v.s)
      })
      if (c.cmp.length > 1) {
        const vals = c.cmp.map(v => v.s)
        const sp = Math.max(...vals) - Math.min(...vals)
        if (spreadMax == null || sp > spreadMax) {
          spreadMax = sp
          spreadTime = c.time
        }
      }
    })
    const cmpModels = COMPARE_KEYS.map(k => MODELS[k].short)
      .filter(n => cmpByModel.has(n))
      .map(n => ({ name: n, max: +cmpByModel.get(n).toFixed(1) }))
    // Do oceny limitu: najwyższa wartość z wybranego modelu i ze wszystkich modeli natywnych
    let effMax = ws?.max ?? null
    let effModel = model.short
    cmpModels.forEach(m => {
      if (effMax == null || m.max > effMax) {
        effMax = m.max
        effModel = m.name
      }
    })
    if (spreadMax != null && spreadMax >= SPREAD_WARN) {
      flags.push({
        key: 'spread',
        color: 'warning',
        icon: 'compare_arrows',
        label: `rozrzut modeli ${fmt1(spreadMax)} m/s`,
        tip: `Modele różnią się na ${z} m o ${fmt1(spreadMax)} m/s (${spreadTime}) — prognoza niepewna, licz się z silniejszym wiatrem.`
      })
    }
    if (effMax != null && ws && effMax > ws.max + 0.05) {
      flags.push({
        key: 'cmp',
        color: effMax > tier.wind ? 'negative' : 'warning',
        icon: 'trending_up',
        label: `${effModel}: ${fmt1(effMax)} m/s`,
        tip: `Model ${effModel} liczy na ${z} m silniejszy wiatr (${fmt1(effMax)} m/s) niż ${model.name} (${fmt1(ws.max)} m/s). Ocena limitu bierze najwyższą wartość.`
      })
    }

    let state = effMax == null ? 'none' : effMax > tier.wind ? 'over' : effMax > tier.wind * 0.8 ? 'near' : 'ok'
    // Zabezpieczenie: wartość interpolowana bywa niedoszacowana (do ~0,7 m/s względem
    // danych modelu) — jeśli wyższy poziom natywny przekracza limit, nie oceniamy „w normie”.
    if (state === 'ok' && neighbourMax?.hi != null && neighbourMax.hi > tier.wind) {
      state = 'near'
      flags.push({
        key: 'nb',
        color: 'warning',
        icon: 'north',
        label: `${src.hi} m ponad limit`,
        tip: `Wartość ${z} m jest interpolowana, a poziom modelu ${src.hi} m przekracza limit (${fmt1(neighbourMax.hi)} m/s). Traktuj jako blisko limitu.`
      })
    }
    const overTimes = cells
      .filter(c => Math.max(c.s ?? -1, ...c.cmp.map(v => v.s)) > tier.wind)
      .map(c => c.time)
    return {
      height: z,
      src,
      avg: ws?.avg ?? null,
      max: ws?.max ?? null,
      maxTime: maxCell?.time ?? '',
      pct: effMax != null ? Math.round(effMax / tier.wind * 100) : 0,
      effMax,
      effModel,
      cmpModels,
      spreadMax,
      dir: md ? dirName(md.dir) : '—',
      dirDeg: md ? Math.round(md.dir) : null,
      tempAvg: ts?.avg ?? null,
      tempMin: ts?.min ?? null,
      tempMax: ts?.max ?? null,
      lapse,
      tempLayer: tl ? `${tl.lo}–${tl.hi}` : '',
      shearMax,
      turnMax,
      shearLayer: wl ? `${wl.lo}–${wl.hi}` : '',
      neighbourMax,
      flags,
      icingTimes,
      rimeTimes,
      cloudTimes,
      overTimes,
      state
    }
  })
  const profile = buildProfile(hourGrid)
  const profileByHour = Object.fromEntries(hourGrid.map(r => [r.time, buildProfile([r])]))

  // --- Porywy (tylko 10 m) ---
  const gusts = idx.map(i => h.wind_gusts_10m?.[i]).filter(v => v != null)
  const gustMax = gusts.length ? Math.max(...gusts) : null
  const gustMaxI = gustMax != null ? idx.find(i => h.wind_gusts_10m[i] === gustMax) : null
  const gust = {
    max: gustMax,
    time: gustMaxI != null ? hhmm(gustMaxI) : '',
    state: gustMax == null ? 'none' : gustMax > tier.gust ? 'over' : gustMax > tier.gust * 0.8 ? 'near' : 'ok',
    times: idx.filter(i => h.wind_gusts_10m?.[i] > tier.gust).map(hhmm)
  }

  // --- Parametry przy gruncie ---
  const temp2 = summarize(idx.map(i => h.temperature_2m?.[i]))
  const rh = summarize(idx.map(i => h.relative_humidity_2m?.[i]))
  const vis = summarize(hourGrid.map(r => r.vis))
  const precip = +idx.reduce((a, i) => a + (h.precipitation?.[i] || 0), 0).toFixed(1)
  const cloudLow = summarize(idx.map(i => h.cloud_cover_low?.[i]))
  // Granica mrozu = wysokość izotermy 0 °C, przeliczona na metry nad terenem węzła modelu.
  // Wartość ≤ 0 = model umieszcza izotermę pod terenem, czyli mróz już przy ziemi.
  const terrain = extras.elevation ?? data.elevation
  const freezeRows = idx.map(i => {
    const j = extras.byTime.get(h.time[i])
    const v = j != null ? extras.h.freezing_level_height?.[j] : null
    return v != null ? { time: hhmm(i), agl: Math.max(0, v - terrain) } : null
  }).filter(Boolean)
  const freeze = freezeRows.length
    ? {
        min: freezeRows.reduce((a, b) => (b.agl < a.agl ? b : a)),
        max: freezeRows.reduce((a, b) => (b.agl > a.agl ? b : a))
      }
    : null
  const fmtFreeze = v => v <= 0 ? 'przy gruncie' : `${Math.round(v / 10) * 10} m`
  let freezeValue = '—'
  let freezeNote = ''
  if (freeze) {
    if (freeze.max.agl <= 0) {
      freezeValue = 'przy gruncie'
      freezeNote = 'Przez całe okno 0 °C jest już przy ziemi — na każdej wysokości lotu panuje mróz.'
    } else if (freeze.min.agl === freeze.max.agl) {
      freezeValue = fmtFreeze(freeze.min.agl)
      freezeNote = `Na ${fmtFreeze(freeze.min.agl)} nad terenem temperatura spada do 0 °C — wyżej jest mróz.`
    } else {
      freezeValue = `${fmtFreeze(freeze.min.agl)} → ${fmtFreeze(freeze.max.agl)}`
      freezeNote = `Wysokość, na której temperatura spada do 0 °C — wyżej jest mróz. Najniżej o ${freeze.min.time}` +
        (freeze.min.agl <= 0 ? ' (mróz już przy ziemi)' : ` (${fmtFreeze(freeze.min.agl)} nad terenem)`) +
        `, najwyżej o ${freeze.max.time} (${fmtFreeze(freeze.max.agl)} nad terenem).`
    }
    if (freeze.max.agl > 0) freezeNote += ' Przy inwersji mróz może być też niżej — temperatury na wysokościach lotu są w profilu.'
  }
  const cape = summarize(idx.map(i => h.cape?.[i]))
  const cloudBases = hourGrid.map(r => r.cloudBase).filter(v => v != null)
  const cloudBaseMin = cloudBases.length ? Math.min(...cloudBases) : null
  const thunderTimes = hourGrid.filter(r => r.code >= 95).map(r => r.time)
  const prTimes = hourGrid.filter(r => r.pr > 0).map(r => r.time)
  const fogTimes = hourGrid.filter(r => r.vis != null && r.vis < 1000).map(r => r.time)
  const visBadTimes = hourGrid.filter(r => r.vis != null && r.vis < 500).map(r => r.time)

  // --- Werdykt ---
  const noGo = []
  const caution = []
  const { kpMax, kpPredicted } = kp

  // Ograniczenia wysokościowe: wiatr ponad limit, oblodzenie, chmura (utrata VLOS)
  const blocking = profile.filter(p => p.state === 'over' || p.icingTimes.length || p.cloudTimes.length)
  for (const p of blocking) {
    const why = []
    if (p.state === 'over') why.push(`wiatr maks. ${fmt1(p.effMax)} m/s${p.effModel !== model.short ? ` (${p.effModel})` : ''} > ${fmt1(tier.wind)} m/s (${span(p.overTimes)})`)
    if (p.icingTimes.length) why.push(`oblodzenie (${span(p.icingTimes)})`)
    if (p.cloudTimes.length) why.push(`możliwa chmura (${span(p.cloudTimes)})`)
    noGo.push({ height: true, text: `${p.height} m AGL: ${why.join(', ')}` })
  }
  const near = profile.filter(p => p.state === 'near')
  if (near.length) caution.push(`wiatr blisko limitu na ${near.map(p => `${p.height} m (${fmt1(p.effMax ?? p.max)} m/s${p.effModel !== model.short ? `, ${p.effModel}` : ''})`).join(', ')}`)
  const spreadRows = profile.filter(p => p.spreadMax != null && p.spreadMax >= SPREAD_WARN)
  if (spreadRows.length) caution.push(`duży rozrzut modeli (do ${fmt1(Math.max(...spreadRows.map(p => p.spreadMax)))} m/s) na ${spreadRows.map(p => p.height + ' m').join(', ')} — prognoza niepewna`)
  const rimeRows = profile.filter(p => p.rimeTimes.length && !p.icingTimes.length)
  if (rimeRows.length) caution.push(`możliwa szadź (mróz, wilgotność ≥ ${RIME_RH} %) na ${rimeRows.map(p => p.height + ' m').join(', ')}`)
  const shearRows = profile.filter(p => p.flags.some(f => f.key === 'shear'))
  if (shearRows.length) {
    const worst = shearRows.reduce((a, b) => (b.shearMax > a.shearMax ? b : a))
    caution.push(`uskok wiatru do ${fmt1(worst.shearMax)} m/s w warstwie ${worst.shearLayer} m`)
  }
  const invRows = profile.filter(p => p.flags.some(f => f.key === 'inv'))
  if (invRows.length) caution.push(`inwersja temperatury do ${Math.max(...invRows.map(p => p.height))} m — możliwe nagłe zmiany wiatru i mgła`)
  if (profile.some(p => p.state === 'none')) {
    caution.push(`brak danych modelu dla ${profile.filter(p => p.state === 'none').map(p => p.height + ' m').join(', ')} — nie oceniono`)
  }

  if (gust.state === 'over') noGo.push({ text: `porywy (wys. 10 m) ${fmt1(gustMax)} m/s > ${fmt1(tier.gust)} m/s (${span(gust.times)})` })
  else if (gust.state === 'near') caution.push(`porywy (wys. 10 m) do ${fmt1(gustMax)} m/s`)
  const w10 = profile[0]
  if (gustMax != null && w10.max != null && gustMax >= 5 && gustMax > w10.max * 1.7) {
    caution.push('porywisty wiatr przy gruncie (poryw > 1,7× wiatru średniego) — turbulencja mechaniczna')
  }

  if (thunderTimes.length) noGo.push({ text: `burza w oknie (${span(thunderTimes)})` })
  if (cape && cape.max > 1000) noGo.push({ text: `CAPE ${Math.round(cape.max)} J/kg — silna konwekcja` })
  else if (cape && cape.max > 500) caution.push(`CAPE ${Math.round(cape.max)} J/kg — możliwe prądy wznoszące`)
  if (vis && vis.min < 500) noGo.push({ text: `widzialność < 500 m (${span(visBadTimes)}) — utrata VLOS` })
  else if (vis && vis.min < 3000) caution.push(`widzialność ${fmtVis(vis.min)} — ograniczony VLOS`)
  if (precip > 0) caution.push(`opady ${fmt1(precip)} mm (${span(prTimes)})`)
  const kpSuffix = kpPredicted ? ' (prognoza)' : ''
  if (kpMax != null && kpMax >= 7) noGo.push({ text: `Kp ${fmt1(kpMax)}${kpSuffix} — silna burza geomagnetyczna, GPS/RTH zawodne` })
  else if (kpMax != null && kpMax >= 5) caution.push(`Kp ${fmt1(kpMax)}${kpSuffix} — burza geomagnetyczna, możliwe zakłócenia GNSS`)
  if (temp2 && temp2.min < 0) caution.push(`mróz ${fmt1(temp2.min)} °C — mniejsza pojemność baterii`)

  const generalNoGo = noGo.filter(n => !n.height)
  const firstBlocked = DISPLAY_HEIGHTS.findIndex(z => blocking.some(p => p.height === z))
  let verdict
  if (generalNoGo.length || firstBlocked === 0) {
    verdict = { label: 'NIE LATAĆ', icon: 'cancel', cls: 'verdict--no' }
  } else if (firstBlocked > 0) {
    verdict = { label: `LOT OGRANICZONY DO ${DISPLAY_HEIGHTS[firstBlocked - 1]} M AGL`, icon: 'vertical_align_bottom', cls: 'verdict--warn' }
  } else if (caution.length) {
    verdict = { label: 'LATAĆ Z OGRANICZENIAMI', icon: 'warning', cls: 'verdict--warn' }
  } else {
    verdict = { label: 'WARUNKI DOBRE DO LOTU', icon: 'check_circle', cls: 'verdict--go' }
  }
  verdict.reasons = [
    ...noGo.map(n => ({ text: n.text, level: 'no' })),
    ...caution.map(t => ({ text: t, level: 'caution' }))
  ]

  const tempsWin = hourGrid.map(r => r.cells[0].t)
  const t10 = summarize(tempsWin)
  const wxSummary = [
    `opady ${fmt1(precip)} mm` + (prTimes.length ? ` (${span(prTimes)})` : ''),
    fogTimes.length ? `mgła/zamglenie ${span(fogTimes)}` : 'bez mgły',
    thunderTimes.length ? `BURZA ${span(thunderTimes)}` : 'bez burzy',
    temp2 ? `temp. 2 m ${fmt1(temp2.min)}…${fmt1(temp2.max)} °C` : null,
    t10 && profile[profile.length - 1].tempAvg != null ? `temp. 200 m śr. ${fmt1(profile[profile.length - 1].tempAvg)} °C` : null
  ].filter(Boolean).join(' · ')

  const modelSrc = `${model.name}`
  return {
    placeLabel: pt.label,
    lat: data.latitude,
    lon: data.longitude,
    elevation: data.elevation,
    model,
    modelNote,
    compareNames: COMPARE_KEYS.map(k => MODELS[k].short).filter(n => compareAll.some(c => c.name === n)),
    verdict,
    profile,
    profileByHour,
    srcByHeight,
    hourGrid,
    gust,
    cloudBaseMin,
    wxSummary,
    tierLabel: tier.label,
    tierWind: tier.wind,
    tierGust: tier.gust,
    tierSrc: tier.src,
    stats: [
      { icon: 'device_thermostat', label: 'Temp. 2 m', value: temp2 ? `${fmt1(temp2.min)} … ${fmt1(temp2.max)} °C` : '—', src: modelSrc },
      { icon: 'water', label: 'Wilgotność', value: rh ? `${Math.round(rh.min)}–${Math.round(rh.max)} %` : '—', src: modelSrc, note: rh && temp2 && temp2.min <= ICING_TEMP && rh.max >= RIME_RH ? `Przy mrozie i wilgotności ≥ ${RIME_RH} % możliwy osad szadzi na śmigłach.` : '' },
      { icon: 'umbrella', label: 'Opady', value: `${fmt1(precip)} mm`, src: modelSrc },
      { icon: 'visibility', label: 'Widzialność min', value: vis ? fmtVis(vis.min) : '—', src: visFromModel ? modelSrc : 'Open-Meteo' },
      { icon: 'cloud', label: 'Chmury niskie', value: cloudLow ? `śr. ${Math.round(cloudLow.avg)} %` : '—', src: modelSrc },
      { icon: 'ac_unit', label: 'Granica 0 °C', value: freezeValue, note: freezeNote, src: 'Open-Meteo' },
      { icon: 'bolt', label: 'CAPE maks', value: cape ? `${Math.round(cape.max)} J/kg` : '—', src: modelSrc },
      { icon: 'satellite_alt', label: 'Kp maks', value: kpMax != null ? fmt1(kpMax) + kpSuffix : '—', src: 'NOAA SWPC' },
      { icon: 'wb_twilight', label: 'Wschód / zachód', value: `${(extras.daily.sunrise?.[0] || '').slice(11) || '—'} / ${(extras.daily.sunset?.[0] || '').slice(11) || '—'}`, src: 'Open-Meteo' }
    ],
    advice: buildAdvice({ temp2, vis, precip, gustMax, profile, thunder: thunderTimes.length > 0, cape, tier, freeze, cloudBaseMin })
  }
}

// Wybór godziny profilu: null = całe okno (śr./maks.), 'HH:MM' = pojedyncza godzina
const profileHour = ref(null)
const profileHourOptions = computed(() => [
  { label: 'Całe okno (śr. / maks.)', value: null },
  ...(result.value?.hourGrid || []).map(r => ({ label: `Godz. ${r.time}`, value: r.time }))
])
const hourList = computed(() => (result.value?.hourGrid || []).map(r => r.time))
function canStepHour (dir) {
  const list = hourList.value
  if (!list.length) return false
  if (profileHour.value == null) return true
  const k = list.indexOf(profileHour.value) + dir
  return k >= -1 && k < list.length
}
function stepHour (dir) {
  const list = hourList.value
  if (profileHour.value == null) {
    profileHour.value = dir > 0 ? list[0] : list[list.length - 1]
    return
  }
  const k = list.indexOf(profileHour.value) + dir
  profileHour.value = k < 0 ? null : list[Math.min(k, list.length - 1)]
}
// Szczegóły okna godziny: wybrana wysokość (domyślnie 10 m, zapamiętywana między otwarciami)
const detailHeight = ref(10)
const detailSel = computed(() => {
  const d = slotDetail.value
  const r = result.value
  if (!d || !r) return null
  const zi = Math.max(0, DISPLAY_HEIGHTS.indexOf(detailHeight.value))
  const z = DISPLAY_HEIGHTS[zi]
  const p = r.profileByHour?.[d.time]?.[zi]
  if (!p) return null
  const cell = d.cells[zi]
  // Porywy pokazujemy wyłącznie tam, gdzie podaje je model (10 m) — bez szacowania wyżej.
  const gustModel = zi === 0
  const gust = gustModel ? d.gust : null
  const gustState = gust == null ? 'none' : gust > r.tierGust ? 'over' : gust > r.tierGust * 0.8 ? 'near' : 'ok'
  const inCloud = d.cloudBase != null && z >= d.cloudBase
  const icing = icingLevel({ t: cell.t, inCloud, pr: d.pr, code: d.code, vis: d.vis, rh: d.rh })
  return { z, p, cell, gust, gustModel, gustState, inCloud, icing }
})

function showHourProfile (time) {
  profileHour.value = time
  slotDetail.value = null
}

// W profilu pokazujemy od najwyższej wysokości (jak na wysokościomierzu)
const profileDesc = computed(() => {
  const r = result.value
  if (!r) return []
  const rows = (profileHour.value && r.profileByHour?.[profileHour.value]) || r.profile
  return [...rows].reverse()
})

const pdfHourList = computed(() => (result.value?.hourGrid || []).map(r => r.time))

function togglePdfHour (h) {
  pdfHours.value = pdfHours.value.includes(h)
    ? pdfHours.value.filter(x => x !== h)
    : [...pdfHours.value, h]
}

function openPdfDialog () {
  pdfHours.value = [...pdfHourList.value]
  pdfDlg.value = true
}

function generatePdf () {
  const r = result.value
  if (!r) return
  const doc = new JsPDF()
  doc.addFileToVFS('Roboto-Regular.ttf', robotoRegularB64.split(',')[1])
  doc.addFileToVFS('Roboto-Bold.ttf', robotoBoldB64.split(',')[1])
  doc.addFont('Roboto-Regular.ttf', 'Roboto', 'normal')
  doc.addFont('Roboto-Bold.ttf', 'Roboto', 'bold')
  doc.setFont('Roboto', 'normal')

  const sec = pdfSections.value
  const PW = doc.internal.pageSize.getWidth()
  const PH = doc.internal.pageSize.getHeight()
  let y = 15
  const ensure = need => {
    if (y + need > PH - 14) {
      doc.addPage()
      y = 15
    }
  }
  const para = (text, opts = {}) => {
    const lines = doc.splitTextToSize(text, PW - 28)
    ensure(lines.length * (opts.lineHeight || 5))
    doc.text(lines, 14, y, opts)
    y += lines.length * (opts.lineHeight || 5)
  }
  const heading = text => {
    ensure(10)
    doc.setFont('Roboto', 'bold')
    doc.setFontSize(10)
    doc.text(text, 14, y)
    y += 3
  }
  const note = text => {
    doc.setFont('Roboto', 'normal')
    doc.setFontSize(8)
    doc.setTextColor(120, 120, 120)
    para(text, { lineHeight: 4 })
    doc.setTextColor(0, 0, 0)
    y += 2
  }

  // Nagłówek
  doc.setFont('Roboto', 'bold')
  doc.setFontSize(15)
  doc.text('Ocena warunków lotu BSP', 14, y)
  y += 8
  doc.setFont('Roboto', 'normal')
  doc.setFontSize(9)
  para(`${r.placeLabel} - ${r.lat.toFixed(4)}N, ${r.lon.toFixed(4)}E, teren ${Math.round(r.elevation)} m n.p.m.`)
  para(`Data: ${props.date} · Okno: ${hourFrom.value}:00-${hourTo.value}:00 · Wygenerowano: ${lastUpdate.value || '-'}`)
  para(`BSP: ${r.tierLabel} - limit wiatru ${fmt1(r.tierWind)} m/s, porywy ${fmt1(r.tierGust)} m/s (${r.tierSrc})`)
  note(`Profil pionowy: model ${r.model.name} (${r.model.provider}), siatka ${r.model.grid}, dane godzinowe. Poziomy natywne: ${r.model.wind.join(', ')} m. Pozostałe wysokości - interpolacja logarytmiczna między sąsiednimi poziomami natywnymi; bez ekstrapolacji. ${r.modelNote}`)

  // Werdykt
  if (sec.includes('verdict')) {
    const vc = r.verdict.cls === 'verdict--no' ? [211, 47, 47] : r.verdict.cls === 'verdict--warn' ? [194, 120, 3] : [46, 125, 50]
    ensure(12)
    doc.setFont('Roboto', 'bold')
    doc.setFontSize(12)
    doc.setTextColor(...vc)
    doc.text(r.verdict.label, 14, y)
    y += 6
    doc.setFont('Roboto', 'normal')
    doc.setFontSize(9)
    doc.setTextColor(0, 0, 0)
    if (r.verdict.reasons.length) {
      for (const reason of r.verdict.reasons) {
        doc.setFont('Roboto', reason.level === 'no' ? 'bold' : 'normal')
        para(`• ${reason.text}`)
      }
      doc.setFont('Roboto', 'normal')
    } else {
      para('Brak istotnych zagrożeń w wybranym oknie.')
    }
    y += 4
  }

  const tableOpts = {
    styles: { font: 'Roboto', fontSize: 8, cellPadding: 1.4 },
    headStyles: { font: 'Roboto', fontStyle: 'bold', fillColor: [45, 62, 47], fontSize: 8 },
    margin: { left: 14, right: 14 },
    theme: 'grid'
  }
  const stateFill = s => s === 'over' ? [198, 40, 40] : s === 'near' ? [255, 179, 0] : null

  // Profil pionowy
  if (sec.includes('wind')) {
    heading('Profil pionowy [m AGL] - wiatr [m/s], temperatura [°C]')
    const rows = [...r.profile].reverse()
    autoTable(doc, {
      ...tableOpts,
      startY: y,
      head: [['Wys.', 'Śr.', 'Maks.', 'Skąd', 'Temp. śr.', 'Grad. °C/100 m', 'Źródło', 'Modele (maks.)', 'Zjawiska', 'Ocena']],
      body: rows.map(p => [
        `${p.height} m`,
        fmt1(p.avg),
        fmt1(p.max),
        p.dirDeg != null ? `${p.dir} ${p.dirDeg}°` : '-',
        fmt1(p.tempAvg),
        p.lapse != null ? fmtSigned(p.lapse).replace('−', '-') : '-',
        srcLabel(p.src),
        p.cmpModels.map(m => `${m.name} ${fmt1(m.max)}`).join('\n') || '-',
        p.flags.map(f => f.label).join(', ') || '-',
        stateLabel(p.state)
      ]),
      didParseCell (d) {
        if (d.section !== 'body' || d.column.index !== 9) return
        const fill = stateFill(rows[d.row.index].state)
        if (fill) {
          d.cell.styles.fillColor = fill
          if (rows[d.row.index].state === 'over') d.cell.styles.textColor = [255, 255, 255]
        }
      }
    })
    y = doc.lastAutoTable.finalY + 3
    note(`Poryw = najsilniejszy podmuch w ciągu poprzedzającej godziny, tylko na wys. 10 m AGL: maks. ${fmt1(r.gust.max)} m/s, ${stateLabel(r.gust.state)}. "Blisko limitu" = powyżej ${fmt1(r.tierWind * 0.8)} m/s (80% limitu). Uskok = zmiana wektora wiatru w warstwie między poziomami modelu (od ${SHEAR_WARN} m/s). Gradient dodatni = inwersja. Chmura = szacunek podstawy 125 m x (T - Td).`)
  }

  // Parametry kluczowe
  if (sec.includes('stats')) {
    heading('Parametry przy gruncie i ogólne')
    autoTable(doc, {
      ...tableOpts,
      startY: y,
      body: r.stats.map(s => [s.label, s.value.replace('→', '-') + (s.note ? `\n${s.note}` : ''), s.src || ''])
    })
    y = doc.lastAutoTable.finalY + 6
  }

  // Siatka godzinowa
  const gridRows = (r.hourGrid || []).filter(row => pdfHours.value.includes(row.time))
  if (sec.includes('grid') && gridRows.length) {
    heading('Wiatr godzina po godzinie [m/s] - wysokości m AGL, kierunek skąd wieje')
    autoTable(doc, {
      ...tableOpts,
      styles: { ...tableOpts.styles, fontSize: 7, halign: 'center' },
      startY: y,
      head: [['Godz.', ...DISPLAY_HEIGHTS.map((z, zi) => `${z} m${r.srcByHeight[zi].kind === 'interp' ? '*' : ''}`), 'Poryw (wys. 10 m)', 'Opad mm', 'Pogoda']],
      body: gridRows.map(row => [
        row.time,
        ...row.cells.map(c => c.s != null ? `${fmt1(c.s)}\n${dirName(c.d)}` : '-'),
        fmt1(row.gust),
        fmt1(row.pr),
        wxDesc(row.code)
      ]),
      didParseCell (d) {
        if (d.section !== 'body') return
        const row = gridRows[d.row.index]
        const ci = d.column.index - 1
        const cls = ci >= 0 && ci < DISPLAY_HEIGHTS.length ? row.cells[ci].cls : ci === DISPLAY_HEIGHTS.length ? row.gustCls : ''
        if (cls === 'q-no') {
          d.cell.styles.fillColor = [198, 40, 40]
          d.cell.styles.textColor = [255, 255, 255]
        } else if (cls === 'q-warn') {
          d.cell.styles.fillColor = [255, 179, 0]
        }
      }
    })
    y = doc.lastAutoTable.finalY + 3
    note('* = wartość interpolowana (log.) z sąsiednich poziomów modelu. Bursztyn = >80% limitu, czerwony = ponad limit. "-" = brak danych modelu dla tej wysokości.')
  }

  // Rady praktyczne
  if (sec.includes('advice') && r.advice) {
    heading('Rady praktyczne')
    y += 2
    doc.setFontSize(9)
    doc.setFont('Roboto', 'bold')
    para('Dla pilota')
    doc.setFont('Roboto', 'normal')
    for (const a of r.advice.pilot) para(`• ${a}`)
    y += 1
    doc.setFont('Roboto', 'bold')
    para('Sprzęt')
    doc.setFont('Roboto', 'normal')
    for (const a of r.advice.gear) para(`• ${a}`)
    y += 2
  }

  if (sec.includes('summary') && r.wxSummary) {
    doc.setFont('Roboto', 'bold')
    doc.setFontSize(9)
    para(`Okno: ${r.wxSummary}`)
  }

  // Stopka na każdej stronie
  const pages = doc.getNumberOfPages()
  for (let p = 1; p <= pages; p++) {
    doc.setPage(p)
    doc.setFont('Roboto', 'normal')
    doc.setFontSize(7.5)
    doc.setTextColor(140, 140, 140)
    doc.text(`KitBag 721 · kitbag721.pl · dane: Open-Meteo (${r.model.name}), NOAA SWPC · Dokument poglądowy - decyzję o locie podejmuje dowódca/pilot · ${p}/${pages}`, 14, PH - 8)
  }
  doc.setTextColor(0, 0, 0)

  pdfDlg.value = false
  doc.save(`ocena-bsp-${props.date}.pdf`)
}

function buildAdvice ({ temp2, vis, precip, gustMax, profile, thunder, cape, tier, freeze, cloudBaseMin }) {
  const pilot = []
  const gear = []
  if (temp2 && temp2.min < 0) {
    pilot.push('Ciepło się ubrać, uważać na odmrożenia')
    gear.push('Trzymać baterie przy ciele — zimno skraca czas lotu; start z baterią ogrzaną')
  }
  if (precip > 0) {
    pilot.push('Ochrona przed opadami, suche rękawice')
    gear.push('Osłonić sprzęt przed deszczem/śniegiem (elektronika, kamera)')
  }
  if (gustMax != null && gustMax > 10) pilot.push('Osłonić ciało od wiatru')
  const icing = profile.filter(p => p.icingTimes.length)
  if (icing.length) {
    pilot.push(`UWAGA NA OBLODZENIE od ${icing[0].height} m AGL — unikać chmur i mżawki`)
    gear.push('Po locie sprawdzić śmigła pod kątem lodu')
  }
  if (cloudBaseMin != null) pilot.push(`Szacowana podstawa chmur ~${cloudBaseMin} m AGL — nie wchodzić w chmury, utrzymać VLOS`)
  const shear = profile.find(p => p.flags.some(f => f.key === 'shear'))
  if (shear) pilot.push(`Uskok wiatru w warstwie ${shear.shearLayer} m — wznosić się powoli, obserwować dryf i pobór prądu`)
  const higher = profile.filter(p => p.max != null)
  if (higher.length > 1 && higher[higher.length - 1].max > higher[0].max * 1.7) {
    pilot.push('Wiatr wyraźnie narasta z wysokością — planować powrót pod wiatr, z zapasem baterii')
  }
  if (vis && vis.min < 3000) pilot.push('Ograniczona widoczność — kontrolować otoczenie, radar pogodowy')
  if (thunder || (cape && cape.max > 500)) {
    pilot.push('Kontrolować otoczenie i radar pogodowy — ryzyko konwekcji')
    gear.push('Mieć plan awaryjnego lądowania')
  }
  if (freeze && freeze.min.agl < 1000 && precip > 0) gear.push(`Granica mrozu od ${fmtFreeze0(freeze.min.agl)} nad terenem — opady mogą być marznące`)
  if (!pilot.length) pilot.push('Warunki pozwalają na standardowe operowanie')
  if (!gear.length) gear.push('Standardowe procedury przedlotowe')
  gear.push(`Limit wiatru (${tier.label}): ${fmt1(tier.wind)} m/s, porywy ${fmt1(tier.gust)} m/s`)
  return { pilot, gear }
}
</script>

<style scoped>
.sig-muted {
  color: var(--app-text-muted, #617080);
}

.soft-card {
  background: var(--app-surface-2, rgba(0, 0, 0, 0.02));
  border-color: var(--app-border, rgba(0, 0, 0, 0.1));
  border-radius: 12px;
}

.verdict {
  border-left: 5px solid;
}
.verdict--go {
  background: rgba(46, 125, 50, 0.12);
  border-left-color: #2e7d32;
}
.verdict--warn {
  background: rgba(249, 168, 37, 0.14);
  border-left-color: #f9a825;
}
.verdict--no {
  background: rgba(198, 40, 40, 0.12);
  border-left-color: #c62828;
}

.model-toggle {
  border: 1px solid var(--app-border, rgba(0, 0, 0, 0.12));
}

.pi-head {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: 8px;
  row-gap: 2px;
}
.pi-speed {
  font-size: 1.1rem;
  font-weight: 700;
}
.pi-badge {
  font-size: 11px;
  padding: 3px 6px;
}
.pi-readings {
  display: flex;
  flex-wrap: wrap;
  column-gap: 14px;
  row-gap: 2px;
  margin-top: 4px;
}
.pi-reading {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  white-space: nowrap;
}
.pi-models {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 2px 8px;
  font-size: 12px;
  margin-top: 4px;
}
.pi-model {
  white-space: nowrap;
  padding: 0 4px;
  border-radius: 4px;
  background: var(--app-surface-2, rgba(0, 0, 0, 0.04));
}
.pi-model--top {
  background: rgba(249, 168, 37, 0.25);
}
.pi-neighbours {
  font-size: 12px;
  margin-top: 4px;
}
.pi-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  margin-top: 6px;
}
.pi-chips .q-chip {
  margin: 0;
}
.detail-card {
  width: 560px;
  max-width: 96vw;
}
.detail-table th,
.detail-table td {
  padding: 4px 6px;
}
.detail-table .tr-interp td {
  font-style: italic;
}
.detail-table tbody tr {
  transition: background-color 120ms ease;
}
.detail-table tbody tr.tr-active td:not(.q-no):not(.q-warn) {
  background: rgba(25, 118, 210, 0.12);
}
.detail-table tbody tr.tr-active td {
  font-weight: 700;
}
.detail-table tbody tr.tr-active td:first-child {
  box-shadow: inset 4px 0 0 var(--q-primary);
}
.height-detail {
  border-radius: 10px;
  border-color: var(--q-primary);
}
.hour-select {
  min-width: 170px;
}
.hour-table th:first-child,
.hour-table td:first-child {
  position: sticky;
  left: 0;
  z-index: 1;
  background: var(--app-surface, #fff);
}
@media (max-width: 599px) {
  .profile-item {
    padding: 8px 8px 8px 6px;
  }
  .pi-avatar {
    min-width: 52px;
    padding-right: 8px;
  }
  .pi-speed {
    font-size: 1rem;
  }
  .height-avatar .ha-num {
    font-size: 15px;
  }
  .height-avatar .ha-unit {
    font-size: 8px;
  }
  .pi-readings {
    column-gap: 10px;
    font-size: 13px;
  }
  .pi-chip {
    font-size: 12px;
  }
  .hour-table th,
  .hour-table td {
    padding: 3px 4px;
    font-size: 12px;
  }
  .full-width-xs {
    width: 100%;
  }
}

.help-exp {
  border: 1px solid var(--app-border, rgba(0, 0, 0, 0.1));
  border-radius: 10px;
  overflow: hidden;
}
.help-list {
  margin: 0;
  padding-left: 18px;
}
.help-list li {
  margin-bottom: 6px;
}

.profile-list {
  border-radius: 12px;
  overflow: hidden;
  border-color: var(--app-border, rgba(0, 0, 0, 0.1));
}
.profile-item {
  border-left: 4px solid transparent;
  padding-top: 10px;
  padding-bottom: 10px;
}
.pi--over { border-left-color: #c62828; background: rgba(198, 40, 40, 0.05); }
.pi--near { border-left-color: #f9a825; background: rgba(249, 168, 37, 0.06); }
.pi--ok { border-left-color: #2e7d32; }
.pi--none { border-left-color: #9e9e9e; }

.height-avatar .ha-num {
  font-size: 18px;
  font-weight: 700;
  line-height: 1;
}
.height-avatar .ha-unit {
  font-size: 9px;
  line-height: 1;
  margin-top: 3px;
  opacity: 0.9;
}
.pct-label {
  font-size: 11px;
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(128px, 1fr));
  grid-auto-rows: 1fr;
  gap: 8px;
}
.stat-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  padding: 8px 10px;
}
.stat-head {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
.stat-label,
.stat-src {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  /* zapas na lewy wysięg glifów (A, O), inaczej overflow je przycina */
  padding-left: 2px;
  margin-left: -2px;
}
.stat-label {
  flex: 1;
  min-width: 0;
  font-size: 12px;
  color: var(--app-text-muted, #617080);
}
.stat-info {
  margin: -4px -4px -4px 0;
}
.stat-value {
  font-size: 16px;
  font-weight: 700;
  line-height: 1.25;
  margin: 4px 0 2px;
  overflow-wrap: anywhere;
}
.stat-note-pop {
  max-width: 300px;
  font-size: 13px;
}
.stat-note {
  font-size: 11px;
  line-height: 1.3;
  margin-top: 2px;
}
.stat-src {
  font-size: 10px;
}

.advice-ico {
  min-width: 24px;
  padding-right: 6px;
}

.hour-table {
  border-radius: 10px;
  overflow-x: auto;
}
.hour-table th,
.hour-table td {
  white-space: nowrap;
  padding: 4px 6px;
}
.hour-table .th-interp,
.hour-table .td-interp {
  font-style: italic;
}
td.q-warn {
  background: rgba(249, 168, 37, 0.22);
}
td.q-no {
  background: rgba(198, 40, 40, 0.22);
  font-weight: 700;
}
.th-sub {
  font-size: 10px;
  font-weight: 400;
  opacity: 0.75;
}
.cell-val {
  font-weight: 600;
}

.legend-warn {
  background: rgba(249, 168, 37, 0.25);
  border-radius: 4px;
  padding: 0 4px;
}
.legend-no {
  background: rgba(198, 40, 40, 0.22);
  border-radius: 4px;
  padding: 0 4px;
}
</style>
