- **class** `arr` (`php\lib\arr`).
- **package** `std`.

```php
use php\lib\arr;
// или
use std;
```

Класс для работы с массивами и итераторами в php, состоит только из статических методов, экземпляр класса создать невозможно.

---

#### Статичные методы
- `arr ::`[`count()`](#count)
- `arr ::`[`has()`](#has)
- `arr ::`[`toArray()`](#toarray)

---

### `count()`
```php
arr::count(array|Countable|Iterator $collection): int
```
Метод возвращает количество элементов в массиве или в объекте-итераторе или в объекте, который реализует интерфейс Countable с методом `count()`.

> ⚠️ Внимание, для итераторов происходит полный перебор всех элементов для подсчета количества, поэтому, для больших списков операция может занять достаточно много времени!

```php
$array = [1, 2, 3, 4, 5];

$count = arr::count($array);


class Cars imlements Countable {
    function count() {
       return 3;
    }
}

$cars = new Cars();
$carCount = arr::count($cars); // carCount будет 3.
```