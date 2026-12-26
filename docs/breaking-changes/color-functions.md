---
title: Цветовые функции
icon: lucide/newspaper
---

> Некоторые цветовые функции, разработанные с предположением, что все цвета взаимосовместимы, теперь больше не имеют смысла, поскольку Sass поддерживает все цветовые пространства CSS Color 4.

Исторически все цветовые значения Sass охватывали одну и ту же гамму: независимо от того, определялись ли цвета как RGB, HSL или HWB, они покрывали только [гамму `sRGB`](https://en.wikipedia.org/wiki/SRGB) и могли представлять только те цвета, которые мониторы могли отображать с середины 1990-х годов. Когда Sass добавлял свой первоначальный набор цветовых функций, они предполагали, что все цвета можно свободно конвертировать между любыми из этих представлений и что для каждого названия канала, такого как `red` или `hue`, существует однозначное значение.

Выпуск [CSS Color 4](https://developer.mozilla.org/en-US/blog/css-color-module-level-4/) изменил всё это. Он добавил поддержку многих новых цветовых пространств с более широкими гаммами, чем `sRGB`. Чтобы поддерживать эти цвета, Sass пришлось переосмыслить работу цветовых функций. В дополнение к добавлению новых функций, таких как [`color.channel()`](../modules/color/#channel) и [`color.to-space()`](../modules/color/#to-space), ряд старых функций был удалён, поскольку они основывались на предположениях, которые больше не соответствуют действительности.

### Старые функции каналов {#old-channel-functions}

Названия каналов теперь неоднозначны в разных цветовых пространствах. Наследуемое RGB-пространство имеет канал `red`, но такие же каналы есть и в `display-p3`, `rec2020` и многих других. Чтобы избежать неоднозначности, `color.red()`, `color.green()`, `color.blue()`, `color.hue()`, `color.saturation()`, `color.lightness()`, `color.whiteness()`, `color.blackness()`, `color.alpha()` и `color.opacity()` были удалены. Вместо этого вы можете использовать функцию [`color.channel()`](../modules/color/#channel), чтобы получить значение конкретного канала, обычно с явным аргументом `$space`, указывающим, в каком цветовом пространстве вы хотите интерпретировать цвет.

=== "SCSS"

    ```scss
    @use "sass:color";

    $color: #c71585;
    // Вместо `color.red($color)`:
    @debug color.channel($color, "red", $space: rgb);

    // У этих функций не было аналогов в старых функциях.
    @debug color.channel($color, "red", $space: display-p3);
    @debug color.channel($color, "hue", $space: oklch);
    ```

=== "SASS"

    ```sass
    @use "sass:color"

    $color: #c71585
    // Вместо `color.red($color)`:
    @debug color.channel($color, "red", $space: rgb)

    // У этих функций не было аналогов в старых функциях.
    @debug color.channel($color, "red", $space: display-p3)
    @debug color.channel($color, "hue", $space: oklch)
    ```

### Функции корректировки одного канала {#single-channel-adjustment-functions}

У этих функций такая же проблема неоднозначности, как и у старых функций каналов, а _ещё_ они уже были избыточными по отношению к [`color.adjust()`](../modules/color/#adjust) ещё до добавления поддержки Color 4. Более того, часто лучше использовать [`color.scale()`](../modules/color/#scale), поскольку она лучше подходит для внесения изменений относительно существующего цвета, а не в абсолютных величинах. Чтобы избежать этих проблем, `adjust-hue()`, `saturate()`, `desaturate()`, `lighten()`, `darken()`, `opacify()`, `fade-in()`, `transparentize()` и `fade-out()` были удалены. Обратите внимание, что у этих функций никогда не было модульных аналогов, поскольку их использование уже не рекомендовалось.

=== "SCSS"

    ```scss
    @use "sass:color";

    $color: #c71585;
    // Вместо `lighten($color, 15%):`
    @debug color.adjust($color, $lightness: 15%, $space: hsl);

    // У этих функций не было аналогов в старых функциях.
    @debug color.adjust($color, $lightness: 15%, $space: oklch);
    @debug color.scale($color, $lightness: 15%, $space: oklch);
    ```

=== "SASS"

    ```sass
    @use "sass:color"

    $color: #c71585
    // Вместо `lighten($color, 15%):`
    @debug color.adjust($color, $lightness: 15%, $space: hsl)

    // У этих функций не было аналогов в старых функциях.
    @debug color.adjust($color, $lightness: 15%, $space: oklch)
    @debug color.scale($color, $lightness: 15%, $space: oklch)
    ```

## Историческое поведение {#historical-behavior}

До Dart Sass 2.0.0 перечисленные выше функции каналов возвращали значение указанного канала цвета после преобразования цвета в `rgb`, `hsl` или `hwb`. Они поддерживали только [наследуемые цвета](../values/colors#legacy-color-spaces) и были объявлены устаревшими в Dart Sass 1.79.0.

Функции корректировки в основном были эквивалентны вызову `color.adjust` с соответствующим названием канала:

* `$hue` для `adjust-hue()`;
* `$saturation` для `saturate()` и `desaturate()`;
* `$lightness` для `lighten()` и `darken()`; и
* `$alpha` для `opacify()`, `fade-in()`, `transparentize()` и `fade-out()`.

Функции `desaturate()`, `darken()`, `transparentize()` и `fade-out()` в основном были эквивалентны передаче *отрицательного* значения аргумента. Например, `darken($color, 15%)` работала как `color.adjust($color, $lightness: -15%, $space: "hsl")`.

В отличие от `color.adjust()`, функции корректировки поддерживали только [наследуемые цвета](../values/colors#legacy-color-spaces), и были объявлены устаревшими в Dart Sass 1.79.0.

--8<-- "includes/silence-warnings.md"
