---
title: Экспорты по умолчанию
icon: lucide/newspaper
---

> Чтобы загрузить API Sass с помощью [модулей ECMAScript](https://nodejs.org/api/esm.html#modules-ecmascript-modules), необходимо использовать `import * as sass from 'sass'`.

Исторически Dart Sass был доступен только как CommonJS-модуль. Это означало, что любой, кто использовал его из проекта, использующего встроенную поддержку ECMAScript-модулей Node.js, мог загружать его так, как будто он предоставлял [экспорт по умолчанию](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export#using_the_default_export):

```js
import sass from 'sass'; // Не делай так больше
```

Это никогда не предполагалось командой Sass, и это не соответствовало объявлениям типов, предоставляемым с пакетом, но это _действительно_ работало. Мы удалили эту возможность в Dart Sass 2.0.0 и теперь требуем, чтобы пользователи ECMAScript-модулей использовали только именованные экспорты пакета:

```js
import * as sass from 'sass'; // Делайте так
```

Прежнее поведение было объявлено устаревшим в Dart Sass 1.54.0.
