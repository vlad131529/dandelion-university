# Event loop, task, microtask и кадр рендера

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать async/await, Promise, setTimeout, input lag, requestAnimationFrame и почему тяжелый JS блокирует интерфейс.

## Что понять

- call stack
- heap
- event loop
- task queue
- microtask queue
- Promise jobs
- setTimeout
- requestAnimationFrame
- render frame
- long task
- main thread
- input delay

## Практика

- предсказать порядок логов с Promise и setTimeout
- поймать long task в Performance panel
- перенести визуальное обновление в requestAnimationFrame
- разбить тяжелую работу на куски

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop
2. https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame
3. https://web.dev/articles/optimize-long-tasks
