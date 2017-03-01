- abstract **class** `UXTextInputControl` (`php\gui\UXTextInputControl`) **extends** [`UXControl`](UXControl).

> Классы наследники:

> [`UXTextFiled`](UXTextFiled), [`UXTextArea`](UXTextArea).

Базовый абстрактный класс всех компонентов, предназначенных для ввода текстовой информации.

---

#### Свойства
- `->`[`text`](#text-string)
- `->`[`font`](#font-uxfont)
- `->`[`selection`](#selection-array)
- `->`[`selectedText`](#selectedtext-string)
- `->`[`promptText`](#prompttext-string)
- `->`[`length`](#length-int)
- `->`[`editable`](#editable-bool)

#### Методы
- `->`[`copy()`](#copy)
- `->`[`cut()`](#cut)
- `->`[`paste()`](#paste)
- `->`[`clear()`](#clear)
- `->`[`end()`](#end)
- `->`[`home()`](#home)
- `->`[`forward()`](#forward)
- `->`[`backward()`](#backward)
- `->`[`nextWord()`](#nextword)
- `->`[`previousWord()`](#previousword)
- `->`[`selectAll()`](#selectall)
- `->`[`selectBackward()`](#selectbackward)
- `->`[`selectEnd()`](#selectend)
- `->`[`selectEndOfNextWord()`](#selectendofnextword)
- `->`[`selectForward()`](#selectforward)
- `->`[`selectHome()`](#selecthome)
- `->`[`selectNextWord()`](#selectnextword)
- `->`[`selectPreviousWord()`](#selectpreviousword)
- `->`[`selectPositionCaret()`](#selectpositioncaret)
- `->`[`selectRange()`](#selectrange)
- `->`[`extendSelection()`](#extendselection)
- `->`[`deselect()`](#deselect)
- `->`[`appendText()`](#appendtext)
- `->`[`insertText()`](#inserttext)
- `->`[`replaceText()`](#replacetext)
- `->`[`replaceSelection()`](#replaceselection)
- `->`[`positionCaret()`](#positioncaret)
- `->`[`undo()`](#undo)
- `->`[`redo()`](#redo)
- `->`[`commitValue()`](#commitvalue)
- `->`[`cancelEdit()`](#canceledit)

---

## Свойства

### `text` (string)
Введенный текст.

---

### `font` ([UXFont](UXFont))
Шрифт текст для ввода. 

```php
$field->font = UXFont::of('Tahoma', 16);
```