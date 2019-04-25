[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico50]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-50.png

[hw-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-20.png
[hw-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-30.png
[hw-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-40.png

[cap-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png
[cap-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-40.png

[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[warn-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-30.png
[warn-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-40.png

[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[link-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-25.png

[err-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-20.png
[err-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-25.png
[err-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-30.png

[file-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-20.png
[file-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-25.png
[file-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-30.png

[dir-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-20.png
[dir-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-25.png
[dir-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-30.png
[dir-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-40.png

[bash-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-20.png
[bash-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-25.png
[bash-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-30.png
[bash-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-40.png

[git-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-20.png
[git-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-25.png
[git-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-30.png

[wink-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-20.png
[wink-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png
[wink-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-30.png

[point-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-20.png
[point-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-25.png
[point-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-30.png

[ok-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-20.png
[ok-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-25.png
[ok-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-30.png

[super-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-20.png
[super-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-25.png
[super-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-30.png


## ![ico25] Атрибут `transition`

плавный переход элемента в новое состояние

Когда изменяются значения атрибутов стиля, наблюдается непрятный резкий "скачок" при переходе элемента из одного состояния в другое:

![](https://github.com/garevna/wiki/blob/master/media/transition-start-1.gif?raw=true)

Атрибут `transition` позволяет сделать такой переход более плавным:

![](https://github.com/garevna/wiki/blob/master/media/transition-start-2.gif?raw=true)

Для того, чтобы анимировать изменение значений CSS-атрибутов в течение определенного времени, нужно указать:

| <sup>переход</sup> | <sup>анимируемое свойство</sup> | <sup>время анимации</sup> | <sup>задержка начала анимации</sup> | <sup>характер анимации</sup> |
|:-:|:-:|:-:|:-:|:-:|
| transition: | width | 1s | 0.5s | linear |
| transition: | font-size | 0.5s |  | ease |

Когда меняются значения CSS-свойств ?

Это может происходить при использовании псевдоклассов, например - **`:hover`**

Или в результате изменения размеров окна при установленных медиа-правилах **`@media`**

<img src="https://github.com/garevna/wiki/blob/master/media/transition-start-3.gif?raw=true" width="300"/>

<sup>Переходы применяются ко всем элементам, а также к псевдоэлементам `:before` и `:after`</sup>

| property<img width="300"/> | comment |
|-|-|
| <sup>**transition-property**</sup> | <sup>название CSS-атрибута, к которому будет применен эффект перехода<br>Можно указать как один атрибут, так и перечень атрибутов через запятую<br>Если указать значение **`all`**, то эффект перехода будет применяться ко всем атрибутам стиля элемента</sup> |
| **<sup>transition-duration</sup>** | <sup>интервал времени ( сек ), в течение которого будет присходить переход<br>Если разные свойства имеют разные значения для перехода, они указываются через запятую<br>Если продолжительность перехода не указана, то анимация при смене значений свойств происходить не будет</sup> |
| **<sup>transition-timing-function</sup>** | <sup>Свойство задаёт способ анимации перехода:<br>плавная анимация ( **`ease`** )<br>плавное начало ( **`ease-in`** )<br> плавное окончание ( **`ease-out`** )<br>плавное начало и плавное окончание ( **`ease-in-out`** )<br>линейная анимация перехода ( **`linear`** )<br>анимация перехода, описываемая функцией Безье ( **`cubic-bezier`** )<br>Если определять переходы для нескольких атрибутов стиля, можно задавать различные способы анимации для каждого из них</sup> |
| **<sup>transition-delay</sup>** | <sup>Задержка перехода ( опционально )<br>Можно "отсрочить" начало перехода на заданное число секунд</sup> |


#### ![cap-25] 1

```css
.animated {
    width: 100px;
    height: 100px;
    background: green;
    transition-property: width;
    transition-duration: 0.5s;
    transition-delay: 0.2s;
    transition-timing-function: ease-in-out;
}
.animated:hover {
    width: 200px;
}
```

Все это можно объединить в одном атрибуте **transition**:

```css
.animated {
    transition: width 0.5s 0.2s ease-in-out;
}
.animated:hover {
    width: 200px;
}
```

________________________________________________________________________________________

#### ![cap-30] 2

![](https://github.com/garevna/wiki/blob/master/media/transition-2.gif?raw=true)

```css
body { background: #000; }
.animated {
    position: fixed;
    top: calc(100vmin - 150px);
    left: calc(80vmin - 50px);
    width: 16vmin;
    height: 16vmin;
    border-radius: 50%;
    background: blue;
    transition: all 3s 0.2s cubic-bezier(1.0, -0.5, 0.5, 1.0);
}
body:hover .animated {
    transform: translate(-50vw, -70vh) scale(0.5);
}
```

________________________________________________________________________________________

#### ![cap-30] 3

![](https://github.com/garevna/wiki/blob/master/media/transition-1.gif?raw=true)

```css
:root {
    --transition-duration: 3s;
    --trasition-delay: 0s;
    --bezier--positive: cubic-bezier(1.0, 0.8, 0.0, 0.9);
    --bezier--negative: cubic-bezier(1.0, -0.5, 0.4, 1.5);
    --width: max-content;
    --height: max-content;
    font-family: Arial;
    background: black;
}
.animated {
    position: relative;
    width: var(--width);
    height: var(--height);
    margin: 3rem;
    white-space: nowrap;
    border: solid 1px;
    padding: 1rem 2rem;
    transition-property: all;
    transition-duration: var(--transition-duration);
    transition-delay: var(--trasition-delay);
    -webkit-font-smoothing: antialiased;
}
.container:hover .animated {
    transform: translate(70vw, 0);
}
.bezier-positive {
    color: yellow;
    transition-timing-function: var(--bezier--positive);
}
.bezier-negative {
    color: magenta;
    transition-timing-function: var(--bezier--negative);
}
.linear {
    color: cyan;
    transition-timing-function: linear;
}
.ease-in-out {
    color: green;
    transition-timing-function: ease-in-out;
}
.ease-out {
    color: red;
    transition-timing-function: ease-out;
}
.ease-in {
    color: orange;
    transition-timing-function: ease-in;
}
.ease {
    color: lightblue;
    transition-timing-function: ease-in;
}
```

```html
<div class="container">
    <div class="animated ease">Ease</div>
    <div class="animated ease-in">Ease In</div>
    <div class="animated ease-out">Ease Out</div>
    <div class="animated ease-in-out">Ease In Out</div>
    <div class="animated linear">Linear</div>
    <div class="animated custom">cubic-bezier</div>
    <div class="animated negative">cubic-bezier negative</div>
</div>
```