# TanStack Query

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

TanStack Query закрывает большую часть работы с server state: кеш, синхронизацию, stale-данные, retry, invalidation, mutations, optimistic updates и Devtools.

## Подтемы

1. QueryClient.
2. QueryClientProvider.
3. Query keys.
4. Query function.
5. `useQuery`.
6. `useMutation`.
7. Invalidation.
8. Optimistic updates.
9. Pagination.
10. Infinite queries.
11. Prefetching.
12. Retries.
13. Background refetching.
14. Suspense mode.
15. Devtools.
16. Организация query hooks в приложении.
17. Ошибки: нестабильные keys, смешивание с Zustand, ручное дублирование кеша.

## Практика

1. Подключить QueryClient.
2. Сделать `useTasksQuery` и `useCreateTaskMutation`.
3. Настроить invalidation после создания задачи.
4. Сделать optimistic update для toggle completed.
5. Проверить поведение через TanStack Query Devtools.

## Литература

1. TanStack Query - Overview: https://tanstack.com/query/latest/docs/framework/react/overview
2. TanStack Query - Quick Start: https://tanstack.com/query/latest/docs/framework/react/quick-start
3. TanStack Query - Query Keys: https://tanstack.com/query/latest/docs/framework/react/guides/query-keys
4. TanStack Query - Mutations: https://tanstack.com/query/latest/docs/framework/react/guides/mutations
5. TanStack Query - Optimistic Updates: https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates
