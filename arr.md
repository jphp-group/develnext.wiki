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