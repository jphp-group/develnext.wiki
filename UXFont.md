- **class** `UXFont` (`php\gui\text\UXFont`)
```php
use php\gui\text\UXFont;
```

Класс отвечающий за шрифт в системе интерфейсов DevelNext. Шрифт содержит такие параметры как имя шрифта, размер и жирность. Однако, цвет не входит в параметры шрифта!

---

#### Свойства
- `->`[`name`](#name-string) - _имя шрифта_
- `->`[`family`](#family-string) - _имя группы шрифтов_
- `->`[`size`](#size-int) - _размер_
- `->`[`style`](#style-string) - _стиль_
- `->`[`lineHeight`](#lineheight-double) - _высота одного символа в пикселях_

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

---

### `load()`
```php
load(Stream $stream, int $size): UXFont
```
Загружает шрифт из потока (это может быть и файл) под определенным размером `$size`.

```php
$font = UXFont::load(Stream::of('res://fonts/Consolas.ttf'), 16); // загружает шрифт из ресурсов src/fonts/Consolas.ttf.
```

---

### `getDefault()`
```php
getDefault(): UXFont
```
Возвращает шрифт системы по-умолчанию.

---

### `getFontNames()`
```php
getFontNames(string $family): array
```
Возвращает массив названий семейства шрифтов `$family`.

---

### `getFamilies()`
```php
getFamilies(): array
```
Возвращает список все доступных шрифтов в системе в виде массива строк.