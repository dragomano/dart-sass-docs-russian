---
title: Слэш как деление
icon: lucide/newspaper
---

> Теперь Sass везде рассматривает `/` как разделитель, а не как оператор деления, за исключением выражений `calc()`.

В чистом CSS `/` всегда был разделителем. Начиная с CSS 1 он использовался в качестве части синтаксиса сокращённой записи [`font`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/font#shorthand_property_order) для разделения `font-size` и `line-height`, а недавно стал важной частью синтаксиса сокращённой записи [`grid`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid) и [нового синтаксиса цветов](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value#syntax). Рассматривать его как разделитель в Sass тоже необходимо для достижения нашей основной цели проектирования — совместимости с CSS.

Списки теперь поддерживают `/` в качестве разделителя так же, как запятые и пробелы.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use "sass:list";

    $list: "do" / "re" / "mi";
    @debug list.nth($list, 2); // "re"
    @debug list.separator($list); // slash
    ```

=== "Sass"

    ```sass
    @use "sass:list"

    $list: "do" / "re" / "mi"
    @debug list.nth($list, 2)  // "re"
    @debug list.separator($list)  // slash
    ```

</div>

Разделитель-слэш связывает слабее пробелов, но сильнее запятых, поэтому, например, `1 2 / 3 4, 5` эквивалентно `((1 2) / (3 4)), 5`.

## Историческое поведение {#historical-behavior}

Исторически Sass использовал сложные эвристики, чтобы определить, считать ли `/` делением или разделителем. Когда два числа разделялись символом `/`, Sass выводил результат через слэш, а не делил их, если только не выполнялось одно из следующих условий:

* Любое из выражений не было числовым литералом (например, переменная или вызов функции).
* Результат сохранялся в переменной или возвращался функцией.
* Операция была заключена в круглые скобки, если только эти скобки не находились снаружи списка, содержащего операцию.
* Результат использовался как часть другой операции (кроме `/`).
* Результат возвращался [вычислением](../values/calculations).

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @debug 15px / 30px; // 15px/30px
    @debug (10px + 5px) / 30px; // 0.5

    $result: 15px / 30px;
    @debug $result; // 0.5

    @function fifteen-divided-by-thirty() {
      @return 15px / 30px;
    }
    @debug fifteen-divided-by-thirty(); // 0.5

    @debug (15px/30px); // 0.5
    @debug (bold 15px/30px sans-serif); // bold 15px/30px sans-serif
    @debug 15px/30px + 1; // 1.5
    ```

=== "Sass"

    ```sass
    @debug 15px / 30px  // 15px/30px
    @debug (10px + 5px) / 30px  // 0.5

    $result: 15px / 30px
    @debug $result  // 0.5

    @function fifteen-divided-by-thirty()
      @return 15px / 30px

    @debug fifteen-divided-by-thirty()  // 0.5

    @debug (15px/30px)  // 0.5
    @debug (bold 15px/30px sans-serif)  // bold 15px/30px sans-serif
    @debug 15px/30px + 1  // 1.5
    ```

</div>

Для значений, не являющихся числами, слэш никогда не интерпретировался как деление, а вместо этого возвращал строку без кавычек.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use "sass:meta";

    $value: auto-flow / 1fr 1fr 1fr;
    @debug $value; // auto-flow/1fr 1fr 1fr
    @debug meta.type-of($value); // string
    ```

=== "Sass"

    ```sass
    @use "sass:meta"

    $value: auto-flow / 1fr 1fr 1fr
    @debug $value  // auto-flow/1fr 1fr 1fr
    @debug meta.type-of($value)  // string
    ```

</div>

Начиная с версии 1.33.0, Dart Sass выдавал предупреждение об устаревании `slash-div` для всех использований `/`, которые рассматривались как операции деления, а не разделители. Этот выпуск также добавил [функцию `math.div()`](../modules/math#div) в качестве нового рекомендуемого способа записи деления в Sass, а также поддержку `slash` как разделителя списка и [функцию `list.slash()`](../modules/list#slash) для создания таких списков до появления литерального синтаксиса. Чтобы писать код, совместимый как с Dart Sass 1.x, так и с Dart Sass 2.x, используйте `math.div()` для деления и `list.slash()` для создания списков с разделителем слэш.

### Автоматическая миграция {#automatic-migration}

Вы можете использовать [мигратор Sass](https://github.com/sass/migrator#readme) для автоматического обновления ваших таблиц стилей для использования `math.div()` и `list.slash()`.

```sh
$ npm install -g sass-migrator
$ sass-migrator division **/*.scss
```

## `list.slash()` {#list-slash}

Начиная с версии 2.0.0, Dart Sass выдаёт предупреждение об устаревании `slash-div` для [функции `list.slash()`](../modules/list#slash). Эта функция больше не нужна, поскольку теперь можно создавать литеральные списки с разделителем слэш. В конечном итоге она будет удалена в Dart Sass 3.0.0.

--8<-- "includes/silence-warnings.md"
