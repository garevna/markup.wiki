[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png


## ![cap-30] Шаблон «скелета» HTML-страницы

```html 
<!DOCTYPE HTML>
<html lang="ru">
  <head>
     <meta charset="UTF-8">
     <title>Название страницы</title>
     <meta name="description" content="Описание страницы" />
     <link rel="stylesheet" type="text/css" href="путь к файлу css" />
     <link rel="icon" href="путь к файлу, где хранится фавикон-img">
     <script type="text/javascript" src="путь к файлу js"></script>
   </head>

   <body>
       <!-- Шапка страницы ->
       <header class="header">
          <!-- Логотип -->  
          <strong class="logo"><a href="home.html">
            <img src="путь к картинке логотипа" alt="текст логотипа">
          </a></strong>
            <nav>
                ul>li>a
            </nav>
       </header>
       <!-- Контент страницы -->
       <main>
         <section>
             <h1>Заголовок страницы</h1>
             Основная часть
         </section>
       </main>

       <aside>
           Боковая колонка (сайдбар)
       </aside>


       <!-- Нижняя часть страницы -->
       <footer>
           Подвал страницы
        </footer>
  </body>
</html>
```