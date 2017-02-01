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
Высота изображения в пикселях.

---

### `height` (double)
Ширина изображения в пикселях.

---

### `progress` (double)
Прогресс загрузки изображения от 0 до 1, где 1 - это 100%.

---

## Методы