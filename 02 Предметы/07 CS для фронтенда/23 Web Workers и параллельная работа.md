# Web Workers и параллельная работа

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы выносить тяжелые вычисления с main thread, не блокировать UI и понимать обмен данными между потоками.

## Что понять

- main thread
- worker thread
- Dedicated Worker
- Shared Worker как обзор
- postMessage
- structured clone
- Transferable objects
- Comlink как идея
- ограничения DOM в worker
- когда worker не нужен

## Практика

- создать worker для тяжелого расчета
- передать ArrayBuffer как transferable
- сравнить UI до и после worker
- объяснить стоимость сериализации сообщений

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API
2. https://developer.mozilla.org/en-US/docs/Web/API/Worker/postMessage
3. https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm
