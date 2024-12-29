[cap-25]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png
[warn-25]: https://github.com/garevna/js-course/blob/master/ico/warning.png


# :mortar_board: Текст

## :mortar_board: text-overflow 

Теперь рассмотрим ситуацию, когда отображается только часть текста, а то, что выходит за пределы контейнера, обрезается

Для того, чтобы текст, выходящий за границу контенера, не отображался, устанавливаем значения свойств:
* _`white-space: nowrap`_
* _`overflow: hidden`_

Теперь используем свойство **`text-overflow`**:

###### CSS

```css
p {
    max-width: 50%;
    white-space: nowrap;
    overflow: hidden;
}
p:hover {
    white-space: pre-wrap;
}
.dots {
    text-overflow: ellipsis;
}
.clip {
    text-overflow: clip;
}
```

###### html

```html
<body>
<h4>text-overflow: ellipsis</h4>
<p class="ellipsis">
    The word-break property in CSS can be used to change when line breaks ought to occur.
    Normally, line breaks in text can only occur in certain spaces,
    like when there is a space or a hyphen
</p>

<h4>text-overflow: clip</h4>
<p class="clip">
    The word-break property in CSS can be used to change when line breaks ought to occur. 
    Normally, line breaks in text can only occur in certain spaces, 
    like when there is a space or a hyphen
</p>
</body>
```

| <img src="https://github.com/garevna/wiki/blob/master/media/text-9.gif?raw=true" width="400"/> |
|-|