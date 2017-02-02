- abstract **class** `UXLabeled` (`php\gui\UXLabeled`) **extends** [`UXControl`](UXControl).

> Классы наследники:

> [`UXButtonBase`](UXButtonBase), [`UXLabel`](UXLabel).

Базовый абстрактный класс всех текстовых объектов, таких как кнопки, тексты и т.п.

---

#### Свойства
- `->`[`alignment`](#alignment-string)
- `->`[`textAlignment`](#textalignment-string)
- `->`[`wrapText`](#wraptext-bool)
- `->`[`underline`](#underline-bool)
- `->`[`text`](#text-string)
- `->`[`textColor`](#textcolor-uxcolor)
- `->`[`font`](#font-uxfont)
- `->`[`graphic`](#graphic-uxnode)
- `->`[`graphicTextGap`](#graphictextgap-double)
- `->`[`ellipsisString`](#ellipsisstring-string)
- `->`[`contentDisplay`](#contentdisplay-string)
- `->`[`mnemonicParsing`](#mnemonicparsing-bool)
- См. у класса родителя [`UXControl`](UXControl).

#### Методы
- См. у класса родителя [`UXControl`](UXControl).

---

## Свойства

### `alignment` (string)
Выравнивание текста внутри области всего компонента, учитывается ширина и высота компонента, по-умолчанию `BASELINE_CENTER`.
```php
'BASELINE_LEFT' // слева и по центру текста написания.
'BASELINE_CENTER' // по-центру относительно текста написания.
'BASELINE_RIGHT' // справа и по центру текста написания.
'TOP_LEFT' // сверху-слева.
'TOP_CENTER' // сверху, в центре.
'TOP_RIGHT' // сверху-справа.
'BOTTOM_LEFT' // снизу-слева.
'BOTTOM_CENTER' // снизу, в центре.
'BOTTOM_RIGHT' // снизу-справа.
```
