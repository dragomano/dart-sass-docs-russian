---
title: Имена функций
icon: lucide/newspaper
---

> Это небольшое критическое изменение запрещает определять пользовательские функции, имена которых совпадают с именами обычных CSS-функций, имеющих специальный синтаксис, — даже если они написаны не в нижнем регистре. Также убирается специальный разбор вызовов функций, для которых он был не нужен.

### Имена пользовательских функций {#user-defined-function-names}

Пользователи больше не могут определять функции с именами `url`, `expression` или `element` без учёта регистра. Эти имена функций имеют специальный разбор в CSS, из-за чего их очень сложно вызывать как функции Sass.

!!! info "Информация"

    В рамках этого изменения были сняты некоторые другие ограничения на допустимые имена функций. Функции с вендорными префиксами, имена которых заканчиваются на `-url`, `-expression`, `-and`, `-or` и `-not`, больше не будут вызывать ошибок.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    @function URL($path) {
      @return url(https://example.org/#{$path});
    }
    ```

=== "Sass"

    ```sass
    @function URL($path)
      @return url(https://example.org/#{$path})
    ```

```ini title="Ошибка"
Invalid function name.
  ╷
1 │ @function URL($path) {
  │           ^^^
  ╵
  - 1:11  root stylesheet
```

</div>

### Вызовы функций {#function-calls}

Вендорно-префиксные версии функции `expression()` или функций `progid:...()` больше не имеют специального разбора. Ни один браузер никогда фактически не реализовывал вендорно-префиксные версии этих функций, поэтому наличие специального разбора для них не нужно. Вендорно-префиксные функции `expression()`, такие как `-foo-expression()`, теперь разбираются как обычные функции Sass:

<div class="grid" markdown>

=== "SCSS"

    ```scss
    div {
      width: -foo-expression(1px + 1px);
    }
    ```

=== "Sass"

    ```sass
    div
      width: -foo-expression(1px + 1px)
    ```

```css title="CSS"
div {
  width: -foo-expression(2px);
}
```

</div>

...и вендорно-префиксные функции `progid:...()`, такие как `-foo-progid:bar()`, являются синтаксическими ошибками, потому что это в общем случае невалидный синтаксис CSS.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    div {
      filter: -foo-progid:DXImageTransform.Microsoft.gradient(
        startColorstr='#000000',
        endColorstr='#FFFFFF'
      );
    }
    ```

=== "Sass"

    ```sass
    div
      filter: -foo-progid:DXImageTransform.Microsoft.gradient(
        startColorstr='#000000',
        endColorstr='#FFFFFF'
      )
    ```

```ini title="Ошибка"
expected ";".
  ╷
2 │   filter: -foo-progid:DXImageTransform.Microsoft.gradient(
  │                      ^
  ╵
  - 2:22  root stylesheet
```

</div>

## Историческое поведение {#historical-behavior}

### Имена пользовательских функций {#user-defined-function-names-1}

Функции с полностью строчными именами `url`, `expression` или `element` всегда были запрещены, но если хотя бы одна буква была заглавной, они были разрешены. Однако имена функций в CSS нечувствительны к регистру, поэтому Sass разбирал *вызовы* версий этих функций в верхнем регистре как специальный синтаксис, а не как вызовы функций Sass. Это означало, что функции, определённые с такими именами, могли (почти) никогда не вызываться. Определение функций с версиями этих имён в верхнем регистре было объявлено устаревшим в Dart Sass 1.98.0.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @function URL($path) {
      @return url(https://example.org/#{$path});
    }

    body {
      // Обратите внимание, что это НЕ вызывает функцию.
      background-image: URL(fuzzycat.png);
    }
    ```

=== "Sass"

    ```sass
    @function URL($path)
      @return url(https://example.org/#{$path})


    body
      // Обратите внимание, что это НЕ вызывает функцию.
      background-image: URL(fuzzycat.png)
    ```

```css title="CSS"
body {
  background-image: URL(fuzzycat.png);
}
```

</div>

### Вызовы функций {#function-calls-1}

Вендорно-префиксные функции `expression()` и `progid:...` ранее рассматривались как функции со специальным синтаксисом, содержимое которых вообще не интерпретировалось Sass.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    div {
      width: -foo-expression(1px + 1px);
      filter: -foo-progid:DXImageTransform.Microsoft.gradient(
        startColorstr='#000000',
        endColorstr='#FFFFFF'
      );
    }
    ```

=== "Sass"

    ```sass
    div
      width: -foo-expression(1px + 1px)
      filter: -foo-progid:DXImageTransform.Microsoft.gradient(
        startColorstr='#000000',
        endColorstr='#FFFFFF'
      )
    ```

```css title="CSS"
div {
  width: -foo-expression(1px + 1px);
  filter: -foo-progid:DXImageTransform.Microsoft.gradient(startColorstr='#000000', endColorstr='#FFFFFF');
}
```

</div>

--8<-- "includes/silence-warnings.md"
