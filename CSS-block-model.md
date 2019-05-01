[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] Блочная модель

| Блочная модель | <sup>Модель описания элемента как прямоугольного блока посредством установки его размеров, границ и отступов</sup> |
|-|-|
| ![](https://github.com/garevna/wiki/blob/master/media/block-model.gif?raw=true) | <sup>Она включает 4 компоненты:<br> границу ( **`border`** ),<br> внешние ( **`margin`** ) и внутренние ( **`padding`** ) отступы,<br> и размеры содержимого элемента<br><br>**`border`** - толщина обводки по краям элемента<br>**`margin`** - пространство между границами элемента и соседних объектов<br>**`padding`** - пространство между границами элемента и его контента ( дочерних элементов ) </sup>|

<sup>Внешние, внутренние отступы и рамка элемента не являются обязательными, по умолчанию их значение равно нулю</sup>

<sup>Тем не менее, некоторые браузеры добавляют этим свойствам положительные значения по умолчанию на основе своих таблиц стилей</sup>

<sup>Очистить стили браузеров для всех элементов можно при помощи универсального селектора:</sup>

```css
* {
    margin: 0;
    padding: 0;
}
```

![warn-25] Фон элемента распространяется на поля **padding** элемента

![warn-25] **padding** не может принимать отрицательных значений

![warn-25] Внешние отступы всегда остаются прозрачными и через них виден фон родительского элемента

![](https://github.com/garevna/wiki/blob/master/media/block-model-01.gif?raw=true)

![warn-25] **margin** может принимать отрицательные значения

![warn-25] Отрицательные значения **margin-top**/**margin-left** смещают элемент вверх / влево

![warn-25] При сдвиге элемента с помощью отрицательных значений **margin** соседние элементы занимают освободившееся пространство


| Значения отступов |  |
|:-|-|
| <sup>**margin-top** - _верхнее_</sup><br/><sup>**margin-right** - _правое_</sup><br/><sup>**margin-bottom** - _нижнее_</sup><br/><sup>**margin-left** - _левое_</sup><br/><br/><sup>**padding-top** - _верхнее_</sup><br/><sup>**padding-right** - _правое_</sup><br/><sup>**padding-bottom** - _нижнее_</sup><br/><sup>**padding-left** - _левое_</sup> | ![](https://github.com/garevna/wiki/blob/master/images/padding.jpg?raw=true) |

![cap-25] 

Отступы задаются по ходу часовой стрелки, начиная сверху:

```css
div {
    margin: 10px 0 20px 30px;
    padding: 10px 20px;
}
```

_____________________________________________________________________________________

### ![ico25] border

Граница, или рамка элемента, задаётся с помощью атрибута **_border_**

Стиль **_border_** задается с помощью атрибутов:

* **border-style**
* **border-width**
* **border-color**

или одной строкой:

```
border: [style] [width] [color];
```

###### [![cap-25] border](https://codepen.io/garevna-the-bashful/pen/KYeRJz?editors=0100)

| <img src="https://github.com/garevna/wiki/blob/master/media/border-1.gif?raw=true" width="800"/> |
|-|


###### ![cap-25] border-radius

Кроме того, можно задавать скругление уголков блока с помощью атрибута **border-radius**

| <img src="https://github.com/garevna/wiki/blob/master/media/border-2.gif?raw=true" width="800"/> |
|-|

