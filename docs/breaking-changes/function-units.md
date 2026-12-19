---
title: Строгие единицы измерения функций
icon: lucide/newspaper
---

> Различные встроенные функции теперь более строги в отношении того, какие единицы измерения они допускают, и более последовательно их обрабатывают. Это делает Sass более совместимым со спецификацией CSS и помогает быстрее замечать ошибки.

## Оттенок {#hue}

При указании оттенка цвета CSS допускает только [единицы измерения угла](https://drafts.csswg.org/css-values-4/#angles) (`deg`, `grad`, `rad` или `turn`) и числа без единиц измерения, которые интерпретирует как `deg`. Теперь Sass ведёт себя так же: переводит единицы измерения угла в `deg` и выдаёт ошибку, если параметру оттенка передано число с единицей измерения, не являющейся единицей угла.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(0.5turn, 100%, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(0.5turn, 100%, 50%)
    ```

```css title="CSS"
.sidebar {
  background-color: hsl(180, 100%, 50%);
}
```

</div>

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(120px, 100%, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(120px, 100%, 50%)
    ```

```ini title="Ошибка"
Expected 120px to have an angle unit (deg, grad, rad, turn).
  ╷
2 │   background-color: hsl(120px, 100%, 50%);
  │                     ^^^^^^^^^^^^^^^^^^^^^
  ╵
  - 2:21  root stylesheet
```

</div>

### Историческое поведение {#historical-behavior}

Исторически Sass интерпретировал *любую* единицу измерения как `deg`, в том числе другие единицы измерения угла. Например, `hsl(0.5turn, 100%, 50%)` интерпретировался как `hsl(0.5deg, 100%, 50%)` вместо правильной интерпретации `hsl(180deg, 100%, 50%)`.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(0.5turn, 100%, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(0.5turn, 100%, 50%)
    ```

```css title="CSS"
.sidebar {
  background-color: hsl(0.5, 100%, 50%);
}
```

</div>

<div class="grid" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(120px, 100%, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(120px, 100%, 50%)
    ```

```css title="CSS"
.sidebar {
  background-color: hsl(120, 100%, 50%);
}
```

</div>

Начиная с 1.32.0 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в любую функцию число с единицей измерения, отличной от `deg`, в качестве оттенка, но само поведение при этом не менялось.

В Dart Sass 1.52.1 изменился способ обработки единиц измерения угла для параметров оттенка, чтобы привести его в соответствие со спецификацией CSS. Числа с единицами `grad`, `rad` или `turn` преобразовывались в `deg`: `0.5turn` преобразуется в `180deg`, `100grad` — в `90deg` и так далее. Способ интерпретации единиц измерения, не являющихся единицами угла, при этом не изменился.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(0.5turn, 100%, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(0.5turn, 100%, 50%)
    ```

```css title="CSS"
.sidebar {
  background-color: hsl(180, 100%, 50%);
}
```

</div>

## Насыщенность и яркость {#saturation-and-lightness}

При указании насыщенности и яркости HSL-цвета в синтаксисе с запятыми `hsl($hue, saturation, $lightness)` CSS допускает только единицу `%`. Даже числа без единиц измерения не допускаются (в отличие от оттенка). Теперь Sass ведёт себя так же и выдаёт ошибку для чисел без единицы `%`.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(0, 50, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(0, 50, 50%)
    ```

```ini title="Ошибка"
$saturation: Expected 50 to have unit %.
  ╷
2 │   background-color: hsl(0, 50, 50%);
  │                     ^^^^^^^^^^^^^^^
  ╵
  - 2:21  root stylesheet
```

</div>

!!! warning "Предупреждение"

    В версиях Sass от 2.0.0 до 2.2.0 числа без единиц измерения ошибочно запрещались для *всех* значений каналов насыщенности и яркости, а также для значений каналов белизны и черноты цветов HWB. Это поведение непреднамеренно делало Sass несовместимым с CSS и было удалено в Dart Sass 2.2.0.

### Историческое поведение {#historical-behavior-1}

Исторически Sass интерпретировал *любую* единицу измерения (или её отсутствие) как `%`.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    .sidebar {
      background-color: hsl(0, 50px, 50%);
      color: hsl(180, 100, 50%);
    }
    ```

=== "Sass"

    ```sass
    .sidebar
      background-color: hsl(0, 50px, 50%)
      color: hsl(180, 100, 50%)
    ```

```css title="CSS"
.sidebar {
  background-color: hsl(0, 50%, 50%);
  color: hsl(180, 100%, 50%);
}
```

</div>

Начиная с 1.32.0 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в любую функцию число без единиц измерения или с единицей измерения, отличной от `%`, в качестве яркости или насыщенности.

## Альфа {#alpha}

При указании альфа-значения цвета CSS (начиная с [Colors Level 4](https://www.w3.org/TR/css-color-4/)) допускает либо значения без единиц измерения от 0 до 1, либо значения `%` от `0%` до `100%`. Теперь Sass ведёт себя так же, последовательно трактуя проценты как эквивалент соответствующих десятичных значений, и выдаёт ошибку для любой другой единицы измерения.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.change(red, $alpha: 0.8%);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.change(red, $alpha: 0.8%)
    ```

```css title="CSS"
.sidebar {
  background-color: rgba(255, 0, 0, 0.008);
}
```

</div>

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.change(red, $alpha: 0.8px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.change(red, $alpha: 0.8px)
    ```

```ini title="Ошибка"
$alpha: 0.8px must have no units or unit %
  ╷
4 │   background-color: color.change(red, $alpha: 0.8px);
  │                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ╵
  - 4:21  root stylesheet
```

</div>

### Историческое поведение {#historical-behavior-2}

Исторически Sass полностью игнорировал единицы измерения в аргументе `$alpha` функций [`color.change()`](../modules/color#change) и [`color.adjust()`](../modules/color#adjust).

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.change(red, $alpha: 0.8%);
      color: color.change(blue, $alpha: 0.8px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.change(red, $alpha: 0.8%)
      color: color.change(blue, $alpha: 0.8px)
    ```

```css title="CSS"
.sidebar {
  background-color: rgba(255, 0, 0, 0.8);
  color: rgba(0, 0, 255, 0.8);
}
```

</div>

Начиная с 1.56.0 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в `color.change()` или `color.adjust()` число с любой единицей измерения, включая `%`, в качестве альфа-значения.

В Dart Sass 1.79.0 изменился способ обработки единиц `%` для аргумента `alpha` в `color.change()` и `color.adjust()`. Альфа-значения с единицей `%` теперь делятся на `100%`, превращаясь в числа без единиц измерения от 0 до 1.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.change(red, $alpha: 0.8%);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.change(red, $alpha: 0.8%)
    ```

```css title="CSS"
.sidebar {
  background-color: rgba(255, 0, 0, 0.008);
}
```

</div>

## `math.random()`

Функция [`math.random()`](../modules/math#random) теперь возвращает число с теми же единицами измерения, что и её аргумент `$limit`.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:math';

    .sidebar {
      width: math.random($limit: 200px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:math'

    .sidebar
      width: math.random($limit: 200px)
    ```

```css title="CSS"
.sidebar {
  width: 115px;
}
```

</div>

### Историческое поведение {#historical-behavior-3}

Исторически функция `math.random()` игнорировала единицы измерения в `$limit` и всегда возвращала значение без единиц измерения.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:math';

    .sidebar {
      width: math.random($limit: 200px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:math'

    .sidebar
      width: math.random($limit: 200px)
    ```

```css title="CSS"
.sidebar {
  width: 117;
}
```

</div>

Начиная с 1.54.5 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в `math.random()` аргумент `$limit` с единицами измерения.

## Вес {#weight}

Функции [`color.mix()`](../modules/color#mix) и [`color.invert()`](../modules/color#invert) теперь выдают ошибку, если их аргументы `$weight` не имеют единицу `%`.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.mix(red, blue, 80);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.mix(red, blue, 80)
    ```

```ini title="Ошибка"
$weight: Expected 80 to have unit %.
  ╷
4 │   background-color: color.mix(red, blue, 80);
  │                     ^^^^^^^^^^^^^^^^^^^^^^^^
  ╵
  - 4:21  root stylesheet
```

</div>

### Историческое поведение {#historical-behavior-4}

Исторически эти функции полностью игнорировали единицы измерения в параметрах `$weight` и интерпретировали их так, будто они были процентами.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:color';

    .sidebar {
      background-color: color.mix(red, blue, 80);
      color: color.invert(green, 20px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:color'

    .sidebar
      background-color: color.mix(red, blue, 80)
      color: color.invert(green, 20px)
    ```

```css title="CSS"
.sidebar {
  background-color: #cc0033;
  color: rgb(20%, 50.1176470588%, 20%);
}
```

</div>

Начиная с 1.56.0 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в `color.mix()` или `color.invert()` аргумент `$weight` без единиц измерения или с единицами измерения, отличными от `%`.

## Индекс {#index}

Функции [`list.nth()`](../modules/list#nth) и [`list.set-nth()`](../modules/list#set-nth) теперь выдают ошибки, если для их аргументов `$n` используется любая единица измерения.

<div class="grid error" markdown>

=== "SCSS"

    ```scss
     @use 'sass:list';

    .sidebar {
      background-color: list.nth(red green blue, 2px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:list'

    .sidebar
      background-color: list.nth(red green blue, 2px)
    ```

```ini title="Ошибка"
$n: Expected 2px to have no units.
  ╷
4 │   background-color: list.nth(red green blue, 2px);
  │                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ╵
  - 4:21  root stylesheet
```

</div>

### Историческое поведение {#historical-behavior-5}

Исторически эти функции полностью игнорировали единицы измерения в параметрах `$n`.

<div class="grid" markdown>

=== "SCSS"

    ```scss
    @use 'sass:list';

    .sidebar {
      $options: list.set-nth(red green blue, 1s, yellow);
      background-color: list.nth($options, 1px);
    }
    ```

=== "Sass"

    ```sass
    @use 'sass:list'

    .sidebar
      $options: list.set-nth(red green blue, 1s, yellow)
      background-color: list.nth($options, 1px)
    ```

```css title="CSS"
.sidebar {
  background-color: yellow;
}
```

</div>

Начиная с 1.56.0 Dart Sass выдавал предупреждение об устаревании `function-units`, если вы передавали в `list.nth()` или `list.set-nth()` аргумент `$n` с единицами измерения.

--8<-- "includes/silence-warnings.md"
