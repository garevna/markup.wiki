[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] [Блочная модель](CSS-block-model)

____________________________________________________________________________________________________

## ![ico25] Блочные и строчные элементы


![](https://github.com/garevna/wiki/blob/master/media/display-03.gif?raw=true)

У каждого элемента есть [дефолтные настройки отображения](https://www.w3schools.com/html/html_blocks.asp)

| ![ico20] Блочные элементы | | | |
|-|-|-|-|
| Наиболее прозрачным образом ведут себя блочные элементы<br>Для них работают как внешние, так и внутренние оступы, как сверху, так и снизу, и уж тем более слева и справа<br>Они по умолчанию растягиваются на всю ширину видимой части окна браузера, хотя им можно установить ширину<br>Установка ширины не повлияет на их захватническое поведение - они не допустят появления соседей слева или справа |<sup>`<address>`<br>`<article>`<br>`<aside>`<br>`<blockquote>`<br>`<canvas>`<br>`<dd>`<br>`<div>`<br>`<dl>`<br>`<dt>`<br></sup> | <sup>`<fieldset>`<br>`<figcaption>`<br>`<figure>`<br>`<footer>`<br>`<form>`<br>`<h1>-<h6>`<br>`<header>`<br>`<hr>`<br>`<li>`<br>`<main>`<br></sup> | <sup>`<nav>`<br>`<ol>`<br>`<p>`<br>`<pre>`<br>`<section>`<br>`<table>`<br>`<tfoot>`<br>`<ul>`<br>`<video>`</sup> |

![](https://github.com/garevna/wiki/blob/master/media/block-model-02.gif?raw=true)

__________________________________________________________________________________________________________

| ![ico20] Блочно-строчные элементы | |
|-|-|
| Инлайновый контекст, в котором участвует элемент, имеет высоту строки<br>Она определяется метриками шрифта для обычного ( строчного ) текста<br>Блочно-строчные элементы влияют на высоту строки, причем не только своими размерами, но также внутренними и внешними отступами и вертикальным выравниванием ( vertical-align )<br>Таким образом их блочные характеристики отражаются на внешнем строчном контексте | <sup>`<img>`<br>`<button>`<br>`<input>`<br>`<select>`<br>`<textarea>`<br>`<legend>`</sup> |

![](https://github.com/garevna/wiki/blob/master/media/block-model-05.gif?raw=true)

<sup>Обратите внимание, что при изменении значения **`vertical-align`** для элемента **`img`** высота строки изменяется</sup>

<sup>По умолчанию выравнивание происходит по базовой линии текста, в силу чего ниже картинки образуется зазор, что приводит к увеличению высоты строки</sup>

<sup>Если изменить [вертикальное выравнивание](vertical-align) элемента **`img`**, например, так:</sup>

```css
img {
    vertical-align: bottom;
}
```

<sup>то зазор исчезает, и высота контейнера становится равной высоте изображения плюс удвоенная ширина рамки контейнера<br>
( поскольку высота изображения больше высоты строки )</sup>

<sup>Установка отступов **`margin`** и **`padding`** для элементов **`input`** и **`button`** также приводит к изменению высоты строки</sup>

<sup>При этом инлайновые элементы влияют на высоту строки только своим значением **`font-family`** и **`font-size`**</sup>

![](https://github.com/garevna/wiki/blob/master/media/block-model-04.gif?raw=true)

![](https://github.com/garevna/wiki/blob/master/media/block-model-03.gif?raw=true)

______________________________________________________________________________________________


______________________________________________________________________________________________

| ![ico20] Строчные элементы | | | |
|-|-|-|-|
| Немного сложнее со строчными элементами<br>У них работают только боковые `margin`<br>Сверху и снизу внешние отступы не работают<br>Элемент всегда центрируется в строке |<sup>`<a>`<br>`<abbr>`<br>`<acronym>`<br>`<b>`<br>`<bdo>`<br>`<big>`<br>`<br>`<br>`<cite>`<br>`<code>`</sup> | <sup>`<dfn>`<br>`<em>`<br>`<i>`<br>`<kbd>`<br>`<label>`<br>`<map>`<br>`<output>`<br>`<q>`<br>`<samp>`</sup> | <sup>`<small>`<br>`<span>`<br>`<strong>`<br>`<sub>`<br>`<sup>`<br>`<time>`<br>`<tt>`<br>`<var>`</sup> |

```css
a, span, b, strong, em, i, big {
    margin: 10px 20px;
    padding: 10px 20px;
    line-height: 30px;
}
```

![](https://github.com/garevna/wiki/blob/master/media/display-04.gif?raw=true)

У них есть `padding`, и они "работают" в том смысле, что если задать элементу background-color, то он окрасит внутренние отступы, но это не повлияет на положение элемента в строке

```css
a, b {
    margin: 20px;
    padding: 50px;
}
```

![](https://github.com/garevna/wiki/blob/master/media/display-05.gif?raw=true)

____________________________________________________________________________________________________________

## ![ico25] Атрибут `display`

С помощью этого атрибута можно изменить дефолтные настройки отображения элемента

свойство display отвечает за:

* Внешнее поведение элемента — как он взаимодействует с соседями
* Внутреннее поведение элемента — как он влияет на размещение своих потомков




| <sup>display</sup> | <sup>Описание</sup> |
|-|-|
| `inline`       | <sup>строчный</sup> |
| `block`        | <sup>блочный</sup> |
| `inline-block` | <sup>блочно-строчный</sup> |
| `table`        | <sup>таблица</sup> |
| `none`         | <sup>элемент не отображается, его место освобождается</sup> |
| ...            | ... |

![](https://github.com/garevna/wiki/blob/master/media/display-01.gif?raw=true)