- **class** `UXRegion` (`php\gui\layout\UXRegion`) **extends** [`UXParent`](UXParent).

Абстрактный класс всех визуальных компонентов, имеющих минимальные и максимальные размеры, отступы и цвет фона.

> Классы наследники:

> [`UXControl`](UXControl)

---

#### Свойства
- `->`[`minSize`](#minsize-array)
- `->`[`maxSize`](#maxsize-array)
- `->`[`minWidth`](#minwidth-double)
- `->`[`minHeight`](#minheight-double)
- `->`[`maxWidth`](#maxwidth-double)
- `->`[`maxHeight`](#maxheight-double)
- `->`[`padding`](#padding-double--array)
- `->`[`paddingLeft`](#paddingleft-double)
- `->`[`paddingRight`](#paddingright-double)
- `->`[`paddingTop`](#paddingtop-double)
- `->`[`paddingBottom`](#paddingbottom-double)
- `->`[`backgroundColor`](#backgroundcolor-uxcolor)
- См. у класса родителя [`UXParent`](UXParent).

#### Методы
- См. у класса родителя [`UXParent`](UXParent).

---

## Свойства

### `minSize` (array)
Минимальные размеры компонента, высота и ширина, в виде массива `[width, height]`. Меньше этих размеров компонент не сможет быть. `-1` означает отсутствие лимитов.

---

### `maxSize` (array)
Максимальные размеры компонента, высота и ширина, в виде массива `[width, height]`. Больше этих размеров компонент не сможет быть. `-1` означает отсутствие лимитов.

---

### `minWidth` (double)
Минимальная ширина компонента, `-1` - означает отсутствие лимита.

---

### `minHeight` (double)
Минимальная высота компонента, `-1` - означает отсутствие лимита.

---

### `maxWidth` (double)
Максимальная ширина компонента, `-1` - означает отсутствие лимита.

---

### `maxHeight` (double)
Максимальная высота компонента, `-1` - означает отсутствие лимита.

---

### `padding` (double / array)
Внутренние отступы компонента в виде числа (для всех сторон один отступ) или массива (для каждой стороны отступ). Массив вида:
```php
[right, top, left, bottom]
```

---

### `paddingLeft` (double)
Внутренний отступ с левой стороны.

---

### `paddingRight` (double)
Внутренний отступ с правой стороны.

---

### `paddingTop` (double)
Внутренний отступ с верхней стороны.

---

### `paddingBottom` (double)
Внутренний отступ с нижней стороны.

---

### `backgroundColor` ([UXColor](UXColor))
Цвет заднего фона компонента.