# Архитектура React-приложения

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

Архитектура нужна, чтобы приложение росло без хаоса: где лежат компоненты, фичи, shared-код, API layer, state, роуты, тесты и доменные правила.

## Подтемы

1. Feature-based structure.
2. Shared UI.
3. Entities и features.
4. Pages/routes.
5. API layer.
6. Domain layer без фанатизма.
7. Dependency direction.
8. Public API модулей.
9. Barrel files: где можно и где опасно.
10. Absolute imports.
11. Code splitting.
12. Error boundaries.
13. Provider composition.
14. Конфигурация приложения.
15. Feature flags.
16. Архитектурные запахи: циклические зависимости, общий `utils`, толстые компоненты.

## Практика

1. Разложить todo-приложение по feature-based структуре.
2. Вынести API layer из компонентов.
3. Сделать публичный API фичи через `index.ts`.
4. Найти и убрать циклическую зависимость.

## Литература

1. React Docs - Thinking in React: https://react.dev/learn/thinking-in-react
2. Feature-Sliced Design: https://feature-sliced.design/
