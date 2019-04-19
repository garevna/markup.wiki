[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png


# ![ico25] [Текст](CSS-text)

## ![ico20] white-space

Если вы вставите в текст несколько пробелов подряд, браузер по умолчанию будет выводить их как один единственный пробел

Это не всегда удобно

Для вывода текста "как есть" можно воспользоваться элементом **`pre`**

Сравним вывод текста в элементе **`pre`** с выводом такого же текста, но с помощью обычного элемента **`p`**

<sub>![warn-25] Для чистоты эксперимента в контейнер `head` нужно вставить meta-тег, управляющий отображением страницы на различных девайсах:</sub>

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