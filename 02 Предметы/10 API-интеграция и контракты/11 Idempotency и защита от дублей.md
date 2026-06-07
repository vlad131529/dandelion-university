# Idempotency и защита от дублей

Предмет: [[02 Предметы/10 API-интеграция и контракты/00 Карта предмета|API-интеграция и контракты]]

## Зачем фронтендеру

Чтобы двойной клик, retry или плохая сеть не создавали дубликаты заказов и действий.

## Что понять

- idempotency key
- duplicate request
- double submit
- disabled pending button
- retry after mutation
- deduplication
- client request id
- server guarantees

## Практика

- защитить форму от double submit
- спроектировать idempotency key
- объяснить риск повторного POST

## Минимальный результат

Ты можешь применить тему в реальном фронтенд-проекте, объяснить основные риски и проверить результат в коде, браузере или DevTools.

