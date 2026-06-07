# Context

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

Context решает передачу значения через дерево, но не является универсальной заменой state manager. Важно понимать границы применения и влияние на рендеры.

## Подтемы

1. Provider и Consumer через `useContext`.
2. Когда context уместен.
3. Theme, locale, auth session, feature flags.
4. Context splitting.
5. Значение provider и лишние рендеры.
6. Context + reducer.
7. Context как dependency injection.
8. Почему не надо класть все состояние в один context.

## Практика

1. Сделать theme provider.
2. Разделить один большой context на два маленьких.
3. Прокинуть сервис API через context и сравнить с прямым импортом.

## Литература

1. React Docs - Passing Data Deeply with Context: https://react.dev/learn/passing-data-deeply-with-context
2. React Docs - Scaling Up with Reducer and Context: https://react.dev/learn/scaling-up-with-reducer-and-context
