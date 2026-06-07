# Zustand

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

Zustand - легкий external store для клиентского состояния. Хорош для UI-состояния, настроек, небольших доменных сценариев и случаев, где Context начинает мешать.

## Подтемы

1. Создание store.
2. Selectors.
3. Actions.
4. Иммутабельные обновления.
5. TypeScript.
6. Middleware.
7. Devtools.
8. Persist.
9. Slices pattern.
10. Derived values.
11. Когда Zustand не нужен.
12. Почему server state не стоит хранить в Zustand.

## Практика

1. Сделать store для UI-фильтров и выбранной темы.
2. Добавить selectors, чтобы компоненты не ререндерились от лишних полей.
3. Добавить persist для локальных настроек.
4. Не класть список задач с сервера в Zustand, а объяснить почему.

## Литература

1. Zustand - Introduction: https://zustand.docs.pmnd.rs/getting-started/introduction
2. Zustand - Updating state: https://zustand.docs.pmnd.rs/guides/updating-state
3. Zustand - TypeScript guide: https://zustand.docs.pmnd.rs/guides/typescript
4. Zustand - Devtools middleware: https://zustand.docs.pmnd.rs/middlewares/devtools
