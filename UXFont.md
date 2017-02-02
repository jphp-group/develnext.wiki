- **class** `UXFont` (`php\gui\text\UXFont`)

Класс отвечающий за шрифт в системе интерфейсов DevelNext. Шрифт содержит такие параметры как имя шрифта, размер и жирность. Однако, цвет не входит в параметры шрифта!

---

#### Свойства
- `->`[`name`](#name-string)
- `->`[`family`](#family-string)
- `->`[`size`](#size-int)
- `->`[`style`](#style-string)
- `->`[`lineHeight`](#lineHeight-double)

#### Статичные методы
- `UXFont ::`[`of()`](#of)
- `UXFont ::`[`load()`](#load)
- `UXFont ::`[`getDefault()`](#getdefault)
- `UXFont ::`[`getFontNames()`](#getfontnames)
- `UXFont ::`[`getFamilies()`](#getfamilies)

#### Методы

- [Конструктор (`new`)](#__construct) `__construct`
- `->`[`withName()`](#withname)
- `->`[`withSize()`](#withsize)
- `->`[`withNameAndSize()`](#withnameandsize)
- `->`[`withBold()`](#withbold)
- `->`[`withThin()`](#withthin)
- `->`[`withItalic()`](#withitalic)
- `->`[`withRegular()`](#withregular)
- `->`[`calculateTextWidth()`](#calculatetextwidth)

---

## Свойства

### `name` (string)
Полное название шрифта.

---

### `family` (string)
Название семьи (family) шрифтов, например `System` (системный шрифт по-умолчанию).

---

### `size` (int)
Размер шрифта (`pt`).

---

### `style` (string)
Стиль шрифта (жирность `Bold`, `Regular` обычный, `Italic` наклонный, все через пробел). Например `Bold Italic`.

---

### `lineHeight` (double)
> Только для чтения!

Максимальная высота буквы шрифта в пикселях. 

---

## Статичные методы

### `of()`
```php
of(string $family, int $size, $fontWeight = 'THIN', bool $italic = false): UXFont
```
Создает новый шрифт из названия, размера и стиля.

```php
$font = UXFont::of('Tahoma', 16, 'BOLD', true); // Tahoma 16, жирный + наклонный.
```