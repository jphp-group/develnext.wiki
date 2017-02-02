- **class** `UXListView` (`php\gui\UXListView`) **extends** [`UXControl`](UXControl).

Класс компонента для отображений списков в GUI, в котором можно выделять элементы.

> Изображение компонента:

> ![image](https://cloud.githubusercontent.com/assets/1113915/22548733/f102a79e-e958-11e6-8c69-a59221f9ffe6.png)

> ![image](https://cloud.githubusercontent.com/assets/1113915/22548679/b09d9cae-e958-11e6-8914-adee0cf8c2e3.png)

---

#### Свойства
- `->`[`editable`](#editable-bool)
- `->`[`editingIndex`](#editingindex-int)
- `->`[`fixedCellSize`](#fixedcellsize-double)
- `->`[`placeholder`](#placeholder-uxnode)
- `->`[`items`](#items-uxlist)
- `->`[`itemsText`](#itemstext-string)
- `->`[`orientation`](#orientation-string)
- `->`[`multipleSelection`](#multipleselection-bool)
- `->`[`selectedIndexes`](#selectedindexes-array)
- `->`[`selectedIndex`](#selectedindex-int)
- `->`[`focusedIndex`](#focusedindex-int)
- `->`[`selectedItems`](#selecteditems-array)
- `->`[`selectedItem`](#selecteditem-mixed)
- `->`[`focusedItem`](#focuseditem-mixed)

#### Методы
- [Конструктор (`new`)](#__construct) `__construct`
- `->`[`scrollTo()`](#scrollto)
- `->`[`edit()`](#edit)
- `->`[`setCellFactory`](#setcellfactory)
- `->`[`setDraggableCellFactory`](#setdraggablecellfactory)
- `->`[`update`](#update)