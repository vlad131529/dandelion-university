# Производительность React

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

Производительность React - это не только `memo`. Нужно понимать причину лишних рендеров, размер бандла, работу списков, сетевые задержки и границы кеширования.

## Подтемы

1. Измерение перед оптимизацией.
2. React DevTools Profiler.
3. Лишние рендеры.
4. `memo`.
5. `useMemo`.
6. `useCallback`.
7. Стабильные props.
8. Context splitting.
9. Selector subscriptions.
10. Виртуализация списков.
11. Code splitting.
12. Lazy loading.
13. Suspense boundaries.
14. Bundle analysis.
15. Web Vitals.
16. Производительность форм.
17. Производительность таблиц.

## Практика

1. Найти лишний рендер через Profiler.
2. Исправить его без слепого добавления `memo` везде.
3. Виртуализировать длинный список.
4. Разделить тяжелый route через lazy loading.

## Литература

1. React API - memo: https://react.dev/reference/react/memo
2. React API - useMemo: https://react.dev/reference/react/useMemo
3. React API - useCallback: https://react.dev/reference/react/useCallback
4. web.dev - Web Vitals: https://web.dev/vitals/
