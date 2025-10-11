# SmoothDropdown — анимированный дропдаун (аккордеон)

## Описание

Класс **SmoothDropdown** реализует плавное раскрытие и сворачивание дропдауна (аккордеона) с помощью изменения CSS-свойства `height`. Анимация выполняется через `requestAnimationFrame` и CSS-переходы, обеспечивая плавный визуальный эффект без рывков.

После завершения анимации высота элемента автоматически сбрасывается в значение `auto`, чтобы контент мог адаптироваться под своё реальное содержимое.

## Особенности

- Плавная анимация открытия и закрытия за счет `height` и CSS transition.
    
- Использует `requestAnimationFrame` для более предсказуемой отрисовки.
    
- После завершения анимации inline-стиль высоты удаляется.
    
- Требует базовых CSS-правил: `transition: height ...` и `overflow: hidden` на теле дропдауна.
    
- Поддерживает любой динамический контент внутри.
    

## Структура HTML

Пример ожидаемой структуры:

```html
<div class="dropdown js-smooth-dropdown">
  <div class="title">Заголовок</div>
  <div class="body">
    Содержимое, которое будет анимировано
  </div>
</div>
```

## Использование

```javascript
const dropdownNode = document.querySelector('.js-smooth-dropdown');
const dropdown = new SmoothDropdown(dropdownNode);
dropdown.initialize();
```

## Принцип работы

1. При инициализации компонент находит элементы заголовка и тела.
    
2. Навешивается обработчик на клик по заголовку.
    
3. При открытии:
    
    - высота устанавливается в 0;
        
    - затем плавно анимируется до `scrollHeight`.
        
4. При закрытии:
    
    - высота устанавливается на текущую;
        
    - затем плавно анимируется до 0.
        
5. После завершения transition высота сбрасывается в `auto`.
    

## Минимальные стили

```scss
.smooth-dropdown {
  .title {
    position: relative;
    display: block;
    font-weight: 700;
    cursor: pointer;

    &::after {
      position: absolute;
      top: 50%;
      right: 0;
      content: '\f105';
      font-family: $font-awesome;
      font-weight: 400;
      transition: transform 300ms ease;
      transform: translateY(-50%);
    }
  }

  .body {
    display: flex;
    flex-direction: column;
    height: 0;
    transition: height 0.3s ease;
    overflow: hidden;
  }

  .body.is-open {
    // высота задается через JS
  }

  &:has(.body.is-open) {
    .title::after {
      transform: translateY(-50%) rotate(90deg);
    }
  }
}
```

## Рекомендации

- Убедитесь, что для `.body` задан `overflow: hidden`, иначе анимация не будет корректной.
    
- Время анимации в CSS должно совпадать с ожидаемым поведением.
    
- Компонент хорошо работает с динамическим контентом, включая списки, текст и изображения.
    
- Можно использовать несколько дропдаунов на одной странице, инициализируя их по отдельности.