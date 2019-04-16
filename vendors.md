[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png

[opera]: http://garevna.pp.ua/html-css/module-01/images/compatible_opera2020.gif
[mozilla]: http://garevna.pp.ua/html-css/module-01/images/compatible_firefox2020.gif
[seamonkey]: http://garevna.pp.ua/html-css/module-01/images/seamonkey-logo.png
[camino]: http://garevna.pp.ua/html-css/module-01/images/Camino_Logo.gif
[ie]: http://garevna.pp.ua/html-css/module-01/images/compatible_ie2020.gif
[safari]: http://garevna.pp.ua/html-css/module-01/images/compatible_safari2020.gif
[konqueror]: http://garevna.pp.ua/html-css/module-01/images/konqueror.gif
[chrome]: http://garevna.pp.ua/html-css/module-01/images/compatible_chrome2020.gif

## ![ico25] Ведорные префиксы

###### Вендор - производитель

Вендорные префиксы — это приставки к атибуту стиля ( названию CSS свойства ), которые добавляют производители браузеров для нестандартизированных свойств

<sup>Идентификаторы, которые начинаются с `-` или `_`, зарезервированы для CSS расширений браузеров</sup>

#### Вендорные префиксы самых распространенных браузеров:

| <sup>Вендорный префикс</sup> | <sup>Производитель</sup> | <sup>Браузер</sup> | <sup>Браузерный движок</sup> |
|-|-|-|-|
| **`-o-`**, **`-op-`**, **`-xv-`**| <sup>Opera Software</sup> | ![opera] <sup>Opera</sup> | `Presto` |
| **`-moz-`** | <sup>Mozilla</sup> | ![mozilla] <sup>Firefox, </sup>![seamonkey] <sup>SeaMonkey, </sup>![camino] <sup>Camino и др.</sup> | `Gecko` |
| **`-ms-`** | <sup>Microsoft</sup> | ![ie] <sup>Internet Explorer 8</sup> | `Trident` |
| **`-khtml-`** | <sup>KDE</sup> | ![safari] <sup>Safari до версии 3, </sup>![konqueror] <sup>Konqueror и др.</sup> | `KHTML` |
| **`-webkit-`** | <sup>Apple</sup> | ![safari] <sup>Safari 3+, </sup>![chrome] <sup>Google Chrome и др.</sup> |  `WebKit` |

`KHTML послужил основой для WebKit`
______________________________________________________

#### ![cap-25] Пример

```html
<style>
    /* Тень объекта */
    .shadow_box {
      -webkit-box-shadow: inset 2px 2px 3px rgba(0, 0, 0, 0.5);
      -moz-box-shadow: inset 2px 2px 3px rgba(0, 0, 0, 0.5);
      -o-box-shadow: inset 2px 2px 3px rgba(0, 0, 0, 0.5);
      box-shadow: inset 2px 2px 3px rgba(0, 0, 0, 0.5);
    }
    /* Тень текста */
    .shadow_text {
        -webkit-text-shadow: 1px 1px 0px rgba(0, 0, 0, 0.5);
        -moz-text-shadow: 1px1px 0px rgba(0, 0, 0, 0.5);
        -o-text-shadow: 1px 1px 0px rgba(0, 0, 0, 0.5);
        text-shadow: 1px 1px 0px rgba(0, 0, 0, 0.5);
    }
    /* Закругленные уголки */
    .rounded_corners {
        -webkit-border-radius: 5px;
        -moz-border-radius: 5px;
        -o-border-radius: 5px;
        border-radius: 5px;
    }
```