[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png


# ![ico25] Текст

При работе с текстом нужно знать о строчных и блочных элементах, о чем подробнее речь пойдет [далее](CSS-block-model)

В качестве контейнеров для текста обычно выступают следующие элементы:

* `p` - параграф ( абзац текста )
* `h1` | `h2` | `h3` | `h4` | `h5` | `h6` - заголовки

Эти элементы по умолчанию занимают всю ширину страницы


```html
<body>
   <h1>Header</h1>
   <h2>Sub-header</h2>
   <p>The word-break property in CSS can be used to change when line breaks ought to occur. 
      Normally, line breaks in text can only occur in certain spaces, 
      like when there is a space or a hyphen</p>
</body>
``` 

| <img src="https://github.com/garevna/wiki/blob/master/media/text-1.gif?raw=true" width="400"/> |
|-|

Однако мы можем установить ширину этих элементов с помощью CSS:

```html
<head>
    <style>
        h1, h2 { width: 200px; }
        p { width: 300px; }
    </style>
</head>
<body>
   <h1>Header</h1>
   <h2>Sub-header</h2>
   <p>The word-break property in CSS can be used to change when line breaks ought to occur. 
      Normally, line breaks in text can only occur in certain spaces, 
      like when there is a space or a hyphen</p>
</body>
```

| <img src="https://github.com/garevna/wiki/blob/master/media/text-2.gif?raw=true" width="400"/> |
|-|


Эти элементы называют **_блочными_**, поскольку по умолчанию они не позволяют другим элементам располагаться справа или слева - только сверху или снизу

<sup>Как видите, даже когда размер блочного элемента значительно меньше ширины страницы, он все равно находится в гордом одиночестве, и пространство слева от него остается пустым</sup>

___________________________________________________________________________________________________

## ![ico20] Горизонтальное выравнивание 

###### text-align

Свойство выравнивает строки текста внутри блока по ширине относительно его границ.

```html
<head>
    <style>
        h1 { text-align: center; }
        h2 { text-align: right; }
        h3 { text-align: left; }
        p { text-align: justify; }
    </style>
</head>
<body>
    <h1>Заголовок первого уровня</h1>
    <h2>Заголовок второго уровня</h2>
    <h3>Заголовок третьего уровня</h3>
   <p>The word-break property in CSS can be used to change when line breaks ought to occur.
      Normally, line breaks in text can only occur in certain spaces, 
      like when there is a space or a hyphen</p>
</body>
```

| <img src="https://github.com/garevna/wiki/blob/master/media/text-3.gif?raw=true" width="400"/> |
|-|

________________________

###### [**Вертикальное выравнивание**](vertical-align) мы будем подробнее изучать далее 

________________________________________________________________________________________________________________________

## ![ico20] Размер шрифта и высота строки 

###### font-size / line-height

Свойство задаёт расстояние между базовыми линиями строк текста, определяя величину, на которую увеличивается или уменьшается высота блока каждого элемента.

```css
h1 {
    font-size: 16px;
    line-height: 20px;
}
```

_____________________________________________________________________________________________

### ![ico20] Шрифты и единицы измерения
 

###### Единицы измерения

-   **px** – абсолютные, чёткие, понятные

-   **em** – относительно размера шрифта

-   **rem** - размер относительно размера шрифта элемента \<html\>

-   **%** – относительно такого же свойства родителя

-   **vw** – 1% ширины окна

-   **vh** – 1% высоты окна
