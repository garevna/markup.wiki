[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] [Блочная модель](CSS-block-model)

## ![ico20] Атрибут `float`

В обычном порядке блочные элементы отображаются, начиная с верхнего края окна браузера по направлению к нижнему краю

Свойство **`float`** позволяет перемещать любой элемент, выравнивая его по левому или правому краю веб-страницы или
содержащего его элемента-контейнера

При этом остальные блочные элементы будут его игнорировать, а строчные элементы будут смещаться вправо или влево,
освобождая для него пространство и обтекая его

| <sup>**float:**</sup> | <sup>**comment**</sup> |
|-|-|
| **none**  | <sup>Значение по умолчанию<br>Также отменяет любое перемещение для элемента из группы элементов, для которых уже установлено обтекание</sup> |
| **left**  | <sup>Элемент изымается из нормального потока элементов и позиционируется по левому краю блока-контейнера</sup> |
| **right** | <sup>Элемент позиционируется по правому краю блока-контейнера</sup> |


В [![cap-25] **примере**](https://codepen.io/garevna-the-bashful/pen/pBLgvE?editors=1100) показано обтекание картинки текстом, а заодно еще раз - как работает [**vertical-align**](vertical-align)

_____________________________________________________________________________________

#### ![ico20] [clearfix](https://www.w3schools.com/howto/howto_css_clearfix.asp)

Очистка потока стилями при помощи класса `clearfix` и псевдокласса **`:after`**

```css
.clearfix:after {
    content: "";
    display: table;
    clear: both;
}
```