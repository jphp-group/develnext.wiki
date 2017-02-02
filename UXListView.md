- **class** `UXListView` (`php\gui\UXListView`) **extends** [`UXControl`](UXControl).

> ![image](https://cloud.githubusercontent.com/assets/1113915/22548733/f102a79e-e958-11e6-8c69-a59221f9ffe6.png)

Класс компонента для отображений списков в GUI, в котором можно выделять элементы.

> Изображение компонента:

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

---

## Свойства

### `editable` (bool)
Возможность редактировать элементы списка двойным кликом или вызовом метода [`edit()`](#edit). По-умолчанию `false`.

---

### `editingIndex` (int)
> Только для чтения.

Индекс элемента, который в данный момент находится на редактировании.

---

### `fixedCellSize` (int)
Размер ячейки, высота каждого элемента в списке, по-умолчанию значение `-1`, которое означает, что высота будет высчитываться автоматически.

![image](https://cloud.githubusercontent.com/assets/1113915/22548914/e3b8a9ca-e959-11e6-974e-ada27a99b7de.png)

---

### `placeholder` ([UXNode](UXNode))
Компонент, который будет отображаться если список пустой. Это может быть что угодно, картинка, кнопка, любой визуальный компонент. По-умолчанию `null`, что означает - при пустом списке ничего отображаться не будет.

```php
$listView->placeholder = new UXLabel('Список пуст.');
```

---

### `items` ([UXList](UXList))
Содержимое списка, набор его элементов. Обычно он состоит из строк, однако это могут быть любые значения - числа, текст, объекты и даже другие визуальные компоненты. 

> По-умолчанию, при отображении списка компонент пытается любое значение привести к строке, в этом случае, для объектов будет вызываться их магический метод `__toString()`. Это поведение можно переопределить через метод [`setCellFactory()`](#setcellfactory).