# SOLID в React

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

SOLID в React - это не попытка натянуть ООП на компоненты. Это способ видеть ответственность, зависимости, расширяемость и устойчивость компонентного API.

## Принципы

1. Single Responsibility Principle: компонент или hook должен иметь понятную причину для изменения.
2. Open/Closed Principle: расширяем поведение через композицию, props, slots, adapters, не ломая существующий компонент.
3. Liskov Substitution Principle: варианты компонента должны сохранять ожидаемый контракт.
4. Interface Segregation Principle: не заставлять потребителя передавать props, которые ему не нужны.
5. Dependency Inversion Principle: высокоуровневый UI не должен жестко зависеть от конкретного API-клиента, storage или аналитики.

## React-практики

1. Разделять UI, state/model и API layer.
2. Не смешивать запросы, форматирование, валидацию и разметку в одном компоненте.
3. Проектировать props как маленький публичный контракт.
4. Использовать композицию вместо boolean-пропсов, когда вариантов становится много.
5. Вводить adapter/facade для внешних библиотек.
6. Прокидывать зависимости через props/context там, где это улучшает тестируемость.
7. Не делать универсальный компонент, который знает слишком много сценариев.
8. Держать feature boundary и не импортировать внутренности чужой фичи.

## Практика

1. Найти компонент с 3+ причинами для изменения и разделить его.
2. Убрать boolean explosion через композицию или variants.
3. Сделать adapter над API-клиентом.
4. Написать тест, где dependency injection позволяет заменить реальный сервис фейком.
5. Проверить props компонента на Interface Segregation.

## Литература

1. React Docs - Thinking in React: https://react.dev/learn/thinking-in-react
2. React Docs - Separating Events from Effects: https://react.dev/learn/separating-events-from-effects
3. React Docs - Reusing Logic with Custom Hooks: https://react.dev/learn/reusing-logic-with-custom-hooks
