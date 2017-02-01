- **class** `UXImage` (`php\gui\UXImage`)

Класс объектов, которые хранят изображения в памяти, в том числе и для GUI компонентов. Данный класс не является сам компонентом. 

#### Свойства
- [width](#width-double)
- [height](#height-double)
- [progress](#progress-double)

#### Методы
 - [Конструктор](#__construct) `__construct`
 - [getPixelColor()](#getpixelcolor)
 - [getPixelARGB()](#getpixelargb)
 - [cancel()](#cancel)
 - [isError()](#iserror)
 - [isBackgroundLoading()](#isbackgroundloading)
 - [save()](#save)

#### Статичные методы
 - [ofUrl()](#ofurl)

---

## Свойства

### `width` (double)
Ширина изображения в пикселях.

---

### `height` (double)
Высота изображения в пикселях.

---

### `progress` (double)
Прогресс загрузки изображения от 0 до 1, где 1 - это 100%.

---

## Методы

### `__construct()`
```php
__construct(Stream|string $stream [, bool $requiredWidth, bool $requiredHeight, $proportional = true])
```

```php
$image = new UXImage('path/to/image.png');
```

---

### `getPixelColor()`
```php
getPixelColor(int $x, int $y): UXColor
```
Возвращает цвет пикселя изображения по `x, y`, результат объект класса [UXColor](UXColor).