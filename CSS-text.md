[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png


# ![ico25] Текст

<sup>При работе с текстом нужно знать о строчных и блочных элементах, о чем подробнее речь пойдет [далее](CSS-block-model)</sup>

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

| <img src="https://github.com/garevna/wiki/blob/master/media/text-10.gif?raw=true" width="480"/> |
|-|

_____________________________________________________________________________________________

## ![ico20] Шрифты

### [![link-20] Google Fonts](https://fonts.google.com/)

##### Show fonts

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-1.gif?raw=true" width="550"/> |
|-|

##### Select fonts

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-2.gif?raw=true" width="550"/> |
|-|

_____________________________________________________________________

#### ![ico20] Google Fonts

```html
<html>
  <head>
    <link href="https://fonts.googleapis.com/css?family=Cute+Font|Montserrat|Roboto" 
          rel="stylesheet">
    <style>
        body {
            font-family: Roboto;
            font-size:16px;
        }
        h1 {
            font-family: "Cute Font";
            font-size: 3em;
        }
        h2 {
            font-family: Montserrat;
            font-size: 1.5em;
        }
    </style>
  </head>
  <body>
    <h1>Google Fonts</h1>
    <h2>Google Fonts</h2>
    <p>Google Fonts Google Fonts Google Fonts 
       Google Fonts Google Fonts Google Fonts 
       Google Fonts Google Fonts Google Fonts
    </p>
  </body>
</html>
```

| <img src="http://icecream.me/uploads/b69291f1d9a1dd84aafa34dd61e5c9a1.png" width="500" /> |
|-|

____________________________________________________________________________________________

### ![ico20] Font Awesome

Подлинкуем [Font Awesome](https://fontawesome.com/v4.7.0/icons/) к странице:

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-3.gif?raw=true" width="800" /> |
|-|

![cap-25] Теперь разметка страницы будет такой:

```html
<html>
  <head>
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.1/css/all.css" 
          integrity="sha384-50oBUHEmvpQ+1lW4y57PTFmhCaXp0ML5d60M1M7uH2+nqUivzIebhndOJK28anvf" 
          crossorigin="anonymous">

    <style>
        html {
            font-family: Arial;
            font-size:16px;
            line-height: 32px;
            color: #555;
        }
        body {
            padding: 20px;
        }
        h1 {
            font-size: 2em;
            color: #079;
        }
        h2 {
            font-size: 1.5em;
            color: #d70;
        }
        .ico { font-size: 1.5rem; color: #fa0; }
    </style>
  </head>
  <body>
    <h1> Font Awesome</h1>
    
    <h2> Icons</h2>
    
    <p> Font Awesome's CDN is the quickest and easiest way to get Font Awesome on your website</p>
    <p> Start placing icons in your HTML's &lt;body&gt;</p>
    <p> Find the right icon and learn how to add it onto your page</p>
  </body>
</html>
```

Осталось только вставить [**иконки**](https://fontawesome.com/icons?d=gallery):

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-4.gif?raw=true" width="800" /> |
|-|

______________________________________________________________________________________________

### ![ico20] @font-face

Файлы шрифтов имеют несколько форматов:

* **ttf**
* **otf**
* **woff**
* **eot**
* **svg**
...

<sup>Браузеры иногда не поддерживают некоторые форматы файлов шрифтов, поэтому для гарантии правильного отображения шрифта лучше подключить несколько различных типов файлов</sup>

Медиа-правило **`@font-face`** описывает загружаемый шрифт

![cap-25] 

Предположим, что на сервере есть папка **_`/css/fonts/`_**, в которой хранятся файлы шрифтов, и там есть файлы `Comic Sans MS.ttf`, `Comic Sans MS.eot`, `Comic Sans MS.otf`, `Comic Sans MS.woff` и `Comic Sans MS.svg`

Тогда можно подключить шрифт **Comic Sans MS** следующим образом:
 
```css
@font-face {
    font-family: 'Comic Sans MS';
    src: url("/css/fonts/Comic Sans MS.ttf");
    src: local('Comic Sans MS'), local('Comic Sans-MS'),
         url("/css/fonts/Comic Sans MS.eot") format("embedded-opentype"),
         url("/css/fonts/Comic Sans MS.otf") format("opentype"),
         url("/css/fonts/Comic Sans MS.woff") format("woff"),
         url("/css/fonts/Comic Sans MS.svg");
}
```

###### src

Определяет ресурс, где хранится шрифт

<sup>Это может быть URL-адрес расположения удаленного файла шрифта или имя шрифта на компьютере пользователя</sup>

###### local() | url()

* Если в правиле была объявлена функция **_`local()`_** с названием шрифта, то будет производиться поиск на компьютере пользователя, и в случае обнаружения будет использован этот шрифт
* В противном случае будет скачан и использован шрифт, указанный в функции **_`url()`_**
 
<sup>Одновременное использование **_`url()`_** и **_`local()`_** в правиле **`@font-face`** позволяет использовать локальный шрифт, если он доступен, или скачать копию шрифта, если на компьютере пользователя его не окажется</sup>

###### format()

Чтобы дать браузеру возможность выбрать наиболее подходящий формат шрифта, его можно указать при объявлении внутри функции **_`format()`_**

Доступными являются следующие форматы: `woff`, `woff2`, `truetype`, `opentype`, `embedded-opentype` и `svg`


______________________________________________________________________________________________

#### [Единицы измерения](CSS-block-model#units)

