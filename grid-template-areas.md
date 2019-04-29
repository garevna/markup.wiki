[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png

# ![ico25] Grid layout

__________________________________________________________________________________________________

## ![ico20] Именованные области сетки

<sup>**grid-template-areas**</sup><br>
<sup>**grid-area</sup>**

Именованные области сетки создаются с помощью атрибута **`grid-template-areas`**

Каждой ячейке сетки ставится в соответствие имя области, которой эта ячейка будет принадлежать

###### grid-template-areas

```css
.grid-container {
    display: grid;
    grid-template-columns: 2fr 3fr 1fr;
    grid-template-rows: 1fr 4fr 1fr;
    grid-template-areas: "top top right"
                        "left middle right"
                        "left bottom bottom"
}
```

В таблице 3 столбца и 3 строки

т.е. в каждой строке будет 3 ячейки

* запись **_"top top right"_** - это перечисление имен областей, к которым относятся ячейки первой строки:

    * первая и вторая ячейки - к области `top`
    * третья  ячейка - к области `right`

* запись **_"left middle right"_** - это перечисление имен областей, к которым относятся ячейки второй строки:

    * первая ячейка - к области `left`
    * вторая ячейка - к области `middle`
    * третья  ячейка - к области `right`

* запись **_"left bottom bottom"_** - это перечисление имен областей, к которым относятся ячейки второй строки:

    * первая ячейка - к области `left`
    * вторая и третья ячейки - к области `bottom`

| | <sup>2fr</sup> | <sup>3fr</sup> | <sup>1fr</sup> |
|:-:|:-:|:-:|:-:|
| <sup>**1fr**</sup> | `top` | `top` | `right` |
| <sup>**8fr**</sup> | `left` | `middle` | `right` |
| <sup>**1fr**</sup> | `left` | `bottom` | `bottom` |

<sup>![warn-25] Область может иметь только прямоугольную форму</sup>

_________________________________________________________________________________________________________

Итак, у нас есть пять именованных областей сетки: `left`, `right`, `top`, `bottom` и `middle`

Теперь займемся "поселением жильцов"

Для размещения элемента в сетке необходимо указать имя области с помощью CSS-атрибута **`grid-area`**

<sup>![warn-25] Если вы разместите два элемента в одной и той же области сетки, они наложатся друг на друга</sup>

###### grid-area

```css
.grid-top-element {
    grid-area: top;
}
```

После этого элемент с классом **`grid-top-element`** займет все ячейки сетки, привязанные к этой области

```css
.grid-right-element {
    grid-area: right;
}

.grid-left-element {
    grid-area: left;
}

.grid-bottom-element {
    grid-area: bottom;
}
```

![](https://github.com/garevna/wiki/blob/master/media/grid-areas.gif?raw=true)

___________________________________________________________________________________________________

#### ![cap-25] 1

Создадим сетку с именованными областями в контейнере **body**, используя атрибут **`grid-template-areas`**:

###### grid-template-areas

```css
body {
  margin: 0;
  font-family: Arial;
  display: grid;
  width: 100vw;
  height: 100vh;
  grid-template-columns: 25vw 1fr;
  grid-template-rows: 10vh 1fr 10vh ;
  grid-template-areas: "head head"
                       "nav  main"
                       "nav  foot";
}
```

Сетка состоит из 2-х колонок и 3-х строк

С помощью атрибута **`grid-template-areas`** мы создали именованные области сетки

Каждой ячейке сетки мы поставили в соответствие имя области, которой эта ячейка будет принадлежать

<table>
  <tr>
    <th rowspan="2"><sup>Строка</sup></th><th colspan="2"><sup>Колонка</sup></th>
  </tr>
  <tr><th><sup>1</sup></th><th><sup>2</sup></th></tr>
  <tr><th><sup>1</sup></th><th>head</th><th>head</th></tr>
  <tr><th><sup>2</sup></th><th>nav</th><th>main</th></tr>
  <tr><th><sup>3</sup></th><th>nav</th><th>foot</th></tr>
</table>

<sup>Обе ячейки 1-ой строки будет занимать элемент, у которого атрибут **`grid-area`** будет иметь значение **_head_**</sup>

<sup>Пусть это будет элемент **header**</sup>

###### header

```css
header {
  grid-area: head;
  background-color: #057;
  color: #dde;
}
```

<sup>Первые ячейки 2-ой и 3-ей строки будет занимать элемент, у которого атрибут **`grid-area`** будет иметь значение **_nav_**</sup>

<sup>Пусть это будет элемент **nav**</sup>

###### nav

```css
nav {
  grid-area: nav;
  background-color: #444;
  color: white;
}
```

<sup>Вторую ячейку 2-ой строки будет занимать элемент, у которого атрибут **`grid-area`** будет иметь значение **_main_**</sup>

<sup>Пусть это будет элемент **main**</sup>

###### main

```css
main {
  grid-area: main;
  background-color: #dde;
}
```

<sup>Вторую ячейку 3-ей строки будет занимать элемент, у которого атрибут **`grid-area`** будет иметь значение **_foot_**</sup>

<sup>Пусть это будет элемент **footer**</sup>

###### footer

```css
footer {
  grid-area: foot;
  background-color: #057;
  color: #dde;
}
```

Теперь определим медиа-правила для различных девайсов

Для девайсов с шириной viewport до 600px определим вертикальный макет:

```css
@media screen and (max-width: 600px) {
  body {
    grid-template-areas: "head"
                         "nav"
                         "main"
                         "foot";
    grid-template-rows: 10vh 8vh 1fr 10vh ;
    grid-template-columns: 100vw;
  }
}
```

<sup>Как видите, в сетке всего 1 колонка, а строк уже 4</sup>

Для девайсов с высотой viewport не более 480px определим горизонтальный макет ( независимо от ширины )

```css
@media screen and (max-height: 480px) {
  body {
    grid-template-areas: "head head"
                         "nav main"
                         "nav foot";
    grid-template-rows: 15vh 70vh 15vh ;
    grid-template-columns: 25vw 75vw;
  }
}
```

Для девайсов, у которых высота не превышает 480px или ширина не превышает 600px, уменьшим внешние отступы и размеры шрифта заголовков:

```css
@media screen and (max-height: 480px), (max-width: 600px) {
  h1, h2, h3 { margin: 1vh 2vw; }
  h1 {
      font-size: 1.4rem;
  }
  h2 {
      font-size: 1.2rem;
  }
  h3 {
      font-size: 1rem;
  }
}
```

Мы получили вот такую сетку:

![](https://github.com/garevna/wiki/blob/master/media/grid-06.gif?raw=true)

___________________________________________________________________________________________________________

Осталось только вставить элементы на страницу:

```html
<body>
  <header>
    <h2>Header</h2>
  </header>
  <nav>
    <h3>Navigation</h3>
  </nav>
  <main>
    <h3>Main</h3>
  </main>
  <footer>
    <h3>Footer</h3>
  </footer>
</body>
```

![](https://github.com/garevna/wiki/raw/master/media/grid-07.gif?raw=true)