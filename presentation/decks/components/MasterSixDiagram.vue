<script setup>
import { computed } from 'vue'

const props = defineProps({ kind: { type: String, required: true } })
const branchKinds = ['same', 'bagFit', 'forest', 'bagPredict', 'boostPredict']
const cycleKinds = ['quadratic', 'general', 'classifier']
const starts = {
  same: 'Одна выборка D · одни настройки CART',
  bagFit: 'Одна обучающая выборка D',
  forest: 'Одна обучающая выборка D',
  bagPredict: 'Новый объект x',
  boostPredict: 'Новый объект x',
}
const chips = ['1 · 2 · 2 · 4 · 5', '3 · 3 · 1 · 5 · 3', '2 · 4 · 1 · 4 · 5']
const cycles = {
  quadratic: [
    ['Остатки', 'rᵢₘ = yᵢ − Fₘ₋₁(xᵢ)'],
    ['Дерево на (xᵢ, rᵢₘ)', 'Квадратичный критерий'],
    ['Обновление', 'Fₘ = Fₘ₋₁ + ηhₘ'],
  ],
  general: [
    ['Текущие прогнозы', 'zᵢ = Fₘ₋₁(xᵢ)'],
    ['Псевдоостатки', 'gᵢₘ = −∂L(yᵢ, zᵢ)/∂zᵢ'],
    ['Дерево на (xᵢ, gᵢₘ)', 'При необходимости', 'уточняем листья'],
    ['Обновление', 'Fₘ = Fₘ₋₁ + ηhₘ'],
  ],
  classifier: [
    ['Текущий score', 'zᵢ = Fₘ₋₁(xᵢ)'],
    ['Сигмоида', 'pᵢ = σ(zᵢ)'],
    ['Псевдоостатки', 'gᵢₘ = yᵢ − pᵢ'],
    ['Дерево на (xᵢ, gᵢₘ)', 'Листья по log loss'],
    ['Обновляем score', 'Fₘ = Fₘ₋₁ + ηhₘ'],
  ],
}
const centers = [180, 550, 920]
const pred = computed(() => props.kind.endsWith('Predict'))
const uid = computed(() => 'm06-arrow-' + props.kind)
const currentCycle = computed(() => cycles[props.kind] ?? [])
const gap = computed(() => currentCycle.value.length === 5 ? 16 : 36)
const cell = computed(() => (1100 - 2 * 5 - (currentCycle.value.length - 1) * gap.value) / currentCycle.value.length)
const stageNames = ['F₀', 'F₁', 'F₂', 'F₃']
const curve = 'M 68 86 C 112 180 205 245 300 251 C 385 261 482 212 560 178'
</script>

<template>
  <svg v-if="branchKinds.includes(kind)" class="m06-diagram m06-diagram-branches" viewBox="0 0 1100 330" role="img" :aria-label="starts[kind] + ' → три ветви ансамбля'">
    <defs><marker :id="uid" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="m06-arrow" /></marker></defs>
    <rect x="314" y="5" width="472" height="51" rx="8" class="m06-node" />
    <text x="550" y="38">{{ starts[kind] }}</text>
    <path v-for="x in centers" :key="x" :d="'M550 56V78H'+x+'V101'" class="m06-edge" :marker-end="'url(#'+uid+')'" />
    <g v-for="(x,i) in centers" :key="'trees-'+i" :transform="'translate('+x+',0)'">
      <rect x="-148" y="105" width="296" height="47" rx="6" class="m06-node" />
      <text y="135">{{ pred ? 'Дерево ' + (i+1) : kind === 'same' ? 'Один и тот же CART' : 'Бутстреп: ' + chips[i] }}</text>
      <path d="M0 152V169M0 169L-49 209M0 169L49 209M-49 209L-74 239M-49 209L-25 239M49 209L25 239M49 209L74 239" class="m06-edge" />
      <circle cy="169" r="8" class="m06-root" /><circle cx="-49" cy="209" r="8" class="m06-root" /><circle cx="49" cy="209" r="8" class="m06-root" />
      <rect v-for="leaf in [-74,-25,25,74]" :key="leaf" :x="leaf-8" y="231" width="16" height="16" rx="3" class="m06-node" />
      <template v-if="kind === 'forest'">
        <text y="273" class="m06-diagram-alt">Новые кандидаты в узлах</text>
      </template>
      <template v-else-if="pred">
        <text y="273">{{ (kind === 'bagPredict' ? ['T₁(x)', 'T₂(x)', 'T₃(x)'] : ['h₁(x)', 'h₂(x)', 'h₃(x)'])[i] }}</text>
        <path :d="'M0 282Q0 313 '+(550-x)+' 320'" class="m06-edge" />
      </template>
      <text v-else y="277" class="m06-diagram-alt">{{ kind === 'same' ? 'То же дерево' : 'Дерево ' + (i+1) }}</text>
    </g>
    <g v-if="pred">
      <rect x="365" y="295" width="370" height="35" rx="6" class="m06-node-accent" />
      <text x="550" y="320">{{ kind === 'bagPredict' ? 'Среднее прогнозов' : 'Сумма поправок и старт' }}</text>
    </g>
  </svg>
  <svg v-else-if="cycleKinds.includes(kind)" class="m06-diagram" viewBox="0 0 1100 253" role="img" aria-label="Операции одной итерации с обратной стрелкой к её началу">
    <defs><marker :id="uid" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="m06-arrow" /></marker></defs>
    <g v-for="(lines,i) in currentCycle" :key="i" :transform="'translate('+(5+i*(cell+gap))+',0)'">
      <rect y="45" :width="cell" height="102" rx="8" :class="i === currentCycle.length-1 ? 'm06-node-accent' : 'm06-node'" />
      <text :x="cell/2" y="75" class="m06-diagram-bold">{{ lines[0] }}</text>
      <text v-for="(line,j) in lines.slice(1)" :key="line" :x="cell/2" :y="103+j*25">{{ line }}</text>
      <path v-if="i < currentCycle.length-1" :d="'M'+cell+' 97h'+(gap-3)" class="m06-edge" :marker-end="'url(#'+uid+')'" />
    </g>
    <path :d="'M'+(1095-cell/2)+' 152V206H'+(5+cell/2)+'V153'" class="m06-edge" :marker-end="'url(#'+uid+')'" />
    <text x="550" y="234" class="m06-diagram-alt">Следующая итерация: пересчитываем прогнозы</text>
  </svg>
  <svg v-else-if="kind === 'sequential'" class="m06-diagram" viewBox="0 0 550 385" role="img" aria-label="Вертикальная цепочка: из F₀ получаем F₁, F₂, F₃ добавлением разных деревьев">
    <defs><marker :id="uid" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="m06-arrow" /></marker></defs>
    <g v-for="(name,i) in stageNames" :key="name" :transform="'translate(0,'+(i*104)+')'">
      <rect x="35" y="9" width="190" height="54" rx="7" class="m06-node" /><text x="130" y="45" class="m06-diagram-bold">{{ name }}</text>
      <template v-if="i < 3">
        <path d="M130 63V107" class="m06-edge" :marker-end="'url(#'+uid+')'" /><path d="M288 85H140" class="m06-edge" :marker-end="'url(#'+uid+')'" />
        <rect x="290" y="60" width="210" height="51" rx="7" class="m06-node-accent" />
        <text x="395" y="93">{{ ['Дерево h₁','Дерево h₂','Дерево h₃'][i] }}</text>
      </template>
    </g>
  </svg>
  <svg v-else-if="kind === 'interaction' || kind === 'similar'" class="m06-diagram m06-diagram-tree" viewBox="0 0 1100 320" role="img" :aria-label="kind === 'interaction' ? 'Дерево с условиями по району и площади' : 'Два похожих корневых разбиения по площади'" >
    <template v-if="kind==='interaction'">
      <rect x="453" y="8" width="194" height="46" rx="6" class="m06-node" /><text x="550" y="39">Район — центр?</text>
      <path d="M550 54L277 122M550 54L823 122M277 173L141 257M277 173L413 257M823 173L687 257M823 173L959 257" class="m06-edge" />
      <text x="392" y="83" class="m06-diagram-alt">да</text><text x="708" y="83" class="m06-diagram-alt">нет</text>
      <rect x="169" y="122" width="216" height="51" rx="6" class="m06-node" /><rect x="715" y="122" width="216" height="51" rx="6" class="m06-node" />
      <text x="277" y="155">Площадь ≤ 60?</text><text x="823" y="155">Площадь ≤ 75?</text>
      <text v-for="(x,i) in [196,357,744,907]" :key="x" :x="x" y="211" class="m06-diagram-alt">{{ i%2 === 0 ? 'да' : 'нет' }}</text>
      <g v-for="(x,i) in [141,413,687,959]" :key="'leaf-'+x"><rect :x="x-74" y="256" width="148" height="54" rx="6" class="m06-node-accent" /><text :x="x" y="292">{{ ['+2','+5','0','+3'][i] }}</text></g>
    </template>
    <template v-else>
      <g v-for="(x,i) in [265,835]" :key="x" :transform="'translate('+x+',0)'">
        <text y="26" class="m06-diagram-alt">Дерево {{i+1}} · свой бутстреп</text>
        <path d="M0 99L-116 163M0 99L116 163M-116 207L-177 260M-116 207L-55 260M116 207L55 260M116 207L177 260" class="m06-edge" />
        <rect x="-120" y="53" width="240" height="46" rx="6" class="m06-node-accent" />
        <text y="84">{{ i ? 'Площадь ≤ 61 м²?' : 'Площадь ≤ 60 м²?' }}</text>
        <g v-for="(dx,j) in [-116,116]" :key="dx">
          <rect :x="dx-94" y="162" width="188" height="46" rx="6" class="m06-node" />
          <text :x="dx" y="193">{{ j ? (i ? 'Есть лифт?' : 'Этаж ≤ 3?') : (i ? 'Возраст ≤ 20?' : 'Центр?') }}</text>
        </g>
        <circle v-for="dx in [-177,-55,55,177]" :key="dx" :cx="dx" cy="260" r="8" class="m06-root" />
      </g>
    </template>
  </svg>
  <svg v-else-if="kind === 'gradientStump'" class="m06-diagram" viewBox="0 0 625 395" role="img" aria-label="Пень со значениями 4 и −0,5 приближает псевдоостатки; новый объект попадает в правый лист">
    <path d="M90 38V320H602M90 207H602" fill="none" class="m06-edge" />
    <text x="278" y="25" class="m06-diagram-alt">Псевдоостаток / поправка</text>
    <text x="522" y="379" class="m06-diagram-alt">Признак x</text>
    <path d="M91 71H239V224H600" fill="none" stroke="#087969" stroke-width="5" />
    <path d="M486 320V224" fill="none" stroke="#2864b4" stroke-dasharray="7 6" stroke-width="3" />
    <circle cx="161" cy="71" r="9" class="m06-dot" /><circle cx="326" cy="275" r="9" class="m06-dot" /><circle cx="554" cy="173" r="9" class="m06-dot" />
    <circle cx="486" cy="224" r="9" class="m06-root" />
    <text x="62" y="79">4</text><text x="54" y="280">−2</text><text x="65" y="181">1</text><text x="54" y="213">0</text>
    <text x="486" y="350" class="m06-diagram-alt">новый x</text><text x="538" y="250">−0,5</text>
  </svg>
  <svg v-else-if="kind === 'stage' || kind === 'early'" class="m06-diagram" viewBox="0 0 615 395" role="img" aria-label="Условная валидационная кривая с отмеченной лучшей стадией и границей обучения">
    <path d="M68 51V312H595" fill="none" class="m06-edge" />
    <text x="145" y="36" class="m06-diagram-alt">Validation MSE</text>
    <path v-if="kind==='stage'" :d="curve" fill="none" stroke="#2864b4" stroke-width="4" />
    <template v-else>
      <path d="M68 86C112 180 205 245 300 251C343 256 378 247 419 231" fill="none" stroke="#2864b4" stroke-width="4" />
      <path d="M419 231C473 215 518 194 560 178" fill="none" stroke="#b8c8d6" stroke-width="3" stroke-dasharray="5 6" />
    </template>
    <path d="M310 251V312" class="m06-edge m06-dash" /><circle cx="310" cy="251" r="7" class="m06-root" />
    <text x="303" y="347" class="m06-diagram-alt">Лучшая стадия</text>
    <path :d="kind==='stage' ? 'M560 178V312' : 'M419 231V312'" class="m06-edge m06-dash" />
    <circle :cx="kind==='stage' ? 560 : 419" :cy="kind==='stage' ? 178 : 231" r="8" class="m06-dot" />
    <text :x="kind==='stage' ? 518 : 483" y="347" class="m06-diagram-alt">{{ kind==='stage' ? 'Все M построены' : 'Остановка' }}</text>
    <text x="396" y="385" class="m06-diagram-alt">Число деревьев · условная схема</text>
  </svg>
  <svg v-else class="m06-diagram" :class="{ 'm06-diagram-compact': kind==='final' }" viewBox="0 0 1100 150" role="img" :aria-label="kind==='final' ? 'Параллельное усреднение и последовательное сложение' : 'Сумма поправок, сигмоида, вероятность и класс'">
    <defs><marker :id="uid" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto"><path d="M0 0L8 4 0 8Z" class="m06-arrow" /></marker></defs>
    <g v-if="kind==='final'">
      <path d="M90 75H175L251 28M175 75H251M175 75L251 122M322 28L390 75M322 75H390M322 122L390 75" class="m06-edge" />
      <text x="62" y="82">x</text>
      <g v-for="(y,i) in [10,57,104]" :key="y"><rect x="250" :y="y" width="73" height="36" rx="5" class="m06-node" /><text x="286" :y="y+25">{{ ['T₁','T₂','T₃'][i] }}</text></g>
      <rect x="389" y="53" width="136" height="44" rx="6" class="m06-node-accent" /><text x="457" y="83">Среднее</text>
      <g v-for="(x,i) in [596,729,862,995]" :key="x">
        <rect :x="x" y="53" width="70" height="44" rx="6" class="m06-node" /><text :x="x+35" y="83">{{ stageNames[i] }}</text>
        <path v-if="i<3" :d="'M'+(x+70)+' 75h58'" class="m06-edge" :marker-end="'url(#'+uid+')'" />
        <text v-if="i<3" :x="x+100" y="43">{{ ['+ηh₁','+ηh₂','+ηh₃'][i] }}</text>
      </g>
    </g>
    <g v-else v-for="(lines,i) in [['Новый x'],['Константа +','поправки'],['Итоговый score'],['Сигмоида →','вероятность'],['Порог → класс']]" :key="i" :transform="'translate('+(i*222)+',0)'">
      <rect x="3" y="35" width="199" height="80" rx="7" :class="i===4 ? 'm06-node-accent' : 'm06-node'" />
      <text x="103" :y="lines.length===1 ? 83 : 69">{{ lines[0] }}</text>
      <text v-if="lines[1]" x="103" y="96">{{ lines[1] }}</text>
      <path v-if="i<4" d="M202 76h19" class="m06-edge" :marker-end="'url(#'+uid+')'" />
    </g>
  </svg>
</template>
