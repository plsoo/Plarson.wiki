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

```HTML
<div class="stepper">
  <div class="btn btn-stepper-decrease">-</div>
  <input type="number" value="1" min="1" max="10">
  <div class="btn btn-stepper-increase">+</div>
</div>
```

### Объяснение структуры

- `.stepper` — корневой контейнер.
    
- `.btn-stepper-decrease` — кнопка уменьшения значения.
    
- `<input type="number">` — поле ввода с поддержкой `min`, `max` и начального значения `value`.
    
- `.btn-stepper-increase` — кнопка увеличения значения.
    

---

## Пример инициализации

```JS
const stepperNode = document.querySelector('.stepper');
const stepper = new Stepper(stepperNode, {
  debounce: 200,
  callbacks: {
    onChange: (value) => {
      console.log('Новое значение:', value);
    }
   }
});
```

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

```CSS
.stepper {
  display: inline-flex;
  align-items: center;
  border: 1px solid #ccc;
  border-radius: 6px;
  overflow: hidden;
  width: max-content;
}  

.stepper input {
  width: 50px;
  text-align: center;
  border: none;
  outline: none;
}

.stepper .btn {
  padding: 6px 12px;
  cursor: pointer;
  user-select: none;
  background: #f5f5f5;
}

.stepper .btn:hover {
  background: #e0e0e0;
}
```

---

## Когда использовать

- При выборе количества товаров.
    
- При вводе числовых значений, где шаг равен `1`.
    
- Когда нужно ограничить диапазон значений (`min` / `max`).