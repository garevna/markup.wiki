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

_____________________________

## ![ico20] white-space

Если вы вставите в текст несколько пробелов подряд, браузер по умолчанию будет выводить их как один единственный пробел

Это не всегда удобно

Для вывода текста "как есть" можно воспользоваться элементом **`pre`**

Сравним вывод текста в элементе **`pre`** с выводом такого же текста, но с помощью обычного элемента **`p`**

<sub>![warn-25]Для чистоты эксперимента в контейнер `head` нужно вставить meta-тег, управляющий отображением страницы на различных девайсах:</sub>

```html
<meta name="viewport" 
      content="width=device-width, 
      initial-scale=1.0, 
      maximum-scale=1.0, 
      user-scalable=no">
```

Итак, вставим на страницу следующую разметку:

```html
<pre>
    _____________________________________________________

    The word-break property in CSS
        can be used to change
            when line breaks ought to occur
                Normally, line breaks in text
            can only occur in certain spaces,
        like when there is a space or a hyphen


    ______________________________________________________
</pre>

<p>
    _____________________________________________________

    The word-break property in CSS
        can be used to change
            when line breaks ought to occur
                Normally, line breaks in text
            can only occur in certain spaces,
        like when there is a space or a hyphen


    ______________________________________________________
</p>
```

и посмотрим, что у нас получилось:

| <img src="https://github.com/garevna/wiki/blob/master/media/text-4.gif?raw=true" width="500"/> |
|-|

__________

Теперь внесем небольшие изменения в нашу разметку с помощью CSS

добавим стилевой атрибут **`white-space`** со значением **_`pre`_** элементу `p`:

```html
<head>
   <style>
       p {
           white-space: pre;
       }
   </style>
</head>
<body>
   <pre>
    _____________________________________________________

    The word-break property in CSS
        can be used to change
            when line breaks ought to occur
                Normally, line breaks in text
            can only occur in certain spaces,
        like when there is a space or a hyphen


    ______________________________________________________
   </pre>

   <p>
    _____________________________________________________

    The word-break property in CSS
        can be used to change
            when line breaks ought to occur
                Normally, line breaks in text
            can only occur in certain spaces,
        like when there is a space or a hyphen


    ______________________________________________________
   </p>
</body>
```

Теперь элемент **`p`** ведет себя так же, как элемент **`pre`**:

| <img src="https://github.com/garevna/wiki/blob/master/media/text-5.gif?raw=true" width="500"/> |
|-|

_________________________

###### white-space

| <sup>Возможные&nbsp;значения</sup> | <sup></sup> |
|-|-|
| **`normal`** | <sup>Значение по умолчанию<br>Повторяющиеся пробелы и разрывы строк игнорируются, текст переносится по обычным правилам</sup> |
| **`nowrap`** | <sup>Повторяющиеся пробелы и разрывы строк игнорируются, причем разрывы строк подавляются даже тогда, когда текст выходит за границы контейнера</sup> |
| **`pre`** | <sup>Текст выводится "как есть", т.е. выводятся повторяющиеся пробелы и переводы строк, а перевод строки при переполнении ширины контейнера не работает</sup> |
| **`pre-line`** | <sup>Повторяющиеся пробелы игнорируются, текст переносится по обычным правилам, но перевод строки учитывается<br>В старых версиях браузеров поддержка не полная</sup> |
| **`pre-wrap`** | <sup>Аналогично значению `pre` за исключением того, что строка переносится при переполнении ширины контейнера</sup> |

| <img src="https://github.com/garevna/wiki/blob/master/media/text-6.gif?raw=true" width="500"/> |
|-|

________________________________________________________________________________________________________________________

## ![ico20] overflow 

Мы уже убедились, что контенер для текста может переполняться

<sup>Давайте посмотрим еще раз</sup>

<sup>Создадим два конейнера для текста ( элементы **`p`** )</sup>

<sup>Ограничим их размер шириной 400 и высотой 200 пикселей</sup>

```css
p {
    width: 400px;
    height: 200px;
}
```

<sup>На картинке контейнеры **`p`** обозначены красной рамкой</sup>

<sup>Во втором контейнере есть текст, и, как мы видим, этот текст выходит за границы контейнера ( переполнение )</sup>

<sup>Произошло переполнение ( _overflow_ )</sup>

<sup>Если теперь вставить текст в первый контейнер, и этот текст также будет превышать размер контейнера **`p`**, то произойдет крайне неприятная вещь - текст из первого контейнера наложится на текст второго элемента **`p`**</sup>

| <img src="https://github.com/garevna/wiki/blob/master/media/text-7.gif?raw=true" width="500"/> |
|-|

<sup>Для разрешения таких ситуаций есть CSS-атрибут **`overflow`**</sup>

###### overflow

| <sup>Возможные&nbsp;значения</sup> | <sup></sup> |
|-|-|
| **`visible`** | <sup>Значение по умолчанию<br>Текст может отображаться снаружи контейнера</sup> |
| **`hidden`** | <sup>Текст обрезается, прокрутки нет</sup> |
| **`scroll`** | <sup>Текст обрезается<br>Полосы прокрутки появляются в любом случае, даже если нет необходимости ( текст не переполняет контейнер )</sup> |
| **`auto`** | <sup>Прокрутка появляется только при необходимости, т.е. если текст переполняет контейнер</sup> |

| <img src="https://github.com/garevna/wiki/blob/master/media/text-8.gif?raw=true" width="300"/> |
|-|

_____________________________

## ![ico20] text-overflow 

Теперь рассмотрим ситуацию, когда 

_____________________________

## ![ico20] Размер шрифта и высота строки 

###### font-size / line-height

Свойство задаёт расстояние между базовыми линиями строк текста, определяя величину, на которую увеличивается или уменьшается высота блока каждого элемента.

```css
h1 {
    font-size: 16px;
    line-height: 20px;
}
```

_____________________

## ![ico20] text-overflow



_____________________

### ![ico20] Шрифты и единицы измерения
 
Используя различные шрифты для заголовков, абзацев и других элементов, можно задавать определенный стиль письменных сообщений, передавая желаемые эмоции и настроение.

### :mortar_board: Единицы измерения

-   **px** – абсолютные, чёткие, понятные;

-   **em** – относительно размера шрифта;

-   **rem** - задаёт размер относительно размера шрифта элемента \<html\>;

-   **%** – относительно такого же свойства родителя;

-   **vw** – 1% ширины окна;

-   **vh** – 1% высоты окна.
