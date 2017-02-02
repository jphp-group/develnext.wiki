- **class** `UXParent` (`php\gui\UXParent`) **extends** [`UXNode`](UXNode).

> Классы наследники:

> [`UXRegion`](UXRegion), [`UXWebView`](UXWebView)

---

#### Свойства
- `->`[`childrenUnmodifiable`](#childrenunmodifiable-uxlist)
- `->`[`stylesheets`](#stylesheets-uxlist)
- См. у класса родителя [`UXNode`](UXNode).

#### Методы
- `->`[`findFocusedNode()`](#findfocusednode)
- `->`[`requestLayout()`](#requestLayout)
- См. у класса родителя [`UXNode`](UXNode).

---

## Свойства

### `childrenUnmodifiable` ([UXList](UXList))
Список компонентов "детей", которые находятся внутри компонента.

---

### `stylesheets` ([UXList](UXList))
Список файлов со стилями css, которые применяются к компоненту.

---

## Методы
 
### `findFocusedNode()`
```php
findFocusedNode(): UXNode | null
```
Возвращает внутренний компонент, на котором находится фокус.

---

### `requestLayout()`
Пересчитывает размеры и позицию компонента, относительно его родителя-слоя.
