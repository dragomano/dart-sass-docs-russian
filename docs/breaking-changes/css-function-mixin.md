---
title: Функции и миксины, начинающиеся с --
icon: lucide/newspaper
---

> Имена функций и миксинов, начинающиеся с `--`, запрещены.

В общем случае Sass разрешает использовать любой допустимый CSS-идентификатор для любого определения Sass. Это включает идентификаторы, начинающиеся с `--`, которые пользователи чаще всего знают в контексте [пользовательских свойств CSS](https://www.w3.org/TR/css-variables-1/). Однако рабочая группа CSS [добавила встроенную поддержку](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Custom_functions_and_mixins) функций и миксинов в сам CSS с помощью at-правил `@mixin` и `@function`, как в Sass. (Нам лестно быть таким источником вдохновения!)

Это означает, что Sass, чтобы сохранить свой основной принцип проектирования — совместимость с CSS, при этом поддерживая функции и миксины Sass на этапе сборки, должен уметь различать CSS и Sass объявления, использующие одинаковые имена at-правил. К счастью, их легко различить: имена CSS-функций и миксинов должны начинаться с `--`, как и пользовательские свойства.

Чтобы гарантировать, что функции и миксины Sass не неоднозначны со своими CSS-аналогами, имена, начинающиеся с `--`, теперь зарезервированы для чистого CSS. Для `@function` это означает, что правило будет передано прямо в CSS:

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @function --transparent(--color, --alpha) {
      result: oklch(from var(--color) l c h / var(--alpha));
    }
    ```

=== "Sass"

    ```sass
    @function --transparent(--color, --alpha)
      result: oklch(from var(--color) l c h / var(--alpha))
    ```

```css title="CSS"
@function --transparent(--color, --alpha) {
  result: oklch(from var(--color) l c h / var(--alpha));
}
```

</div>

Для миксинов имена, начинающиеся с `--`, являются ошибкой. По правилам Sass мы не добавляем поддержку новой возможности CSS, пока она не появится хотя бы в одном браузере, а миксины пока не добрались до этого этапа.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    @mixin --error() {
      color: red;
    }
    ```

=== "Sass"

    ```sass
    @mixin --error()
      color: red
    ```

```ini title="Ошибка"
Sass @mixin names beginning with -- are forbidden for forward-compatibility with plain CSS mixins.

For details, see https://sass-lang.com/d/css-function-mixin
  ╷
1 │ @mixin --error() {
  │        ^^^^^^^
  ╵
  - 1:8  root stylesheet
```

</div>

## Историческое поведение {#historical-behavior}

Исторически Sass разрешал функциям и миксинам использовать имена, начинающиеся с `--` (хотя в модульной системе они всё ещё были [приватными](../at-rules/use/#private-members)).

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    @function --transparent($color, $alpha) {
      @return color.change($color, $alpha: $alpha);
    }

    @mixin --error() {
      background-color: --transparent(red, 0.3);
    }

    .sidebar {
      @include --error;
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    @function --transparent($color, $alpha)
      @return color.change($color, $alpha: $alpha)


    @mixin --error()
      background-color: --transparent(red, 0.3)


    .sidebar
      @include --error
    ```

```css title="CSS"
.sidebar {
  background-color: rgba(255, 0, 0, 0.3);
}
```

</div>

Начиная с версии 1.76.0, Dart Sass выдавал предупреждение об устаревании `css-function-mixin` как для функций, так и для миксинов, начинающихся с `--`.

Начиная с версии 1.94.0, обычные CSS-функции разбирались как обычные at-правила, но миксины, имена которых начинались с `--`, всё ещё были только устаревшими.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @function --transparent(--color, --alpha) {
      result: oklch(from var(--color) l c h / var(--alpha));
    }
    ```

=== "Sass"

    ```sass
    @function --transparent(--color, --alpha)
      result: oklch(from var(--color) l c h / var(--alpha))
    ```

```css title="CSS"
@function --transparent(--color, --alpha) {
  result: oklch(from var(--color) l c h / var(--alpha));
}
```

</div>

--8<-- "includes/silence-warnings.md"
