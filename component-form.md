[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png

# ![ico25] [Компонентная вёрстка](components)

#### ![cap-30] CSS-компонент "Форма"

| <img src="https://github.com/garevna/wiki/blob/master/media/components-5.gif?raw=true" width="700"> |
|-|

Обратите внимание, что модификаторы **_`form-component--email`_**, **_`form-component--password`_** и **_`form-component--name`_** позволяют управлять содержимым формы

Для того, чтобы в форме отображались определенные поля, необходимо включить соответствующие модификаторы:

* **_`form-component--name`_** чтобы в форме отображалось поле **`name`**
* **_`form-component--email`_** чтобы в форме отображалось поле **`email`**
* **_`form-component--password`_** чтобы в форме отображалось поле **`password`**

Добавляя или удаляя модификаторы, можно настраивать форму:

| <img src="https://github.com/garevna/wiki/blob/master/media/components-5-1.gif?raw=true" width="500"> |
|-|

###### html

```html
<form action="#" 
      class="form-component 
             form-component--email 
             form-component--password">
    <div class="form-col form-col-name" before="Enter your name: ">
        <input type="text" placeholder="Name">
    </div>
    <div class="form-col form-col-email" before="Enter your email here: ">
        <input type="email" placeholder="Email">
    </div>
    <div class="form-col form-col-password" before="Do you remember your password? ">
        <input type="password" placeholder="Password">
    </div>
    <button type="submit">Submit</button>
</form>
```

###### CSS

```css
.form-component {
    margin: 10vh 10vw;
    height: max-content;
    border: inset 1px;
    box-sizing: border-box;
    text-align: center;
    font-family: Arial;
    padding: 10%;
    background: #eef;
}

.form-component .form-col {
    width: 80%;
    margin: 2rem 10%;
    display: none;
}

.form-component--name .form-col-name,
.form-component--email .form-col-email,
.form-component--password .form-col-password {
    display: block;
}

.form-component .form-col input {
	  display: inline-block;
	  vertical-align: middle;
	  border: 1px inset;
    padding: 1rem 2rem;
    margin-top: 1rem;
}

.form-component .form-col:before {
    content: attr(before);
    color: #333;
}
.form-component button {
    padding: 1rem 2rem;
    font-size: 1.2rem;
}

@media screen and (max-width:480px) {
    .form-component {
        margin: 10vh 0; 
        padding: 0;
    }
    .form-component .form-col {
        padding: 0;
    }
    .form-component .form-col input {
        max-width: 50vh;
        padding: 0.8rem 0.5rem;
    }
    .form-component button {
        padding: 0.5rem 0.5rem;
        font-size: 1.0rem;
        margin-bottom: 2rem;
    }
}
```