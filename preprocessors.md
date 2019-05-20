[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png
[ico50]: https://github.com/garevna/js-course/blob/master/ico/a-level-50.png

[hw-20]: https://github.com/garevna/js-course/blob/master/ico/briefcase-20.png
[hw-30]: https://github.com/garevna/js-course/blob/master/ico/briefcase-30.png
[hw-40]: https://github.com/garevna/js-course/blob/master/ico/briefcase-40.png

[cap-20]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-25]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-30]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-40]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png

[warn-25]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-30]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-40]: https://github.com/garevna/js-course/blob/master/ico/warning.png

[link-20]: https://github.com/garevna/js-course/blob/master/ico/link-20.png
[link-25]: https://github.com/garevna/js-course/blob/master/ico/link-25.png


# ![ico25] CSS preprocessor

CSS препроцессор - это программа, которая генерирует CSS код из файлов стилей с расширенным синтаксисом

Как правило, расширение происходит путем добавления в синтаксис обычного CSS: 

* примесей 
* вложенных правил
* селекторов наследования

![cap-25] 

```css
body {
    background: #1d1f20;
    padding: 50px;
    overflow: hidden;
    color: #FFF;

    * {
        box-sizing:border-box;
        text-rendering:optimizeLegibility;
        -webkit-font-smoothing:antialiased;
    }
  
    .text-wrap {
        margin: 0;
        position: relative;
        width: 100%;
  
        svg {
            position: absolute;
            width: 100%;
            height: auto;
            font: bold 100px sans-serif;
            text-transform: uppercase;
      
            .img-layer {
                fill: url(#p-img);
            }
      
            .gradient-layer {
                fill: url(#gr-overlay);
            }
        }
    }
}
```

_______________________________________________________________________

* [SASS](https://sass-scss.ru/guide/)
    * [playground](https://www.sassmeister.com/)
* [LESS](http://lesscss.org/)