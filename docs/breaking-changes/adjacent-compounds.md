---
title: Смежные составные селекторы
icon: lucide/newspaper
---

> Начиная с Dart Sass 2.3.0, нельзя записывать два [составных селектора](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Selector_structure#compound_selector) подряд без пробела между ними, например `[id]a`: это приводит к ошибке.

Селекторы, записанные таким образом, не допускаются в CSS, потому что неясно, подразумевалось ли, что они должны быть эквивалентны (например) `a[id]` или `[id] a`. Теперь Sass тоже запрещает их: между составными селекторами должен быть пробел (или явный комбинатор, такой как `+` или `~`), иначе Sass выдаст ошибку парсинга.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    [id]a {
      color: red;
    }
    ```

=== "Sass"

    ```sass
    [id]a
      color: red
    ```

```ini title="Ошибка"
Adjacent compound selectors must be separated by whitespace.

[id] a

More info: https://sass-lang.com/d/adjacent-compounds
  ╷
1 │ [id]a {
  │ ^^^^^
  ╵
  - 1:1  root stylesheet
```

</div>

!!! warning "Предупреждение"

    Это изменение было объявлено в составе Dart Sass 2.0.0, и предполагалось, что оно войдёт в этот выпуск, но из-за недосмотра было отложено до версии 2.3.0, вышедшей позже на той же неделе.

## Историческое поведение {#historical-behavior}

В старых версиях Sass смежные составные селекторы разбирались так, как будто между ними был пробел (то есть `[id]a` разбирался так же, как `[id] a`). Такое поведение было объявлено устаревшим в Dart Sass 1.100.0.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    article [id]a {
      color: red;
    }
    ```

=== "Sass"

    ```sass
    article [id]a
      color: red
    ```

```css title="CSS"
article [id] a {
  color: red;
}
```

</div>

--8<-- "includes/silence-warnings.md"
