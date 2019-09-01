## Выравнивание блока по центру экрана

### 1

~~~html
<body>
    <div class="box"></div>
</body>
~~~

~~~css
.box {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: #000;
    color: #fff;
    width: 300px;
    height: 200px;
}
~~~