# CalltouchFormSubmitter.js
Класс для упрощения обработки и отправки данных с форм в сервис Calltouch.<br>
После инициализации на формах с атрибутом `data-calltouch-restapi-form` отслеживается событие `submit`. Перед отправкой формы скрипт находит все инпуты с атрибутом `data-calltouch-param` и вытягивает значения атрибутов `name` и `value` (или `data-value-from`), собирая объект для отправки.<br><br>
**Использует в себе метод обработки события `Faze.on`, иначе говоря зависит от библиотеки [Faze](https://github.com/ThunderTeasers/Faze/wiki)**

## Инициализация
```javascript
new CalltouchFormSubmitter( {siteID: *ID*, modId: *ID*. debug: false} );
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
**`data-calltouch-restapi-form`** - Навешивает на форму отслеживание события `submit`. Предполагается, что данные формы отправляются вне calltouch асинхронным запросом, поэтому для события выполняется метод `preventDefault()`.<br><br>

**`data-calltouch-submit="true"`** - Стандартная отправка формы после передачи данных. Иногда это бывает нужно.