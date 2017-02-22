- **class** `reflect` (`php\lib\reflect`).

```php
use php\lib\str;
```
Утилитный класс для работы с рефлексией в php, позволяет получать необходимую информацию о классах и типах.

---

#### Статичные методы

- [`typeOf()`](#typeof)
- [`typeModule()`](#typemodule)
- [`functionModule()`](#functionmodule)
- [`newInstance()`](#newinstance)

---

### `typeOf()`
```php
typeOf(object $object, bool $toLowerCase = false): string
```
Метод возвращает название класс объекта `$object`, параметр `$toLowerCase` позволяет приводить название класса всегда в нижний регистр, если это необходимо.

```php
class Car { }

$car = new Car();

var_dump( reflect::typeOf($car) ); // выведет Car.
```