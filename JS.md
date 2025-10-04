# CalltouchFormSubmitter.js
Класс для упрощения обработки и отправки данных с форм в сервис Calltouch.<br>
После инициализации на формах с атрибутом `data-calltouch-restapi-form` отслеживается событие `submit`. Перед отправкой формы скрипт находит все инпуты с атрибутом `data-calltouch-param` и вытягивает значения атрибутов `name` и `value` (или `data-value-from`), собирая объект для отправки.<br><br>
**Использует в себе метод обработки события `Faze.on`, иначе говоря зависит от библиотеки [Faze](https://github.com/ThunderTeasers/Faze/wiki)**

## Инициализация
```javascript
new CalltouchFormSubmitter( {siteID: *ID*, modId: *ID*, debug: false} );
```

**`siteId`** - ID сайта внутри ЛК Calltouch.<br>
**`modId`**  - Идентификатор скрипта Calltouch.<br>
**`debug`**  - Режим отладки.

## Пример использования
```markdown
<form method="POST" data-calltouch-restapi-form>
  <input type="hidden" data-calltouch-param name="subject" value="Тема заявки">
  <input type="hidden" data-calltouch-param name="fio"  data-value-from="user-name">
  <input type="hidden" data-calltouch-param name="phoneNumber" data-value-from="user-phone">
  <input type="hidden" data-calltouch-param name="email" data-value-from="user-email">

  <input type="text" name="user-name" placeholder="Ваше имя">
  <input type="phone" name="user-phone" placeholder="Телефон">
  <input type="email" name="user-email" placeholder="E-mail">

  <input type="submit" value="Отправить">
</form>
```

**Результат**
```json
{
  "subject": "Тема заявки",
  "fio": "*Значение инпута user-name*",
  "phoneNumber": "*Значение инпута user-phone*",
  "email": "*Значение инпута user-email*"
}
```

## Атрибуты
**`data-calltouch-restapi-form`** - Навешивает на форму отслеживание события `submit`. Предполагается, что данные формы отправляются вне calltouch асинхронным запросом, поэтому для события выполняется метод `preventDefault()`.<br>

**`data-calltouch-submit="true"`** - Стандартная отправка формы после передачи данных. Иногда это бывает нужно.


# Stepper — числовой ввод с кнопками увеличения/уменьшения

`Stepper` — это UI-компонент, который позволяет удобно управлять числовым значением через поле ввода с кнопками `+` и `–`.

Компонент часто используется в интернет-магазинах (например, для выбора количества товара в корзине) или формах, где нужно ограниченное целое число с минимальным и максимальным значением.

---

## Возможности

- Управление значением с помощью кнопок `+` и `–`.
    
- Поддержка ручного ввода через `<input type="number">`.
    
- Настраиваемая задержка вызова обработчика (`debounce`).
    
- Гибкие селекторы для кнопок (если нужны свои классы).
    
- Колбэк `onChange`, который вызывается при любом изменении значения.
    

---

## Пример HTML-разметки

`<div class="stepper">   <div class="btn btn-stepper-decrease">-</div>   <input type="number" value="1" min="1" max="10">   <div class="btn btn-stepper-increase">+</div> </div>`

### Объяснение структуры

- `.stepper` — корневой контейнер.
    
- `.btn-stepper-decrease` — кнопка уменьшения значения.
    
- `<input type="number">` — поле ввода с поддержкой `min`, `max` и начального значения `value`.
    
- `.btn-stepper-increase` — кнопка увеличения значения.
    

---

## Пример инициализации

`const stepperNode = document.querySelector('.stepper');  const stepper = new Stepper(stepperNode, {   debounce: 200,   callbacks: {     onChange: (value) => {       console.log('Новое значение:', value);     }   } });`

---

## Конфигурация

|Параметр|Тип|Значение по умолчанию|Описание|
|---|---|---|---|
|`debounce`|`number`|`300`|Задержка в миллисекундах для вызова `onChange`.|
|`selectors.btnIncrease`|`string`|`'btn-stepper-increase'`|Класс кнопки увеличения.|
|`selectors.btnDecrease`|`string`|`'btn-stepper-decrease'`|Класс кнопки уменьшения.|
|`callbacks.onChange`|`function`|`null`|Колбэк, вызываемый при изменении значения. Получает текущее число как аргумент.|

---

## API класса

### `constructor(node, config = {})`

Создаёт новый экземпляр `Stepper`.

- `node` — DOM-элемент с разметкой компонента.
    
- `config` — объект настроек.
    

### `getValue(): number`

Возвращает текущее значение из `input`.

---

## Важные детали реализации

- **Ограничения min/max**: если в `<input>` указаны атрибуты `min` и `max`, компонент учитывает их при изменении значения.
    
- **Защита от некорректных значений**: если пользователь введёт не число, используется `fallback` (по умолчанию `0` или `1` при изменении).
    
- **Debounce**: при частых изменениях (например, быстрых кликах) колбэк `onChange` будет вызван только после паузы.
    

---

## Минимальный пример CSS

`.stepper {   display: inline-flex;   align-items: center;   border: 1px solid #ccc;   border-radius: 6px;   overflow: hidden;   width: max-content; }  .stepper input {   width: 50px;   text-align: center;   border: none;   outline: none; }  .stepper .btn {   padding: 6px 12px;   cursor: pointer;   user-select: none;   background: #f5f5f5; }  .stepper .btn:hover {   background: #e0e0e0; }`

---

## Когда использовать

- При выборе количества товаров.
    
- При вводе числовых значений, где шаг равен `1`.
    
- Когда нужно ограничить диапазон значений (`min` / `max`).
    

---

Хочешь, я добавлю в эту доку ещё раздел **"Расширение"** — как сделать поддержку `step` из `<input step="5">`, чтобы `+/-` работали не только с шагом `1`?