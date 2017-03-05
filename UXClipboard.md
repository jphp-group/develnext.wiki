- **class** `UXClipboard` (`php\gui\UXClipboard`)
- **package** `gui`

```php
use php\gui\UXClipboard;
// или
use gui;
```

Утилитарный класс для работы с буфером обмена системы (функции копирования и вставки в рамках всей ОС). Класс имеет только статичные методы, невозможно создать объект данного класса.

---

#### Статичные методы

- `UXClipboard ::`[`clear()`](#clear) - _очистка буфера_
- `UXClipboard ::`[`getText()`](#gettext) - _получить текст из буфера_
- `UXClipboard ::`[`setText()`](#settext) - _положить текст в буфер_
- `UXClipboard ::`[`setContent()`](#setcontent) - _положить контент в буфер_
- `UXClipboard ::`[`getImage()`](#getimage) - _получить изображение из буфера_
- `UXClipboard ::`[`getFiles()`](#getfiles) - _получить пути к файлам из буфера_
- `UXClipboard ::`[`getHtml()`](#gethtml) - _получить html из буфера_
- `UXClipboard ::`[`getUrl()`](#geturl) - _получить ссылку из буфера_
- `UXClipboard ::`[`hasText()`](#hastext) - _есть ли текст в буфере_
- `UXClipboard ::`[`hasImage()`](#hasimage) - _есть ли изображение в буфере_
- `UXClipboard ::`[`hasFiles()`](#hasfiles) - _есть ли пути к файлам в буфере_
- `UXClipboard ::`[`hasHtml()`](#hashtml) - _есть ли html в буфере_