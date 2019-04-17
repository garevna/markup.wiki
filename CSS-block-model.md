[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] Блочная модель

Блочная модель - это способ описания размеров и интервалов элемента

Она состоит из 4 элементов: границы ( `border` ), поля ( `margin` ), отступов ( `padding` ) и размеров самого элемента

![](https://github.com/garevna/wiki/blob/master/media/block-model.gif?raw=true)

* **border**: толщина обводки по краям элемента
* **padding**: пространство между границами элемента и его дочерних элементов

    ![warn-25] <sup>Фон элемента распространяется на поля **padding** элемента</sup>

    ![warn-25] <sup>**padding** не может принимать отрицательных значений</sup>

* **margin**: пространство между границами элемента и соседних объектов

    ![warn-25] <sup>Внешние отступы всегда остаются прозрачными и через них виден фон родительского элемента</sup>

    ![warn-25] <sup>**margin** может принимать отрицательные значения</sup>

    ![warn-25] <sup>Отрицательные значения **margin-top**/**margin-left** смещают элемент вверх / влево</sup>

    ![warn-25] <sup>При сдвиге элемента с помощью отрицательных значений **margin** соседние элементы занимают освободившееся пространство</sup>

Значения **_padding_** и **_margin_** задаются сверху по ходу часовой стрелки:

<sup>_верхнее_</sup><br/>
<sup>_правое_</sup><br/>
<sup>_нижнее_</sup><br/>
<sup>_левое_</sup>

___________________________________________________

## ![ico25] Единицы измерения

### ![ico20] Абсолютные

| единицы | комментарий |
|-|-|
| **px** | <sup>пиксель экрана</sup> |
| **pc** | <sup>пики ( 1pc = 12pt )</sup> |
| **pt** | <sup>точки</sup> |

![warn-25] Размер точки ( `pt` ) зависит от разрешения экрана

| <sup>Разрешение</sup> | <sup>1pt</sup> | <sup>ширина ( px )</sup> | <sup>высота ( px )</sup> |
|:-:|:-:|:-:|:-:|
| 1x | 1px | 1 | 1 |
| 2x | 4px | 2 | 2 |
| 3x | 9px | 3 | 3 |
| ... | ... | ... | ... |

При разрешении **`1x`** одна точка равна 1 пикселю ( 1pt = 1px )

При разрешении **`2x`** `1pt = 4px`, потому что ширина `2px` умножается на высоту `2px`

При разрешении **`3x`** `1pt = 9px` ( `3px` умножается на `3px` )

... и так далее

______________________________________

### ![ico20] Относительные размеры

| единицы | комментарий |
|-|-|
| **%** | <sup>процент от размеров родительского блока или **_viewport_**</sup> |
| **em** | <sup>измерение относительно высоты базового шрифта</sup> |
| **rem** | <sup>относительно размера шрифта элемента `<html>`</sup> |
| **vh** | <sup> 1vh = 1% высоты viewport</sup> |
| **vw** | <sup>1vw = 1% ширины viewport</sup> |
| **vmin** | <sup>1vmin = минимум ( 1vh, 1vw )</sup> |

#### ![cap-25] em

```css
body { font-size: 16pt; }
p    { font-size: 0.8em; }
h1   { font-size: 1.2em; }
h2   { font-size: 1em; }
div {
    width: 25em;
    height: 25em;
    background-color: #ffaa0090;
}
```

```html
<body>
    <h1>em</h1>
    <h2>относительный размер</h2>
    <p>Абзац текста ( параграф )</p>
    <div></div>
    1em эквивалентно размеру шрифта по умолчанию, то есть 16pt<br>
    1.2em = 19.2pt<br>
    0.8em = 12.8pt<br>
    2em = 32pt
</body>
```

#### ![cap-25] vh | vw | rem

```css
body { margin: 0; }
div {
    width: 50vw;
    height: 50vh;
    margin: 5vh 25vw;
    background-color: #ffaa0090;
}
figure {
    width: 30rem;
    height: 30rem;
    margin: -10rem 10rem;
    background-color: #ff00ff90;
}
```

```html
<body>
    <div></div>
    <figure></figure>
</body>
```

_____________________________________________________________________________________

Граница, или рамка элемента, задаётся с помощью свойства **_border_**

![](https://github.com/garevna/wiki/blob/master/images/padding.jpg?raw=true)

<sup>Внешние, внутренние отступы и рамка элемента не являются обязательными, по умолчанию их значение равно нулю</sup>

<sup>Тем не менее, некоторые браузеры добавляют этим свойствам положительные значения по умолчанию на основе своих таблиц стилей</sup>

<sup>Очистить стили браузеров для всех элементов можно при помощи универсального селектора:</sup>

```css
* {
    margin: 0;
    padding: 0;
}
```

_______________________________________________________________________________________

## ![ico25] Свойство `display`

Свойство, которое определяет, как элемент должен быть показан в документе.


| **display:** | **comment**       |
|--------------|-------------------|
| inline       | инлайн (строчный) |
| block        | блочный           |
| inline-block | инлайн-блочный    |
| table        | таблица           |
| flex         | флекс             |
| ...          | ...               |
| none         | \-                |

_______________________________________________________________________

## ![ico25] Позиционирование

Свойство **`position`** позволяет точно задать новое местоположение блока относительно того места, где он находился бы в нормальном потоке документа

По умолчанию все элементы располагаются последовательно один за другим в том порядке, в котором они определены в структуре HTML-документа

| Значение&nbsp;атрибута `position` | comment |
|-|-|
| **`static`**  | <sup>Значение по умолчанию, означает отсутствие позиционирования<br/>Элементы отображаются последовательно один за другим в том порядке, в котором они определены в HTML-документе<br/>Используется для очистки любого другого значения позиционирования</sup> |
| :small_orange_diamond:**`relative`** | <sup>Относительно позиционированный элемент сдвигается со своего обычного места в разных направлениях относительно границ родительского контейнера, а пространство, которое он занимал, не исчезает<br/>При этом такой элемент может перекрывать другое содержимое на странице</sup> |
| :small_orange_diamond:**`absolute`** | <sup>Абсолютно позиционированный элемент удаляется из потока документа и позиционируется относительно границ содержащего его контейнера или окна браузера<br/>Контейнер для абсолютно позиционированного элемента — ближайший элемент-предок, значение свойства **`position`** которого равно **_`relative`_**</sup> |
| :small_orange_diamond:**`fixed`** | <sup>Положение элемента фиксируется относительно viewport, сам элемент при этом удаляется из основного потока документа<br>Элемент не меняет своего положения во время прокрутки страницы<br/></sup> |

:small_orange_diamond: - будут работать **top, right, bottom, left**

____________________________________________________________________________

## ![ico25] Атрибут `float`

В обычном порядке блочные элементы отображаются, начиная с верхнего края окна браузера по направлению к нижнему краю

Свойство **float** позволяет перемещать любой элемент, выравнивая его по левому или правому краю веб-страницы или
содержащего его элемента-контейнера

При этом остальные блочные элементы будут его игнорировать, а строчные элементы будут смещаться вправо или влево,
освобождая для него пространство и обтекая его

| **float:** | **comment** |
|-|-|
| **none**  | Значение по умолчанию. Также отменяет любое перемещение для элемента из группы элементов, для которых уже установлено обтекание. |
| **left**  | Элемент изымается из нормального потока элементов и позиционируется по левому краю блока-контейнера |
| **right** | Элемент позиционируется по правому краю блока-контейнера |


Очистка потока стилями при помощи класса `clearfix` и псевдокласса `:after`

```css
.clearfix:after {
    content: "";
    display: table;
    clear: both;
}
```

________________________________________________

## ![ico25] Текст

### ![ico20] Базовая линия

это линия, проходящая по нижнему краю прямых знаков

Высота строки — это ограничивающая рамка, созданная вокруг текста

<sup>Размещая базовую линию каждой строки текста на равномерно расположенных линиях, вы можете легко привести все элементы интерфейса в гармоничный [**_вертикальный ритм_**](https://web3r.ru/adaptive-vertical-rhythm)</sup>


### ![ico20] Горизонтальное выравнивание 

###### text-align

Свойство выравнивает строки текста внутри блока по ширине относительно его границ

```css
p { text-align: left; }
p { text-align: right; }
p { text-align: center; }
```

_____________________________________________________________________________

### ![ico20] Размер шрифта и высота строки 

###### font-size / line-height

Свойство задаёт расстояние между базовыми линиями строк текста, определяя величину, на которую увеличивается или уменьшается высота блока каждого элемента

```css
h1 {
    font-size: 16px;
    line-height: 20px;
}
```

______________________________________________________

### ![ico20] [Вертикальное выравнивание](https://developer.mozilla.org/ru/docs/Web/CSS/vertical-align)

###### vertical-align

![warn-25] Применяется только к строчным элементам, ячейкам таблиц, изображениям и полям форм

![warn-25] Не выравнивает содержимое блочного элемента

#### ![cap-25] 1

```css
* { box-sizing: border-box; }

img {
  margin-right: 0.5em;
}

p {
  height: 3em;
  padding: 0 .5em;
  font-family: Arial;
  text-decoration: underline overline;
  margin-left: auto;
  margin-right: auto;
  width: 80%;
}
```

```html
<body>
  <p>
    top:<img style="vertical-align:top" 
         src="https://garevna.github.io/a-level-js-lessons/ico/coffee-25.png"> 
    middle:<img style="vertical-align:middle" 
         src="https://garevna.github.io/a-level-js-lessons/ico/coffee-25.png"> 
    bottom:<img style="vertical-align:bottom" 
         src="https://garevna.github.io/a-level-js-lessons/ico/coffee-25.png"> 
    super:<img style="vertical-align:super" 
         src="https://garevna.github.io/a-level-js-lessons/ico/coffee-25.png"> 
    sub:<img style="vertical-align:sub" 
         src="https://garevna.github.io/a-level-js-lessons/ico/coffee-25.png"> 
</p>
</body>
```

| ![](https://github.com/garevna/wiki/blob/master/images/vertical-align.png?raw=true) |
|:-:|

________________________________________________


#### ![cap-25] 2

| ![](https://github.com/garevna/wiki/blob/master/images/vertical-align-1.png?raw=true) |
|:-:|

#### ![cap-25] 3

```html
<table>
   <thead>
      <tr>
         <th width="150" scope="col">top</th>
         <th width="170" scope="col">middle</th>
         <th width="170" scope="col">bottom</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td style="vertical-align:top">
             vertical-align:top
         </td>
         <td style="vertical-align:middle">
             vertical-align:middle
         </td>
         <td style="vertical-align: bottom;">
             vertical-align:bottom
         </td>
         <td>
             If the grid container has a definite or maximal size in the relevant axis, 
             then the number of repetitions is the largest possible positive integer 
             that does not cause the grid to overflow its grid container. 
             Treating each track as its maximal track sizing function, if that is definite. 
             Otherwise, as its minimum track sizing function, and taking grid-gap into account. 
             If any number of repetitions would overflow, then the repetition is 1. 
             Otherwise, if the grid container has a definite minimal size in the relevant axis, 
             the number of repetitions is the smallest possible positive integer that fulfills 
             that minimum requirement. Otherwise, the specified track list repeats only once.
         </td>
      </tr>
   </tbody>
</table>
```

![](https://github.com/garevna/wiki/blob/master/images/vertical-align-2.png?raw=true)

________________________________________________________________________________

## ![ico25] Фон

Каждый элемент имеет фоновый слой, который может быть прозрачным (по умолчанию), цветной заливкой и изображением

В качестве изображения может выступать градиент или картинка

Для одного элемента можно задать несколько фоновых изображений


| &nbsp;&nbsp;**Название&nbsp;атрибута**&nbsp;&nbsp; | **comment** |
|-|-|
| **`background-color`**    | <sup>устанавливает цветную заливку для любого HTML-элемента. Для блочных элементов цвет фона распространяется на всю ширину и высоту блока элемента, для строчных — только на область их содержимого</sup> |
| **`background-image`**    | <sup>устанавливает изображение в качестве фона для элемента. Фоновым изображением может быть картинка или градиент</sup> |
| **`background-repeat`**   | <sup>определяет, каким образом будет повторяться фоновый рисунок</sup> |
| **`background-position`** | <sup>управляет точным расположением фонового изображения. Можно определить начальную позицию фонового изображения в виде горизонтальной и вертикальной координат посредством ключевых слов, точных абсолютных и процентных значений</sup> |
| **`background-size`**     | <sup>позволяет масштабировать фоновое изображение по вертикали и горизонтали ( **`background-image`** ). Оно описывает, как изображение будет растягиваться и обрезаться, чтобы полностью закрыть собой фоновую область. С помощью этого свойства изображение также можно уменьшать по ширине и по высоте</sup> |
| ...                 | ...                                                                                                                                                                                                                                                                                                    |

_____________________

### ![ico20] Пиксельная сетка

Каждый элемент пользовательского интерфейса должен быть выровнен по пиксельной сетке

Эта подход, известная как "подгонка пикселей", гарантирует, что элементы будут выглядеть четко на девайсе юзера

<sup>С текстом несколько другая специфика, поскольку для того, чтобы буквы хорошо читались, нужно использовать сглаживание ( `anti-aliasing` )</sup>

<sup>Поэтому не стоит подгонять каждую точку текста под пиксельную сетку</sup>