[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[wink-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-30.png
[super-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-30.png

# ![ico25] [Блочная модель](CSS-block-model)


## ![ico25] Фон элемента

Каждый элемент имеет **`background`** ( фоновый слой ), который может быть прозрачным (по умолчанию), цветной заливкой и изображением

В качестве изображения может выступать градиент или картинка

Для одного элемента можно задать несколько фоновых изображений


| &nbsp;&nbsp;&nbsp;&nbsp;**Название&nbsp;атрибута**&nbsp;&nbsp;&nbsp;&nbsp; | **comment** |
|-|-|
| **`background-color`**    | <sup>устанавливает цветную заливку для любого HTML-элемента. Для блочных элементов цвет фона распространяется на всю ширину и высоту блока элемента, для строчных — только на область их содержимого</sup> |
| **`background-image`**    | <sup>устанавливает изображение в качестве фона для элемента. Фоновым изображением может быть картинка или градиент</sup> |
| **`background-repeat`**   | <sup>определяет, каким образом будет повторяться фоновый рисунок</sup> |
| **`background-position`** | <sup>управляет точным расположением фонового изображения. Можно определить начальную позицию фонового изображения в виде горизонтальной и вертикальной координат посредством ключевых слов, точных абсолютных и процентных значений</sup> |
| **`background-size`**     | <sup>позволяет масштабировать фоновое изображение по вертикали и горизонтали ( **`background-image`** ). Оно описывает, как изображение будет растягиваться и обрезаться, чтобы полностью закрыть собой фоновую область. С помощью этого свойства изображение также можно уменьшать по ширине и по высоте</sup> |
| **`background-attachment`** | |

#### ![cap-25] image

###### CSS

```css
body { margin: 0; }
div {
    width: 50vw;
    height: 50vh;
    margin: 5vh 25vw;
}
.back-picture {
    background-image: url(https://ichef.bbci.co.uk/news/976/cpsprodpb/1C41/production/_104133270_78bd83b4-ec17-4ce1-be30-07dc58cc0f6d.jpg);
    background-repeat: no-repeat;
    background-size: contain;
    background-position: center center;
}
```

###### html

```html
<body>
    <div class="back-picture"></div>
</body>
```

###### Result

![](https://github.com/garevna/wiki/blob/master/media/background-1.gif?raw=true)
___________________________________________________________________________________

#### ![cap-25] textures

###### CSS

```css
body {
    margin: 0;
    background-image: url(https://s3-production.bobvila.com/articles/wp-content/uploads/2016/10/popcorn-ceiling1.jpg);
    background-repeat: repeat;
    background-size: 30%;
}
div {
    width: 50vw;
    height: 50vh;
    margin: 5vh 25vw;
}
.back-picture {
    background-image: url(https://www.tripwiremagazine.com/wp-content/uploads/2014/02/ice-textures-featured.jpg);
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center center;
}
```

###### html

```html
<body>
    <div class="back-picture"></div>
</body>
```

###### Result

![](https://github.com/garevna/wiki/blob/master/media/background-2.gif?raw=true)
___________________________________________________________________________________

### ![ico20] gradient

###### CSS

<table><tr><td width="150"></td><td>

<sup>Для старых браузеров, не поддерживающих градиент, ставьте обычную заливку</sup>

```css
body {
    background: #059;
}
```

<sup>**Если вы очень любите вендорные префиксы**</sup>

<sup>хотите уважить старые версии мозиллы ( до 15-ой включительно ) - пожал-ста:</sup>

```css
body {
    background: -moz-linear-gradient(top, #059 0%, #5bf 40%, #f90 100%);
```

<sup>для Chrome с 10-го по 25-ый и Safari с 5-го по 6-ой</sup>

```css
body {
    background: -webkit-linear-gradient(top, #059 0%, #5bf 40%, #f90 100%);
```

<sup>и совсем уже извращенцам - для очень древних ишаков ( с 6-го по 9-ый )</sup>

```css
body {
    filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#059', endColorstr='#f90', GradientType=0 );
}
```

![super-30] <sup>**Нормально**: для ишака 10+, мозиллы 16+, Chrome 26+, Opera 12+, Safari 7+</sup>

```css
body {
    background: linear-gradient(to bottom, #059 0%,#5bf 40%, #f90 100%);
}
```

<sup>Теперь посмотрите в окошко, и увидите результат</sup> ![wink-30]

</td></tr></table>

Советую воспользоваться услугами [![link-20] генератора градиента](http://www.colorzilla.com/gradient-editor/)

___________________________________________________

#### ![cap-25] gradient

Сначала зададим градиентную заливку для страницы:

```css
body {
    background: linear-gradient(to bottom, #059 0%, #5bf 40%, #f80 100%);
    font-family: Arial;
    font-size: 16px;
    margin: 0;
}
```

Теперь сделаем класс для текста с фоновой картинкой:

```css
.text {
   font-size: 15em;
   font-weight: bold;
   text-align: center;
   background: url(http://metagrid2.sv.vt.edu/~chris582/textures/crystal.jpg);
   background-repeat: no-repeat;
   background-size: 100%;
   background-attachment: fixed;
   -webkit-text-fill-color: transparent;
   -webkit-background-clip: text;
}
```

Опишем круглую фигуру, расположенную горизонтально по центру:

```css
figure {
    width: 200px;
    height: 200px;
    margin-left: calc(50% - 100px);
    border-radius: 50%;
    box-sizing: border-box;
}
```

<sup>Здесь мы использовали функцию **`calc`**</sup>

<sup>`50%` - это половина ширины viewport</sup>

<sup>`100px` - это половина ширины фигуры</sup>

Теперь опишем класс элемента с фоновой картинкой:

```css
.ellipse {
    background-image: url(https://i.pinimg.com/originals/bf/fe/de/bffede1d81ebe6ddb2eb3033dc86ac68.gif);
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center center;
    background-attachment: fixed;
}
```

Осталось вставить соответствующие элементы в документ:

###### html

```html
<body>
    <div class="text">SPACE</div>
    <figure class="ellipse"></figure>
</body>
```

###### Result

![](https://github.com/garevna/wiki/blob/master/media/background-3.gif?raw=true)

Обратите внимание, что фон внутри текста и внутри фигуры прокручивается при скроллинге страницы

Это происходит потому, что для атрибута **`background-attachment`** установлено значение **_`fixed`_**

т.е. элементы прокручиваются, а фон - нет

Если для атрибута **`background-attachment`** установить значение **_`local`_**, то при прокрутке страницы фон внутри элемента будет прокручиваться вместе с элементом

[![cap-25] **Пример**](https://codepen.io/garevna-the-bashful/pen/zXWPWK)

___________________________________________________________________________________

#### Еще примеры

* [![cap-25] Multiply Background](https://jsbin.com/lezecaq/edit?html,output)
* [![cap-25] Text  Background](https://codepen.io/garevna-the-bashful/pen/bJrrMQ?editors=1100)

