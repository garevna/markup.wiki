[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] [Блочная модель](CSS-block-model)

____________________________________________________________________________________________________

## ![ico25] Атрибут `display`

С помощью этого атрибута можно изменить дефолтные настройки отображения элемента

[по умолчанию](https://www.w3schools.com/html/html_blocks.asp)

| <sup>блочные</sup> | <sup>блочные</sup> | <sup>строчные</sup> | <sup>строчные</sup> | <sup>блочно-строчные</sup> |
|-|-|-|-|-|
|<sup>`<address>`<br>`<article>`<br>`<aside>`<br>`<blockquote>`<br>`<canvas>`<br>`<dd>`<br>`<div>`<br>`<dl>`<br>`<dt>`<br>`<fieldset>`<br>`<figcaption>`<br>`<figure>`<br>`<footer>`<br>`<form>`<br></sup> | <sup>`<h1>-<h6>`<br>`<header>`<br>`<hr>`<br>`<li>`<br>`<main>`<br>`<nav>`<br>`<ol>`<br>`<p>`<br>`<pre>`<br>`<section>`<br>`<table>`<br>`<tfoot>`<br>`<ul>`<br>`<video>`</sup> | <sup>`<a>`<br>`<abbr>`<br>`<acronym>`<br>`<b>`<br>`<bdo>`<br>`<big>`<br>`<br>`<br>`<cite>`<br>`<code>`<br>`<dfn>`<br>`<em>`<br>`<i>`<br>`<kbd>`<br></sup> | <sup>`<label>`<br>`<map>`<br>`<output>`<br>`<q>`<br>`<samp>`<br>`<small>`<br>`<span>`<br>`<strong>`<br>`<sub>`<br>`<sup>`<br>`<time>`<br>`<tt>`<br>`<var>`</sup> | <sup>`<img>`<br>`<button>`<br>`<input>`<br>`<select>`<br>`<textarea>`</sup> |

Наиболее прозрачным образом ведут себя блочные элементы

Для них работают как внешние, так и внутренние оступы, как сверху, так и снизу, и уж тем более слева и справа

Они по умолчанию растягиваются на всю ширину видимой части окна браузера, хотя им можно установить ширину

Установка ширины не повлияет на их захватническое поведение - они не допустят появления соседей слева или справа

![](https://github.com/garevna/wiki/blob/master/media/display-03.gif?raw=true)

Немного сложнее со строчными элементами

У них работают только боковые `margin`

Сверху и снизу внешние отступы не работают

```css
a, span, b, strong, em, i, big {
    margin: 10px 20px;
    padding: 10px 20px;
    line-height: 30px;
}
```

![](https://github.com/garevna/wiki/blob/master/media/display-04.gif?raw=true)

У них есть `padding`, и они "работают" в том смысле, что если задать элементу background-color, то он окрасит внутренние отступы, но это не повлияет на положение элемента в строке

![](https://github.com/garevna/wiki/blob/master/media/display-05.gif?raw=true)

| <sup>display</sup> | <sup>Описание</sup> |
|-|-|
| `inline`       | <sup>строчный</sup> |
| `block`        | <sup>блочный</sup> |
| `inline-block` | <sup>блочно-строчный</sup> |
| `table`        | <sup>таблица</sup> |
| `none`         | <sup>элемент не отображается, его место освобождается</sup> |
| ...            | ... |

![](https://github.com/garevna/wiki/blob/master/media/display-01.gif?raw=true)