[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png


# ![ico25] [Текст](CSS-text)

## ![ico20] Атрибут overflow 

Мы уже убедились, что контенер для текста может переполняться

<sup>Давайте посмотрим еще раз</sup>

<sup>Создадим два конейнера для текста ( элементы **`p`** )</sup>

<sup>Ограничим их размер шириной 400 и высотой 200 пикселей</sup>

```css
p {
    width: 400px;
    height: 200px;
}
```

<sup>На картинке контейнеры **`p`** обозначены красной рамкой</sup>

<sup>Во втором контейнере есть текст, и, как мы видим, этот текст выходит за границы контейнера ( переполнение )</sup>

<sup>Произошло переполнение ( _overflow_ )</sup>

<sup>Если теперь вставить текст в первый контейнер, и этот текст также будет превышать размер контейнера **`p`**, то произойдет крайне неприятная вещь - текст из первого контейнера наложится на текст второго элемента **`p`**</sup>

| <img src="https://github.com/garevna/wiki/blob/master/media/text-7.gif?raw=true" width="500"/> |
|-|

<sup>Для разрешения таких ситуаций есть CSS-атрибут **`overflow`**</sup>

###### overflow

| <sup>Возможные&nbsp;значения</sup> | <sup></sup> |
|-|-|
| **`visible`** | <sup>Значение по умолчанию<br>Текст может отображаться снаружи контейнера</sup> |
| **`hidden`** | <sup>Текст обрезается, прокрутки нет</sup> |
| **`scroll`** | <sup>Текст обрезается<br>Полосы прокрутки появляются в любом случае, даже если нет необходимости ( текст не переполняет контейнер )</sup> |
| **`auto`** | <sup>Прокрутка появляется только при необходимости, т.е. если текст переполняет контейнер</sup> |

| <img src="https://github.com/garevna/wiki/blob/master/media/text-8.gif?raw=true" width="300"/> |
|-|

__________________________________________

[![cap-25] **Пример в песочнице**](https://jsbin.com/nufiyakumi/edit?html,output)