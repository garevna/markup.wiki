[opera]: http://garevna.pp.ua/html-css/module-01/images/compatible_opera2020.gif
[mozilla]: http://garevna.pp.ua/html-css/module-01/images/compatible_firefox2020.gif
[seamonkey]: http://garevna.pp.ua/html-css/module-01/images/seamonkey-logo.png
[camino]: http://garevna.pp.ua/html-css/module-01/images/Camino_Logo.gif
[ie]: http://garevna.pp.ua/html-css/module-01/images/compatible_ie2020.gif
[safari]: http://garevna.pp.ua/html-css/module-01/images/compatible_safari2020.gif
[konqueror]: http://garevna.pp.ua/html-css/module-01/images/konqueror.gif
[chrome]: http://garevna.pp.ua/html-css/module-01/images/compatible_chrome2020.gif

## Ведорные префиксы

**Вендор** - производитель

Вендорные префиксы — это приставки к атибуту стиля (названию CSS свойства), которые добавляют производители браузеров для нестандартизированных свойств

Идентификаторы, которые начинаются с `-` или `_`, зарезервированы для CSS расширений браузеров

#### Вендорные префиксы самых распространенных браузеров:

| Вендорный префикс | Производитель | Браузер | Браузерный движок |
|-|-|-|-|
| -o-, -op-, -xv-| Opera Software | ![opera] Opera | Presto |
| -moz- | Mozilla | ![mozilla] Firefox, ![seamonkey] SeaMonkey, ![camino] Camino и др. | Gecko |
| -ms- | Microsoft | ![ie] Internet Explorer 8 | Trident |
| -khtml- | KDE | ![safari] Safari до версии 3, ![konqueror] Konqueror и др. | KHTML |
| -webkit- | Apple | ![safari] Safari 3+, ![chrome] Google Chrome и др. |  WebKit |

`KHTML послужил основой для WebKit`
______________________________________________________

:coffee: Пример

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