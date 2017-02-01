- **class** `UXScreen` (`php\gui\UXScreen`).

Класс для работы с разрешением экрана пользователя. У класса приватный конструктор, объекты UXScreen можно получить только через статичные методы:

---

#### Свойства
- [dpi](#dpi-double)
- [bounds](#bounds-array)
- [visualBounds](#visualbounds-array)

#### Статичные методы
- [getPrimary()](#getprimary)
- [getScreens()](#getscreens)

---

## Свойства

### `dpi` (double)
DPI значение экрана. [https://ru.wikipedia.org/wiki/Dots_per_inch](https://ru.wikipedia.org/wiki/Dots_per_inch)

---

### `bounds` (array)
Размеры экрана в виде массива:
```php
['x' => 0, 'y' => 0, 'width' => 0, 'height' => 0]
```

---

### `visualBounds` (array)
Визуальные параметры экрана в виде массива:
```php
['x' => 0, 'y' => 0, 'width' => 0, 'height' => 0]
```