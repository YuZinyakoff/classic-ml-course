---
theme: default
title: "Ансамбли моделей: от случайного леса к градиентному бустингу"
author: НИУ ВШЭ
info: Магистратура · Неделя 6
colorSchema: light
highlighter: shiki
lineNumbers: false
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
  class: week11 masters-week06 relative
duration: 90min
exportFilename: masters-2026-week-06-short-v4
download: false
---
<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Ансамбли моделей" cover />
<div class="w11-body m06-body">
<div class="m06-copy"><strong>От случайного леса к градиентному бустингу</strong></div>
<div class="m06-question">Как получить сильную модель из нескольких деревьев?</div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Почему дерево меняется при повторном обучении?" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:400px"><img src="/assets/week-11/01_repeated_trees-left.png" alt="Чёрная истинная кривая и ступени семи регрессионных деревьев" /></figure><div class="m06-stack"><div class="m06-copy">Фиксируем распределение, размер выборки, алгоритм и глубину дерева (до 7).</div><div class="m06-copy">Семь независимых выборок дают семь деревьев. Чёрная линия — условное среднее, цветные ступени — прогнозы.</div><div class="m06-result">Другие наблюдения меняют оценки порогов и средние в листьях.</div></div></div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Один объект, много возможных прогнозов" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:398px"><span class="m06-focal"><img src="/assets/week-11/01_repeated_trees-left.png" alt="Прогнозы семи деревьев; вертикаль отмечает фиксированную точку" /><span aria-hidden="true" class="m06-mark-line" style="left:84.7%;top:10%;height:74%"></span></span></figure><div class="m06-stack"><div class="m06-copy">Фиксируем <MathBlock formula="x_0=0{,}75" class="m06-inline" :display="false" />; при неизменном алгоритме меняем независимые реализации выборки <MathBlock formula="D" class="m06-inline" :display="false" />.</div><MathBlock formula="\hat f_{D_1}(x_0),\;\hat f_{D_2}(x_0),\;\ldots" /><div class="m06-result">При одном и том же <MathBlock formula="x_0" class="m06-inline" :display="false" /> прогноз <MathBlock formula="\hat f_D(x_0)" class="m06-inline" :display="false" /> случаен из-за случайности обучающей выборки.</div></div></div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Даже идеальный прогноз не угадает каждый ответ" />
<div class="w11-body m06-body">
<div class="m06-copy">Например, дома одинаковой площади с одинаковым числом жильцов могут потреблять разное количество энергии.</div>
<div class="m06-box"><MathBlock formula="m(x)=\mathbb E[Y\mid X=x],\qquad Y=m(x)+\varepsilon,\qquad \mathbb E[\varepsilon\mid X=x]=0." /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Оптимальная точка отсчёта</strong>При квадратичной ошибке лучший прогноз в популяции — условное среднее <MathBlock formula="m(x)" class="m06-inline" :display="false" />.</div><div class="m06-rail"><strong>Неустранимый шум</strong>Остаётся <MathBlock formula="\sigma^2(x)=\operatorname{Var}(Y\mid X=x)" class="m06-inline" :display="false" />. Это свойство данных и доступных признаков; величина может зависеть от <MathBlock formula="x" class="m06-inline" :display="false" />.</div></div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Два разных средних" />
<div class="w11-body m06-body">
<div class="m06-grid"><div class="m06-rail"><strong>Ответы новых объектов</strong><MathBlock formula="m(x_0)=\mathbb E[Y\mid X=x_0]" /><div class="m06-copy">Усредняем возможные ответы при одинаковых признаках.</div></div><div class="m06-rail"><strong>Прогнозы обученных моделей</strong><MathBlock formula="\mu(x_0)=\mathbb E_D[\hat f_D(x_0)]" /><div class="m06-copy">Усредняем прогнозы моделей, обученных на разных выборках.</div></div></div>
<div class="m06-result">Для одних и тех же признаков эти два средних могут не совпасть.</div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Смещение: систематическая ошибка процедуры" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:375px"><img src="/assets/week-11/02_pointwise_bias_variance.png" alt="Распределение 150 прогнозов; оранжевая линия правее чёрной" /></figure><div class="m06-stack"><MathBlock formula="\operatorname{Bias}(x_0)=\mu(x_0)-m(x_0)" /><div class="m06-context">150 обучений на независимых выборках; <MathBlock formula="x_0=0{,}32" class="m06-inline" :display="false" />. Оранжевая линия — среднее 150 прогнозов (оценка <MathBlock formula="\mu(x_0)" class="m06-inline" :display="false" />), чёрная — истинное условное среднее.</div><div class="m06-copy"><MathBlock formula="0{,}564-0{,}534\approx +0{,}030" class="m06-inline" :display="false" />: среднее завышает истину.</div></div></div>
<div class="m06-result">Отрицательный знак означал бы занижение. В квадратичную ошибку входит квадрат смещения.</div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Разброс: чувствительность к данным" />
<div class="w11-body m06-body m06-tight">
<div class="m06-grid m06-wide-left"><figure class="m06-figure" style="--m06-height:350px"><img src="/assets/week-11/02_pointwise_bias_variance.png" alt="Ширина облака прогнозов и полоса вокруг эмпирического среднего" /></figure><div class="m06-stack"><div class="m06-copy">Нас интересует ширина облака по горизонтали. Высота точек лишь разводит совпадения.</div><div class="m06-context">Полоса: среднее 150 прогнозов ± одно стандартное отклонение. Это не доверительный интервал.</div></div></div>
<div class="m06-box"><MathBlock formula="\operatorname{Var}_D(\hat f_D(x_0))=\mathbb E_D[(\hat f_D(x_0)-\mu(x_0))^2]." /></div>
<div class="m06-context">Даже при малом смещении прогноз отдельной обученной модели может сильно отклоняться.</div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Две картины ошибки: смещение и разброс" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:410px"><img src="/assets/week-11/10_target_metaphor.png" alt="Две мишени: тесное облако со смещением и широкое облако вокруг цели" /></figure><div class="m06-stack"><div class="m06-copy">Центр — условное среднее; попадание — прогноз после отдельного обучения в фиксированной точке.</div><div class="m06-rail"><strong>Слева</strong>Малый разброс, большое смещение.</div><div class="m06-rail"><strong>Справа</strong>Большой разброс, малое смещение.</div></div></div>
</div>

---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Разложение ожидаемой квадратичной ошибки" />
<div class="w11-body m06-body">
<div class="m06-context">Фиксируем <MathBlock formula="X=x" class="m06-inline" :display="false" />. Новое наблюдение независимо от обучающей выборки <MathBlock formula="D" class="m06-inline" :display="false" />; вторые моменты конечны.</div>
<div class="m06-box"><MathBlock formula="\begin{aligned}\mathbb E_{D,Y\mid X=x}\!\left[(Y-\hat f_D(x))^2\right]&amp;=\underbrace{\sigma^2(x)}_{\text{шум}}+\underbrace{(\mu(x)-m(x))^2}_{\text{смещение}^{\,2}}+\underbrace{\operatorname{Var}_D(\hat f_D(x))}_{\text{разброс}}.\end{aligned}" /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Шум</strong>Останется даже у оптимального предиктора.</div><div class="m06-rail"><strong>Смещение и разброс</strong>При том же распределении и признаках риск можно снизить, уменьшив квадрат смещения, разброс или оба слагаемых.</div></div>
<div class="m06-context">Для общего риска усредняем по распределению <MathBlock formula="X" class="m06-inline" :display="false" />. Получаем ожидаемую ошибку на новых данных.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Вспомним переобучение" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:385px"><img src="/assets/week-01/complexity-errors.svg" alt="Ошибка на обучении и новых объектах при росте гибкости" /></figure><div class="m06-stack"><div class="m06-copy">По горизонтали — гибкость, например глубина дерева. По вертикали — ошибка.</div><div v-click="1"><div class="m06-copy">Более гибкое дерево обычно снижает ошибку на обучении. На отложенных данных после некоторой точки она может вырасти.</div></div><div class="m06-question">Почему более гибкая модель может хуже предсказывать новые объекты?</div></div></div>
</div>

---
clicks: 3
---

<MasterSixHeader section="I · Смещение, разброс и переобучение" title="Гибкость, смещение и разброс" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:334px"><img src="/assets/week-11/09_tradeoff_schematic.png" alt="Схема компонентов квадратичного риска при росте гибкости" /></figure><div class="m06-stack"><div class="m06-context">По вертикали — компоненты ошибки в фиксированной точке.</div><div v-click="1"><div class="m06-copy">Средний прогноз может стать точнее: квадрат смещения падает.</div></div><div v-click="2"><div class="m06-copy">Чувствительность к выборке может расти вместе с разбросом.</div></div><div v-click="3"><div class="m06-context">Шум неизменен; у суммы на схеме есть минимум.</div></div></div></div>
<div class="m06-result">Train- и validation-кривые не дают отдельных оценок смещения и разброса. Показан типичный сценарий, а не универсальная форма.</div>
</div>

---

<MasterSixHeader section="II · Усреднение моделей" title="Можно ли сохранить гибкость и уменьшить разброс?" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:384px"><img src="/assets/week-11/01_repeated_trees-right.png" alt="48 прогнозов деревьев и их среднее" /></figure><div class="m06-stack"><div class="m06-copy">В начале было семь деревьев. Здесь — 48 независимых обучений.</div><div class="m06-context">Оси — признак и прогноз. Голубые линии — деревья, чёрная — истина, оранжевая — среднее.</div><div class="m06-rail"><strong>Ансамбль — композиция нескольких моделей</strong><MathBlock formula="\bar T_B(x)=\frac1B\sum_{b=1}^{B}T_b(x)" /></div><div class="m06-result">Здесь среднее ближе к истине. Почему?</div></div></div>
</div>

---
clicks: 1
---

<MasterSixHeader section="II · Усреднение моделей" title="Некоррелированные прогнозы: выигрыш в B раз" />
<div class="w11-body m06-body">
<div class="m06-copy">Фиксируем <MathBlock formula="x" class="m06-inline" :display="false" />. Повторное обучение делает прогноз случайным. Предположим, что у каждого базового прогноза <MathBlock formula="T_b" class="m06-inline" :display="false" /> одна дисперсия <MathBlock formula="\tau^2" class="m06-inline" :display="false" />. Попарные ковариации равны нулю.</div>
<div class="m06-box"><MathBlock formula="\operatorname{Var}(\bar T_B)=\frac1{B^2}\operatorname{Var}\!\left(\sum_{b=1}^{B}T_b\right)=\frac1{B^2}\sum_{b=1}^{B}\operatorname{Var}(T_b)=\frac{\tau^2}{B}." /></div>
<div v-click="1"><div class="m06-result">При <MathBlock formula="\tau^2=4" class="m06-inline" :display="false" />: четыре прогноза дают дисперсию среднего 1, шестнадцать — 0,25. Глубину самих деревьев мы не меняли.</div></div>
<div class="m06-question">Что меняется, если модели склонны отклоняться в одну сторону?</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="II · Усреднение моделей" title="Когда колебания компенсируются?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-question">Каким будет средний прогноз двух моделей в каждом повторе?</div>
<div class="m06-states"><div v-show="$clicks === 0" class="m06-stage"><div class="m06-grid"><figure class="m06-figure " style="--m06-height:298px"><img src="/assets/masters-week06/m06-opposed-question.svg" alt="Две модели отклоняются в разные стороны" /></figure><figure class="m06-figure " style="--m06-height:298px"><img src="/assets/masters-week06/m06-aligned-question.svg" alt="Две модели движутся синхронно" /></figure></div></div><div v-show="$clicks > 0" class="m06-stage"><div class="m06-grid"><figure class="m06-figure " style="--m06-height:298px"><img src="/assets/week-11/15_predictions_opposed.svg" alt="Среднее постоянно и равно 10" /></figure><figure class="m06-figure " style="--m06-height:298px"><img src="/assets/week-11/15_predictions_aligned.svg" alt="Среднее повторяет колебания моделей" /></figure></div></div></div>
<div class="m06-context">Оси — повтор обучения и прогноз в одной точке. Синяя и пунктирная линии — две модели.</div>
<div v-click="1"><div class="m06-result">Среднее (зелёная линия): слева постоянно и равно 10 за счёт отрицательной корреляции, справа колеблется.</div></div>
</div>

---

<MasterSixHeader section="II · Усреднение моделей" title="Как корреляция влияет на дисперсию?" />
<div class="w11-body m06-body">
<div class="m06-copy">У прогнозов одинаковая дисперсия <MathBlock formula="\tau^2" class="m06-inline" :display="false" /> и общая попарная корреляция <MathBlock formula="0\le\rho\le1" class="m06-inline" :display="false" />.</div>
<div class="m06-box"><MathBlock formula="\operatorname{Var}(\bar T_B)=\tau^2\left(\rho+\frac{1-\rho}{B}\right)." /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Нулевая корреляция</strong><MathBlock formula="\rho=0:\quad\operatorname{Var}(\bar T_B)=\tau^2/B." /></div><div class="m06-rail"><strong>Совершенная положительная корреляция</strong><MathBlock formula="\rho=1:\quad\operatorname{Var}(\bar T_B)=\tau^2." /></div></div>
<div class="m06-result">При общей реакции моделей на выборку усреднение компенсирует только часть колебаний.</div>
</div>

---

<MasterSixHeader section="II · Усреднение моделей" title="Почему число моделей не решает всё" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:388px"><img src="/assets/week-11/06_corr_variance.png" alt="Доля исходной дисперсии при росте числа прогнозов" /></figure><div class="m06-stack"><div class="m06-context">По горизонтали — число моделей <MathBlock formula="B" class="m06-inline" :display="false" />, по вертикали — доля дисперсии одного прогноза.</div><div class="m06-copy">При <MathBlock formula="\rho=0{,}2" class="m06-inline" :display="false" />: 10 моделей оставляют 28%, 100 — 20,8%.</div><MathBlock formula="\lim_{B\to\infty}\operatorname{Var}(\bar T_B)=\rho\tau^2" /><div class="m06-context"><MathBlock formula="\rho" class="m06-inline" :display="false" /> и <MathBlock formula="\tau^2" class="m06-inline" :display="false" /> фиксированы. Дополнительный выигрыш уменьшается.</div></div></div>
</div>

---

<MasterSixHeader section="II · Усреднение моделей" title="А что со смещением?" />
<div class="w11-body m06-body">
<div class="m06-copy">Предположим, что при повторном обучении все базовые прогнозы имеют одно и то же ожидание.</div>
<div class="m06-box"><MathBlock formula="\mathbb E[\bar T_B(x)]=\frac1B\sum_{b=1}^{B}\mathbb E[T_b(x)]=\mathbb E[T_1(x)]." /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Условное среднее</strong><MathBlock formula="m(x)=10" /></div><div class="m06-rail"><strong>Каждая модель в среднем прогнозирует 20</strong><MathBlock formula="\mathbb E[\bar T_B(x)]=20,\quad \operatorname{Bias}(x)=+10." /></div></div>
<div class="m06-result">Уменьшение разброса среднего не исправит общий систематический сдвиг.</div>
</div>

---

<MasterSixHeader section="II · Усреднение моделей" title="Итак: зачем ансамбль?" />
<div class="w11-body m06-body">
<div class="m06-box"><MathBlock formula="\operatorname{Risk}(x)=\operatorname{Bias}^2(x)+\operatorname{Var}_D(\hat f_D(x))+\sigma^2(x)." /></div>
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:359px"><img src="/assets/week-11/13_forest_target.png" alt="Мишень: прогнозы ансамбля собраны плотнее" /></figure><div class="m06-stack"><div class="m06-copy">Для квадратичного риска нам нужны достаточно точные в среднем базовые модели и разнообразие, чтобы их колебания компенсировались.</div><div class="m06-context">Пока мы получали разнообразие из независимых обучающих выборок.</div><div class="m06-question">Как получить разные модели из одной таблицы?</div></div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="В нашем распоряжении одна обучающая выборка" />
<div class="w11-body m06-body">
<div class="m06-copy">В опыте выше мы сами генерировали независимые выборки. В обычной задаче данные собраны один раз.</div>
<MasterSixDiagram kind="same" />
<div class="m06-result">Если алгоритм CART детерминирован и использует одну таблицу с теми же настройками, прогнозы совпадут. Усреднять их бесполезно.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Как получить разные обучающие наборы?" />
<div class="w11-body m06-body">
<div class="m06-copy">Вместо неизвестного распределения используем исходную таблицу как эмпирическое распределение: каждая из пяти строк равновероятна.</div>
<figure class="m06-figure m06-wide-fig" style="--m06-height:211px"><img src="/assets/week-11/04_bootstrap_rows-indices.png" alt="Пять строк и три повторные выборки индексов" /></figure>
<div class="m06-grid"><div class="m06-rail"><strong>Все строки без возвращения</strong>Меняется только порядок.</div><div class="m06-rail"><strong>Строки с возвращением</strong>Разные строки могут появиться разное число раз.</div></div>
<div class="m06-context">Так имитируем повторный сбор данных, используя одну и ту же таблицу.</div>
</div>

---
clicks: 5
---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Бутстреп: повторная выборка с возвращением" />
<div class="w11-body m06-body">
<div class="m06-copy">Из исходной таблицы с <MathBlock formula="n" class="m06-inline" :display="false" /> строками извлекаем <MathBlock formula="n" class="m06-inline" :display="false" /> индексов. Каждый раз равновероятно выбираем один из исходных индексов. После извлечения он снова доступен.</div>
<div class="m06-context">Исходные строки: №1 → 2; №2 → 4; №3 → 7; №4 → 9; №5 → 13.</div>
<div class="w11-chips m06-bootstrap"><span v-click="1">№2 · 4</span><span v-click="2">№5 · 13</span><span v-click="3">№2 · 4</span><span v-click="4">№1 · 2</span><span v-click="5">№5 · 13</span></div>
<div v-click="5"><div class="m06-result">Строки 2 и 5 повторились, строки 3 и 4 не попали. При нескольких признаках переносим всю пару <MathBlock formula="(x_i,y_i)" class="m06-inline" :display="false" />.</div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Одна таблица, три бутстрепа" />
<div class="w11-body m06-body">
<figure class="m06-figure m06-wide-fig" style="--m06-height:285px"><img src="/assets/week-11/04_bootstrap_rows-indices.png" alt="Три повторные выборки из пяти исходных строк" /></figure>
<div class="m06-grid"><div class="m06-rail"><strong>Разные частоты</strong>Если строка повторилась, её ошибка несколько раз участвует в критерии обучения.</div><div class="m06-rail"><strong>Разные деревья</strong>Из-за новых частот могут измениться пороги и средние в листьях.</div></div>
<div class="m06-context">Повтор похож на увеличение веса наблюдения в критерии, но ограничения реализации могут считать строки и веса по-разному.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Бэггинг: как обучаем ансамбль" />
<div class="w11-body m06-body">
<div class="m06-copy">Бэггинг (bagging, bootstrap aggregating) объединяет бутстреп и усреднение моделей.</div>
<MasterSixDiagram kind="bagFit" />
<div class="m06-result">Каждое дерево учится предсказывать исходный ответ по своей таблице. Деревья можно обучать параллельно.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Бэггинг: как предсказываем" />
<div class="w11-body m06-body">
<MasterSixDiagram kind="bagPredict" />
<div class="m06-box"><MathBlock formula="\hat f_B(x)=\frac1B\sum_{b=1}^{B}T_b(x)." /></div>
<div class="m06-context">Все деревья оценивают новый объект. В регрессии усредняем числовые прогнозы.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Что усреднение даёт решающим пням?" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:406px"><img src="/assets/week-11/05_bagging_shallow_deep-left.png" alt="Решающий пень, среднее 150 пней и истинная функция" /></figure><div class="m06-stack"><div class="m06-context">Оси — признак и ответ / прогноз. Чёрная линия — истина; голубая — один пень на всей выборке; оранжевая — среднее 150 бутстреп-пней.</div><div class="m06-result">Среднее сглаживает ступень, но в этом опыте не восстанавливает изгибы зависимости.</div></div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Бэггинг глубоких деревьев" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:406px"><img src="/assets/week-11/05_bagging_shallow_deep-right.png" alt="Глубокое дерево и средний прогноз 150 бутстреп-деревьев" /></figure><div class="m06-stack"><div class="m06-context">Та же таблица и те же шкалы, что для пней. Чёрная — истина, голубая — глубокое дерево, оранжевая — среднее 150 бутстреп-деревьев.</div><div class="m06-copy">Гибкие деревья описывают изгибы, но чувствительны к обучающим строкам.</div><div class="m06-result">Усреднение сглаживает часть скачков; выразительность самих деревьев по-прежнему важна.</div></div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Итак: каким моделям помогает бэггинг?" />
<div class="w11-body m06-body">
<div class="m06-grid"><div class="m06-rail"><strong>Решающие пни</strong><div class="m06-copy">Усреднение сглаживает ступень, но не восстанавливает сложные изгибы в нашем опыте.</div></div><div class="m06-rail"><strong>Глубокие деревья</strong><div class="m06-copy">Деревья передают изгибы зависимости. Усреднение сглаживает часть нестабильных скачков.</div></div></div>
<div class="m06-result">Бэггинг особенно полезен для гибких моделей, чьи прогнозы чувствительны к выборке.</div>
<div class="m06-question">Что, если даже на разных бутстрепах деревья всё равно похожи?</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Почему бутстрепа может оказаться мало?" />
<div class="w11-body m06-body">
<div class="m06-copy">Если площадь особенно информативна, два дерева на разных бутстрепах могут начать с похожих порогов по площади.</div>
<MasterSixDiagram kind="similar" />
<div class="m06-question">Как дать шанс другим признакам?</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Случайный лес: два источника случайности" />
<div class="w11-body m06-body">
<MasterSixDiagram kind="forest" />
<div class="m06-grid"><div class="m06-rail"><strong>На уровне ансамбля</strong>У каждого дерева свой бутстреп строк.</div><div class="m06-rail"><strong>Внутри каждого дерева</strong>В каждом узле заново выбираем признаки-кандидаты.</div></div>
</div>

---
clicks: 2
---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Новый набор кандидатов в каждом узле" />
<div class="w11-body m06-body">
<div class="m06-copy">Для дерева уже выбран набор строк. В каждом узле случайно выбираем 3 из 6 признаков.</div>
<div class="w11-node-stage"><div class="w11-node"><div class="w11-small">Корень</div><div>Площадь · этаж · лифт</div><strong>Лучшее разбиение: площадь</strong></div><div class="w11-branches"><div v-click="1" class="w11-reveal"><div class="w11-node"><div class="w11-small">Левый потомок</div><div>Район · возраст · комнаты</div><strong>Лучшее разбиение: район</strong></div></div><div v-click="2" class="w11-reveal"><div class="w11-node"><div class="w11-small">Правый потомок</div><div>Площадь · возраст · лифт</div><strong>Лучшее разбиение: возраст</strong></div></div></div></div>
<div class="m06-result">Случайность задаёт кандидатов. Среди них CART выбирает признак и порог по критерию разбиения.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="От дерева к случайному лесу" />
<div class="w11-body m06-body">
<table class="m06-table m06-compare"><thead><tr><th scope="col"></th><th scope="col">Обычное дерево</th><th scope="col">Бэггинг деревьев</th><th scope="col">Случайный лес</th></tr></thead><tbody><tr><th scope="row">Строки</th><td>Исходные</td><td>Бутстреп</td><td>Бутстреп</td></tr><tr><th scope="row">Признаки в узле</th><td>Все</td><td>Все</td><td>Случайные кандидаты</td></tr><tr><th scope="row">Прогноз регрессии</th><td>Лист</td><td>Среднее деревьев</td><td>Среднее деревьев</td></tr></tbody></table>
<div class="m06-result">При всех признаках в каждом узле и бутстрепе лес сводится к идее бэггинга деревьев; реализации могут отличаться.</div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Сколько признаков рассматривать в узле?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-context">Синтетика: 2 информативных и 8 шумовых признаков, 150 деревьев, одно разбиение train/validation.</div>
<div class="m06-panels"><figure class="m06-figure " style="--m06-height:250px"><img src="/assets/masters-week06/m06-rf-quality.png" alt="Validation ROC-AUC леса по числу кандидатов" /></figure><figure class="m06-figure " style="--m06-height:250px"><img src="/assets/masters-week06/m06-rf-correlation.png" alt="Средняя попарная корреляция прогнозов деревьев по числу кандидатов" /></figure></div>
<div class="m06-grid m06-top"><div class="m06-rail"><strong>Качество леса</strong>Мало кандидатов — проще пропустить сильный признак. В этом опыте лучшая ROC-AUC при 4.</div><div class="m06-rail"><strong>Сходство деревьев</strong>Больше кандидатов — чаще доступны сильные признаки, но деревья могут стать похожими.</div></div>
<div class="m06-context">Справа — корреляция прогнозов вероятностей на валидации для одного леса. <MathBlock formula="\rho" class="m06-inline" :display="false" /> в формуле усреднения относится к повторам обучения в одной точке.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Как лес предсказывает класс?" />
<div class="w11-body m06-body">
<div class="m06-copy">В sklearn лес усредняет оценки вероятности класса от деревьев. Затем выбирает класс с максимальной средней оценкой.</div>
<table class="m06-table "><thead><tr><th scope="col">Дерево</th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th></tr></thead><tbody><tr><th scope="row">Вероятность класса 1</th><td>0,90</td><td>0,49</td><td>0,49</td></tr><tr><th scope="row">Предсказанный класс дерева</th><td>1</td><td>0</td><td>0</td></tr></tbody></table>
<div class="m06-question">Какой класс получим после усреднения?</div>
<div v-click="1"><div class="m06-result">Средняя вероятность 0,627 → класс 1. Жёсткое голосование отдельных меток дало бы класс 0.</div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Сколько деревьев и какой сложности?" />
<div class="w11-body m06-body">
<div class="m06-grid"><div class="m06-rail"><strong>Число деревьев</strong><code>n_estimators</code>: усредняем больше прогнозов. Обычно среднее стабилизируется, дополнительный выигрыш убывает, а расходы растут.</div><div class="m06-rail"><strong>Кандидаты в узле</strong><code>max_features</code>: влияет на силу разбиений и сходство деревьев.</div></div>
<div class="m06-rail"><strong>Размер базового дерева</strong><code>max_depth</code> и <code>min_samples_leaf</code> ограничивают сложность. Подбираем их по оценке на проверочных данных.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Out-of-bag: кто может оценить объект №1?" />
<div class="w11-body m06-body">
<div class="m06-copy">Строки — деревья. Столбцы — объекты. OOB означает, что строка не попала в бутстреп данного дерева.</div>
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:338px"><span class="m06-focal"><img src="/assets/week-11/08_oob_matrix.png" alt="Матрица попаданий объектов в бутстрепы деревьев" /><span v-click="1" aria-hidden="true" class="m06-mark" style="left:17%;top:4%;width:9%;height:83%"></span><span v-click="1" aria-hidden="true" class="m06-mark" style="left:2.5%;top:25%;width:23.4%;height:12%"></span><span v-click="1" aria-hidden="true" class="m06-mark" style="left:2.5%;top:52.5%;width:23.4%;height:12%"></span></span></figure><div class="m06-stack"><div class="m06-question">Какие деревья не видели объект №1?</div><div v-click="1"><div class="m06-stack"><div class="m06-copy">Деревья 2 и 4: прогнозы 8 и 12.</div><MathBlock formula="\hat f_{\mathrm{OOB}}(x_1)=\frac{8+12}{2}=10." /><div class="m06-context">При <MathBlock formula="y_1=11" class="m06-inline" :display="false" /> квадрат ошибки равен 1.</div></div></div></div></div>
<div v-click="1"><div class="m06-result">Собираем такие прогнозы для объектов, у которых есть OOB-деревья. Это внутренняя оценка для подходящей структуры данных; финальный тест остаётся независимым.</div></div>
</div>

---

<MasterSixHeader section="III · Бутстреп, бэггинг и случайный лес" title="Итак: случайный лес" />
<div class="w11-body m06-body m06-tight m06-rf-recap">
<MasterSixDiagram kind="forest" />
<div class="m06-grid"><div class="m06-rail"><strong>Разнообразие при обучении</strong>Свой бутстреп для каждого дерева; новые кандидаты в каждом узле.</div><div class="m06-rail"><strong>Агрегация при прогнозе</strong><MathBlock formula="\hat f_B(x)=\frac1B\sum\nolimits_b T_b(x)." /><div class="m06-context">Для классификации в sklearn усредняем оценки вероятностей.</div></div></div>
<div class="m06-context">Усреднение снижает разброс. Настройки: число деревьев, глубина, размер листа и кандидаты.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Другой способ построить ансамбль" />
<div class="w11-body m06-body">
<div class="m06-copy">В случайном лесе усредняли прогнозы моделей исходной задачи. Теперь начнём с модели <MathBlock formula="F_0(x)" class="m06-inline" :display="false" /> и будем добавлять функции-поправки.</div>
<div class="m06-box"><MathBlock formula="F_M(x)=F_0(x)+\sum_{m=1}^{M}h_m(x)." /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Аддитивная модель</strong><div class="m06-copy">Сумма базовых функций.</div></div><div class="m06-rail"><strong>Поправка зависит от объекта</strong><div class="m06-copy">Может повысить прогноз для одних объектов и понизить для других.</div></div></div>
<div class="m06-context">Пока добавляем каждую поправку целиком.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Как обучить аддитивную модель?" />
<div class="w11-body m06-body">
<div class="m06-copy">Дана выборка <MathBlock formula="D=\{(x_i,y_i)\}_{i=1}^{n}" class="m06-inline" :display="false" />. Хотим предсказывать числовой ответ. Выбираем потерю <MathBlock formula="L" class="m06-inline" :display="false" /> и минимизируем эмпирический риск.</div>
<div class="m06-box"><MathBlock formula="R_n(F)=\frac1n\sum_{i=1}^{n}L(y_i,F(x_i))." /></div>
<div class="m06-result">При совместном поиске разбиений и значений листьев изменение любого дерева влияет на прогноз всей суммы. Будем строить её поэтапно.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Строим композицию поэтапно" />
<div class="w11-body m06-body">
<div class="m06-grid"><MasterSixDiagram kind="sequential" /><div class="m06-stack"><MathBlock formula="F_m(x)=F_{m-1}(x)+h_m(x)." /><div class="m06-copy">Фиксируем уже построенную композицию. Подбираем одну новую функцию, чтобы улучшить текущий прогноз.</div><div class="m06-result">Это жадное обучение: на каждом шаге решаем одну локальную задачу, без совместного поиска всех деревьев.</div></div></div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Четыре решения при обучении" />
<div class="w11-body m06-body">
<div class="m06-grid"><div class="m06-rail"><strong>1. Старт</strong><div class="m06-copy">Какой прогноз сделать, пока нет деревьев?</div></div><div class="m06-rail"><strong>2. Очередное дерево</strong><div class="m06-copy">Чему его обучать?</div></div></div>
<div class="m06-grid"><div class="m06-rail"><strong>3. Обновление</strong><div class="m06-copy">Какую долю поправки добавить?</div></div><div class="m06-rail"><strong>4. Остановка</strong><div class="m06-copy">Когда перестать добавлять деревья?</div></div></div>
<div class="m06-result">Сначала ответим на первые три вопроса для квадратичной потери. К выбору числа деревьев вернёмся в регуляризации.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Начнём с квадратичной потери" />
<div class="w11-body m06-body">
<div class="m06-box"><MathBlock formula="L(y,z)=\tfrac12(y-z)^2,\qquad R_n(F)=\frac1{2n}\sum_i \bigl(y_i-F(x_i)\bigr)^2." /></div>
<div class="m06-copy"><MathBlock formula="z" class="m06-inline" :display="false" /> — числовой прогноз для объекта. Множитель <MathBlock formula="1/2" class="m06-inline" :display="false" /> не меняет минимум. Для отчётной оценки качества используем обычную MSE: <MathBlock formula="\frac1n\sum_i(y_i-F(x_i))^2" class="m06-inline" :display="false" />.</div>
<div class="m06-result">Для этой потери получится простой алгоритм: очередное дерево учится на остатках.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Начальная модель — константа" />
<div class="w11-body m06-body m06-tight">
<div class="m06-box"><MathBlock formula="c_0=\arg\min_c\frac1{2n}\sum_i(y_i-c)^2=\bar y,\qquad F_0(x)=c_0." /></div>
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:320px"><img src="/assets/masters-week06/stump-initial.svg" alt="Шесть ответов и начальная горизонтальная линия на уровне 5" /></figure><div class="m06-stack"><div class="m06-copy">Пока прогнозируем всем объектам одно число. Из МНК знаем: квадратичную ошибку минимизирует среднее.</div><div class="m06-result">На шести объектах среднее равно 5. Синяя линия завышает первые ответы и занижает последние.</div></div></div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Остаток подсказывает поправку" />
<div class="w11-body m06-body">
<div class="m06-context">На шаге m остаток считаем до добавления m-го дерева.</div>
<MathBlock formula="r_{im}=y_i-F_{m-1}(x_i)." class="m06-large" />
<div class="m06-grid"><div class="m06-rail"><strong>Ответ выше прогноза</strong><MathBlock formula="y=12,\quad F=5\ \Rightarrow\ r=+7" /><div class="m06-copy">Надо повысить прогноз.</div></div><div class="m06-rail"><strong>Ответ ниже прогноза</strong><MathBlock formula="y=2,\quad F=5\ \Rightarrow\ r=-3" /><div class="m06-copy">Надо понизить прогноз.</div></div></div>
<div class="m06-result">У нового объекта ответ неизвестен. Обучим <MathBlock formula="h_m(x)" class="m06-inline" :display="false" /> предсказывать поправку по признакам.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Что изменится после добавления поправки?" />
<div class="w11-body m06-body">
<div class="m06-copy">Фиксируем <MathBlock formula="F_{m-1}" class="m06-inline" :display="false" />. Пока добавляем функцию <MathBlock formula="h" class="m06-inline" :display="false" /> целиком. Что получится, если вычесть обновлённый прогноз из ответа?</div>
<div class="m06-box"><MathBlock formula="y_i-\bigl[F_{m-1}(x_i)+h(x_i)\bigr]=r_{im}-h(x_i)." /></div>
<div v-click="1"><div class="m06-stack"><div class="m06-flow"><div>Прогноз 5, ответ 12</div><b aria-hidden="true">→</b><div>Поправка +4 → прогноз 9</div><b aria-hidden="true">→</b><div>Новый остаток 12 − 9 = 3</div></div><div class="m06-context">Тот же остаток получим, если из прежнего остатка 7 вычтем поправку 4.</div></div></div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Почему дерево учится на остатках?" />
<div class="w11-body m06-body">
<div class="m06-box"><MathBlock formula="\underbrace{\sum_i\bigl(y_i-F_{m-1}(x_i)-h(x_i)\bigr)^2}_{\text{RSS нового ансамбля}}=\underbrace{\sum_i\bigl(r_{im}-h(x_i)\bigr)^2}_{\text{RSS дерева на остатках}}." /></div>
<div class="m06-flow"><div>Таблица <MathBlock formula="(X,y)" class="m06-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Те же строки, ответы <MathBlock formula="r_{im}" class="m06-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Регрессионное дерево CART</div></div>
<div class="m06-copy">Обучаем регрессионное дерево с квадратичным критерием. Его цель — остатки текущего ансамбля, поэтому лист прогнозирует средний остаток попавших в него обучающих объектов.</div>
<div class="m06-context">CART ищет разбиения жадно. Если дерево приблизило остатки лучше нулевой поправки, при полном добавлении обучающая ошибка уменьшится.</div>
</div>

---

<MasterSixHeader section="IV · Аддитивная модель и остатки" title="Темп обучения: сколько поправки добавить?" />
<div class="w11-body m06-body">
<div class="m06-copy">Следующее дерево может подхватить шум, оставшийся в остатках. Будем менять ансамбль постепенно: добавим только долю найденной поправки.</div>
<MathBlock formula="F_m(x)=F_{m-1}(x)+\eta h_m(x),\qquad 0&lt;\eta\le1." class="m06-large" />
<table class="m06-table "><thead><tr><th scope="col">Текущий прогноз</th><th scope="col">Поправка дерева</th><th scope="col">Темп обучения</th><th scope="col">Новый прогноз</th></tr></thead><tbody><tr><th scope="row">5</th><td>4</td><td>1</td><td>9</td></tr><tr><th scope="row">5</th><td>4</td><td>0,1</td><td>5,4</td></tr></tbody></table>
<div class="m06-result">После каждого обновления пересчитываем остатки. Темп влияет на то, чему будет учиться следующее дерево.</div>
<div class="m06-context">В следующем примере берём <MathBlock formula="\eta=1" class="m06-inline" :display="false" />, чтобы проследить арифметику.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Две итерации: исходная таблица" />
<div class="w11-body m06-body">
<div class="m06-copy">Шесть наблюдений. Начальный прогноз равен 5 на каждой строке. Обучаем пни — деревья глубины 1; <MathBlock formula="\eta=1" class="m06-inline" :display="false" />.</div>
<table class="m06-table "><thead><tr><th scope="col">Признак <MathBlock formula="x_i" class="m06-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ <MathBlock formula="y_i" class="m06-inline" :display="false" /></th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row">Прогноз <MathBlock formula="F_0" class="m06-inline" :display="false" /></th><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td></tr><tr><th scope="row">Остаток <MathBlock formula="r_{i1}" class="m06-inline" :display="false" /></th><td class="m06-key">−4</td><td class="m06-key">−3</td><td class="m06-key">−2</td><td class="m06-key">0</td><td class="m06-key">2</td><td class="m06-key">7</td></tr></tbody></table>
<MathBlock formula="\mathrm{MSE}_0=\frac{16+9+4+0+4+49}{6}=\frac{82}{6}\approx13{,}667." />
<div class="m06-question">Дерево обучаем на всех шести объектах; его целевая переменная — последняя строка.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="V · Две итерации бустинга" title="Первое дерево: как выбираем порог?" />
<div class="w11-body m06-body">
<div class="m06-context">Проверяем середины между соседними значениями x. Для каждого порога измеряем RSS — сумму квадратов отклонений от среднего в своём листе.</div>
<div class="m06-grid"><div class="m06-rail"><strong>Слева от 4,5</strong>Остатки <MathBlock formula="(−4,−3,−2,0)" class="m06-inline" :display="false" /> → среднее −2,25.</div><div class="m06-rail"><strong>Справа от 4,5</strong>Остатки <MathBlock formula="(2,7)" class="m06-inline" :display="false" /> → среднее 4,5.</div></div>
<MathBlock formula="\mathrm{RSS}(4{,}5)=(3{,}0625+0{,}5625+0{,}0625+5{,}0625)+(6{,}25+6{,}25)=21{,}25." />
<div v-click="1"><table class="m06-table "><thead><tr><th scope="col">Порог</th><th scope="col">1,5</th><th scope="col">2,5</th><th scope="col">3,5</th><th scope="col" class="m06-key">4,5</th><th scope="col">5,5</th></tr></thead><tbody><tr><th scope="row">RSS</th><td>62,80</td><td>45,25</td><td>28,00</td><td class="m06-key">21,25</td><td>23,20</td></tr></tbody></table></div>
<div class="m06-context">Выбираем порог с минимальной RSS.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Первое дерево: функция-поправка" />
<div class="w11-body m06-body">
<div class="m06-grid m06-formula-side"><figure class="m06-figure" style="--m06-height:405px"><img src="/assets/masters-week06/stump-tree-1.svg" alt="Остатки первой итерации и ступень первого дерева" /></figure><div class="m06-stack"><MathBlock formula="h_1(x)=\begin{cases}-2{,}25,&amp;x\le4{,}5,\\4{,}5,&amp;x&gt;4{,}5.\end{cases}" /><div class="m06-copy">По вертикали теперь остаток или поправка. Оранжевые точки — остатки, зелёная ступень — их среднее в каждом листе.</div><div class="m06-result">Дерево прогнозирует изменение текущего ансамбля.</div></div></div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Добавляем первую поправку" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:405px"><img src="/assets/masters-week06/stump-update-1.svg" alt="Ответы неизменны, новый прогноз 2,75 слева и 9,50 справа" /></figure><div class="m06-stack"><MathBlock formula="F_1(x)=5+h_1(x)" /><div class="m06-copy">После обновления: слева 2,75, справа 9,50.</div><div class="m06-context">Вернулись к оси ответа. Серая линия — старый прогноз, синяя — новый.</div><div class="m06-result">Train MSE: <MathBlock formula="21{,}25/6\approx3{,}542" class="m06-inline" :display="false" /> вместо 13,667.</div></div></div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Второе дерево видит новые остатки" />
<div class="w11-body m06-body">
<table class="m06-table "><thead><tr><th scope="col">Признак <MathBlock formula="x_i" class="m06-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ <MathBlock formula="y_i" class="m06-inline" :display="false" /></th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row">Прогноз <MathBlock formula="F_1" class="m06-inline" :display="false" /></th><td>2,75</td><td>2,75</td><td>2,75</td><td>2,75</td><td>9,50</td><td>9,50</td></tr><tr><th scope="row">Остаток <MathBlock formula="r_{i2}" class="m06-inline" :display="false" /></th><td class="m06-key">−1,75</td><td class="m06-key">−0,75</td><td class="m06-key">0,25</td><td class="m06-key">2,25</td><td class="m06-key">−2,50</td><td class="m06-key">2,50</td></tr></tbody></table>
<div class="m06-context">При прежнем пороге 4,5 средние новых остатков в обоих листьях равны нулю.</div>
<div class="m06-question">Можно ли улучшить ансамбль порогом в другом месте?</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Второе дерево выбирает новый порог" />
<div class="w11-body m06-body">
<div class="m06-copy">Сравним те же кандидаты, но посчитаем RSS на новых остатках <MathBlock formula="r_{i2}" class="m06-inline" :display="false" />.</div>
<table class="m06-table "><thead><tr><th scope="col">Порог</th><th scope="col">1,5</th><th scope="col">2,5</th><th scope="col">3,5</th><th scope="col">4,5</th><th scope="col" class="m06-key">5,5</th></tr></thead><tbody><tr><th scope="row">RSS</th><td>17,575</td><td>16,5625</td><td>17,875</td><td>21,25</td><td class="m06-key">13,75</td></tr></tbody></table>
<div class="m06-result">Теперь минимум при 5,5. Среднее первых пяти остатков — −0,5; последний остаток — 2,5.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Второе дерево: другая функция-поправка" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:405px"><img src="/assets/masters-week06/stump-tree-2.svg" alt="Остатки второй итерации и ступень второго дерева с порогом 5,5" /></figure><div class="m06-stack"><MathBlock formula="h_2(x)=\begin{cases}-0{,}5,&amp;x\le5{,}5,\\2{,}5,&amp;x&gt;5{,}5.\end{cases}" /><div class="m06-copy">По вертикали снова остаток / поправка. Второе дерево приближает остатки текущего ансамбля.</div></div></div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Сумма двух пней сложнее каждого из них" />
<div class="w11-body m06-body">
<div class="m06-grid m06-formula-side"><figure class="m06-figure" style="--m06-height:398px"><img src="/assets/masters-week06/stump-update-2.svg" alt="Второй ансамбль образует три области с постоянным прогнозом" /></figure><div class="m06-stack"><MathBlock formula="F_2(x)=5+h_1(x)+h_2(x)" /><MathBlock formula="F_2(x)=\begin{cases}2{,}25,&amp;x\le4{,}5,\\9,&amp;4{,}5&lt;x\le5{,}5,\\12,&amp;x&gt;5{,}5.\end{cases}" /><div class="m06-result">Две границы → три области. Train MSE: <MathBlock formula="13{,}75/6\approx2{,}292" class="m06-inline" :display="false" />.</div></div></div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Что изменилось у отдельных объектов после второй итерации?" />
<div class="w11-body m06-body">
<div class="m06-copy">Объекты одного листа получают общую поправку. Это улучшает суммарный критерий, но не обязано улучшить каждый прогноз.</div>
<table class="m06-table "><thead><tr><th scope="col">Объект <MathBlock formula="x" class="m06-inline" :display="false" /></th><th scope="col">Остаток до F₂</th><th scope="col">Поправка</th><th scope="col">Остаток после F₂</th></tr></thead><tbody><tr><th scope="row">4</th><td>2,25</td><td>−0,5</td><td>2,75</td></tr><tr><th scope="row">6</th><td>2,50</td><td>+2,5</td><td>0</td></tr></tbody></table>
<div class="m06-result">У четвёртого объекта ошибка выросла, у последнего исчезла.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Предсказываем новый объект" />
<div class="w11-body m06-body m06-tight">
<figure class="m06-figure m06-full" style="--m06-height:400px"><img src="/assets/masters-week06/stump-predict.svg" alt="Вычисление двух листовых поправок для x=5,2 даёт прогноз 9" /></figure>
<div class="m06-result">Для нового объекта нужны только его признаки, стартовая константа и обученные деревья.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Бустинг для квадратичной потери: обучение" />
<div class="w11-body m06-body">
<div class="m06-copy">Стартуем с <MathBlock formula="F_0=\bar y" class="m06-inline" :display="false" />. На шагах <MathBlock formula="m=1,\ldots,M" class="m06-inline" :display="false" /> повторяем один цикл:</div>
<MasterSixDiagram kind="quadratic" />
<div class="m06-result">Ранее обученные деревья остаются неизменными; остатки всякий раз считаем по обновлённой композиции. Пока число итераций задано заранее.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Бустинг для квадратичной потери: предсказание" />
<div class="w11-body m06-body">
<MasterSixDiagram kind="boostPredict" />
<div class="m06-box"><MathBlock formula="F_M(x)=\bar y+\eta\sum_{m=1}^{M}h_m(x)." /></div>
<div class="m06-context">При обучении деревья зависят от предыдущих шагов. Для нового объекта сохранённые деревья можно вычислить отдельно; ответ объекта не нужен.</div>
</div>

---

<MasterSixHeader section="V · Две итерации бустинга" title="Два способа построить ансамбль деревьев" />
<div class="w11-body m06-body m06-tight">
<figure class="m06-figure m06-wide-fig" style="--m06-height:355px"><img src="/assets/masters-week06/forest-vs-boosting.svg" alt="Схемы усреднения деревьев и последовательного сложения поправок" /></figure>
<div class="m06-context">Справа — GBDT для квадратичной потери. Остатки вычисляются по текущему ансамблю.</div>
<div class="m06-question">Что изменится при другой функции потерь?</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Почему обычных остатков недостаточно?" />
<div class="w11-body m06-body">
<div class="m06-copy">Для квадратов минимизация ошибки обновлённого ансамбля совпала с обучением дерева на остатках (при полной поправке).</div>
<div class="m06-box"><MathBlock formula="\sum_i(y_i-F_{m-1}(x_i)-h(x_i))^2=\sum_i(r_{im}-h(x_i))^2." /></div>
<div class="m06-copy">Для абсолютной потери справа получаем сумму модулей. Обычное дерево с RSS уже не решает эту задачу напрямую.</div>
<div class="m06-result">Хотим сохранить привычный цикл: вычислить желаемые поправки, обучить на них регрессионное дерево, обновить ансамбль. Как выбрать поправки для произвольной потери?</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Производная по прогнозу одного объекта" />
<div class="w11-body m06-body">
<div class="m06-grid m06-formula-side"><div class="m06-states"><div v-show="$clicks === 0" class="m06-stage"><figure class="m06-figure " style="--m06-height:421px"><img src="/assets/masters-week06/m06-loss-question.svg" alt="Функция потерь при фиксированном ответе и текущем прогнозе" /></figure></div><div v-show="$clicks > 0" class="m06-stage"><figure class="m06-figure " style="--m06-height:421px"><img src="/assets/masters-week06/single-prediction-loss.svg" alt="Кривая потерь с касательной в текущей точке" /></figure></div></div><div class="m06-stack"><div class="m06-context">Фиксируем ответ <MathBlock formula="y=9" class="m06-inline" :display="false" />. Текущий прогноз 5; по горизонтали — возможный прогноз <MathBlock formula="z" class="m06-inline" :display="false" />, по вертикали — <MathBlock formula="L(9,z)" class="m06-inline" :display="false" />.</div><MathBlock formula="L(9,z)=\tfrac12(9-z)^2." /><div class="m06-question">Куда сдвинуть прогноз 5?</div><div v-click="1"><div class="m06-stack"><MathBlock formula="\left.\frac{dL(9,z)}{dz}\right|_{z=5}=5-9=-4." /><div class="m06-result">Производная равна −4. Чтобы локально уменьшить потерю, сдвигаемся в противоположном направлении. Берём производную со знаком минус: −(−4) = +4.</div></div></div></div></div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="От параметров к прогнозам" />
<div class="w11-body m06-body">
<div class="m06-grid m06-top"><div class="m06-rail"><strong>В линейной регрессии</strong><MathBlock formula="\theta_{\rm new}=\theta-\alpha\nabla_\theta R_n." /><div class="m06-copy">Меняем коэффициенты модели.</div></div><div class="m06-rail"><strong>В бустинге</strong><MathBlock formula="F_m(x)=F_{m-1}(x)+\eta h_m(x)." /><div class="m06-copy">Хотим найти новую функцию, которая улучшит прогнозы.</div></div></div>
<div class="m06-copy">Сначала выясним, как желательно изменить прогноз каждого обучающего объекта. Для этого представим их как вектор из n чисел:</div>
<div class="m06-box"><MathBlock formula="\mathbf z=(F_{m-1}(x_1),\ldots,F_{m-1}(x_n))^\top,\qquad Q(\mathbf z)=\sum_i L(y_i,z_i)." /></div>
<div class="m06-context">Рассматриваем координаты прогнозов как переменные оптимизации. Используем сумму потерь: деление на n только масштабировало бы градиент.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Как изменить прогнозы, чтобы уменьшить потерю?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-copy">В сумме потерь <MathBlock formula="Q(\mathbf z)=\sum_i L(y_i,z_i)" class="m06-inline" :display="false" /> каждая координата <MathBlock formula="z_i" class="m06-inline" :display="false" /> входит только в своё слагаемое. Поэтому производную по ней легко найти.</div>
<div class="m06-box"><MathBlock formula="\frac{\partial Q}{\partial z_i}=\frac{\partial L(y_i,z_i)}{\partial z_i},\qquad g_{im}=-\left.\frac{\partial L(y_i,z)}{\partial z}\right|_{z=F_{m-1}(x_i)}." /></div>
<div class="m06-copy">Знак минус нужен для движения в сторону уменьшения потери. Числа <MathBlock formula="g_{im}" class="m06-inline" :display="false" /> называются псевдоостатками: они образуют антиградиент по прогнозам.</div>
<div class="m06-rail"><strong>Для квадратичной потери</strong><MathBlock formula="-\frac{\partial}{\partial z}\frac12(y_i-z)^2=y_i-z." /></div>
<div class="m06-result">Обычные остатки — частный случай псевдоостатков. При другой потере желаемые поправки вычисляются иначе.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Как потеря меняет псевдоостатки" />
<div class="w11-body m06-body m06-tight">
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:360px"><img src="/assets/masters-week06/loss-gradients.svg" alt="Псевдоостатки квадратичной потери, абсолютной потери и функции Хьюбера" /></figure><div class="m06-stack"><div class="m06-context">По горизонтали — остаток <MathBlock formula="r=y-z" class="m06-inline" :display="false" />. По вертикали — псевдоостаток <MathBlock formula="g" class="m06-inline" :display="false" />.</div><MathBlock formula="\begin{aligned}g_{\rm кв.}&amp;=r,\\g_{\rm абс.}&amp;=\operatorname{sign}(r),\\g_{\rm Хьюбер}&amp;=\operatorname{clip}(r,-\delta,\delta).\end{aligned}" /><div class="m06-context">Для абсолютной потери при <MathBlock formula="r=0" class="m06-inline" :display="false" /> выбираем субградиент 0. Для Хьюбера порог <MathBlock formula="\delta" class="m06-inline" :display="false" /> фиксирован.</div></div></div>
<div class="m06-result">При <MathBlock formula="r=100" class="m06-inline" :display="false" /> и <MathBlock formula="\delta=2" class="m06-inline" :display="false" /> получаем 100, 1 и 2. Потеря определяет, насколько сильно большой остаток влияет на желаемую поправку.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Как получить поправку для любого объекта?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-context">Псевдоостатки можно вычислить для обучающих объектов, поскольку известны их ответы. Для новых объектов ответы неизвестны. Обучим регрессионное дерево предсказывать псевдоостатки по признакам.</div>
<div class="m06-grid m06-formula-side"><MasterSixV3Visual kind="huberStump" /><div class="m06-stack"><div class="m06-context">Пример: x = 1, 2, 3; ответы 9, 3, 6; текущие прогнозы 5. Для Хьюбера с порогом 2 псевдоостатки равны +2, −2, +1.</div><MathBlock formula="h(x)=\begin{cases}2,&amp;x\le1{,}5,\\-0{,}5,&amp;x&gt;1{,}5.\end{cases}" /><div class="m06-context">Оранжевые точки — псевдоостатки. Зелёная ступень — обученный пень. Для нового объекта x = 4 дерево выдаёт −0,5.</div></div></div>
<div class="m06-result">Получили функцию-поправку, которую можно прибавить к текущей модели. Она приближает желаемые изменения прогнозов.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Почему дерево обучаем с квадратичным критерием?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-grid m06-formula-side"><MasterSixV3Visual kind="gradientGeometry" style="max-height:255px" /><div class="m06-stack"><div class="m06-context">Оранжевая стрелка — желаемое направление изменения всех прогнозов (антиградиент). Зелёная — изменение, которое может дать дерево.</div><div class="m06-context">Ищем дерево, чьи прогнозы как можно ближе к псевдоостаткам. Сумма квадратов разностей измеряет квадрат евклидова расстояния между векторами.</div></div></div>
<div class="m06-box"><MathBlock formula="\sum_i(g_{im}-h(x_i))^2\ \longrightarrow\ \min_h." /></div>
<div class="m06-result">Исходная потеря определяет желаемое направление. RSS помогает приблизить его деревом. Если дерево ближе к антиградиенту, чем нулевая поправка, малый положительный шаг уменьшает дифференцируемую потерю.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Почему бустинг называется градиентным?" />
<div class="w11-body m06-body">
<div class="m06-copy">Мы хотим уменьшить потерю текущей модели. Для этого вычисляем антиградиент по её прогнозам на обучающих объектах.</div>
<div class="m06-flow"><div>Текущие прогнозы</div><b aria-hidden="true">→</b><div>Псевдоостатки</div><b aria-hidden="true">→</b><div>Дерево-поправка</div></div>
<div class="m06-box"><MathBlock formula="F_m(\cdot)=F_{m-1}(\cdot)+\eta h_m(\cdot)." /></div>
<div class="m06-result">В линейной регрессии обновляли коэффициенты. Здесь добавляем новую функцию, приближающую антиградиент на обучающей выборке. Такой подход называют градиентным спуском в пространстве функций (functional gradient descent).</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Общий GBDT: начальная модель" />
<div class="w11-body m06-body">
<div class="m06-copy">Градиентный бустинг на деревьях (GBDT) начинает с лучшего постоянного прогноза для выбранной потери.</div>
<div class="m06-box"><MathBlock formula="c_0\in\arg\min_c\sum_i L(y_i,c),\qquad F_0(x)=c_0." /></div>
<div class="m06-grid"><div class="m06-rail"><strong>Квадратичная потеря</strong><div class="m06-copy">Среднее ответов.</div></div><div class="m06-rail"><strong>Абсолютная потеря</strong><div class="m06-copy">Медиана ответов.</div></div></div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Общий GBDT: одна итерация" />
<div class="w11-body m06-body">
<div class="m06-copy">Ранее построенные деревья фиксированы. На каждой итерации используем текущие прогнозы.</div>
<MasterSixDiagram kind="general" />
<div class="m06-result">После построения дерева можно дополнительно подобрать числовые значения в его листьях по исходной функции потерь, не меняя разбиения.</div>
</div>

---

<MasterSixHeader section="VI · Общий градиентный бустинг" title="Общий GBDT: как предсказываем" />
<div class="w11-body m06-body">
<MasterSixDiagram kind="boostPredict" />
<div class="m06-box"><MathBlock formula="F_M(x)=c_0+\eta\sum_{m=1}^M h_m(x)." /></div>
<div class="m06-context">Выбранная потеря меняет старт, псевдоостатки и значения в листьях. Сумма сохранённых функций устроена одинаково. Применим этот механизм к классификации.</div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="Бустинг для классификации: от score к вероятности" />
<div class="w11-body m06-body m06-tight">
<div class="m06-copy">В бинарной классификации хотим оценить вероятность класса 1. Сумма числовых поправок деревьев может выходить за диапазон от 0 до 1: например, 0,5 + 2 − 0,3 = 2,2.</div>
<div class="m06-grid m06-top"><div class="m06-rail"><strong>Логистическая регрессия</strong><MathBlock formula="z=\beta_0+x^\top\beta" /><div class="m06-v3-down">↓ сигмоида</div><MathBlock formula="p=\sigma(z)" /></div><div class="m06-rail"><strong>Градиентный бустинг</strong><MathBlock formula="z=F_M(x)=c_0+\eta\sum_m h_m(x)" /><div class="m06-v3-down">↓ сигмоида</div><MathBlock formula="p=\sigma(z)" /></div></div>
<div class="m06-box"><MathBlock formula="p=\frac1{1+e^{-z}},\qquad z=\log\frac{p}{1-p}." /></div>
<div class="m06-result">В обоих случаях минимизируем log loss по меткам 0 и 1. В бустинге ансамбль строит вещественный score (логит модельной вероятности), а отдельные деревья добавляют к нему поправки.</div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="Начальная модель: та же вероятность в другой шкале" />
<div class="w11-body m06-body">
<div class="m06-copy">Из 100 объектов 20 положительных. Если признаки пока не учитываем и в выборке представлены оба класса, log loss минимальна при <MathBlock formula="p_0=\bar y=0{,}2" class="m06-inline" :display="false" />.</div>
<div class="m06-box"><MathBlock formula="F_0(x)=c_0=\log\frac{p_0}{1-p_0}=\log\frac{0{,}2}{0{,}8}\approx-1{,}386." /></div>
<div class="m06-flow"><div>Вероятность <MathBlock formula="p_0=0{,}2" class="m06-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Логит <MathBlock formula="c_0\approx-1{,}386" class="m06-inline" :display="false" /></div><b aria-hidden="true">→</b><div>Сигмоида даёт <MathBlock formula="p_0=0{,}2" class="m06-inline" :display="false" /></div></div>
<div class="m06-result">Старт и поправки складываются в шкале score. Если положить <MathBlock formula="c_0=0{,}2" class="m06-inline" :display="false" />, то после сигмоиды получим около 0,55, а не 0,2.</div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="Псевдоостатки для log loss" />
<div class="w11-body m06-body">
<div class="m06-copy">Текущий ансамбль выдаёт score <MathBlock formula="z_i=F_{m-1}(x_i)" class="m06-inline" :display="false" />. По нему вычисляем вероятность <MathBlock formula="p_i=\sigma(z_i)" class="m06-inline" :display="false" />.</div>
<div class="m06-box"><MathBlock formula="L(y,z)=-y\log p-\bigl(1-y\bigr)\log(1-p),\qquad p=\sigma(z)." /></div>
<div class="m06-copy">Как и раньше, берём производную потери по выходу ансамбля (теперь это score) и меняем знак.</div>
<div class="m06-box"><MathBlock formula="\frac{\partial L}{\partial z}=p-y,\qquad g_{im}=y_i-p_i." /></div>
<div class="m06-result">Для объекта класса 1 псевдоостаток положителен, для класса 0 — отрицателен (при конечном score). Дерево учится предсказывать эти числа.</div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="На чём обучается дерево?" />
<div class="w11-body m06-body m06-tight">
<table class="m06-table"><thead><tr><th scope="col">Метка y</th><th scope="col">Вероятность p</th><th scope="col">Псевдоостаток g = y − p</th><th scope="col">Как сдвигать score</th></tr></thead><tbody><tr><th scope="row">1</th><td>0,9</td><td>+0,1</td><td>Немного повысить</td></tr><tr><th scope="row">1</th><td>0,1</td><td>+0,9</td><td>Повысить сильнее</td></tr><tr><th scope="row">0</th><td>0,9</td><td>−0,9</td><td>Понизить сильнее</td></tr><tr><th scope="row">0</th><td>0,1</td><td>−0,1</td><td>Немного понизить</td></tr></tbody></table>
<div class="m06-copy">У уверенной ошибки модуль псевдоостатка больше; знак задаёт направление изменения score.</div>
<div class="m06-result">Метки равны 0 или 1, а цель нового дерева — числа <MathBlock formula="y_i-p_i" class="m06-inline" :display="false" />: они бывают дробными и отрицательными. Поэтому обучаем регрессионное дерево.</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="VII · Бинарная классификация" title="Классификационный GBDT: цикл обучения" />
<div class="w11-body m06-body m06-tight">
<div class="m06-context">Старт <MathBlock formula="F_0=c_0" class="m06-inline" :display="false" /> — логит доли единиц.</div>
<MasterSixV3Visual kind="scoreTrain" :stage="$clicks" />
<div v-click="1"><div class="m06-result">Сигмоида нужна на каждой итерации для текущих вероятностей и log loss. Поправки деревьев складываем в шкале score.</div></div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="Классификационный GBDT: предсказание" />
<div class="w11-body m06-body">
<MasterSixDiagram kind="classificationPredict" />
<div class="m06-box"><MathBlock formula="z=F_M(x)=c_0+\eta\sum_m h_m(x),\qquad p=\sigma(z)." /></div>
<div class="m06-result">Порог решения (например, 0,5) переводит вероятность в класс. Ответ нового объекта для расчёта не нужен.</div>
<div class="m06-context">В лесе sklearn усредняем вероятности деревьев. Здесь сначала суммируем поправки к score, затем один раз применяем сигмоиду.</div>
</div>

---

<MasterSixHeader section="VII · Бинарная классификация" title="Итак: один алгоритм для двух задач" />
<div class="w11-body m06-body m06-tight">
<div class="m06-copy">В обеих задачах приближаем антиградиент выбранной потери регрессионными деревьями.</div>
<MathBlock formula="F_m(x)=F_{m-1}(x)+\eta h_m(x)." />
<table class="m06-table m06-compare"><thead><tr><th scope="col"></th><th scope="col">Квадратичная регрессия</th><th scope="col">Бинарная классификация</th></tr></thead><tbody><tr><th scope="row">Задача</th><td>Числовой ответ</td><td>Вероятность класса 1</td></tr><tr><th scope="row">Выход <MathBlock formula="F(x)" class="m06-inline" :display="false" /></th><td>Прогноз ответа</td><td>Score (логит)</td></tr><tr><th scope="row">Потеря</th><td>Квадратичная</td><td>Log loss</td></tr><tr><th scope="row">Старт</th><td>Среднее ответов</td><td>Логит доли единиц</td></tr><tr><th scope="row">Псевдоостатки</th><td><MathBlock formula="y_i-F_{m-1}(x_i)" class="m06-inline" :display="false" /></td><td><MathBlock formula="y_i-\sigma(F_{m-1}(x_i))" class="m06-inline" :display="false" /></td></tr><tr><th scope="row">Прогноз</th><td><MathBlock formula="F_M(x)" class="m06-inline" :display="false" /></td><td><MathBlock formula="\sigma(F_M(x))" class="m06-inline" :display="false" /></td></tr></tbody></table>
<div class="m06-question">Какую зависимость может описать сумма простых деревьев?</div>
</div>

---

<MasterSixHeader section="VIII · Смещение и разброс бустинга" title="Как растёт сложность композиции?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-context">Хватит ли одной поправки? В опыте — 90 обучающих объектов, стандартное отклонение шума 0,23; глубина 2, <MathBlock formula="\eta=0{,}2" class="m06-inline" :display="false" />.</div>
<div class="w11-three"><figure class="m06-figure" style="--m06-height:238px"><img src="/assets/masters-week06/m06-stage-1.svg" alt="Одна итерация: синяя ступенчатая модель грубо повторяет форму" /></figure><figure class="m06-figure" style="--m06-height:238px"><img src="/assets/masters-week06/m06-stage-10.svg" alt="Десять итераций: прогноз ближе к истинной зависимости" /></figure><figure class="m06-figure" style="--m06-height:238px"><img src="/assets/masters-week06/m06-stage-100.svg" alt="Сто итераций: мелкие ступени следуют за наблюдениями" /></figure></div>
<div class="m06-context">Общие оси: x от −3 до 3, ответ / прогноз от −1,8 до 1,8. Точки — обучающие наблюдения, пунктир — истина, синяя линия — ансамбль.</div>
<div class="m06-result">При 100 деревьях ступени мельче; модель подстроилась под точки. Малая train MSE ещё не говорит о качестве на новых данных. Глубина задаёт сложность одной поправки, а число деревьев — сложность всей композиции.</div>
</div>

---

<MasterSixHeader section="VIII · Смещение и разброс бустинга" title="Возвращаемся к смещению и разбросу" />
<div class="w11-body m06-body">
<div class="m06-copy">Ранее мы изучали прогнозы дерева при повторном обучении. Что произойдёт со смещением и разбросом, когда добавляем деревья в бустинге?</div>
<div class="m06-flow"><div>240 независимых выборок по 90 объектов</div><b aria-hidden="true">→</b><div>Отдельный ансамбль на каждой выборке</div><b aria-hidden="true">→</b><div>Прогнозы на стадиях в точке <MathBlock formula="x_0=1{,}2" class="m06-inline" :display="false" /></div></div>
<div class="m06-context">Та же истинная зависимость <MathBlock formula="\sin(1{,}7x)+0{,}28x" class="m06-inline" :display="false" /> и шум со стандартным отклонением 0,23, что в предыдущем опыте со стадиями. Для каждого ансамбля — деревья глубины 2, темп 0,1, генератор случайности алгоритма зафиксирован.</div>
<div class="m06-result">Сравниваем стадии по множеству обучений, а не ухудшение или улучшение одного ансамбля.</div>
</div>

---
clicks: 3
---

<MasterSixHeader section="VIII · Смещение и разброс бустинга" title="Возвращаемся к мишени" />
<div class="w11-body m06-body m06-tight">
<figure class="m06-figure m06-wide-fig" style="--m06-height:266px"><img src="/assets/masters-week06/boost-bias-target.svg" alt="Мишени прогнозов при нуле, сорока и трёхстах деревьях" /></figure>
<div class="m06-context">Центр мишени — истинное среднее <MathBlock formula="\approx1{,}228" class="m06-inline" :display="false" />. Первые 48 из 240 прогнозов при <MathBlock formula="x_0=1{,}2" class="m06-inline" :display="false" />; вертикальный сдвиг только разводит точки.</div>
<div class="m06-coords"><div v-click="1"><div class="m06-rail"><strong>0 деревьев</strong>Средний прогноз далеко от цели.</div></div><div v-click="2"><div class="m06-rail"><strong>40 деревьев</strong>Центр облака уже ближе.</div></div><div v-click="3"><div class="m06-rail"><strong>300 деревьев</strong>Среднее ближе, облако шире.</div></div></div>
<div class="m06-context">В другой точке картина может отличаться; рост разброса не обязательно монотонный.</div>
</div>

---

<MasterSixHeader section="VIII · Смещение и разброс бустинга" title="Число деревьев и bias–variance trade-off" />
<div class="w11-body m06-body">
<div class="m06-grid m06-formula-side"><figure class="m06-figure" style="--m06-height:407px"><img src="/assets/masters-week06/boost-bias-variance.svg" alt="Квадрат смещения, разброс, шум и суммарный риск по числу деревьев" /></figure><div class="m06-stack"><div class="m06-context">По горизонтали — число деревьев на симметрично-логарифмической шкале: позволяет показать ноль и разнести поздние стадии.</div><div class="m06-copy">Смещение и разброс оцениваем в 201 точке общей сетки и усредняем. По вертикали — эти средние компоненты. Синий квадрат смещения сначала быстро падает, оранжевый разброс позже растёт; зелёная сумма включает шум (0,0529).</div><div class="m06-result">Суммарная оценка минимальна при 40 деревьях среди проверенных стадий.</div></div></div>
</div>

---

<MasterSixHeader section="VIII · Смещение и разброс бустинга" title="Почему после 40 деревьев риск вырос?" />
<div class="w11-body m06-body">
<table class="m06-table "><thead><tr><th scope="col">Компонента</th><th scope="col">40 деревьев</th><th scope="col">300 деревьев</th><th scope="col">Изменение</th></tr></thead><tbody><tr><th scope="row">Квадрат смещения</th><td>0,00413</td><td>0,00024</td><td>−0,0039</td></tr><tr><th scope="row">Разброс</th><td>0,01572</td><td>0,03853</td><td>+0,0228</td></tr><tr><th scope="row">Риск с неизменным шумом</th><td>0,07275</td><td>0,09167</td><td>+0,0189</td></tr></tbody></table>
<div class="m06-result">Разброс вырос сильнее, чем уменьшился квадрат смещения. Суммарная оценка по повторным обучениям увеличилась.</div>
<div class="m06-question">Как уменьшить смещение и при этом не допустить слишком сильного роста разброса?</div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Почему learning rate меняет саму модель?" />
<div class="w11-body m06-body m06-tight">
<div class="m06-copy">Вернёмся к шести объектам. В обеих ветках одинаковый старт <MathBlock formula="F_0=5" class="m06-inline" :display="false" />, одни и те же остатки и один и тот же детерминированный CART.</div>
<table class="m06-table"><thead><tr><th scope="col">Признак <MathBlock formula="x" class="m06-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ</th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row">Первый остаток</th><td>−4</td><td>−3</td><td>−2</td><td>0</td><td>2</td><td>7</td></tr></tbody></table>
<div class="m06-rail"><strong>Старт: одинаковое первое дерево</strong><MathBlock formula="h_1(x)=\begin{cases}-2{,}25,&amp; x\le4{,}5,\\4{,}5,&amp; x&gt;4{,}5.\end{cases}" /></div>
<div class="m06-question">Бюджет <MathBlock formula="M" class="m06-inline" :display="false" /> задаём отдельно. Что изменится после добавления одного и того же дерева с разным темпом <MathBlock formula="\eta" class="m06-inline" :display="false" />?</div>
</div>

---
clicks: 1
---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Шаг 1: разные прогнозы и остатки" />
<div class="w11-body m06-body m06-tight">
<MathBlock formula="F_1(x)=5+\eta h_1(x),\qquad r_{i2}=y_i-F_1(x_i)." />
<div class="m06-grid m06-top"><div class="m06-v3-eta-full"><div class="m06-rail"><strong>η = 1 · полная поправка</strong><div class="m06-context">Прогноз ответа: 2,75 слева, 9,5 справа.</div></div></div><div class="m06-v3-eta-small"><div class="m06-rail"><strong>η = 0,03 · малая поправка</strong><div class="m06-context">Прогноз ответа: 4,9325 слева, 5,135 справа.</div></div></div></div>
<div class="m06-question">Какими стали остатки, на которых будет учиться второе дерево?</div>
<div v-click="1"><table class="m06-table"><thead><tr><th scope="col">Признак <MathBlock formula="x" class="m06-inline" :display="false" /></th><th scope="col">1</th><th scope="col">2</th><th scope="col">3</th><th scope="col">4</th><th scope="col">5</th><th scope="col">6</th></tr></thead><tbody><tr><th scope="row">Ответ</th><td>1</td><td>2</td><td>3</td><td>5</td><td>7</td><td>12</td></tr><tr><th scope="row"><span class="m06-v3-color-full">Остаток · η = 1</span></th><td>−1,75</td><td>−0,75</td><td>0,25</td><td>2,25</td><td>−2,50</td><td>2,50</td></tr><tr><th scope="row"><span class="m06-v3-color-small">Остаток · η = 0,03</span></th><td>−3,9325</td><td>−2,9325</td><td>−1,9325</td><td>0,0675</td><td>1,865</td><td>6,865</td></tr></tbody></table></div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Шаг 2: разные деревья на новых остатках" />
<div class="w11-body m06-body m06-tight">
<div class="m06-context">По горизонтали — признак; по вертикали — остаток или поправка. Точки — остатки, ступени — вторые деревья. В каждой ветке сравнили все пять порогов.</div>
<div class="m06-grid m06-top"><div class="m06-v3-eta-full"><div class="m06-rail"><strong>η = 1 · порог 5,5</strong><figure class="m06-figure" style="--m06-height:243px"><img src="/assets/masters-week06/m06-path-full.svg" alt="Остатки после полной поправки, порог второго дерева 5,5" /></figure><div class="m06-context">Листья −0,5 и +2,5 · RSS 13,75.</div></div></div><div class="m06-v3-eta-small"><div class="m06-rail"><strong>η = 0,03 · порог 4,5</strong><figure class="m06-figure" style="--m06-height:243px"><img src="/assets/masters-week06/m06-path-small.svg" alt="Остатки после малой поправки, порог второго дерева 4,5" /></figure><div class="m06-context">Листья −2,1825 и +4,365 · RSS 21,25.</div></div></div></div>
<div class="m06-result">Темп меняет прогнозы и остатки, а значит, может изменить разбиения и значения листьев следующих деревьев. Одинаковое <MathBlock formula="\eta M" class="m06-inline" :display="false" /> не гарантирует ту же модель.</div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Темп и число итераций выбираем совместно" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure" style="--m06-height:410px"><img src="/assets/masters-week06/learning-rate.svg" alt="Три кривые validation MSE; точки — минимумы" /></figure><div class="m06-stack"><div class="m06-context">Отдельный опыт: один train и независимая validation из 2000 объектов. Глубина 2, бюджет 500 деревьев.</div><div class="m06-copy">По горизонтали логарифмическая шкала итераций, по вертикали validation MSE. Точки отмечают минимумы.</div><div class="m06-result">Разные траектории дают разные лучшие стадии. Здесь меньший темп потребовал больше деревьев.</div></div></div>
</div>


---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Когда дальнейшее обучение не помогает?" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><figure class="m06-figure " style="--m06-height:415px"><img src="/assets/masters-week06/early-stopping.svg" alt="Train MSE падает, validation MSE достигает минимума при 43 деревьях" /></figure><div class="m06-stack"><div class="m06-copy">По горизонтали — число итераций, по вертикали — MSE. При темпе 0,1 ошибка обучения продолжает падать.</div><div class="m06-result">На валидации минимум 0,07305 на 43-й итерации. Дальше ошибка растёт.</div><div class="m06-context">На практике отдельные смещение и разброс обычно неизвестны; о качестве судим по отложенным данным.</div><div class="m06-question">Как выбрать стадию без использования теста?</div></div></div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Подбор числа деревьев после обучения" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><MasterSixDiagram kind="stage" /><div class="m06-stack"><div class="m06-copy">Сначала обучаем все <MathBlock formula="M" class="m06-inline" :display="false" /> деревьев. Считаем validation MSE промежуточных композиций, например через <code>staged_predict</code>.</div><div class="m06-copy">Выбираем стадию <MathBlock formula="M^*" class="m06-inline" :display="false" /> с наименьшей ошибкой. Используем соответствующий префикс или переобучаем модель с выбранным числом деревьев.</div><div class="m06-context"><code>staged_predict</code> выдаёт прогнозы стадий. Он сам не выбирает стадию и не меняет модель.</div></div></div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Ранняя остановка во время обучения" />
<div class="w11-body m06-body">
<div class="m06-grid m06-split"><MasterSixDiagram kind="early" /><div class="m06-stack"><div class="m06-copy"><MathBlock formula="M" class="m06-inline" :display="false" /> задаёт верхний предел. Измеряем качество на валидации по ходу обучения.</div><div class="m06-copy">Если несколько итераций нет достаточного улучшения, останавливаем добавление деревьев (<code>patience</code>, иногда задаётся <code>tol</code>).</div><div class="m06-context">Фактическая остановка может быть позже лучшей стадии; восстановление лучшего префикса зависит от реализации. Тест не участвует в выборе.</div></div></div>
</div>

---

<MasterSixHeader section="IX · Регуляризация бустинга" title="Итак: чем управляем в бустинге?" />
<div class="w11-body m06-body">
<table class="m06-table m06-compare"><thead><tr><th scope="col">Вопрос</th><th scope="col">Настройка</th></tr></thead><tbody><tr><th scope="row">Насколько сложна одна поправка?</th><td><code>max_depth</code>, <code>min_samples_leaf</code></td></tr><tr><th scope="row">Какую долю поправки добавляем?</th><td><code>learning_rate</code></td></tr><tr><th scope="row">Как долго строим композицию?</th><td><code>n_estimators</code>, ранняя остановка</td></tr><tr><th scope="row">Какую долю строк берём на итерации (без возвращения)?</th><td><code>subsample</code></td></tr></tbody></table>
<div class="m06-result">Темп и число деревьев подбираем вместе. Сложность проверяем по валидации или CV, тест оставляем для оценки зафиксированного решения.</div>
</div>

---

<MasterSixHeader section="X · Сравнение и выводы" title="Случайный лес и GBDT: разные механизмы" />
<div class="w11-body m06-body m06-tight">
<table class="m06-table m06-compare"><thead><tr><th scope="col"></th><th scope="col">Случайный лес</th><th scope="col">Градиентный бустинг</th></tr></thead><tbody><tr><th scope="row">Цель дерева</th><td>Исходный ответ</td><td>Псевдоостатки текущего ансамбля</td></tr><tr><th scope="row">Обучение</th><td>Отдельно, случайные строки и кандидаты</td><td>Последовательно, с учётом текущей ошибки</td></tr><tr><th scope="row">Агрегация</th><td>Среднее прогнозов; для классов в sklearn — вероятностей</td><td>Сумма поправок с константой; сигмоида для бинарного score</td></tr><tr><th scope="row">Типичная глубина</th><td>Глубокие деревья</td><td>Неглубокие деревья</td></tr><tr><th scope="row">Что дают новые деревья</th><td>Стабилизацию среднего</td><td>Новые шаги оптимизации; возможное переобучение</td></tr><tr><th scope="row">Контроль сложности</th><td>Размер дерева, кандидаты, размер ансамбля</td><td>Глубина поправок, темп и число итераций</td></tr></tbody></table>
<div class="m06-context">Глубина в таблице описывает типичный выбор, а не требование метода.</div>
</div>

---

<MasterSixHeader section="X · Сравнение и выводы" title="Ансамбли моделей" />
<div class="w11-body m06-body m06-tight">
<div class="m06-grid"><div class="m06-rail"><strong>Случайный лес</strong><MathBlock formula="F_{\rm RF}(x)=\frac1B\sum_b T_b(x)." /><div class="m06-copy">Регрессия: среднее прогнозов отдельно обученных деревьев. В классификации sklearn усредняет вероятности.</div></div><div class="m06-rail"><strong>Градиентный бустинг</strong><MathBlock formula="F_{\rm GB}(x)=c_0+\eta\sum_m h_m(x)." /><div class="m06-copy">Регрессия: числовой прогноз. Бинарная log loss: score, к которому применяем сигмоиду. Поправки обучаем последовательно.</div></div></div>
<MasterSixDiagram kind="final" />
<div class="m06-result">Квадратичный риск = шум + квадрат смещения + разброс. Оба метода могут менять смещение и разброс. Способ построения определяет, как контролировать сложность и обобщение.</div>
</div>
