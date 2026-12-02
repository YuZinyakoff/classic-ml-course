---
theme: default
title: "Градиентный бустинг"
author: НИУ ВШЭ
info: Неделя 12 · Градиентный бустинг
colorSchema: light
highlighter: shiki
aspectRatio: 16/9
canvasWidth: 1280
routerMode: hash
remoteAssets: false
wakeLock: false
favicon: /assets/favicon.svg
fonts:
  provider: none
  sans: Segoe UI, Arial, sans-serif
  mono: Cascadia Code, Consolas, monospace
defaults:
  layout: default
  transition: fade
  class: week11 week12
duration: 90min
exportFilename: week-12-gradient-boosting
download: false
---

<!-- S01 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Градиентный бустинг" cover />
<div class="w11-body w12-body">
<div class="w11-cover-sub">От обучения на остатках к оптимизации функции предсказания</div>
<div class="w11-text">Деревья → ансамбль → последовательное улучшение прогноза</div>
</div>


---
title: "Как мы строили случайный лес"
---

<!-- S02 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Как мы строили случайный лес" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Обучающая выборка</div><b aria-hidden="true">→</b><div>Бутстреп-выборки и отдельные деревья</div><b aria-hidden="true">→</b><div>Среднее прогнозов</div></div>
<div><MathBlock formula="F_M(x)=\frac{1}{M}\sum_{m=1}^M h_m(x)." class="w11-compact-math" /></div>
<div class="w11-text">В регрессии каждое дерево учится предсказывать исходный ответ <MathBlock formula="y" class="w11-inline" :display="false" /> на своей бутстреп-выборке. В каждом узле оно рассматривает случайный набор признаков-кандидатов. Для обучения одного дерева прогнозы других не нужны.</div>
<div class="w11-result">При одинаковом разбросе и неполной корреляции прогнозов усреднение уменьшает их разброс. А что, если при обучении нового дерева использовать уже построенный ансамбль?</div>
</div>


---
title: "Ансамбль как сумма последовательных поправок"
---

<!-- S03 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Ансамбль как сумма последовательных поправок" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Отправная модель<br><MathBlock formula="F_0(x)" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Первая поправка<br><MathBlock formula="F_1(x)=F_0(x)+h_1(x)" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Вторая поправка<br><MathBlock formula="F_2(x)=F_1(x)+h_2(x)" class="w11-inline" :display="false" /></div></div>
<div><MathBlock formula="F_M(x)=F_0(x)+\sum_{m=1}^M h_m(x)." class="w11-compact-math" /></div>
<div class="w11-text">Совместно выбирать структуры и значения всех деревьев сложно. Поэтому на очередном шаге сохраняем прежний ансамбль и ищем одну функцию, которая улучшит его прогноз.</div>
<div class="w11-result">Стрелки показывают порядок обучения. На вход каждого сохранённого дерева по-прежнему поступают признаки объекта <MathBlock formula="x" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Какие задачи предстоит решить?"
---

<!-- S04 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Какие задачи предстоит решить?" />
<div class="w11-body w12-body">
<div class="w11-text">Бустинг — семейство последовательных ансамблей. Градиентный бустинг использует производные функции потерь; в градиентном бустинге над деревьями (GBDT) поправки строят деревья.</div>
<div class="w12-steps"><div><span class="w12-step-no">1</span>С какого прогноза начать?</div><div><span class="w12-step-no">2</span>Какую цель дать новому дереву?</div><div><span class="w12-step-no">3</span>Какую часть поправки добавить?</div><div><span class="w12-step-no">4</span>Когда остановить обучение?</div></div>
<div class="w11-result">Начнём с регрессии и квадратичной ошибки: здесь первые три шага можно разобрать на небольшом примере.</div>
</div>


---
title: "Лучшая начальная константа"
clicks: 1
---

<!-- S05 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Лучшая начальная константа" />
<div class="w11-body w12-body">
<div class="w11-text">Модель пока даёт один прогноз <MathBlock formula="c" class="w11-inline" :display="false" /> всем объектам. Выберем его так, чтобы сумма потерь была наименьшей. Множитель <MathBlock formula="1/2" class="w11-inline" :display="false" /> упрощает производную и не меняет точку минимума.</div>
<div><MathBlock formula="L(y,z)=\tfrac12(y-z)^2,\qquad \min_c\sum_{i=1}^{n}\tfrac12(y_i-c)^2." class="w11-compact-math" /></div>
<div v-click="1"><MathBlock formula="\sum_{i=1}^{n}(c-y_i)=0 \quad\Longrightarrow\quad c=\bar y=\frac1n\sum_{i=1}^n y_i." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1">Производная равна нулю в среднем ответов, а сумма квадратов выпукла. Поэтому <MathBlock formula="F_0(x)=\bar y" class="w11-inline" :display="false" />. Следующие поправки смогут зависеть от признаков.</div>
</div>


---
title: "Пример 1: шесть наблюдений и начальный прогноз"
---

<!-- S06 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Пример 1: шесть наблюдений и начальный прогноз" />
<div class="w11-body w12-body">
<div class="w11-grid w11-wide">
<figure class="w12-figure" style="--fig-h:400px"><img src="/assets/week-12/stump-initial.svg" alt="Ответы на шести объектах и постоянный прогноз 5" /></figure>
<div class="w11-stack">
<div class="w11-text">Для <MathBlock formula="x=(1,2,3,4,5,6)" class="w11-inline" :display="false" /> ответы равны <MathBlock formula="(1,2,3,5,7,12)" class="w11-inline" :display="false" />. Начальный прогноз — <MathBlock formula="30/6=5" class="w11-inline" :display="false" />.</div>
<div class="w11-small">Точки — ответы, горизонтальная линия — прогноз. Будем строить пни: каждое дерево имеет одно разбиение и два листа.</div>
<div class="w11-question">На каких объектах прогноз выше ответа, а на каких ниже?</div>
</div>
</div>
</div>


---
title: "Остатки подсказывают поправки"
clicks: 1
---

<!-- S07 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Остатки подсказывают поправки" />
<div class="w11-body w12-body">
<div><MathBlock formula="r_{im}=y_i-F_{m-1}(x_i)." class="w11-compact-math" /></div>
<div class="w11-text">Положительный остаток означает, что прогноз занижен. Например, при ответе 12 и прогнозе 5 нужно прибавить 7. При ответе 2 нужно вычесть 3.</div>
<table class="w11-table w12-tbl" v-click="1"><thead><tr><th scope="col">Признак <MathBlock formula="x_i" class="w11-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ <MathBlock formula="y_i" class="w11-inline" :display="false" /></th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row">Начальный прогноз</th><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td></tr><tr><th scope="row">Остаток <MathBlock formula="r_{i1}" class="w11-inline" :display="false" /></th><td>−4</td><td>−3</td><td>−2</td><td>0</td><td>2</td><td>7</td></tr></tbody></table>
<div class="w11-result" v-click="1">В этом примере слева полезны отрицательные поправки, справа — положительные. Дерево позволит связать знак и величину поправки с признаком <MathBlock formula="x" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Поправка должна работать на новых объектах"
---

<!-- S08 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Поправка должна работать на новых объектах" />
<div class="w11-body w12-body">
<div class="w11-text">На обучении остаток известен, потому что известен ответ. Для нового объекта ответа нет. Поэтому обучим функцию <MathBlock formula="h(x)" class="w11-inline" :display="false" /> оценивать поправку по признакам.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Величина</th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Признак <MathBlock formula="x_i" class="w11-inline" :display="false" /></th><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><th scope="row">Прежняя цель <MathBlock formula="y_i" class="w11-inline" :display="false" /></th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row" class="w12-mark">Новая цель <MathBlock formula="r_{i1}" class="w11-inline" :display="false" /></th><td>−4</td><td>−3</td><td>−2</td><td>0</td><td>2</td><td>7</td></tr></tbody></table>
<div class="w11-result">Строки и признаки сохранились; поменялся только целевой столбец. В остатках есть и закономерность, и шум. Почему для этой задачи подходит дерево с квадратичным критерием?</div>
</div>


---
title: "Почему обучение на остатках уменьшает MSE"
clicks: 2
---

<!-- S09 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Почему обучение на остатках уменьшает MSE" />
<div class="w11-body w12-body">
<div class="w11-text">Сначала рассмотрим полное добавление <MathBlock formula="h" class="w11-inline" :display="false" />. Ошибка нового ансамбля на объекте равна прежнему остатку за вычетом поправки:</div>
<div v-click="1"><MathBlock formula="y_i-\bigl(F_{m-1}(x_i)+h(x_i)\bigr)=r_{im}-h(x_i)." class="w11-compact-math" /></div>
<div v-click="2"><MathBlock formula="\underbrace{\sum_i (y_i-F_{m-1}(x_i)-h(x_i))^2}_{\text{сумма квадратов ошибок нового ансамбля}}=\underbrace{\sum_i(r_{im}-h(x_i))^2}_{\text{сумма квадратов ошибок дерева на остатках}}." class="w11-compact-math" /></div>
<div class="w11-result" v-click="2">Деление на <MathBlock formula="n" class="w11-inline" :display="false" /> даёт MSE. Квадратичный CART ищет разбиения, уменьшающие эту сумму. Выбор разбиения жадный: глобального оптимума для глубокого дерева мы не обещаем.</div>
</div>


---
title: "Сколько от поправки прибавлять?"
clicks: 1
---

<!-- S10 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Сколько от поправки прибавлять?" />
<div class="w11-body w12-body">
<div><MathBlock formula="F_m(x)=F_{m-1}(x)+\eta h_m(x),\qquad 0&lt;\eta\le1." class="w11-compact-math" /></div>
<div class="w11-text">Дерево приближает обучающие остатки, в которых есть и закономерность, и шум. Темп обучения <MathBlock formula="\eta" class="w11-inline" :display="false" /> ограничивает величину поправки: модель меняется постепенно. Это один из способов регуляризации.</div>
<div class="w11-flow" v-click="1"><div>Текущий прогноз: 5</div><b aria-hidden="true">→</b><div>Поправка дерева: +4</div><b aria-hidden="true">→</b><div>Полный шаг: 9<br>При <MathBlock formula="\eta=0{,}1" class="w11-inline" :display="false" />: 5,4</div></div>
<div class="w11-result" v-click="1">Для ручного расчёта берём <MathBlock formula="\eta=1" class="w11-inline" :display="false" />. При меньшем темпе остатки пересчитываем после частичного добавления. Влияние темпа на качество проверим позднее на отложенных данных.</div>
</div>


---
title: "Первое дерево: как сравниваем разбиения?"
clicks: 2
---

<!-- S11 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Первое дерево: как сравниваем разбиения?" />
<div class="w11-body w12-body">
<div class="w11-text">Проверим порог 4,5. Слева <MathBlock formula="x=1,2,3,4" class="w11-inline" :display="false" />, справа <MathBlock formula="x=5,6" class="w11-inline" :display="false" />. Лист даёт общую поправку: среднее остатков своей группы.</div>
<table class="w11-table w12-tbl" v-click="1"><thead><tr><th scope="col">Группа</th><th scope="col">Остатки</th><th scope="col">Среднее</th></tr></thead><tbody><tr><th scope="row">Слева</th><td>−4; −3; −2; 0</td><td>−2,25</td></tr><tr><th scope="row">Справа</th><td>2; 7</td><td>4,5</td></tr></tbody></table>
<div v-click="2"><MathBlock formula="\begin{aligned}\operatorname{RSS}(4{,}5)={}&amp;(-4+2{,}25)^2+(-3+2{,}25)^2+(-2+2{,}25)^2+(0+2{,}25)^2\\&amp;+(2-4{,}5)^2+(7-4{,}5)^2=21{,}25.\end{aligned}" class="w11-compact-math" /></div>
<div class="w11-small" v-click="2">RSS — сумма квадратов отклонений остатков от общих поправок в листьях. Теперь сравним кандидатов по одной и той же мере.</div>
</div>


---
title: "Почему выбираем порог 4,5?"
clicks: 1
---

<!-- S12 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Почему выбираем порог 4,5?" />
<div class="w11-body w12-body">
<div class="w11-text">Достаточно проверить середины между соседними значениями признака: внутри каждого промежутка состав листьев одинаков.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Порог</th><th scope="col">1,5</th><th scope="col">2,5</th><th scope="col">3,5</th><th scope="col">4,5</th><th scope="col">5,5</th></tr></thead><tbody><tr><th scope="row">RSS</th><td>62,80</td><td>45,25</td><td>28,00</td><td>21,25</td><td>23,20</td></tr></tbody></table>
<div class="w11-result" v-click="1">Минимум — 21,25 при пороге 4,5. Для пня перебрали все возможные разбиения; глубокий CART повторяет такой локальный поиск в каждом узле.</div>
</div>


---
title: "Первое дерево предсказывает остатки"
---

<!-- S13 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Первое дерево предсказывает остатки" />
<div class="w11-body w12-body">
<div class="w11-grid w11-wide">
<figure class="w12-figure" style="--fig-h:415px"><img src="/assets/week-12/stump-tree-1.svg" alt="Оранжевые остатки и зелёная ступенчатая поправка первого дерева" /></figure>
<div class="w11-stack">
<div><MathBlock formula="h_1(x)=\begin{cases}-2{,}25,&amp;x\le4{,}5,\\4{,}5,&amp;x&gt;4{,}5.\end{cases}" class="w11-compact-math" /></div>
<div class="w11-text">По вертикали — остаток или поправка. Точки — остатки отдельных объектов, ступени — средние в двух листьях.</div>
<div class="w11-result">Чтобы получить прогноз ответа, прибавим эту функцию к начальной константе.</div>
</div>
</div>
</div>


---
title: "Добавляем первую поправку"
clicks: 1
---

<!-- S14 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Добавляем первую поправку" />
<div class="w11-body w12-body">
<div class="w11-grid w11-wide">
<figure class="w12-figure" style="--fig-h:410px"><img src="/assets/week-12/stump-update-1.svg" alt="Ответы и прогнозы до и после добавления первого дерева" /></figure>
<div class="w11-stack">
<div><MathBlock formula="F_1(x)=5+h_1(x)." class="w11-compact-math" /></div>
<div class="w11-text">Слева прогноз снизился до 2,75, справа вырос до 9,5. На рисунке пунктир — старый прогноз, синяя линия — новый.</div>
<div class="w11-result" v-click="1">Train MSE: <MathBlock formula="82/6\approx13{,}667" class="w11-inline" :display="false" /> → <MathBlock formula="21{,}25/6\approx3{,}542" class="w11-inline" :display="false" />. После полного шага это RSS дерева на остатках, делённая на шесть.</div>
</div>
</div>
</div>


---
title: "Целевая переменная второго дерева уже другая"
clicks: 1
---

<!-- S15 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Целевая переменная второго дерева уже другая" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Признак <MathBlock formula="x_i" class="w11-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ</th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row">Новый прогноз</th><td>2,75</td><td>2,75</td><td>2,75</td><td>2,75</td><td>9,50</td><td>9,50</td></tr><tr><th scope="row">Новый остаток</th><td>−1,75</td><td>−0,75</td><td>0,25</td><td>2,25</td><td>−2,50</td><td>2,50</td></tr></tbody></table>
<div class="w11-question">Что предскажет второе дерево, если повторить порог 4,5?</div>
<div class="w11-result" v-click="1">Средние новых остатков слева и справа равны нулю: первый полный шаг уже убрал групповые средние. Полезную поправку стоит искать при другом разбиении.</div>
</div>


---
title: "Второе дерево: новое разбиение"
clicks: 1
---

<!-- S16 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Второе дерево: новое разбиение" />
<div class="w11-body w12-body">
<div class="w11-text">На новых остатках снова сравниваем пять порогов. Те же признаки приводят к другому лучшему разбиению, потому что изменилась цель дерева.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Порог</th><th scope="col">1,5</th><th scope="col">2,5</th><th scope="col">3,5</th><th scope="col">4,5</th><th scope="col">5,5</th></tr></thead><tbody><tr><th scope="row">RSS</th><td>17,575</td><td>16,5625</td><td>17,875</td><td>21,25</td><td>13,75</td></tr></tbody></table>
<div class="w11-result" v-click="1">Минимум при 5,5: в левом листе среднее пяти остатков равно −0,5, а единственный остаток справа равен 2,5.</div>
</div>


---
title: "Какую поправку возвращает второй пень?"
---

<!-- S17 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Какую поправку возвращает второй пень?" />
<div class="w11-body w12-body">
<div class="w11-grid w11-wide">
<figure class="w12-figure" style="--fig-h:410px"><img src="/assets/week-12/stump-tree-2.svg" alt="Остатки второй итерации и ступенчатый прогноз второго дерева" /></figure>
<div class="w11-stack">
<div><MathBlock formula="h_2(x)=\begin{cases}-0{,}5,&amp;x\le5{,}5,\\2{,}5,&amp;x&gt;5{,}5.\end{cases}" class="w11-compact-math" /></div>
<div class="w11-text">По вертикали — новые остатки (точки) и прогноз дерева (ступень).</div>
<div class="w11-result">У двух пней разные границы. Поэтому у суммы будет больше двух областей.</div>
</div>
</div>
</div>


---
title: "Сумма двух пней уже задаёт три области"
---

<!-- S18 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Сумма двух пней уже задаёт три области" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:385px"><img src="/assets/week-12/stump-update-2.svg" alt="Сравнение прогнозов F1 и F2 с истинными ответами" /></figure>
<div class="w11-stack">
<div><MathBlock formula="F_2(x)=5+h_1(x)+h_2(x)." class="w11-compact-math" /></div>
<div><MathBlock formula="F_2(x)=\begin{cases}2{,}25,&amp;x\le4{,}5,\\9,&amp;4{,}5&lt;x\le5{,}5,\\12,&amp;x&gt;5{,}5.\end{cases}" class="w11-compact-math" /></div>
<div class="w11-text">Для <MathBlock formula="x=5" class="w11-inline" :display="false" /> прогноз изменился с 5 до 9,5 и затем до 9 при ответе 7.</div>
</div>
</div>
<div class="w11-result">Train MSE: 13,667 → 3,542 → 2,292. Суммарная ошибка снизилась, хотя на отдельных объектах (например, <MathBlock formula="x=4" class="w11-inline" :display="false" />) ошибка могла вырасти.</div>
</div>


---
title: "Как предсказывать на новом объекте?"
---

<!-- S19 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Как предсказывать на новом объекте?" />
<div class="w11-body w12-body">
<div class="w11-text">Новый объект: <MathBlock formula="x=5{,}2" class="w11-inline" :display="false" />. Каждое сохранённое дерево получает это же значение признака и независимо вычисляет свою поправку.</div>
<figure class="w12-figure" style="--fig-h:310px"><img src="/assets/week-12/stump-predict.svg" alt="Один объект x 5,2 поступает в оба дерева; начальная константа и две поправки сходятся в сумме" /></figure>
<div class="w11-result"><MathBlock formula="F_2(5{,}2)=5+4{,}5-0{,}5=9" class="w11-inline" :display="false" />. Очередная цель зависит от прежнего ансамбля только при обучении. При предсказании деревья не передают друг другу результаты.</div>
</div>


---
title: "Два ансамбля: что происходит при обучении и применении?"
---

<!-- S20 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Два ансамбля: что происходит при обучении и применении?" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Этап</th><th scope="col">Случайный лес</th><th scope="col">Градиентный бустинг (квадрат)</th></tr></thead><tbody><tr><th scope="row">Обучение</th><td>Деревья отдельно учатся предсказывать исходные ответы.</td><td>Цель следующего дерева — остатки текущего ансамбля.</td></tr><tr><th scope="row">Применение</th><td>Все деревья получают один <MathBlock formula="x" class="w11-inline" :display="false" />; берём среднее их прогнозов.</td><td>Все деревья получают один <MathBlock formula="x" class="w11-inline" :display="false" />; к старту прибавляем их поправки.</td></tr></tbody></table>
<div class="w11-result">При фиксированной выборке и раздельной случайности деревья леса можно строить отдельно. Итерации бустинга связаны: остатки пересчитываются после каждой поправки.</div>
</div>


---
title: "От двух пней к нелинейному предиктору"
---

<!-- S21 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="От двух пней к нелинейному предиктору" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:326px"><img src="/assets/week-12/nonlinear-stages-late.svg" alt="Прогнозы ансамбля после 10, 30 и 100 итераций на одной шкале" /></figure>
<div class="w11-small">90 наблюдений: <MathBlock formula="f(x)=\sin(1{,}7x)+0{,}28x" class="w11-inline" :display="false" />, стандартное отклонение шума 0,23, глубина 2, <MathBlock formula="\eta=0{,}2" class="w11-inline" :display="false" />. По вертикали — ответ или прогноз: точки — ответы, пунктир — <MathBlock formula="f(x)" class="w11-inline" :display="false" />, ступени — прогноз.</div>
<div class="w11-result">Сумма деревьев постепенно описывает больше деталей. Поздняя стадия способна воспроизвести и шум — к этому вернёмся после разбора алгоритма.</div>
</div>


---
title: "Одна итерация внутри большого ансамбля"
---

<!-- S22 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Одна итерация внутри большого ансамбля" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:302px"><img src="/assets/week-12/one-iteration.svg" alt="Четвёртая итерация: прежний ансамбль, дерево на остатках, обновлённый ансамбль" /></figure>
<div class="w11-text">Слева — ответы и <MathBlock formula="F_3" class="w11-inline" :display="false" />; в центре — остатки и дерево <MathBlock formula="h_4" class="w11-inline" :display="false" />. Около <MathBlock formula="x=-1" class="w11-inline" :display="false" /> дерево даёт отрицательную поправку, около <MathBlock formula="x=1" class="w11-inline" :display="false" /> — положительную.</div>
<div class="w11-result">Справа — снова шкала ответа: <MathBlock formula="F_4=F_3+0{,}2h_4" class="w11-inline" :display="false" />. После частичного добавления дерева Train MSE снизилась с 0,241 до 0,183.</div>
</div>


---
title: "Итак: почему работает обучение на остатках"
---

<!-- S23 -->
<WeekTwelveHeader section="Последовательные поправки" part="1" title="Итак: почему работает обучение на остатках" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Начальная модель<br><MathBlock formula="F_0=\bar y" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Вычисляем остатки<br><MathBlock formula="r_{im}=y_i-F_{m-1}(x_i)" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Обучаем CART<br>на <MathBlock formula="(x_i,r_{im})" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Обновляем прогноз<br><MathBlock formula="F_m=F_{m-1}+\eta h_m" class="w11-inline" :display="false" /></div></div>
<div class="w12-loop">↶ После обновления считаем новые остатки и учим следующее дерево.</div>
<div class="w11-text">Для нового объекта применяем <MathBlock formula="F_M(x)=F_0+\eta\sum_m h_m(x)" class="w11-inline" :display="false" />.</div>
<div class="w11-result">При квадратичной потере ошибка ансамбля после полного добавления дерева совпадает с ошибкой этого дерева на остатках, если обе измерять одной мерой. Сохранится ли эта связь при другой функции потерь?</div>
</div>


---
title: "Почему алгоритм на остатках зависит от потери"
---

<!-- S24 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Почему алгоритм на остатках зависит от потери" />
<div class="w11-body w12-body">
<div class="w11-text">Зафиксируем текущую модель <MathBlock formula="F" class="w11-inline" :display="false" /> и остатки <MathBlock formula="r_i=y_i-F(x_i)" class="w11-inline" :display="false" />. При полном добавлении <MathBlock formula="h" class="w11-inline" :display="false" /> средняя квадратичная потеря нового ансамбля равна</div>
<div><MathBlock formula="R_n(F+h)=\frac{1}{2n}\sum_i(y_i-F(x_i)-h(x_i))^2=\frac{1}{2n}\sum_i(r_i-h(x_i))^2." class="w11-compact-math" /></div>
<div class="w11-result">Приближая остатки лучше по MSE, уменьшаем именно исходную квадратичную потерю обновлённой модели. Совпадут ли эти задачи и при другой потере?</div>
</div>


---
title: "Что изменится при другой функции потерь?"
---

<!-- S25 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Что изменится при другой функции потерь?" />
<div class="w11-body w12-body w12-objectives-screen">
<div class="w11-text">Допустим, вместо квадратичной ошибки мы хотим минимизировать потерю Хьюбера. Попробуем оставить прежний алгоритм обучения дерева без изменений.</div>
<div class="w11-grid w11-balanced">
<div><MathBlock formula="\ell_\delta(r)=\begin{cases}\frac12r^2,&amp;|r|\le\delta,\\\delta(|r|-\delta/2),&amp;|r|&gt;\delta.\end{cases}" class="w11-compact-math" /></div>
<div class="w11-small">При остатке <MathBlock formula="r" class="w11-inline" :display="false" /> потеря растёт квадратично до порога <MathBlock formula="\delta&gt;0" class="w11-inline" :display="false" /> по модулю и линейно за ним.</div>
</div>
<div class="w11-grid w11-top w12-objectives">
<div class="w11-rail"><b>Какую потерю хотим уменьшить</b><div><MathBlock formula="\min_h\sum_i\ell_\delta\bigl(r_i-h(x_i)\bigr)" class="w11-compact-math" /></div><div class="w11-small">Потеря Хьюбера всего ансамбля после полного добавления дерева.</div></div>
<div class="w11-rail"><b>Чему обучаем дерево</b><div><MathBlock formula="\min_h\sum_i(r_i-h(x_i))^2" class="w11-compact-math" /></div><div class="w11-small">Квадратичная ошибка предсказания обычных остатков.</div></div>
</div>
<div class="w11-result">Теперь это разные задачи оптимизации. Дерево, хорошо предсказывающее остатки по квадратичному критерию, не обязательно даёт лучшую поправку по Хьюберу.</div>
<div class="w11-text">Дерево можно адаптировать к потере. <strong>А как искать поправки единым способом?</strong></div>
</div>


---
title: "Один объект: в какую сторону менять прогноз?"
clicks: 1
---

<!-- S26 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Один объект: в какую сторону менять прогноз?" />
<div class="w11-body w12-body">
<div class="w11-text">На третьей неделе мы использовали производные потери по параметрам, чтобы понять, как изменить модель. Теперь сначала определим, как желательно изменить сами её прогнозы.</div>
<div class="w11-grid w12-plot-focus">
<div class="w11-states">
<figure class="w12-figure" v-show="$clicks === 0" style="--fig-h:402px"><img src="/assets/week-12/prediction-loss-question.svg" alt="Две функции потерь при ответе 9 и прогнозе 5" /></figure>
<figure class="w12-figure" v-show="$clicks > 0" style="--fig-h:402px"><img src="/assets/week-12/prediction-loss-comparison.svg" alt="Касательные с наклонами −4 и −2 в точке прогноза 5" /></figure>
</div>
<div class="w11-stack w12-tight">
<div class="w11-text">Фиксируем ответ <MathBlock formula="y=9" class="w11-inline" :display="false" />. Меняем прогноз <MathBlock formula="z" class="w11-inline" :display="false" /> и смотрим на потерю <MathBlock formula="L(9,z)" class="w11-inline" :display="false" />. Текущий прогноз равен 5.</div>
<div class="w11-small">Производная <MathBlock formula="\frac{\partial L(y,z)}{\partial z}" class="w11-inline" :display="false" /> показывает локальное изменение потери при изменении прогноза.</div>
<div class="w11-question">Куда сдвинуть прогноз?</div>
<div class="w11-result" v-click="1">Наклоны −4 и −2 отрицательны. Небольшое увеличение прогноза уменьшает обе потери.</div>
</div>
</div>
</div>


---
title: "Градиентный шаг по прогнозу"
---

<!-- S27 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Градиентный шаг по прогнозу" />
<div class="w11-body w12-body">
<div class="w11-text">Временно считаем сам прогноз свободной переменной. Как и в обычном градиентном спуске, делаем шаг против производной:</div>
<div><MathBlock formula="z_{\mathrm{new}}=z-\alpha\frac{\partial L(y,z)}{\partial z},\qquad \alpha&gt;0." class="w11-main-math" /></div>
<div class="w11-text">Для дифференцируемой потери с ненулевой производной достаточно малый положительный шаг <MathBlock formula="\alpha" class="w11-inline" :display="false" /> уменьшает потерю.</div>
<div class="w11-result">Чтобы узнать желательное направление изменения прогноза каждого объекта, вычислим его производную со знаком минус.</div>
</div>


---
title: "Псевдоостаток: компонент антиградиента"
---

<!-- S28 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Псевдоостаток: компонент антиградиента" />
<div class="w11-body w12-body">
<div class="w11-text">На объекте <MathBlock formula="i" class="w11-inline" :display="false" /> берём производную по текущему прогнозу при фиксированном ответе и меняем знак.</div>
<div><MathBlock formula="g_{im}=-\left.\frac{\partial L(y_i,z)}{\partial z}\right|_{z=F_{m-1}(x_i)}." class="w11-compact-math" /></div>
<div class="w11-grid w11-top"><div class="w11-rail"><b>Квадратичная потеря <MathBlock formula="L=\tfrac12(y-z)^2" class="w11-inline" :display="false" /></b><div><MathBlock formula="g_{im}=r_{im}" class="w11-inline" :display="false" />: при ответе 9 и прогнозе 5 получаем <MathBlock formula="9-5=4" class="w11-inline" :display="false" />.</div></div><div class="w11-rail"><b>Потеря Хьюбера, <MathBlock formula="\delta=2" class="w11-inline" :display="false" /></b><div><MathBlock formula="\operatorname{clip}(4,-2,2)=2" class="w11-inline" :display="false" />. Здесь clip оставляет число внутри отрезка и заменяет число за его пределами ближайшей границей.</div></div></div>
<div class="w11-result">Отсюда название: при квадратичной потере получаем обычный остаток, иначе — его обобщение. Это компонент направления спуска; его величина может отличаться от оптимальной поправки.</div>
</div>


---
title: "Свободные координаты прогнозов"
---

<!-- S29 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Свободные координаты прогнозов" />
<div class="w11-body w12-body">
<div class="w11-text">На одной итерации опустим индекс <MathBlock formula="m" class="w11-inline" :display="false" />. Фиксируем обучающую выборку и текущую функцию <MathBlock formula="F" class="w11-inline" :display="false" />. Выпишем все её прогнозы и на время разрешим менять их по отдельности.</div>
<div><MathBlock formula="\mathbf z=(F(x_1),\ldots,F(x_n))^\top,\qquad R_n(\mathbf z)=\frac1n\sum_i L(y_i,z_i)." class="w11-compact-math" /></div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Координата</th><th scope="col"><MathBlock formula="z_1" class="w11-inline" :display="false" /></th><th scope="col">…</th><th scope="col"><MathBlock formula="z_i" class="w11-inline" :display="false" /></th><th scope="col">…</th><th scope="col"><MathBlock formula="z_n" class="w11-inline" :display="false" /></th></tr></thead><tbody><tr><th scope="row">Слагаемое</th><td><MathBlock formula="L(y_1,z_1)" class="w11-inline" :display="false" /></td><td>…</td><td class="w12-mark"><MathBlock formula="L(y_i,z_i)" class="w11-inline" :display="false" /></td><td>…</td><td><MathBlock formula="L(y_n,z_n)" class="w11-inline" :display="false" /></td></tr></tbody></table>
<div class="w11-result">При изменении <MathBlock formula="z_i" class="w11-inline" :display="false" /> меняется только его слагаемое. Это свойство записи риска как суммы, оно не требует независимости объектов.</div>
</div>


---
title: "Антиградиент в пространстве прогнозов"
clicks: 1
---

<!-- S30 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Антиградиент в пространстве прогнозов" />
<div class="w11-body w12-body">
<div class="w11-text">У среднего риска каждое слагаемое входит с множителем <MathBlock formula="1/n" class="w11-inline" :display="false" />. Поэтому частная производная по <MathBlock formula="z_i" class="w11-inline" :display="false" /> использует только потерю объекта <MathBlock formula="i" class="w11-inline" :display="false" />:</div>
<div><MathBlock formula="\frac{\partial R_n}{\partial z_i}=\frac1n\frac{\partial L(y_i,z_i)}{\partial z_i}=-\frac{g_i}{n}." class="w11-compact-math" /></div>
<div v-click="1"><MathBlock formula="-\nabla_{\mathbf z}R_n=\frac1n(g_1,\ldots,g_n)^\top=\frac{\mathbf g}{n}." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1">Если потеря дифференцируема и антиградиент ненулевой, достаточно малый положительный шаг в этом направлении уменьшает обучающую потерю.</div>
</div>


---
title: "Если бы мы могли свободно изменить все прогнозы"
---

<!-- S31 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Если бы мы могли свободно изменить все прогнозы" />
<div class="w11-body w12-body">
<div><MathBlock formula="\mathbf z_{\rm new}=\mathbf z-\alpha\nabla R_n=\mathbf z+(\alpha/n)\mathbf g=\mathbf z+\eta\mathbf g." class="w11-compact-math" /></div>
<div class="w11-text">Положим <MathBlock formula="\eta=\alpha/n" class="w11-inline" :display="false" />: множитель среднего риска вошёл в коэффициент шага. Покомпонентно <MathBlock formula="z_i^{\rm new}=z_i+\eta g_i" class="w11-inline" :display="false" />.</div>
<div class="w11-result">Пока мы обновили только вектор на обучающей выборке. С этим идеализированным шагом будем сравнивать обновление целой прогнозной функции.</div>
</div>


---
title: "Пример 2: желаемые поправки по Хьюберу"
clicks: 1
---

<!-- S32 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Пример 2: желаемые поправки по Хьюберу" />
<div class="w11-body w12-body">
<div class="w11-text">Текущая модель даёт 5 на всех трёх объектах. Этот прогноз задан для примера; мы не подбираем начальную константу. У Хьюбера <MathBlock formula="\delta=2" class="w11-inline" :display="false" />.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Объект <MathBlock formula="x_i" class="w11-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th></tr></thead><tbody><tr><th scope="row">Ответ <MathBlock formula="y_i" class="w11-inline" :display="false" /></th><td>9</td><td>3</td><td>6</td></tr><tr><th scope="row">Текущий прогноз</th><td>5</td><td>5</td><td>5</td></tr><tr><th scope="row">Остаток</th><td>4</td><td>−2</td><td>1</td></tr></tbody></table>
<div class="w11-question">Какие значения получит <MathBlock formula="g_i=\operatorname{clip}(r_i,-2,2)" class="w11-inline" :display="false" />?</div>
<div class="w11-result" v-click="1"><MathBlock formula="\mathbf g=(2,-2,1)^\top" class="w11-inline" :display="false" />. Первому объекту нужен больший прогноз, но Хьюбер ограничивает модуль компоненты двумя.</div>
</div>


---
title: "Проверяем свободное обновление"
clicks: 1
---

<!-- S33 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Проверяем свободное обновление" />
<div class="w11-body w12-body">
<div><MathBlock formula="\mathbf z_{\rm new}=(5,5,5)^\top+(2,-2,1)^\top=(7,3,6)^\top,\qquad \eta=1." class="w11-compact-math" /></div>
<table class="w11-table w12-tbl" v-click="1"><thead><tr><th scope="col">На трёх объектах</th><th scope="col">До шага</th><th scope="col">После свободного шага</th></tr></thead><tbody><tr><th scope="row">Остатки</th><td>4; −2; 1</td><td>2; 0; 0</td></tr><tr><th scope="row">Сумма потерь Хьюбера</th><td>6 + 2 + 0,5 = 8,5</td><td>2 + 0 + 0 = 2</td></tr></tbody></table>
<div class="w11-text" v-click="1">Чтобы получить среднюю потерю, делим обе суммы на 3.</div>
<div class="w11-result" v-click="1">Мы уменьшили потерю, изменив прогнозы трёх обучающих объектов. Однако пока у нас нет правила, которое определяло бы поправку для произвольного объекта.</div>
</div>


---
title: "Свободный шаг не задаёт правило предсказания"
---

<!-- S34 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Свободный шаг не задаёт правило предсказания" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Признак <MathBlock formula="x" class="w11-inline" :display="false" /></th><th scope="col">Ответ <MathBlock formula="y" class="w11-inline" :display="false" /></th><th scope="col">Псевдоостаток <MathBlock formula="g" class="w11-inline" :display="false" /></th></tr></thead><tbody><tr><th scope="row">1</th><td>9</td><td>2</td></tr><tr><th scope="row">2</th><td>3</td><td>−2</td></tr><tr><th scope="row">3</th><td>6</td><td>1</td></tr><tr><th scope="row" class="w12-mark">4 (новый объект)</th><td>?</td><td>?</td></tr></tbody></table>
<div class="w11-text">Для нового объекта мы не знаем <MathBlock formula="y" class="w11-inline" :display="false" />, поэтому не можем вычислить производную потери. В первом примере дерево уже решало похожую задачу: оно возвращало поправку по признакам.</div>
<div class="w11-result">Нужна функция <MathBlock formula="h(x)" class="w11-inline" :display="false" />, которую можно применить после обучения без ответа нового объекта.</div>
</div>


---
title: "Какая функция приблизит свободный шаг?"
---

<!-- S35 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Какая функция приблизит свободный шаг?" />
<div class="w11-body w12-body">
<div class="w11-grid w11-top"><div class="w11-rail"><b>Свободное обновление</b><div><MathBlock formula="z_i^{\rm new}=F(x_i)+\eta g_i" class="w11-inline" :display="false" /></div></div><div class="w11-rail"><b>Обновление функцией</b><div><MathBlock formula="F_{\rm new}(x_i)=F(x_i)+\eta h(x_i)" class="w11-inline" :display="false" /></div></div></div>
<div class="w11-text">Оба обновления начинаются с одного <MathBlock formula="F(x_i)" class="w11-inline" :display="false" /> и используют один темп. Они будут близки, если дерево предсказывает числа, близкие к псевдоостаткам.</div>
<div><MathBlock formula="h(x_i)\approx g_i,\qquad F_{\rm new}(x)=F(x)+\eta h(x)." class="w11-compact-math" /></div>
<div class="w11-result">На train учим функцию воспроизводить желательное направление. Сумма функций задаёт прогноз и для нового объекта.</div>
</div>


---
title: "Что значит спуск в пространстве функций?"
---

<!-- S36 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Что значит спуск в пространстве функций?" />
<div class="w11-body w12-body">
<div class="w11-three">
<div class="w11-rail"><b><MathBlock formula="x\in\mathbb R^p" class="w11-inline" :display="false" /></b>Признаки одного объекта.</div>
<div class="w11-rail"><b><MathBlock formula="\mathbf z\in\mathbb R^n" class="w11-inline" :display="false" /></b>Все прогнозы на train.</div>
<div class="w11-rail"><b><MathBlock formula="F" class="w11-inline" :display="false" /></b>Правило предсказания для любого <MathBlock formula="x" class="w11-inline" :display="false" />.</div>
</div>
<figure class="w12-figure" style="--fig-h:266px"><img src="/assets/week-12/function-update.svg" alt="Изменение коэффициентов слева и сложение функций справа" /></figure>
<div class="w11-result">Обычный градиентный спуск обновляет параметры. Здесь градиентную информацию извлекаем из прогнозов на train, а новую функцию получаем сложением двух функций.</div>
</div>


---
title: "Итак: от потери к обучению новой функции"
---

<!-- S37 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Итак: от потери к обучению новой функции" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Исходная потеря <MathBlock formula="L" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Производные по прогнозам</div><b aria-hidden="true">→</b><div>Вектор <MathBlock formula="\mathbf g" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Функция <MathBlock formula="h(x_i)\approx g_i" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Обновлённая функция</div></div>
<div class="w11-text">Для квадратичной потери с множителем 1/2 <MathBlock formula="g_i=r_i" class="w11-inline" :display="false" />. Поэтому обучение на обычных остатках — частный случай той же схемы.</div>
<div class="w11-question">Как измерить, насколько хорошо функция воспроизводит свободное обновление?</div>
</div>


---
title: "Сравним свободное и приближённое обновления"
clicks: 1
---

<!-- S38 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Сравним свободное и приближённое обновления" />
<div class="w11-body w12-body">
<div class="w11-text">Запишем предсказания функции-поправки вектором <MathBlock formula="\mathbf h=(h(x_1),\ldots,h(x_n))^\top" class="w11-inline" :display="false" />. В двух обновлениях общий старт сокращается:</div>
<div><MathBlock formula="\|(\mathbf z+\eta\mathbf g)-(\mathbf z+\eta\mathbf h)\|^2=\eta^2\|\mathbf g-\mathbf h\|^2." class="w11-compact-math" /></div>
<div v-click="1"><MathBlock formula="\|\mathbf g-\mathbf h\|^2=\sum_{i=1}^{n}\bigl(g_i-h(x_i)\bigr)^2." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1">Темп фиксирован. Чтобы сблизить обновления, уменьшаем сумму квадратов различий по объектам. Это согласуется с евклидовой геометрией обычного градиентного спуска; возможны и другие критерии приближения.</div>
</div>


---
title: "Получили знакомую задачу регрессии"
---

<!-- S39 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Получили знакомую задачу регрессии" />
<div class="w11-body w12-body">
<div><MathBlock formula="\min_{h\in\mathcal H}\sum_i(g_i-h(x_i))^2." class="w11-compact-math" /></div>
<div class="w11-text"><MathBlock formula="\mathcal H" class="w11-inline" :display="false" /> — доступные деревья выбранной сложности. Признаки — прежние <MathBlock formula="x_i" class="w11-inline" :display="false" />, числовая цель — <MathBlock formula="g_i" class="w11-inline" :display="false" />. CART ищет разбиения по RSS и берёт средние <MathBlock formula="g_i" class="w11-inline" :display="false" /> в листьях.</div>
<div class="w11-grid w11-top"><div class="w11-rail"><b>Зачем нужна исходная потеря?</b><div>Она задаёт желательные изменения прогнозов <MathBlock formula="g_i" class="w11-inline" :display="false" />.</div></div><div class="w11-rail"><b>Зачем нужны квадраты?</b><div>Они измеряют, насколько дерево приблизило вектор <MathBlock formula="\mathbf g" class="w11-inline" :display="false" />.</div></div></div>
<div class="w11-result">Проверим, какое дерево получается для тех же трёх объектов с потерей Хьюбера.</div>
</div>


---
title: "Какой порог лучше приближает псевдоостатки?"
clicks: 1
---

<!-- S40 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Какой порог лучше приближает псевдоостатки?" />
<div class="w11-body w12-body">
<div class="w11-text">На трёх объектах псевдоостатки равны 2, −2 и 1. Для каждого порога берём среднее в листе; пунктир показывает ошибки приближения.</div>
<figure class="w12-figure" style="--fig-h:283px"><img src="/assets/week-12/huber-split-candidates.svg" alt="Одинаковые оси для двух порогов: псевдоостатки, ступени по листовым средним и ошибки" /></figure>
<div v-click="1"><MathBlock formula="\operatorname{RSS}(1{,}5)=0^2+(-1{,}5)^2+1{,}5^2=4{,}5,\qquad \operatorname{RSS}(2{,}5)=2^2+(-2)^2+0^2=8." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1">Порог 1,5 выбираем по RSS псевдоостатков. Потерю Хьюбера измерим отдельно.</div>
</div>


---
title: "Дерево приближает антиградиент"
---

<!-- S41 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Дерево приближает антиградиент" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:415px"><img src="/assets/week-12/huber-stump-left.svg" alt="Псевдоостатки и прогноз дерева с порогом 1,5" /></figure>
<div class="w11-stack">
<div><MathBlock formula="h(x)=\begin{cases}2,&amp;x\le1{,}5,\\-0{,}5,&amp;x&gt;1{,}5.\end{cases}" class="w11-compact-math" /></div>
<div class="w11-text">Точки — псевдоостатки, ступени — прогнозы дерева. У <MathBlock formula="x=3" class="w11-inline" :display="false" /> цель равна +1, но дерево возвращает −0,5: в правом листе приходится назначить общую поправку двум объектам.</div>
<div class="w11-result">Проверим, что это приближение даёт по исходной потере.</div>
</div>
</div>
</div>


---
title: "Что даёт приближённое обновление?"
---

<!-- S42 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Что даёт приближённое обновление?" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:380px"><img src="/assets/week-12/huber-stump-right.svg" alt="Прогнозы до и после полного добавления предварительного дерева" /></figure>
<div class="w11-stack">
<div class="w11-text">При полном добавлении предварительного дерева прогнозы: 7; 4,5; 4,5. Остатки: 2; −1,5; 1,5. Их модули не превосходят 2.</div>
<div><MathBlock formula="\tfrac12(2^2+1{,}5^2+1{,}5^2)=4{,}25." class="w11-compact-math" /></div>
<div class="w11-small">Суммарная потеря Хьюбера: 8,5 до шага, 2 при свободном шаге, 4,25 через пень.</div>
</div>
</div>
<div class="w11-result">Дерево уступает свободному шагу на train, но задаёт прогноз и для нового <MathBlock formula="x=4" class="w11-inline" :display="false" />: <MathBlock formula="5-0{,}5=4{,}5" class="w11-inline" :display="false" />. Качество на новых объектах проверяем отдельно.</div>
</div>


---
title: "Три объекта: как направлены поправки?"
---

<!-- S43 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Три объекта: как направлены поправки?" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Объект</th><th scope="col">Псевдоостаток <MathBlock formula="g_i" class="w11-inline" :display="false" /></th><th scope="col">Поправка <MathBlock formula="h(x_i)" class="w11-inline" :display="false" /></th><th scope="col">Произведение</th></tr></thead><tbody><tr><th scope="row">1</th><td>2</td><td>2</td><td class="w12-mark">4</td></tr><tr><th scope="row">2</th><td>−2</td><td>−0,5</td><td class="w12-mark">1</td></tr><tr><th scope="row">3</th><td>1</td><td>−0,5</td><td class="w12-accent">−0,5</td></tr><tr><th scope="row">Сумма</th><td>—</td><td>—</td><td class="w12-mark">4,5</td></tr></tbody></table>
<div class="w11-text">Для первых двух объектов знак поправки совпадает со знаком соответствующей компоненты антиградиента; для третьего — нет. Положительные вклады перевешивают отрицательный.</div>
<div class="w11-question">Почему положительная сумма произведений означает, что небольшой шаг уменьшит исходную потерю?</div>
</div>


---
title: "Что произойдёт при небольшом шаге?"
---

<!-- S44 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Что произойдёт при небольшом шаге?" />
<div class="w11-body w12-body">
<div class="w11-text">Фиксируем уже обученное дерево <MathBlock formula="h" class="w11-inline" :display="false" /> и меняем только размер шага <MathBlock formula="t" class="w11-inline" :display="false" />:</div>
<div><MathBlock formula="F_{\mathrm{new}}(x)=F(x)+th(x)." class="w11-compact-math" /></div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Величина</th><th scope="col"><MathBlock formula="t=0" class="w11-inline" :display="false" /></th><th scope="col"><MathBlock formula="t=0{,}25" class="w11-inline" :display="false" /></th><th scope="col"><MathBlock formula="t=1" class="w11-inline" :display="false" /></th></tr></thead><tbody><tr><th scope="row">Прогноз объекта 1</th><td>5</td><td>5,5</td><td>7</td></tr><tr><th scope="row">Прогноз объекта 2</th><td>5</td><td>4,875</td><td>4,5</td></tr><tr><th scope="row">Прогноз объекта 3</th><td>5</td><td>4,875</td><td>4,5</td></tr><tr><th scope="row">Средняя потеря Хьюбера</th><td>2,833</td><td class="w12-mark">2,464</td><td>1,417</td></tr></tbody></table>
<div class="w11-result">Даже небольшой шаг в направлении найденного дерева уменьшил исходную потерю в нашем примере.</div>
<div class="w11-question">Как заранее определить, будет ли небольшой шаг полезным?</div>
</div>


---
title: "Когда небольшой шаг уменьшает потерю?"
clicks: 1
---

<!-- S45 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Когда небольшой шаг уменьшает потерю?" />
<div class="w11-body w12-body w12-review-compact">
<div class="w11-text">Обозначим через <MathBlock formula="\phi(t)" class="w11-inline" :display="false" /> среднюю обучающую потерю ансамбля после шага <MathBlock formula="t" class="w11-inline" :display="false" />. Дерево <MathBlock formula="h" class="w11-inline" :display="false" /> фиксировано:</div>
<div><MathBlock formula="\phi(t)=R_n(F+th)=\frac1n\sum_i L\bigl(y_i,F(x_i)+th(x_i)\bigr)." class="w11-compact-math" /></div>
<div class="w11-text">При <MathBlock formula="t=0" class="w11-inline" :display="false" /> имеем исходную модель. Если потеря дифференцируема и <MathBlock formula="\phi'(0)&lt;0" class="w11-inline" :display="false" />, достаточно малый положительный шаг уменьшает потерю.</div>
<div class="w11-small" v-click="1" data-w12-expected-click="1">Применяем правило цепочки: производная нового прогноза по <MathBlock formula="t" class="w11-inline" :display="false" /> равна <MathBlock formula="h(x_i)" class="w11-inline" :display="false" />.</div>
<div v-click="1" data-w12-expected-click="1"><MathBlock formula="\phi'(0)=\frac1n\sum_i\left.\frac{\partial L(y_i,z)}{\partial z}\right|_{z=F(x_i)}h(x_i)=-\frac1n\sum_i g_i h(x_i)." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1" data-w12-expected-click="1"><strong>Достаточное условие спуска:</strong> <MathBlock formula="\sum_i g_i h(x_i)&gt;0" class="w11-inline" :display="false" />. В нашем примере сумма равна 4,5, поэтому <MathBlock formula="\phi'(0)=-4{,}5/3=-1{,}5" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Почему квадратичное приближение даёт спуск?"
---

<!-- S46 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Почему квадратичное приближение даёт спуск?" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:356px"><img src="/assets/week-12/gradient-geometry.svg" alt="Линии уровня в координатах двух прогнозов, антиградиент и близкая поправка дерева" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-small">Оси — два обучающих прогноза. Зелёная стрелка — антиградиент, синяя — поправка дерева. Сравним с ошибкой нулевой поправки <MathBlock formula="\|\mathbf g\|^2" class="w11-inline" :display="false" />. Острый угол означает положительное скалярное произведение.</div>
<div><MathBlock formula="\|\mathbf g-\mathbf h\|^2&lt;\|\mathbf g\|^2" class="w11-compact-math" /></div>
<div><MathBlock formula="\Longrightarrow -2\langle\mathbf g,\mathbf h\rangle+\|\mathbf h\|^2&lt;0" class="w11-compact-math" /></div>
<div><MathBlock formula="\Longrightarrow\ \langle\mathbf g,\mathbf h\rangle&gt;0." class="w11-compact-math" /></div>
</div>
</div>
<div class="w11-result">Для дерева со средними псевдоостатками в листьях на полной выборке без весов <MathBlock formula="\langle\mathbf g,\mathbf h\rangle=\|\mathbf h\|^2" class="w11-inline" :display="false" />. При дифференцируемой потере ненулевая поправка даёт спуск с достаточно малым положительным шагом.</div>
</div>


---
title: "Итак: мы нашли направление поправки"
---

<!-- S47 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Итак: мы нашли направление поправки" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Исходная функция потерь</div><b aria-hidden="true">→</b><div>Вычисляем псевдоостатки</div><b aria-hidden="true">→</b><div>Обучаем дерево по квадратичному критерию</div><b aria-hidden="true">→</b><div>Получаем функцию-поправку</div></div>
<div class="w11-grid w11-top w12-objectives">
<div class="w11-rail"><b>Направление для каждого объекта</b><div><MathBlock formula="g_i=-\left.\frac{\partial L(y_i,z)}{\partial z}\right|_{z=F(x_i)}" class="w11-compact-math" /></div></div>
<div class="w11-rail"><b>Регрессионное дерево для всей выборки</b><div><MathBlock formula="\min_h\sum_i(g_i-h(x_i))^2" class="w11-compact-math" /></div></div>
</div>
<div class="w11-result">При рассмотренных условиях дерево задаёт направление, в котором достаточно малый положительный шаг уменьшает исходную обучающую потерю.</div>
<div class="w11-question">Но являются ли найденные значения поправок оптимальными по исходной функции потерь?</div>
</div>


---
title: "Структура найдена. Как улучшить значения листьев?"
---

<!-- S48 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Структура найдена. Как улучшить значения листьев?" />
<div class="w11-body w12-body">
<div class="w11-small">На этом обычный CART закончил бы обучение: разбиение найдено, в листьях стоят средние целей. В бустинге можно сохранить разбиение и подобрать числа по исходной потере ансамбля.</div>
<table class="w11-table w12-tbl w12-tbl-tight"><thead><tr><th scope="col">Величина</th><th scope="col">Объект 1</th><th scope="col">Объект 2</th><th scope="col">Объект 3</th></tr></thead><tbody><tr><th scope="row">Признак</th><td>1</td><td>2</td><td>3</td></tr><tr><th scope="row">Ответ</th><td>9</td><td>3</td><td>6</td></tr><tr><th scope="row">Текущий прогноз</th><td>5</td><td>5</td><td>5</td></tr><tr><th scope="row">Остаток</th><td>4</td><td>−2</td><td>1</td></tr><tr><th scope="row">Псевдоостаток</th><td>2</td><td>−2</td><td>1</td></tr><tr><th scope="row">Лист</th><td class="w12-mark">Левый</td><td class="w12-accent">Правый</td><td class="w12-accent">Правый</td></tr><tr><th scope="row">Предварительная поправка</th><td class="w12-mark">2</td><td class="w12-accent">−0,5</td><td class="w12-accent">−0,5</td></tr></tbody></table>
<div class="w11-result">Порог 1,5 остаётся неизменным. Предварительное дерево ещё не добавлено к ансамблю: подбираем замену его значениям, а не вторую поправку поверх них.</div>
</div>


---
title: "Левый лист: подбираем величину поправки"
---

<!-- S49 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Левый лист: подбираем величину поправки" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:396px"><img src="/assets/week-12/huber-leaf-refinement-left.svg" alt="Потеря Хьюбера одного объекта: предварительная поправка 2 и минимум 4" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-text">В левый лист попал объект с ответом 9 и текущим прогнозом 5. Пробуем полностью прибавить поправку <MathBlock formula="c" class="w11-inline" :display="false" />.</div>
<div><MathBlock formula="\begin{aligned}z_{\rm new}&amp;=5+c,\\ r_{\rm new}&amp;=9-(5+c)=4-c.\end{aligned}" class="w11-compact-math" /></div>
<div><MathBlock formula="\min_c \ell_2(4-c)." class="w11-compact-math" /></div>
<div class="w11-small">При <MathBlock formula="c=2" class="w11-inline" :display="false" /> остаток 2 и потеря 2; при <MathBlock formula="c=4" class="w11-inline" :display="false" /> остаток и потеря равны нулю.</div>
<div class="w11-result">Записываем 4 вместо 2. Порог остаётся прежним.</div>
</div>
</div>
</div>


---
title: "Правый лист: одна поправка для двух объектов"
---

<!-- S50 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Правый лист: одна поправка для двух объектов" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:388px"><img src="/assets/week-12/huber-leaf-refinement-right.svg" alt="Минимум суммы потерь Хьюбера в правом листе при −0,5"/><figcaption class="w11-small w12-caption">По вертикали — сумма потерь Хьюбера.</figcaption></figure>
<div class="w11-stack w12-tight">
<div class="w11-small">В правом листе ответы 3 и 6. К обоим текущим прогнозам (5) полностью прибавляем одно и то же <MathBlock formula="c" class="w11-inline" :display="false" />:</div>
<div><MathBlock formula="\begin{aligned}r_2^{\rm new}&amp;=3-(5+c)=-2-c,\\ r_3^{\rm new}&amp;=6-(5+c)=1-c.\end{aligned}" class="w11-compact-math" /></div>
<div><MathBlock formula="\min_c \bigl[\ell_2(-2-c)+\ell_2(1-c)\bigr]." class="w11-compact-math" /></div>
<div class="w11-small">При <MathBlock formula="c=-0{,}5" class="w11-inline" :display="false" /> остатки −1,5 и 1,5 в квадратичной части. Производные по <MathBlock formula="c" class="w11-inline" :display="false" /> компенсируются: <MathBlock formula="-(-1{,}5)-1{,}5=0" class="w11-inline" :display="false" />.</div>
<div class="w11-result">Сумма выпукла. Значение −0,5 уже даёт минимум.</div>
</div>
</div>
</div>


---
title: "Уточнение меняет числа, а не разбиение"
---

<!-- S51 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Уточнение меняет числа, а не разбиение" />
<div class="w11-body w12-body">
<div class="w11-text">Два дерева на рисунке — альтернативные поправки к одному и тому же текущему ансамблю.</div>
<figure class="w12-figure" style="--fig-h:352px"><img src="/assets/week-12/huber-refinement-tree.svg" alt="До и после уточнения: порог 1,5, слева 2 становится 4, справа остаётся минус 0,5" /></figure>
<div class="w11-result">При полном добавлении предварительного дерева сумма потерь Хьюбера равна 4,25; при полном добавлении уточнённого — 2,25. Улучшение целиком пришло из левого листа.</div>
</div>


---
title: "Что изменилось после уточнения листьев?"
---

<!-- S52 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Что изменилось после уточнения листьев?" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Альтернатива для одного исходного F</th><th scope="col">Прогнозы на train</th><th scope="col">Сумма потерь Хьюбера</th></tr></thead><tbody><tr><th scope="row">До шага</th><td>5; 5; 5</td><td>8,5</td></tr><tr><th scope="row">Свободный шаг</th><td>7; 3; 6</td><td>2</td></tr><tr><th scope="row">Предварительное дерево, полный шаг</th><td>7; 4,5; 4,5</td><td>4,25</td></tr><tr><th scope="row">Уточнённое дерево, полный шаг</th><td>9; 4,5; 4,5</td><td class="w12-mark">2,25</td></tr></tbody></table>
<div class="w11-text">Порог 1,5 сохранён. Левое значение изменилось с 2 на 4, правое осталось −0,5. Новые остатки: 0; −1,5; 1,5.</div>
<div class="w11-result">Это четыре состояния для сравнения, а не четыре итерации. Для фактического обновления используем только уточнённое дерево.</div>
</div>


---
title: "Общая задача в листе"
---

<!-- S53 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Общая задача в листе" />
<div class="w11-body w12-body">
<div class="w11-text">Пусть <MathBlock formula="R_{jm}" class="w11-inline" :display="false" /> — область <MathBlock formula="j" class="w11-inline" :display="false" />-го листа на шаге <MathBlock formula="m" class="w11-inline" :display="false" />. При фиксированном разбиении ищем общую поправку <MathBlock formula="c" class="w11-inline" :display="false" /> для попавших в него объектов:</div>
<div><MathBlock formula="\gamma_{jm}\in\arg\min_c\sum_{i:x_i\in R_{jm}}L\bigl(y_i,F_{m-1}(x_i)+c\bigr)." class="w11-compact-math" /></div>
<div class="w11-text">При фиксированном разбиении каждый объект попадает ровно в один лист нового дерева. Изменение значения одного листа влияет только на попавшие в него объекты, поэтому поправки в разных листьях можно оптимизировать независимо.</div>
<div class="w11-result">При квадратичной потере минимум даёт уже найденное среднее остатков. Для других потерь может потребоваться приближение; конечный минимум не всегда достигается.</div>
</div>


---
title: "Теперь применяем темп обучения"
---

<!-- S54 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Теперь применяем темп обучения" />
<div class="w11-body w12-body">
<div class="w12-steps"><div><span class="w12-step-no">1</span><b>Структура</b><br>Квадратичный CART на псевдоостатках определяет группы.</div><div><span class="w12-step-no">2</span><b>Значения листьев</b><br>Уточняем поправки по исходной потере.</div><div><span class="w12-step-no">3</span><b>Масштаб</b><br>Умножаем готовую функцию на темп.</div></div>
<div><MathBlock formula="F_m(x)=F_{m-1}(x)+\eta h_m(x)." class="w11-compact-math" /></div>
<div class="w11-text">Готовое дерево <MathBlock formula="h_m" class="w11-inline" :display="false" /> в примере Хьюбера возвращает 4 или −0,5. При <MathBlock formula="\eta=0{,}1" class="w11-inline" :display="false" /> фактические изменения прогноза равны 0,4 и −0,05.</div>
<div class="w11-result">Темп применяется только после уточнения листьев и не меняет разбиение уже построенного дерева.</div>
</div>


---
title: "Итак: классический GBDT"
---

<!-- S55 -->
<WeekTwelveHeader section="Общий механизм" part="2" title="Итак: классический GBDT" />
<div class="w11-body w12-body">
<div class="w11-text">Стартуем с лучшей константы <MathBlock formula="c_0\in\arg\min_c\sum_i L(y_i,c)" class="w11-inline" :display="false" />, если минимум достигается. Затем на каждом шаге:</div>
<div class="w11-flow"><div>Из текущих прогнозов вычисляем <MathBlock formula="g_{im}" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Обучаем CART на <MathBlock formula="(x_i,g_{im})" class="w11-inline" :display="false" /> по RSS</div><b aria-hidden="true">→</b><div>При необходимости уточняем листья по <MathBlock formula="L" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Прибавляем <MathBlock formula="\eta h_m" class="w11-inline" :display="false" /></div></div>
<div class="w12-loop">↶ Новый ансамбль меняет прогнозы, а значит и цели следующего дерева.</div>
<div><MathBlock formula="F_M(x)=c_0+\eta\sum_{m=1}^M h_m(x)." class="w11-compact-math" /></div>
<div class="w11-result">При квадратичной потере <MathBlock formula="g=r" class="w11-inline" :display="false" /> и уточнять средние в листьях не нужно. Посмотрим, что изменится, если выбрать другую исходную потерю.</div>
</div>


---
title: "Как исходная потеря меняет цели деревьев"
---

<!-- S56 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Как исходная потеря меняет цели деревьев" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:420px"><img src="/assets/week-12/loss-gradients.svg" alt="Связь псевдоостатка с остатком для квадратичной, абсолютной потери и Хьюбера" /></figure>
<div class="w11-stack">
<div class="w11-text">По горизонтали — остаток <MathBlock formula="r=y-F(x)" class="w11-inline" :display="false" />, по вертикали — псевдоостаток <MathBlock formula="g" class="w11-inline" :display="false" />.</div>
<div class="w11-small">Для квадратичной потери <MathBlock formula="g=r" class="w11-inline" :display="false" />. Для абсолютной потери <MathBlock formula="g=\operatorname{sign}(r)" class="w11-inline" :display="false" /> (при нуле выбираем субградиент 0). Для Хьюбера <MathBlock formula="g=\operatorname{clip}(r,-\delta,\delta)" class="w11-inline" :display="false" />.</div>
<div class="w11-result">При <MathBlock formula="r=5" class="w11-inline" :display="false" /> и <MathBlock formula="\delta=2" class="w11-inline" :display="false" /> дерево видит цели 5, 1 и 2. CART во всех случаях сравнивает разбиения по RSS на этих целях.</div>
</div>
</div>
<div class="w11-small">При абсолютной потере уточнённая поправка в листе — медиана обычных остатков.</div>
</div>


---
title: "Устойчивость к изменённым ответам"
---

<!-- S57 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Устойчивость к изменённым ответам" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:322px"><img src="/assets/week-12/robust-regression.svg" alt="Ансамбли на исходной выборке и на выборке с двенадцатью изменёнными ответами" /></figure>
<div class="w11-small">В обучающей выборке 200 объектов. Во второй версии к 12 ответам прибавили +4 или −4. Для каждой потери: 100 деревьев глубины 2, <MathBlock formula="\eta=0{,}1" class="w11-inline" :display="false" />; оценка на одних и тех же 2000 новых наблюдениях без искажений.</div>
<div class="w11-result">Точки — обучающие ответы, линии — прогнозы ансамблей. При квадратичной потере синяя кривая сильнее отклоняется около отдельных экстремальных ответов. Как меняется ошибка?</div>
</div>


---
title: "Как изменение ответов влияет на ошибку?"
---

<!-- S58 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Как изменение ответов влияет на ошибку?" />
<div class="w11-body w12-body">
<div class="w11-text">Сравниваем ошибки на одной и той же валидационной выборке. Меняем только часть обучающих ответов и исходную потерю.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Validation RMSE</th><th scope="col">Квадратичная</th><th scope="col">Абсолютная</th><th scope="col">Хьюбер</th></tr></thead><tbody><tr><th scope="row">Исходные ответы</th><td>0,256</td><td>0,253</td><td>0,257</td></tr><tr><th scope="row">12 изменённых ответов</th><td>0,618</td><td>0,265</td><td>0,392</td></tr></tbody></table>
<div class="w11-small">В этом опыте абсолютная потеря оказалась устойчивее. В sklearn порог Хьюбера пересчитывается на каждом шаге: при <code>alpha=0.9</code> это 90-й процентиль модулей текущих обучающих остатков.</div>
<div class="w11-result">Смена исходной потери позволяет решать и другую задачу — классификацию.</div>
</div>


---
title: "Классификация: что должен возвращать ансамбль?"
---

<!-- S59 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Классификация: что должен возвращать ансамбль?" />
<div class="w11-body w12-body">
<div class="w11-text">Метки равны 0 или 1. Сумма поправок может дать любое вещественное число, поэтому трактуем её как score — логит модельной вероятности.</div>
<div class="w11-grid w11-top"><div class="w11-rail"><b>Логистическая регрессия</b><div><MathBlock formula="z(x)=\beta_0+x^\top\beta" class="w11-inline" :display="false" /></div></div><div class="w11-rail"><b>Градиентный бустинг</b><div><MathBlock formula="z(x)=F_0+\eta\sum_m h_m(x)" class="w11-inline" :display="false" /></div></div></div>
<div><MathBlock formula="p=\sigma(z)=\frac{1}{1+e^{-z}},\qquad z=\log\frac{p}{1-p}." class="w11-compact-math" /></div>
<div class="w11-result">Обе модели переводят score в вероятность одним и тем же способом. Деревья меняют только форму функции, которая выдаёт score.</div>
</div>


---
title: "Учимся по наблюдаемым меткам"
---

<!-- S60 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Учимся по наблюдаемым меткам" />
<div class="w11-body w12-body">
<div class="w11-text">В данных есть признаки и метки, но нет «правильного» score. Оцениваем прогноз по бинарной log loss: за вероятность класса 1 отвечают и модельный score, и сигмоида.</div>
<div><MathBlock formula="L(y,p)=-y\log p-\bigl(1-y\bigr)\log(1-p),\qquad p=\sigma(z)." class="w11-compact-math" /></div>
<div><MathBlock formula="L(y,z)=\log(1+e^z)-yz." class="w11-compact-math" /></div>
<div class="w11-result">Вторая запись получается подстановкой сигмоиды. Потеря та же, что в логистической регрессии. Какая константа даст лучший старт?</div>
</div>


---
title: "Лучшая постоянная вероятность"
clicks: 2
---

<!-- S61 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Лучшая постоянная вероятность" />
<div class="w11-body w12-body">
<div class="w11-text">Пусть <MathBlock formula="n_1" class="w11-inline" :display="false" /> — число единиц, <MathBlock formula="n_0" class="w11-inline" :display="false" /> — число нулей, <MathBlock formula="n=n_1+n_0" class="w11-inline" :display="false" />. Предположим, что оба класса присутствуют. Одна вероятность <MathBlock formula="p" class="w11-inline" :display="false" /> даёт суммарную потерю:</div>
<div><MathBlock formula="S(p)=-n_1\log p-n_0\log(1-p)." class="w11-compact-math" /></div>
<div v-click="1"><MathBlock formula="S'(p)=-\frac{n_1}{p}+\frac{n_0}{1-p}=\frac{np-n_1}{p(1-p)}." class="w11-compact-math" /></div>
<div class="w11-small" v-click="1">При <MathBlock formula="0&lt;p&lt;1" class="w11-inline" :display="false" /> знаменатель положителен. В точке <MathBlock formula="np=n_1" class="w11-inline" :display="false" /> производная меняет знак с минуса на плюс.</div>
<div class="w11-result" v-click="2">Оптимальная постоянная вероятность положительного класса равна его доле в обучающей выборке: <MathBlock formula="p_0=n_1/n=\bar y" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Ансамбль начинает со score"
---

<!-- S62 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Ансамбль начинает со score" />
<div class="w11-body w12-body">
<div class="w11-text">Теперь переведём лучшую постоянную вероятность в шкалу ансамбля. При наличии обоих классов <MathBlock formula="0&lt;p_0&lt;1" class="w11-inline" :display="false" />, и логит конечен.</div>
<div><MathBlock formula="F_0(x)=\log\frac{p_0}{1-p_0}." class="w11-compact-math" /></div>
<div class="w11-flow"><div>Начальная вероятность<br><MathBlock formula="p_0=0{,}2" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Начальный score<br><MathBlock formula="\log(0{,}2/0{,}8)\approx-1{,}386" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Проверка<br><MathBlock formula="\sigma(-1{,}386)\approx0{,}2" class="w11-inline" :display="false" /></div></div>
<div class="w11-result">Если задать score равным 0,2, получится вероятность ≈0,55. Начальная константа и поправки деревьев складываются в шкале score.</div>
</div>


---
title: "Псевдоостатки log loss"
clicks: 1
---

<!-- S63 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Псевдоостатки log loss" />
<div class="w11-body w12-body">
<div class="w11-text">Вспомним запись потери через score <MathBlock formula="z" class="w11-inline" :display="false" />, где <MathBlock formula="p=\sigma(z)" class="w11-inline" :display="false" />. Производная логарифма даёт дробь, которая совпадает с сигмоидой:</div>
<div><MathBlock formula="L(y,z)=\log(1+e^z)-yz,\qquad \partial_z L=\frac{e^z}{1+e^z}-y=p-y." class="w11-compact-math" /></div>
<div v-click="1"><MathBlock formula="g_{im}=y_i-p_{i,m-1},\qquad p_{i,m-1}=\sigma(F_{m-1}(x_i))." class="w11-compact-math" /></div>
<div class="w11-result" v-click="1">Метка 1 требует увеличить score, метка 0 — уменьшить. У уверенной ошибки <MathBlock formula="|y-p|" class="w11-inline" :display="false" /> больше.</div>
</div>


---
title: "Почему в классификации строим регрессионные деревья?"
---

<!-- S64 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Почему в классификации строим регрессионные деревья?" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Метка <MathBlock formula="y" class="w11-inline" :display="false" /></th><th scope="col">Текущая вероятность <MathBlock formula="p" class="w11-inline" :display="false" /></th><th scope="col">Новая числовая цель <MathBlock formula="g=y-p" class="w11-inline" :display="false" /></th></tr></thead><tbody><tr><th scope="row">1</th><td>0,9</td><td>+0,1</td></tr><tr><th scope="row">1</th><td>0,1</td><td>+0,9</td></tr><tr><th scope="row">0</th><td>0,9</td><td>−0,9</td></tr><tr><th scope="row">0</th><td>0,1</td><td>−0,1</td></tr></tbody></table>
<div class="w11-text">Даже объекты одного класса могут требовать разных изменений score. Дерево учится предсказывать вещественные <MathBlock formula="g" class="w11-inline" :display="false" /> по признакам с квадратичным критерием.</div>
<div class="w11-result">Регрессия здесь — способ построить очередную поправку. Качество исходной классификации по-прежнему измеряем log loss.</div>
</div>


---
title: "Первый шаг: шесть объектов и начальные прогнозы"
clicks: 1
---

<!-- S65 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Первый шаг: шесть объектов и начальные прогнозы" />
<div class="w11-body w12-body">
<div class="w11-text">У трёх объектов из шести метка 1, поэтому <MathBlock formula="p_0=0{,}5" class="w11-inline" :display="false" /> и <MathBlock formula="F_0=\log(0{,}5/0{,}5)=0" class="w11-inline" :display="false" />.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Величина</th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Метка</th><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td></tr><tr><th scope="row">Начальный score</th><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><th scope="row">Начальная вероятность</th><td>0,5</td><td>0,5</td><td>0,5</td><td>0,5</td><td>0,5</td><td>0,5</td></tr><tr v-click="1"><th scope="row"><MathBlock formula="g_i=y_i-p_0" class="w11-inline" :display="false" /></th><td>−0,5</td><td>−0,5</td><td>+0,5</td><td>−0,5</td><td>+0,5</td><td>+0,5</td></tr></tbody></table>
<div class="w11-result" v-click="1">Признаки и порог не задаём. Предположим, что дерево уже нашло разбиение, и проследим, как подбираются значения листьев.</div>
</div>


---
title: "Что записал квадратичный CART в листья?"
---

<!-- S66 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Что записал квадратичный CART в листья?" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:352px"><img src="/assets/week-12/logloss-initial-tree.svg" alt="Условное разбиение: слева метки 0 0 1, справа 0 1 1; средние псевдоостатков −1/6 и +1/6" /></figure>
<div class="w11-text">Левый лист получает среднее <MathBlock formula="(-0{,}5-0{,}5+0{,}5)/3=-1/6" class="w11-inline" :display="false" />, правый — <MathBlock formula="(-0{,}5+0{,}5+0{,}5)/3=1/6" class="w11-inline" :display="false" />.</div>
<div class="w11-result">Это предварительные поправки в шкале score. Пока ансамбль остаётся <MathBlock formula="F_0" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Какую вероятность даёт предварительная поправка?"
clicks: 1
---

<!-- S67 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Какую вероятность даёт предварительная поправка?" />
<div class="w11-body w12-body">
<div class="w11-text">Рассмотрим правый лист. Его предварительное значение равно среднему псевдоостатку: <MathBlock formula="b_R=1/6" class="w11-inline" :display="false" />.</div>
<div class="w11-flow" v-click="1"><div>Исходный score<br><MathBlock formula="F_0=0" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Score при полном добавлении<br><MathBlock formula="0+1/6" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Вероятность<br><MathBlock formula="\sigma(1/6)\approx0{,}542" class="w11-inline" :display="false" /></div></div>
<div class="w11-question" v-click="1">Оптимальна ли вероятность 0,542 по log loss для группы, в которой две метки 1 из трёх?</div>
</div>


---
title: "Какая вероятность оптимальна для правого листа?"
clicks: 2
---

<!-- S68 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Какая вероятность оптимальна для правого листа?" />
<div class="w11-body w12-body w12-leaf-opt">
<div class="w11-text">Строим первое дерево поверх постоянного прогноза <MathBlock formula="F_0(x)=0" class="w11-inline" :display="false" />. Рассмотрим правый лист.</div>
<div class="w11-flow"><div>Одинаковый текущий score <MathBlock formula="0" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Общая поправка <MathBlock formula="c" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Одинаковый новый score <MathBlock formula="c" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Общая вероятность <MathBlock formula="p=\sigma(c)" class="w11-inline" :display="false" /></div></div>
<div class="w11-small">Значит, можем минимизировать сумму потерь трёх объектов по одной вероятности <MathBlock formula="p" class="w11-inline" :display="false" />:</div>
<div><MathBlock formula="S(p)=\underbrace{-\log(1-p)}_{y=0}+\underbrace{(-\log p)}_{y=1}+\underbrace{(-\log p)}_{y=1}=-\log(1-p)-2\log p." class="w11-compact-math" /></div>
<div v-click="1" data-w12-expected-click="1"><MathBlock formula="S'(p)=\frac{1}{1-p}-\frac2p=\frac{3p-2}{p(1-p)},\qquad 0&lt;p&lt;1." class="w11-compact-math" /></div>
<div class="w11-result" v-click="2" data-w12-expected-click="2">Минимум достигается при <MathBlock formula="p^*=2/3" class="w11-inline" :display="false" />. Это доля положительного класса в правом листе. Найти одну оптимальную вероятность для всех объектов листа удалось благодаря тому, что до добавления первого дерева их прогнозы были одинаковыми.</div>
</div>


---
title: "На графике виден минимум потери правого листа"
---

<!-- S69 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="На графике виден минимум потери правого листа" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:422px"><img src="/assets/week-12/logloss-leaf-probability.svg" alt="График суммарной log loss; предварительная вероятность 0,542 и минимум 2/3" /></figure>
<div class="w11-stack">
<div class="w11-text">На горизонтальной оси — общая вероятность <MathBlock formula="p" class="w11-inline" :display="false" /> для меток 0, 1 и 1. По вертикали — сумма их трёх потерь.</div>
<div class="w11-result">Предварительное дерево даёт <MathBlock formula="p\approx0{,}542" class="w11-inline" :display="false" />. Минимум лежит правее — при <MathBlock formula="p=2/3" class="w11-inline" :display="false" />. Чтобы получить его, нужно подобрать поправку в шкале score.</div>
</div>
</div>
</div>


---
title: "От оптимальной вероятности к поправке"
clicks: 2
---

<!-- S70 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="От оптимальной вероятности к поправке" />
<div class="w11-body w12-body">
<div class="w11-text">В правом листе при полном добавлении хотим получить <MathBlock formula="p^*=2/3" class="w11-inline" :display="false" />. Для начала найдём итоговый score.</div>
<div v-click="1"><MathBlock formula="z^*=\log\frac{p^*}{1-p^*}=\log\frac{2/3}{1/3}=\log 2." class="w11-compact-math" /></div>
<div class="w11-text" v-click="1">Затем из желаемого score вычитаем текущий: дерево возвращает добавку, а не итоговый прогноз.</div>
<div v-click="2"><MathBlock formula="\gamma_R=z^*-F_0(x)=\log 2-0=\log 2." class="w11-compact-math" /></div>
<div class="w11-result" v-click="2">Слева таким же образом из <MathBlock formula="p^*=1/3" class="w11-inline" :display="false" /> получаем <MathBlock formula="\gamma_L=-\log 2" class="w11-inline" :display="false" />. Вероятность напрямую в лист не записываем.</div>
</div>


---
title: "То же разбиение, новые поправки к score"
---

<!-- S71 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="То же разбиение, новые поправки к score" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:354px"><img src="/assets/week-12/logloss-refinement-tree.svg" alt="Те же условные листья: предварительные −1/6 и +1/6 заменены на −log 2 и +log 2" /></figure>
<div class="w11-text">Квадратичный CART использовал псевдоостатки, чтобы найти структуру. При фиксированной структуре log loss определила новые значения листьев.</div>
<div class="w11-result">Уточнённые числа заменяют предварительные. К <MathBlock formula="F_0" class="w11-inline" :display="false" /> прибавляем только готовое дерево — с выбранным темпом.</div>
</div>


---
title: "Уточнили дерево. Теперь учитываем темп обучения"
---

<!-- S72 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Уточнили дерево. Теперь учитываем темп обучения" />
<div class="w11-body w12-body">
<div><MathBlock formula="F_1(x)=F_0(x)+\eta h_1(x)." class="w11-compact-math" /></div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Способ обновления</th><th scope="col">Вероятность слева</th><th scope="col">Вероятность справа</th></tr></thead><tbody><tr><th scope="row">Предварительные значения, полный шаг</th><td>0,458</td><td>0,542</td></tr><tr><th scope="row">Точные поправки, полный шаг</th><td>1/3</td><td>2/3</td></tr><tr><th scope="row">Точные поправки, <MathBlock formula="\eta=0{,}1" class="w11-inline" :display="false" /></th><td>0,483</td><td>0,517</td></tr></tbody></table>
<div class="w11-result">Справа предварительное значение — <MathBlock formula="1/6" class="w11-inline" :display="false" />, точная поправка — <MathBlock formula="\log 2" class="w11-inline" :display="false" />, фактическое изменение score при темпе 0,1 — <MathBlock formula="0{,}1\log 2" class="w11-inline" :display="false" />. После сигмоиды получаем вероятность ≈0,517.</div>
</div>


---
title: "В одном листе могут быть разные текущие score"
---

<!-- S73 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="В одном листе могут быть разные текущие score" />
<div class="w11-body w12-body w12-review-compact">
<div class="w11-text">Продолжаем пример с шестью объектами. Полностью добавим первое дерево с точными поправками <MathBlock formula="\pm\log 2" class="w11-inline" :display="false" /> (<MathBlock formula="\eta=1" class="w11-inline" :display="false" />), начиная с <MathBlock formula="F_0=0" class="w11-inline" :display="false" />.</div>
<figure class="w12-figure" style="--fig-h:326px"><img src="/assets/week-12/same-leaf-different-scores.svg" alt="В первом дереве объекты A и B находятся в левом листе и получают score минус log 2, а C — в правом и получает плюс log 2. Условное разбиение второго дерева объединяет A, B и C в один лист, остальные три объекта — в другой." /></figure>
<div class="w11-small">У второго дерева своё разбиение. Справа — условная схема, без поиска порога.</div>
<div class="w11-result">В одном листе второго дерева оказались разные текущие score: у A и B — <MathBlock formula="-\log 2" class="w11-inline" :display="false" />, у C — <MathBlock formula="+\log 2" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Как подбирать поправку при разных score?"
---

<!-- S74 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Как подбирать поправку при разных score?" />
<div class="w11-body w12-body w12-review-compact">
<div class="w11-text">Пусть <MathBlock formula="a=\log 2" class="w11-inline" :display="false" />. Ко всем объектам нового листа прибавляем одну поправку <MathBlock formula="c" class="w11-inline" :display="false" />.</div>
<table class="w11-table w12-tbl w12-tbl-tight"><thead><tr><th scope="col">Объект</th><th scope="col">Текущий score</th><th scope="col">Общая поправка</th><th scope="col">Новый score</th></tr></thead><tbody><tr><th scope="row">A</th><td>−a</td><td rowspan="3" class="w12-mark">c</td><td>−a + c</td></tr><tr><th scope="row">B</th><td>−a</td><td>−a + c</td></tr><tr><th scope="row">C</th><td>+a</td><td>+a + c</td></tr></tbody></table>
<div class="w11-small">При условной поправке <MathBlock formula="c=a" class="w11-inline" :display="false" /> вероятности равны 0,5; 0,5 и 0,8. Они различаются: подобрать общую вероятность по доле класса уже нельзя.</div>
<div class="w11-rail w12-fixed-leaf"><b>Подбираем общую поправку в фиксированном листе</b><div><MathBlock formula="\min_c\sum_{i:x_i\in R_{jm}}L\bigl(y_i,F_{m-1}(x_i)+c\bigr)." class="w11-compact-math" /></div></div>
<div class="w11-result">Минимум по общей поправке приближаем численно — методом Ньютона.</div>
</div>


---
title: "Как sklearn приближает минимум в листе"
---

<!-- S75 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Как sklearn приближает минимум в листе" />
<div class="w11-body w12-body">
<div class="w11-text">При разных текущих score простой формулы для точного минимума обычно нет. Классический бинарный GBDT в sklearn приближает его одним шагом Ньютона из <MathBlock formula="c=0" class="w11-inline" :display="false" />.</div>
<div class="w11-small">Здесь <MathBlock formula="p_i" class="w11-inline" :display="false" /> — вероятность по текущему score, до прибавления поправки.</div>
<div><MathBlock formula="\gamma_{\rm Newton}=\frac{\sum_{i\text{ в листе}}(y_i-p_i)}{\sum_{i\text{ в листе}}p_i(1-p_i)}" class="w11-compact-math" /></div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Вернёмся к правому листу первого дерева</th><th scope="col">Поправка к score</th></tr></thead><tbody><tr><th scope="row">Шаг Ньютона</th><td><MathBlock formula="0{,}5/0{,}75=2/3\approx0{,}667" class="w11-inline" :display="false" /></td></tr><tr><th scope="row">Точная оптимальная поправка</th><td><MathBlock formula="\log 2\approx0{,}693" class="w11-inline" :display="false" /></td></tr></tbody></table>
<div class="w11-result">Ньютон учитывает первую и вторую производные потери. На следующей неделе увидим, как вторую производную используют и при построении структуры дерева.</div>
</div>


---
title: "Как предсказывает бинарный GBDT?"
---

<!-- S76 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Как предсказывает бинарный GBDT?" />
<div class="w11-body w12-body">
<div class="w11-grid w12-plot-focus">
<figure class="w12-figure" style="--fig-h:480px"><img src="/assets/week-12/classification-predict.svg" alt="Признаки поступают во все деревья; масштабированная сумма, score, сигмоида, вероятность и порог" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-text">Все деревья получают один объект. При <MathBlock formula="F_0=0" class="w11-inline" :display="false" /> и темпе 0,5 сумма даёт score 0,44. Сигмоида даёт вероятность ≈0,608; при выбранном пороге 0,5 предсказываем класс 1.</div>
<div class="w11-result">Деревья выдают поправки к score. Они не голосуют и не усредняют вероятности. Метка и псевдоостаток при предсказании не нужны.</div>
</div>
</div>
</div>


---
title: "Если классов больше двух"
---

<!-- S77 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Если классов больше двух" />
<div class="w11-body w12-body">
<div class="w11-text">Как на неделе 7, различаем независимые бинарные задачи и одну совместную модель.</div>
<div class="w11-grid w11-top w12-multiclass">
<div class="w11-rail"><b>Один против остальных (OvR)</b>Обучаем <MathBlock formula="K" class="w11-inline" :display="false" /> самостоятельных бинарных моделей, по одной на класс против остальных.</div>
<div class="w11-rail">
<b>Совместный многоклассовый бустинг</b>
<div class="w11-small">Ведём <MathBlock formula="K" class="w11-inline" :display="false" /> score. Softmax связывает классы общим знаменателем; псевдоостаток каждого класса зависит от всех score.</div>
<div><MathBlock formula="p_k(x)=\frac{\exp F_k(x)}{\sum_{j=1}^K\exp F_j(x)}." class="w11-compact-math" /></div>
<div><MathBlock formula="g_{ik}=\mathbf 1\{y_i=k\}-p_k(x_i)." class="w11-compact-math" /></div>
</div>
</div>
<div class="w11-result">Классический многоклассовый GBDT sklearn на каждой итерации строит по одному регрессионному дереву на класс.</div>
</div>


---
title: "Итак: классификационный бустинг"
---

<!-- S78 -->
<WeekTwelveHeader section="Потери и классификация" part="3" title="Итак: классификационный бустинг" />
<div class="w11-body w12-body">
<div class="w11-rail"><b>Обучение</b></div>
<div class="w11-flow"><div>Текущий score → сигмоида</div><b aria-hidden="true">→</b><div>Псевдоостатки <MathBlock formula="y-p" class="w11-inline" :display="false" /> по меткам</div><b aria-hidden="true">→</b><div>Дерево и уточнение по log loss</div><b aria-hidden="true">→</b><div>Обновляем score</div></div>
<div class="w11-rail"><b>Предсказание</b></div>
<div class="w11-flow"><div>Признаки нового объекта</div><b aria-hidden="true">→</b><div>Старт и сумма масштабированных поправок</div><b aria-hidden="true">→</b><div>Сигмоида даёт вероятность</div><b aria-hidden="true">→</b><div>Порог даёт класс</div></div>
<div class="w11-question">Как сделать так, чтобы усложнение ансамбля помогало на новых данных?</div>
</div>


---
title: "Почему часто выбирают неглубокие деревья?"
---

<!-- S79 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Почему часто выбирают неглубокие деревья?" />
<div class="w11-body w12-body">
<div class="w11-text">Рассмотрим квадратичную потерю и полный шаг. Что будет, если первое дерево бустинга точно воспроизведёт все обучающие остатки?</div>
<div><MathBlock formula="F_1(x_i)=F_0(x_i)+\underbrace{y_i-F_0(x_i)}_{h_1(x_i)}=y_i,\qquad \eta=1." class="w11-compact-math" /></div>
<div class="w11-result">В этом предельном случае остатки на обучении станут нулевыми, в том числе у шумных наблюдений. Последующим деревьям нечего исправлять. Ограничение глубины — один из способов регуляризации.</div>
</div>


---
title: "Как глубина меняет форму первой поправки"
---

<!-- S80 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Как глубина меняет форму первой поправки" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:325px"><img src="/assets/week-12/depth-corrections-wide.svg" alt="Три поправки на общих осях: глубина 1, глубина 2 и без ограничения" /></figure>
<div class="w11-small">Одни и те же 90 остатков (точки). Пунктир — истинная зависимость за вычетом начальной константы. Ступени — прогнозы дерева до умножения на <MathBlock formula="\eta" class="w11-inline" :display="false" />.</div>
<div class="w11-result">У дерева без ограничения ступени повторяют отдельные наблюдения, включая шум. Глубина меняет форму поправки, темп — её масштаб.</div>
</div>


---
title: "Что означают нулевые ошибки дерева на остатках?"
---

<!-- S81 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Что означают нулевые ошибки дерева на остатках?" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Глубина</th><th scope="col">Листьев</th><th scope="col">MSE на обучающих остатках</th></tr></thead><tbody><tr><th scope="row">1</th><td>2</td><td>0,25287</td></tr><tr><th scope="row">2</th><td>4</td><td>0,09888</td></tr><tr><th scope="row">Без ограничения</th><td>90</td><td>0</td></tr></tbody></table>
<div class="w11-result">Нулевой результат здесь означает полное воспроизведение обучающих остатков. Для выбора глубины нужна отдельная оценка качества. Сначала разберём ограничение, которое накладывают пни на форму прогноза.</div>
</div>


---
title: "Эффект площади может зависеть от района"
---

<!-- S82 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Эффект площади может зависеть от района" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Условные прогнозы</th><th scope="col">Площадь 40</th><th scope="col">Площадь 60</th><th scope="col">Увеличение</th></tr></thead><tbody><tr><th scope="row">Окраина</th><td>5</td><td>8</td><td class="w12-mark">+3</td></tr><tr><th scope="row">Центр</th><td>7</td><td>13</td><td class="w12-accent">+6</td></tr></tbody></table>
<div class="w11-text">Каждый пень использует не более одного признака. Все пни по площади объединяем в одну функцию, все пни по району — в другую. При постоянной начальной модели получаем:</div>
<div><MathBlock formula="F(x)=F_0+u_{\text{площадь}}(x_1)+u_{\text{район}}(x_2)." class="w11-compact-math" /></div>
<div class="w11-result">В ансамбле из пней увеличение площади даёт одинаковую прибавку к прогнозу в любом районе. Поэтому такой ансамбль не может одновременно воспроизвести оба эффекта из таблицы: +3 на окраине и +6 в центре.</div>
<div class="w11-small">В классификации это ограничение относится к функции score до применения сигмоиды.</div>
</div>


---
title: "Дерево глубины два может учесть район"
---

<!-- S83 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Дерево глубины два может учесть район" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:350px"><img src="/assets/week-12/area-interaction-tree.svg" alt="В корне район, затем разные пороги площади в двух ветвях, прогнозы 5 и 8 против 7 и 13" /></figure>
<div class="w11-text">Первым условием разделяем районы. После этого в каждой ветви можно независимо выбрать порог площади и значения листьев. В примере площадь 40 и 60 даёт +3 на окраине и +6 в центре.</div>
<div class="w11-result">Глубина позволяет описать взаимодействие; наличие подходящего разбиения в обученном дереве зависит от данных.</div>
</div>


---
title: "Как различить графики с взаимодействием?"
---

<!-- S84 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Как различить графики с взаимодействием?" />
<div class="w11-body w12-body">
<figure class="w12-figure" style="--fig-h:335px"><img src="/assets/week-12/interaction-slices.svg" alt="Срезы аддитивной зависимости и зависимости с взаимодействием" /></figure>
<div class="w11-small"><MathBlock formula="f_A=\sin x_1+x_2^2" class="w11-inline" :display="false" />; <MathBlock formula="f_B=f_A+x_1x_2" class="w11-inline" :display="false" />. Каждая кривая меняет <MathBlock formula="x_1" class="w11-inline" :display="false" /> при своём фиксированном <MathBlock formula="x_2" class="w11-inline" :display="false" />.</div>
<div class="w11-result">Слева линии — вертикальные сдвиги одной формы: изменение <MathBlock formula="x_1" class="w11-inline" :display="false" /> даёт один эффект. Справа меняется наклон: эффект зависит от того, на какой кривой мы находимся.</div>
</div>


---
title: "В какой задаче помогла глубина?"
---

<!-- S85 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="В какой задаче помогла глубина?" />
<div class="w11-body w12-body">
<div class="w11-small">Для каждой зависимости: 1200 обучающих и 2500 валидационных объектов из <MathBlock formula="[-2,2]^2" class="w11-inline" :display="false" />, один и тот же шум со стандартным отклонением 0,2. Во всех моделях 300 деревьев, <MathBlock formula="\eta=0{,}05" class="w11-inline" :display="false" />.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Validation RMSE</th><th scope="col">Глубина 1</th><th scope="col">Глубина 2</th><th scope="col">Глубина 4</th></tr></thead><tbody><tr><th scope="row">Аддитивная зависимость A</th><td>0,266</td><td>0,226</td><td>0,228</td></tr><tr><th scope="row">Зависимость B с взаимодействием</th><td>1,382</td><td>0,372</td><td>0,251</td></tr></tbody></table>
<div class="w11-result">В B более глубоким деревьям доступно взаимодействие, которое сумма пней не описывает. В A увеличение глубины с двух до четырёх не дало выигрыша.</div>
</div>


---
title: "Мишени: что происходит при повторном обучении?"
---

<!-- S86 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Мишени: что происходит при повторном обучении?" />
<div class="w11-body w12-body">
<div class="w11-small">240 независимых выборок по 90 объектов. Глубина 2, темп 0,1, стандартное отклонение шума 0,23. Крест — истинное условное среднее в <MathBlock formula="x_0=1{,}2" class="w11-inline" :display="false" /> (≈1,228).</div>
<figure class="w12-figure" style="--fig-h:314px"><img src="/assets/week-12/boost-bias-target.svg" alt="Прогнозы трёх стадий в фиксированной точке на отдельных обучающих выборках" /></figure>
<div class="w11-small">Точка — прогноз в фиксированном x₀ после обучения целого ансамбля на новой независимой выборке. Показаны 48 из 240; вертикальный разнос нужен только для видимости.</div>
<div class="w11-question w12-target-question">При 40 деревьях центр ближе к кресту; при 300 облако шире. Что видно на всём диапазоне?</div>
</div>


---
title: "От одной точки к ожидаемой ошибке на диапазоне"
---

<!-- S87 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="От одной точки к ожидаемой ошибке на диапазоне" />
<div class="w11-body w12-body">
<div><MathBlock formula="\mathbb E[(Y-\widehat F(x))^2\mid X=x]=\operatorname{Bias}^2(x)+\operatorname{Var}(x)+\sigma^2." class="w11-compact-math" /></div>
<div class="w11-grid w12-plot-focus">
<figure class="w12-figure" style="--fig-h:350px"><img src="/assets/week-12/boost-bias-variance.svg" alt="Квадрат смещения, дисперсия и суммарный риск по стадиям" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-small">Как на неделе 11, усредняем по новым обучающим выборкам и новому ответу при заданном <MathBlock formula="x" class="w11-inline" :display="false" />. Шум аддитивный, его дисперсия <MathBlock formula="\sigma^2=0{,}0529" class="w11-inline" :display="false" /> постоянна.</div>
<div class="w11-small">Квадрат смещения и разброс оцениваем по 240 заново обученным ансамблям в каждой из 201 точки, затем усредняем по сетке. Горизонталь — число деревьев, зелёная кривая — сумма трёх компонент.</div>
</div>
</div>
<div class="w11-result">Здесь усредняем по повторным обучениям. Валидационная кривая оценивает префиксы одного обученного ансамбля на отложенных данных.</div>
</div>


---
title: "Когда рост разброса перевешивает уменьшение смещения"
---

<!-- S88 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Когда рост разброса перевешивает уменьшение смещения" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Оценка</th><th scope="col">40 деревьев</th><th scope="col">300 деревьев</th></tr></thead><tbody><tr><th scope="row">Квадрат смещения</th><td>0,00413</td><td>0,00024</td></tr><tr><th scope="row">Разброс</th><td>0,01572</td><td>0,03853</td></tr><tr><th scope="row">Сумма с шумом</th><td class="w12-mark">0,07275</td><td>0,09167</td></tr></tbody></table>
<div class="w11-text">На измеренных стадиях суммарная ошибка минимальна при 40. От 40 до 300 квадрат смещения уменьшился, но разброс вырос сильнее. Это результат данного эксперимента; форма кривых в других задачах может отличаться.</div>
<div class="w11-question">На реальных данных <MathBlock formula="f" class="w11-inline" :display="false" /> неизвестна. Как выбрать сложность без разложения на смещение и разброс?</div>
</div>


---
title: "Итак: гибкость ансамбля и качество на новых данных"
---

<!-- S89 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Итак: гибкость ансамбля и качество на новых данных" />
<div class="w11-body w12-body">
<div class="w12-steps"><div><span class="w12-step-no">1</span>Глубина определяет сложность одной поправки и доступные взаимодействия.</div><div><span class="w12-step-no">2</span>Последовательность поправок может уменьшать смещение, но дальнейшее обучение может увеличивать разброс.</div><div><span class="w12-step-no">3</span>В синтетическом опыте известна <MathBlock formula="f" class="w11-inline" :display="false" /> и доступны повторные обучения. В реальной задаче ожидаемый риск не наблюдаем напрямую.</div></div>
<div class="w11-result">Сложность выбираем по отложенным данным. Сначала посмотрим, как темп меняет сами поправки.</div>
</div>


---
title: "Темп меняет путь обучения, а не только масштаб"
---

<!-- S90 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Темп меняет путь обучения, а не только масштаб" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:335px"><img src="/assets/week-12/stump-tree-1.svg" alt="Первое дерево на шести наблюдениях: порог 4,5, листья −2,25 и +4,5" /></figure>
<div class="w11-stack">
<div class="w11-text">Возвращаемся к шести объектам с ответами 1, 2, 3, 5, 7 и 12. При <MathBlock formula="F_0=5" class="w11-inline" :display="false" /> первое дерево одно и то же: порог 4,5, поправки −2,25 и +4,5.</div>
<div class="w11-small">На графике точки — исходные остатки, ступени — первое дерево до применения темпа.</div>
</div>
</div>
<div class="w11-question">Как два разных темпа изменят остатки для следующего дерева?</div>
</div>

---
title: "Разный темп — разные цели второго дерева"
---

<!-- S91 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Разный темп — разные цели второго дерева" />
<div class="w11-body w12-body">
<div class="w11-text">К начальному прогнозу 5 прибавляем долю первой поправки: −2,25 слева от порога 4,5 и +4,5 справа. Затем пересчитываем остатки.</div>
<table class="w11-table w12-tbl w12-rate-table"><thead><tr><th scope="col">После первого шага</th><th scope="col"><MathBlock formula="\eta=1" class="w11-inline" :display="false" /></th><th scope="col"><MathBlock formula="\eta=0{,}03" class="w11-inline" :display="false" /></th></tr></thead><tbody><tr><th scope="row">Прогноз слева / справа</th><td>2,75 / 9,5</td><td>4,9325 / 5,135</td></tr><tr><th scope="row">Остатки слева</th><td>−1,75; −0,75; 0,25; 2,25</td><td>−3,9325; −2,9325; −1,9325; 0,0675</td></tr><tr><th scope="row">Остатки справа</th><td>−2,5; 2,5</td><td>1,865; 6,865</td></tr><tr><th scope="row">Порог второго дерева</th><td>5,5</td><td>4,5</td></tr></tbody></table>
<div class="w11-result">После полного шага средний остаток в каждом из двух листьев равен нулю. После частичного — нет: прежний порог ещё позволяет уменьшить ошибку на остатках. Именно его и выбирает второе дерево при <MathBlock formula="\eta=0{,}03" class="w11-inline" :display="false" />.</div>
</div>


---
title: "Темп обучения и число итераций выбираем вместе"
---

<!-- S92 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Темп обучения и число итераций выбираем вместе" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:430px"><img src="/assets/week-12/learning-rate.svg" alt="Три валидационные кривые при разных темпах на логарифмической шкале числа деревьев" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-small">Меняем только темп. Фиксируем глубину 2, квадратичную потерю, бюджет 500, те же 90 обучающих и 2000 валидационных объектов. Ось x логарифмическая; ось y — Validation MSE.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Темп</th><th scope="col">Лучшая стадия</th><th scope="col">MSE</th></tr></thead><tbody><tr><th scope="row">0,03</th><td>153</td><td>0,07281</td></tr><tr><th scope="row">0,1</th><td>43</td><td>0,07305</td></tr><tr><th scope="row">0,3</th><td>12</td><td>0,07435</td></tr></tbody></table>
<div class="w11-result">Меньший темп потребовал больше итераций. Минимумы близки; обе настройки выбираем по валидации.</div>
</div>
</div>
</div>


---
title: "Уменьшение обучающей ошибки не гарантирует улучшения на новых данных"
---

<!-- S93 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Уменьшение обучающей ошибки не гарантирует улучшения на новых данных" />
<div class="w11-body w12-body">
<div class="w11-grid w11-balanced">
<figure class="w12-figure" style="--fig-h:401px"><img src="/assets/week-12/early-stopping.svg" alt="Обучающая и валидационная MSE: минимум validation на 43-м дереве" /></figure>
<div class="w11-stack">
<div class="w11-text">Глубина 2, <MathBlock formula="\eta=0{,}1" class="w11-inline" :display="false" />. Синяя линия — обучающая MSE, оранжевая — валидационная MSE одного обучения.</div>
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Стадия</th><th scope="col">Validation MSE</th></tr></thead><tbody><tr><th scope="row">43</th><td>0,07305</td></tr><tr><th scope="row">500</th><td>0,10005</td></tr></tbody></table>
<div class="w11-small">После 43-й стадии валидационная MSE в целом растёт, а обучающая снижается до 0,00066. Стадия 40 из предыдущего опыта — результат повторных обучений.</div>
</div>
</div>
<div class="w11-result">Выбираем стадию по валидации: в этом опыте лучшее значение достигнуто после 43 деревьев.</div>
</div>


---
title: "Вариант 1: выбрать префикс после полного обучения"
---

<!-- S94 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Вариант 1: выбрать префикс после полного обучения" />
<div class="w11-body w12-body">
<div class="w11-text">Префикс из <MathBlock formula="m" class="w11-inline" :display="false" /> деревьев — начальная модель и первые <MathBlock formula="m" class="w11-inline" :display="false" /> поправок, добавленных с темпом обучения.</div>
<div><MathBlock formula="F_m(x)=F_0+\eta\sum_{j=1}^m h_j(x)." class="w11-compact-math" /></div>
<div class="w11-flow"><div>Обучаем все 500 деревьев</div><b aria-hidden="true">→</b><div>Оцениваем MSE каждого префикса на валидации</div><b aria-hidden="true">→</b><div>В этом опыте выбираем <MathBlock formula="m=43" class="w11-inline" :display="false" /></div></div>
<div class="w11-result">Построение остальных деревьев уже оплачено. Чтобы не строить всю последовательность, можно проверять ошибку прямо во время обучения.</div>
</div>


---
title: "Вариант 2: прекращать построение деревьев"
clicks: 2
---

<!-- S95 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Вариант 2: прекращать построение деревьев" />
<div class="w11-body w12-body">
<div class="w11-text">Проверяем валидационную MSE после каждого дерева. Храним лучший минимум и его номер. Счётчик <code>patience</code> ограничивает ожидание улучшения.</div>
<div class="w12-steps"><div><span class="w12-step-no">1</span>Новый минимум: сохраняем стадию, счётчик → 0.</div><div><span class="w12-step-no">2</span>Нет улучшения: счётчик → предыдущее значение + 1.</div><div><span class="w12-step-no">3</span>Счётчик достиг предела: прекращаем обучение.</div></div>
<div class="w11-flow" v-click="1"><div>Стадия 43<br>Новый минимум: 0</div><b aria-hidden="true">→</b><div>Стадии 44–57<br>Счётчик: 1 → 14</div><b aria-hidden="true">→</b><div>Стадия 58<br>Счётчик: 15, остановка</div></div>
<div class="w11-result" v-click="2">В примере предел равен 15, улучшение — строгое уменьшение MSE. В библиотеках может использоваться допуск <code>tol</code>. Стадия остановки и лучшая стадия могут различаться.</div>
</div>


---
title: "Бюджет 500, лучшая стадия 43, остановка 58"
---

<!-- S96 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Бюджет 500, лучшая стадия 43, остановка 58" />
<div class="w11-body w12-body">
<div class="w11-grid w12-plot-focus">
<figure class="w12-figure" style="--fig-h:453px"><img src="/assets/week-12/early-stopping-patience-right.svg" alt="Окрестность ранней остановки: минимум на 43-й стадии и остановка на 58-й" /></figure>
<div class="w11-stack w12-tight">
<table class="w11-table w12-tbl w12-tbl-tight"><thead><tr><th scope="col">Этап</th><th scope="col">Деревьев</th><th scope="col">MSE</th></tr></thead><tbody><tr><th scope="row">Бюджет</th><td>500</td><td>—</td></tr><tr><th scope="row">Минимум</th><td class="w12-mark">43</td><td>0,07305</td></tr><tr><th scope="row">Остановка</th><td class="w12-accent">58</td><td>0,07428</td></tr></tbody></table>
<div class="w11-small">Серый пунктир — отдельное полное обучение. После остановки эти значения были недоступны. Не построили 442 дерева.</div>
<div class="w11-result">Для применения восстанавливаем или заранее сохраняем лучший префикс — 43 дерева.</div>
</div>
</div>
</div>


---
title: "Стохастический бустинг: подвыборка на каждом шаге"
---

<!-- S97 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Стохастический бустинг: подвыборка на каждом шаге" />
<div class="w11-body w12-body">
<div class="w11-grid w12-plot-focus">
<figure class="w12-figure" style="--fig-h:435px"><img src="/assets/week-12/subsample-iteration.svg" alt="На каждой итерации обучаем дерево на подвыборке и обновляем прогнозы для всей обучающей выборки" /></figure>
<div class="w11-stack w12-tight">
<div class="w11-rail"><b>Обучаем на подвыборке</b><div class="w11-small">На каждом шаге заново выбираем объекты без возвращения. В бутстрепе леса объекты выбирают с возвращением.</div></div>
<div class="w11-rail"><b>Обновляем для всей выборки</b><div class="w11-small">Добавляем готовое дерево к прогнозной функции и пересчитываем прогнозы всех обучающих объектов, включая те, что вне подвыборки.</div></div>
<div class="w11-result">Как в mini-batch SGD, часть данных задаёт обновление. Здесь это поправка к функции.</div>
</div>
</div>
</div>


---
title: "Итак: три основных регулятора"
---

<!-- S98 -->
<WeekTwelveHeader section="Выразительность и регуляризация" part="4" title="Итак: три основных регулятора" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl"><thead><tr><th scope="col">Настройка</th><th scope="col">Что меняет</th></tr></thead><tbody><tr><th scope="row"><code>max_depth</code>, <code>min_samples_leaf</code></th><td>Структурную сложность одной поправки.</td></tr><tr><th scope="row"><code>learning_rate</code></th><td>Масштаб каждой готовой поправки.</td></tr><tr><th scope="row"><code>n_estimators</code> и ранняя остановка</th><td>Длину последовательного обучения.</td></tr></tbody></table>
<div class="w11-text">Слишком простое дерево может не описать взаимодействие; слишком гибкое может воспроизвести шум. <code>subsample</code> дополнительно задаёт долю объектов для очередного дерева.</div>
<div class="w11-result">Параметры выбираем совместно по валидации. Сопоставим, чем управление сложностью бустинга отличается от настройки случайного леса.</div>
</div>


---
title: "Случайный лес и бустинг: как собирается ансамбль"
---

<!-- S99 -->
<WeekTwelveHeader section="Сравнение и итоги" part="5" title="Случайный лес и бустинг: как собирается ансамбль" />
<div class="w11-body w12-body">
<table class="w11-table w12-tbl w12-tbl-tight w12-comparison"><thead><tr><th scope="col">Регрессия</th><th scope="col">Случайный лес</th><th scope="col">Градиентный бустинг</th></tr></thead><tbody><tr><th scope="row">Обучение</th><td>Деревья обучаются отдельно.</td><td>Каждое дерево строится с учётом текущего ансамбля.</td></tr><tr><th scope="row">Цель дерева</th><td>Исходный ответ.</td><td>Псевдоостатки для очередной поправки.</td></tr><tr><th scope="row">Агрегация</th><td>Среднее прогнозов.</td><td>Начальная модель и сумма поправок с темпом.</td></tr><tr><th scope="row">Типичная глубина</th><td>Часто деревья глубже.</td><td>Часто деревья неглубокие.</td></tr><tr><th scope="row">Ещё деревья</th><td>Стабилизируют среднее.</td><td>Продолжают обучение; возможна подгонка к шуму.</td></tr><tr><th scope="row">Настройки</th><td>Глубина, размер листа, доля признаков, число деревьев.</td><td>Глубина, размер листа, темп, число итераций, подвыборка.</td></tr></tbody></table>
<div class="w11-result">Глубина — настройка в обоих методах. Качество на новых объектах сравниваем по валидации.</div>
</div>


---
title: "Итак: от функции потерь к ансамблю"
---

<!-- S100 -->
<WeekTwelveHeader section="Сравнение и итоги" part="5" title="Итак: от функции потерь к ансамблю" />
<div class="w11-body w12-body">
<div class="w11-flow"><div>Текущие прогнозы<br><MathBlock formula="F_{m-1}(x_i)" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Производные исходной потери<br><MathBlock formula="g_{im}=-\partial_z L" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>CART на<br><MathBlock formula="(x_i,g_{im})" class="w11-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Уточняем листья по исходной потере</div><b aria-hidden="true">→</b><div>Обновляем<br><MathBlock formula="F_m=F_{m-1}+\eta h_m" class="w11-inline" :display="false" /></div></div>
<div class="w12-loop">↶ Начинаем с лучшей константы. После каждого обновления считаем новые псевдоостатки.</div>
<div class="w11-text">Квадратичная потеря даёт обычные остатки. В классификации сумма поправок даёт score, сигмоида переводит его в вероятность.</div>
<div class="w11-text">Глубина задаёт форму отдельной поправки, темп — её масштаб, число деревьев — длину обучения. Выбираем их по валидации.</div>
<div class="w11-result">На семинаре продолжим эксперимент недели 11: добавим градиентный бустинг и исследуем его качество и регуляризацию.</div>
</div>
