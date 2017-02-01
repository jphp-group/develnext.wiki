- **class** `UXnode` (`php\gui\UXNode`)

#### Свойства
- [id](#id-string)
- [style](#style-string)
- [parent](#parent-uxparent)

#### Методы

#### Описание

Базовый класс для всех визуальных компонентов в DevelNext. От этого класса наследуются кнопки, тексты, списки и все остальное. Это означает, что все визуальные компоненты имеют методы и свойства описанные ниже!

---

Доступ к свойствам компонента выполняется следующим образом:

```php
$var = $button->id; // id - это свойство компонента от класса UXNode.
// или
$var = $this->button->id;

// для изменения свойства достаточно следующего:
$this->button->id = 'new_value';
```

---

## Свойства

### `id` (string)
Идентификатор.

---

### `style` (string)
CSS стили компонента в одну строку.

---

### `parent` ([UXParent](UXParent))
Родительский компонент.

---

### `effects` ([UXEffectPipeline](UXEffectPipeline))
Эффекты компонента.

---

### `clip` ([UXNode](UXNode))
Компонент, по очертанию которого обрезается текущий компонент, по-умолчанию `null`.

---

### `scene` ([UXScene](UXScene))
Сцена, на которой находится компонент.

```php
    /**
     * Форма компонента.
     * @var UXForm
     */
    public $form;

    /**
     * --RU--
     * Окно компонента
     * @var UXWindow
     */
    public $window;

    /**
     * Позиция по X.
     *
     * @var double
     */
    public $x;

    /**
     * Позиция по Y.
     *
     * @var double
     */
    public $y;

    /**
     * Смещение по X.
     * @var double
     */
    public $translateX;

    /**
     * Смещение по Y.
     * @var double
     */
    public $translateY;

    /**
     * @var double
     */
    public $translateZ;

    /**
     * @var double
     */
    public $scaleX;

    /**
     * @var double
     */
    public $scaleY;

    /**
     * @var double
     */
    public $scaleZ;

    /**
     * Экранная позиция по X
     * @var double
     */
    public $screenX;

    /**
     * Экранная позиция по Y
     * @var double
     */
    public $screenY;

    /**
     * Ширина компонента.
     * @var double
     */
    public $width;

    /**
     * Высота компонента.
     * @var double
     */
    public $height;

    /**
     * Размеры (ширина, высота)
     * @var double[]
     */
    public $size;

    /**
     * Позиция (x, y)
     * @var double[]
     */
    public $position;

    /**
     * Видимость
     * @var bool
     */
    public $visible = true;

    /**
     * @var bool
     */
    public $managed = true;

    /**
     * Доступность
     * @var bool
     */
    public $enabled = true;

    /**
     * Прозрачность от 0 до 1.
     * @var double
     */
    public $opacity = 1;

    /**
     * --RU--
     * Угол поворота (от 0 до 360).
     * @var double 0..360
     */
    public $rotate = 0;

    /**
     * Сфокусированный.
     * @readonly
     * @var bool
     */
    public $focused = false;

    /**
     * Доступность фокусировки через Tab.
     * @var bool
     */
    public $focusTraversable = true;

    /**
     * Список CSS классов.
     * @readonly
     * @var UXList of string
     */
    public $classes;

    /**
     * Список CSS классов одной строкой через пробел.
     * @var string
     */
    public $classesString;

    /**
     * Пользовательские данные.
     * @var mixed
     */
    public $userData = null;

    /**
     * Игнорирование действий мышки.
     * @var bool
     */
    public $mouseTransparent = false;

    /**
     * Курсор
     * @var string|UXImage
     */
    public $cursor = 'DEFAULT';

    /**
     * Якорь.
     * @var double|null
     */
    public $leftAnchor, $rightAnchor, $topAnchor, $bottomAnchor = null;

    /**
     * Якоря для фиксации размеров и позиции.
     * @var array
     */
    public $anchors = [];

    /**
     * @readonly
     * @var array
     */
    public $layoutBounds = ['x' => 0.0, 'y' => 0.0, 'z' => 0.0, 'width' => 0.0, 'height' => 0.0, 'depth' => 0.0];

    /**
     * @readonly
     * @var array
     */
    public $boundsInParent = ['x' => 0.0, 'y' => 0.0, 'z' => 0.0, 'width' => 0.0, 'height' => 0.0, 'depth' => 0.0];

    /**
     * UXNode constructor.
     */
    public function __construct()
    {
    }

    /**
     * Getter and Setter for object data
     * @param string $name
     * @param mixed $value (optional)
     * @return mixed
     */
    public function data($name, $value)
    {
    }

    /**
     * @param $x
     * @param $y
     * @return array [x, y]
     */
    public function screenToLocal($x, $y)
    {
    }

    /**
     * Возвращает скриншот компонента.
     * @return UXImage
     */
    public function snapshot()
    {
    }

    /**
     * Ищет и возвращает один компонент по css селектору.
     *
     * @param string $selector
     *
     * @return UXNode
     */
    public function lookup($selector)
    {
    }

    /**
     * Ищет и возвращает все компоненты по css селектору.
     *
     * @param $selector
     *
     * @return UXNode[]
     */
    public function lookupAll($selector)
    {
    }

    /**
     * @param double $width
     * @param double $height
     */
    public function resize($width, $height)
    {
    }

    /**
     * @param double $x
     * @param double $y
     */
    public function relocate($x, $y)
    {
    }

    /**
     * Переместить компонент поверх объектов.
     */
    public function toFront()
    {
    }

    /**
     * Переместить компонент под объекты.
     */
    public function toBack()
    {
    }

    /**
     * Перевести фокус на объект.
     */
    public function requestFocus()
    {
    }

    /**
     * Скрыть объект.
     */
    public function hide()
    {
    }

    /**
     * Показать объект.
     */
    public function show()
    {
    }

    /**
     * Скрыть объект если он видимый, показать если невидим.
     */
    public function toggle()
    {
    }

    /**
     * Возвращает true, если объект не находится ни на каком другом объекте.
     * @return bool
     */
    public function isFree()
    {
    }

    /**
     * Уничтожить объект.
     */
    public function free()
    {
    }

    /**
     * Start drag and drop
     */
    public function startFullDrag()
    {
    }

    /**
     * @param array $modes variants MOVE, COPY, LINK
     * @return UXDragboard
     */
    public function startDrag(array $modes)
    {
    }

    /**
     * @param string|array $name (optional)
     * @param string $value (optional)
     * @return string|array|void
     */
    public function css($name, $value)
    {
    }

    /**
     * @param string $event
     * @param callable $handler
     * @param string $group
     */
    public function on($event, callable $handler, $group = 'general')
    {
    }

    /**
     * @param string $event
     * @param string $group (optional)
     */
    public function off($event, $group)
    {
    }

    /**
     * @param string $event
     * @param UXEvent $e (optional)
     */
    public function trigger($event, UXEvent $e)
    {
    }

    /**
     * Use observer() ..
     * @deprecated
     * @param string $property
     * @param callable $listener (UXNode $self, $property, $oldValue, $newValue)
     */
    public function watch($property, callable $listener)
    {
    }

    /**
     * @param string $property
     * @return UXValue
     * @throws IllegalArgumentException
     */
    public function observer($property)
    {
    }
}
```