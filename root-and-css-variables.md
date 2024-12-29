[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png

## :mortar_board: Псевдокласс `:root`

соответствует корневому элементу дерева документа ( `<html>` )

однако его приоритет ( _specificity_ ) выше, чем у селектора `html`

<sup>Это означает, что в случае конфликта значений CSS-атрибутов "победит" то, что объявлено в **`:root`**</sup>

#### ![cap-25]

```css
:root {
    background-color: yellow;
}
html {
    background-color: green;
}
```

<sup>Цвет подложки будет желтый</sup>

____________________________________________________________________________________

## :mortar_board: CSS variables

#### ![cap-25] 1

Глобальные CSS-переменные можно объявить в **`:root`**:

```css
:root {
    --dark-fone: black;
    --light-fone: white;
    --dark-text: #ccc;
    --light-text: #333;
}
```

Теперь их можно использовать в атрибутах стиля:

```css
.dark {
    background-color: var(--dark-fone);
    color: var(--dark-text);
}
.light {
    background-color: var(--light-fone);
    color: var(--light-text);
}
pre {
    padding: 10px 20px;
}
```

Можно помотреть результат на странице:

```html
<pre class="light">Have a nice day!</pre>
<pre class="dark">Good night!</pre>
```

________________

Однако CSS-переменные можно сделать и локальными:

#### ![cap-25] 2

```css
.dark {
    background-color: var(--dark-fone);
    color: var(--dark-text);
}
    
.light {
    background-color: var(--light-fone);
    color: var(--light-text);
}
    
pre {
    padding: 10px 20px;
    --dark-fone: black;
    --light-fone: white;
    --dark-text: #ccc;
    --light-text: #333;
}
```

Теперь они будут действовать только в элементе `<pre>`:

```html
<div class="light">Have a nice day!</div>
<div class="dark">Good night!</div>

<pre class="light">Have a nice day!</pre>
<pre class="dark">Good night!</pre>
```

