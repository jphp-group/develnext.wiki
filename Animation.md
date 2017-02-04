- **class** `Animation` (`action\Animation`)

Утилитные класс только со статичными методами, для анимирования визуальных компонентов. Класс поддерживает следующие типы анимаций:

- Затухание, изменение прозрачности.
- Изменение масштаба, размеров.
- Изменение позиции, смещение.

> У класса приватный конструктор, невозможно создать объект данного класса.

---

#### Статичные методы

- `Animation ::`[`fadeTo()`](#fadeto)
- `Animation ::`[`fadeIn()`](#fadein)
- `Animation ::`[`fadeOut()`](#fadeout)
- `Animation ::`[`scaleTo()`](#scaleto)
- `Animation ::`[`stopScale()`](#stopscale)
- `Animation ::`[`moveTo()`](#moveto)
- `Animation ::`[`stopMove()`](#stopmove)
- `Animation ::`[`displace()`](#displace)

---

### `fadeTo()`
```php
fadeTo(UXNode | UXWindow $object, int $duration, double $value, callable $callback = null)
```
Анимирует уровень прозрачности объекта, объектом может быть любой визуальный компонент [UXNode](UXNode) или окно [UXWindow](UXWindow).