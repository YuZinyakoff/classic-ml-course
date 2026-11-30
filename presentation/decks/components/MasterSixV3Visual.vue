<script setup>
import { computed } from 'vue'
import '../masters-week06-v3.css'

const props = defineProps({
  kind: { type: String, required: true },
  stage: { type: Number, default: 0 },
})
const arrow = computed(() => 'm06-v3-arrow-' + props.kind)
const slots = [155, 475, 795]
const answer = [9, 3, 6]
const updated = [7, 3, 6]
const pointX = i => 132 + 141 * i
const forecastY = y => 295 - 30 * (y - 2)
const stumpY = y => 171 - 57 * y
const sigmoidX = z => 372 + 51 * z
const sigmoidY = p => 291 - 243 * p
const sigmoid = z => 1 / (1 + Math.exp(-z))
const sigmoidLine = Array.from({ length: 101 }, (_, i) => {
  const z = -5 + i / 10
  return sigmoidX(z) + ',' + sigmoidY(sigmoid(z))
}).join(' ')
const panelY = p => 342 - (p - 5) * 22
const interaction = [
  { title: 'Без взаимодействия', center: [12, 15], edge: [7, 10], change: '+3' },
  { title: 'С взаимодействием', center: [12, 15], edge: [7, 7], change: '0' },
]
const trainNodes = [
  { x: 39, y: 30, head: '1 · Текущий score', body: 'zᵢ = Fₘ₋₁(xᵢ)', type: 'blue' },
  { x: 407, y: 30, head: '2 · Вероятность', body: 'pᵢ = σ(zᵢ)', type: 'green' },
  { x: 775, y: 30, head: '3 · Псевдоостаток', body: 'gᵢₘ = yᵢ − pᵢ', type: 'orange' },
  { x: 775, y: 193, head: '4 · Дерево регрессии', body: 'RSS на парах (xᵢ, gᵢₘ)', type: 'plain' },
  { x: 407, y: 193, head: '5 · Подбор значений', headNext: 'в листьях', body: 'Поправки к score по log loss', type: 'plain' },
  { x: 39, y: 193, head: '6 · Обновление score', body: 'Fₘ = Fₘ₋₁ + ηhₘ', type: 'blue' },
]
</script>

<template>
  <svg v-if="kind === 'gradientFlow'" class="m06-diagram m06-v3-graph v3-gradient-flow" viewBox="0 0 950 215" role="img" :aria-label="stage ? 'Изменение второй координаты влияет на сумму через вторую потерю' : 'Три прогноза связаны каждый со своей потерей; три потери складываются'">
    <defs><marker :id="arrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5 0 7Z" class="v3-arrowhead" /></marker></defs>
    <g v-for="(x,i) in slots" :key="x" :class="stage && i===1 ? 'v3-emphasis' : ''">
      <path :d="'M'+x+' 52V77'" class="v3-edge" :marker-end="'url(#'+arrow+')'" />
      <path :d="'M'+x+' 133Q'+x+' 160 '+(355+120*i)+' 174'" class="v3-edge" :marker-end="'url(#'+arrow+')'" />
      <rect :x="x-60" y="8" width="120" height="44" rx="7" class="v3-node" />
      <text :x="x" y="38">{{ ['z₁','z₂','z₃'][i] }}</text>
      <rect :x="x-102" y="79" width="204" height="54" rx="7" class="v3-node" />
      <text :x="x" y="114">{{ ['L(y₁, z₁)','L(y₂, z₂)','L(y₃, z₃)'][i] }}</text>
    </g>
    <rect x="313" y="176" width="324" height="37" rx="7" class="v3-node v3-blue" />
    <text x="475" y="202">Сумма потерь Q(z)</text>
  </svg>

  <svg v-else-if="kind === 'huberStep'" class="m06-diagram m06-v3-graph" viewBox="0 0 632 390" role="img" aria-label="У Хьюбера прогнозы 5, 5, 5 меняются до 7, 3, 6: вверх, вниз, вверх">
    <defs><marker :id="arrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5 0 7Z" class="v3-green-fill" /></marker></defs>
    <path d="M75 48V297H600" class="v3-edge" />
    <text x="185" y="29">Ответ / прогноз</text>
    <text x="516" y="329">Признак x</text>
    <g v-for="v in [3,5,7,9]" :key="v">
      <path :d="'M75 '+forecastY(v)+'H600'" class="v3-gridline" />
      <text x="52" :y="forecastY(v)+8">{{ v }}</text>
    </g>
    <g v-for="(y,i) in answer" :key="i">
      <line :x1="pointX(i)" :x2="pointX(i)" :y1="forecastY(5)" :y2="forecastY(updated[i])+(updated[i]>5?10:-10)" class="v3-green-line" :marker-end="'url(#'+arrow+')'" />
      <circle :cx="pointX(i)" :cy="forecastY(5)" r="7.5" class="v3-muted" />
      <circle :cx="pointX(i)" :cy="forecastY(updated[i])" r="7.5" class="v3-green-fill" />
      <circle :cx="pointX(i)" :cy="forecastY(y)" r="13.5" class="v3-answer" />
      <text :x="pointX(i)" y="325">{{ i+1 }}</text>
    </g>
    <circle cx="52" cy="364" r="10" class="v3-answer" /><text x="108" y="372">Ответ</text>
    <circle cx="205" cy="364" r="7.5" class="v3-muted" /><text x="298" y="372">Был прогноз</text>
    <circle cx="423" cy="364" r="7.5" class="v3-green-fill" /><text x="522" y="372">Стал прогноз</text>
  </svg>

  <svg v-else-if="kind === 'huberStump'" class="m06-diagram m06-v3-graph" viewBox="0 0 650 365" role="img" aria-label="Псевдоостатки 2, −2, 1; пень с порогом 1,5 даёт 2 слева и −0,5 справа, в том числе при x=4">
    <path d="M85 46V308H623" class="v3-edge" />
    <text x="289" y="26">Псевдоостаток / поправка</text>
    <g v-for="v in [-2,-1,0,1,2]" :key="v">
      <path :d="'M85 '+stumpY(v)+'H623'" class="v3-gridline" /><text x="61" :y="stumpY(v)+8">{{ v }}</text>
    </g>
    <path :d="'M86 '+stumpY(2)+'H202V'+stumpY(-.5)+'H623'" class="v3-green-line" />
    <line x1="555" x2="555" :y1="stumpY(-.5)" y2="308" class="v3-edge v3-dash" />
    <circle v-for="(v,i) in [2,-2,1]" :key="i" :cx="138+139*i" :cy="stumpY(v)" r="8" class="v3-orange-fill" />
    <circle cx="555" :cy="stumpY(-.5)" r="8" class="v3-green-fill" />
    <text x="582" :y="stumpY(-.5)-10">−0,5</text>
    <text x="138" y="341">1</text><text x="277" y="341">2</text><text x="416" y="341">3</text>
    <text x="555" y="341">4 (новый x)</text>
  </svg>

  <svg v-else-if="kind === 'gradientGeometry'" class="m06-diagram m06-v3-graph" viewBox="0 0 626 270" role="img" aria-label="Из общего начала выходят антиградиент и допустимая поправка. Пунктир соединяет концы векторов.">
    <defs>
      <marker :id="arrow+'-green'" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5 0 7Z" class="v3-green-fill" /></marker>
      <marker :id="arrow+'-orange'" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5 0 7Z" class="v3-orange-fill" /></marker>
    </defs>
    <path d="M86 218H585M86 218V28" class="v3-edge" />
    <path d="M86 218L440 62" class="v3-orange-line" :marker-end="'url(#'+arrow+'-orange)'" />
    <path d="M86 218L368 158" class="v3-green-line" :marker-end="'url(#'+arrow+'-green)'" />
    <path d="M440 62L368 158" class="v3-edge v3-dash" />
    <text x="440" y="37" class="v3-orange-fill">Антиградиент</text>
    <text x="352" y="197" class="v3-green-fill">Поправка дерева</text>
    <text x="486" y="115">Расстояние</text>
    <text x="523" y="252">Координата 1</text><text x="23" y="137" transform="rotate(-90 23 137)">Координата 2</text>
  </svg>

  <svg v-else-if="kind === 'leafDecision' || kind === 'leafRefine'" class="m06-diagram m06-v3-graph" :class="{ 'v3-leaf-decision': kind==='leafDecision' }" viewBox="0 0 1100 275" role="img" :aria-label="kind==='leafRefine' ? 'Уточняются значения +1 и −1 до +4 и −10 без изменения структуры' : 'У двух деревьев одинаковые разбиения, но разные значения листьев'">
    <defs><marker :id="arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="v3-arrowhead" /></marker></defs>
    <g v-for="(x,i) in [242,858]" :key="x" :transform="'translate('+x+' 0)'">
      <text y="26" class="v3-strong">{{ i ? 'Значения по исходной потере' : 'Дерево на псевдоостатках' }}</text>
      <rect x="-135" y="57" width="270" height="47" rx="7" class="v3-node" /><text y="88">То же разбиение</text>
      <path d="M0 104L-120 165M0 104L120 165" class="v3-edge" />
      <g v-for="(dx,j) in [-120,120]" :key="dx" :transform="'translate('+dx+' 0)'">
        <rect x="-104" y="165" width="208" height="53" rx="7" class="v3-node" :class="i ? 'v3-green' : 'v3-blue'" />
        <text y="199" class="v3-strong">{{ kind==='leafRefine' ? (i ? ['+4','−10'] : ['+1','−1'])[j] : (i ? ['Новая величина','Новая величина'] : ['Среднее слева','Среднее справа'])[j] }}</text>
        <text v-if="kind==='leafRefine'" y="248" class="v3-caption">{{ ['2; 4; 100','−20; −10; −5'][j] }}</text>
      </g>
    </g>
    <path d="M456 130H642" class="v3-edge" :marker-end="'url(#'+arrow+')'" /><text x="550" y="111" class="v3-caption">Уточняем листья</text>
  </svg>

  <svg v-else-if="kind === 'sigmoid'" class="m06-diagram m06-v3-graph" viewBox="0 0 680 358" role="img" aria-label="Сигмоида: score 0 соответствует вероятности 0,5; score −1,386 соответствует 0,2">
    <path d="M79 47V291H649" class="v3-edge" />
    <text x="163" y="29">Вероятность класса 1</text>
    <polyline :points="sigmoidLine" class="v3-blue-line" />
    <g v-for="(z,i) in [-Math.log(4),0]" :key="i">
      <path :d="'M79 '+sigmoidY(sigmoid(z))+'H'+sigmoidX(z)+'V291'" class="v3-edge v3-dash" />
      <circle :cx="sigmoidX(z)" :cy="sigmoidY(sigmoid(z))" r="7" class="v3-green-fill" />
      <text :x="sigmoidX(z)" y="319">{{ i ? '0' : '−1,386' }}</text>
      <text x="53" :y="sigmoidY(sigmoid(z))+8">{{ i ? '0,5' : '0,2' }}</text>
    </g>
    <text x="56" y="55">1</text><text x="56" y="298">0</text><text x="576" y="340">Score z</text>
  </svg>

  <svg v-else-if="kind === 'scoreTrain'" class="m06-diagram m06-v3-graph" viewBox="0 0 1100 352" role="img" :aria-label="stage ? 'Score, вероятность, псевдоостаток, структура регрессионного дерева, подбор значений в листьях, обновление score' : 'Вычисляем score, вероятность и псевдоостаток'">
    <defs><marker :id="arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="v3-arrowhead" /></marker></defs>
    <path v-for="d in ['M325 73H401','M693 73H769']" :key="d" :d="d" class="v3-edge" :marker-end="'url(#'+arrow+')'" />
    <g v-show="stage > 0">
      <path v-for="d in ['M918 118V186','M775 236H700','M407 236H331','M39 236H14V73H33']" :key="d" :d="d" class="v3-edge" :marker-end="'url(#'+arrow+')'" />
      <text x="550" y="332" class="v3-caption">Следующая итерация: снова вычисляем текущий score</text>
    </g>
    <g v-for="(n,i) in trainNodes" v-show="i < 3 || stage > 0" :key="n.head" :transform="'translate('+n.x+' '+n.y+')'">
      <rect width="286" height="88" rx="8" class="v3-node" :class="'v3-'+n.type" />
      <text v-if="n.headNext" x="143" y="25" class="v3-strong"><tspan x="143">{{ n.head }}</tspan><tspan x="143" dy="24">{{ n.headNext }}</tspan></text>
      <text v-else x="143" y="35" class="v3-strong">{{ n.head }}</text>
      <text x="143" :y="n.headNext ? 74 : 65" class="v3-caption">{{ n.body }}</text>
    </g>
  </svg>

  <svg v-else-if="kind === 'interactions'" class="m06-diagram m06-v3-graph v3-interactions" viewBox="0 0 1100 417" role="img" aria-label="При росте площади с 50 до 65 в центре прогноз 12 → 15. На окраине без взаимодействия 7 → 10, со взаимодействием 7 → 7.">
    <g v-for="(panel,i) in interaction" :key="panel.title" :transform="'translate('+(i*548+5)+' 0)'">
      <text x="270" y="28" class="v3-strong">{{ panel.title }}</text>
      <text x="138" y="66" class="v3-caption">Прогноз цены, усл. ед.</text>
      <path d="M65 96V342H515" class="v3-edge" />
      <g v-for="y in [5,7,10,12,15]" :key="y">
        <path :d="'M65 '+panelY(y)+'H515'" class="v3-gridline" /><text x="43" :y="panelY(y)+8" class="v3-caption">{{ y }}</text>
      </g>
      <path :d="'M148 '+panelY(panel.center[0])+'L438 '+panelY(panel.center[1])" class="v3-blue-line" />
      <path :d="'M148 '+panelY(panel.edge[0])+'L438 '+panelY(panel.edge[1])" class="v3-green-line" />
      <circle v-for="(y,j) in panel.center" :key="'a'+j" :cx="148+290*j" :cy="panelY(y)" r="8" class="v3-blue-fill" />
      <circle v-for="(y,j) in panel.edge" :key="'b'+j" :cx="148+290*j" :cy="panelY(y)" r="8" class="v3-green-fill" />
      <text x="300" :y="panelY(13.5)-16" class="v3-blue-fill">Центр: +3</text>
      <text x="300" :y="panelY((7+panel.edge[1])/2)-16" class="v3-green-fill">Окраина: {{ panel.change }}</text>
      <text x="148" y="375">50</text><text x="438" y="375">65</text>
      <text x="273" y="407" class="v3-caption">Площадь, м²</text>
    </g>
  </svg>
</template>

<style scoped>
.m06-v3-graph { max-height: 370px; }
.m06-v3-graph.v3-gradient-flow { height: 213px; }
.m06-v3-graph.v3-leaf-decision { height: 244px; }
.m06-v3-graph.v3-interactions { height: 339px; }
.m06-v3-graph text { font-size: 23px; }
.m06-v3-graph .v3-strong { font-weight: 650; }
.m06-v3-graph .v3-caption { font-size: 21px; }
.v3-edge { fill: none; stroke: #587793; stroke-width: 2.5; }
.v3-dash { stroke-dasharray: 6 5; }
.v3-arrowhead { fill: #587793; }
.v3-node { fill: #f4f7fb; stroke: #a2bbdb; stroke-width: 1.5; }
.v3-node.v3-blue { fill: #e8f1ff; stroke: #87a9d9; }
.v3-node.v3-green { fill: #e9f5f1; stroke: #7dab9d; }
.v3-node.v3-orange, .v3-emphasis .v3-node { fill: #fff0df; stroke: #bd7536; }
.v3-emphasis .v3-edge { stroke: #a65110; stroke-width: 3.5; }
.v3-gridline { fill: none; stroke: #dbe5f0; stroke-width: 1.6; }
.v3-green-line, .v3-blue-line, .v3-orange-line { fill: none; stroke-width: 4; stroke-linecap: round; }
.v3-green-line { stroke: #087969; }
.v3-blue-line { stroke: #245dcd; }
.v3-orange-line { stroke: #a65110; }
.m06-v3-graph .v3-green-fill { fill: #087969; }
.m06-v3-graph .v3-blue-fill { fill: #245dcd; }
.m06-v3-graph .v3-orange-fill { fill: #a65110; }
.v3-muted { fill: #78889d; }
.v3-answer { fill: none; stroke: #172033; stroke-width: 2.6; }
</style>
