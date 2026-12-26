---
title: "-moz-document"
icon: lucide/newspaper
---

> Раньше в Firefox было правило `@-moz-document`, требовавшее специального разбора. Поскольку [Firefox отказался от поддержки этого правила](https://web.archive.org/web/20200528221656/https://www.fxsitecompat.dev/en-CA/docs/2018/moz-document-support-has-been-dropped-except-for-empty-url-prefix/), Sass также убрал специальный разбор.

`@-moz-document` теперь разбирается так же, как любое другое [обычное at-правило CSS](../at-rules/css/).

## Историческое поведение {#historical-behavior}

Исторически у `@-moz-document` была собственная логика разбора. В большинстве случаев это означало, что он запрещал синтаксис, допустимый для обычных at-правил, но кроме того, он разбирал функцию `domain()` по тем же специальным правилам, что и `url()`.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    @-moz-document domain(http://mozilla.org) {
      .error {
        color: red;
      }
    }
    ```

=== "Sass"

    ```sass
    @-moz-document domain(http://mozilla.org)
      .error
        color: red
    ```

```ini title="Ошибка"
expected ")".
  ╷
2 │   .error {
  │          ^
  ╵
  - 2:10  root stylesheet
```

</div>

Начиная с версии 1.7.2, Dart Sass выдавал предупреждение об устаревании `moz-document` для любого правила `@-moz-document`, кроме тех, что содержали только пустую функцию `url-prefix()`, поскольку она всё ещё используется как CSS-хак для таргетинга Firefox.

--8<-- "includes/silence-warnings.md"
