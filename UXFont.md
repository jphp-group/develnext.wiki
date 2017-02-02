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