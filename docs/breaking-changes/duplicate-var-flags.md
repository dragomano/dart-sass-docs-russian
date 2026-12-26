---
title: Дублирующиеся флаги переменных
icon: lucide/newspaper
---

> Переменные теперь допускают только один флаг `!global` или `!default`.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    $color: red !default !default;
    ```

=== "Sass"

    ```sass
    $color: red !default !default
    ```

```ini title="Ошибка"
Only one !default is allowed per declaration.
  ╷
1 │ $color: red !default !default;
  │                      ^^^^^^^^
  ╵
  - 1:22  root stylesheet
```

</div>

Объявление переменной с одним флагом каждого типа по-прежнему разрешено:

<div class="grid" markdown>

=== "SCSS"

    ```scss
    $color: red !global !default;
    ```

=== "Sass"

    ```sass
    $color: red !global !default
    ```

</div>

## Историческое поведение {#historical-behavior}

До Dart Sass 2.0.0 дополнительные копии одного и того же флага игнорировались. Такое поведение было объявлено устаревшим в Dart Sass 1.62.0.

--8<-- "includes/silence-warnings.md"
