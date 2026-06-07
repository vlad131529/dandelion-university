# Distributed tracing для фронтенда

Предмет: [[02 Предметы/29 Наблюдаемость и аналитика/00 Карта предмета|Наблюдаемость и аналитика]]

## Зачем фронтендеру

Чтобы связать frontend action с backend trace и понять полный путь запроса.

## Что понять

- trace id
- span
- parent span
- trace context
- correlation id
- frontend span
- backend span
- sampling
- OpenTelemetry как идея

## Практика

- описать trace клика по кнопке
- передать correlation id
- найти backend span по frontend error

## Минимальный результат

Ты можешь найти проблему в продакшене, связать ее с релизом или пользовательским сценарием и сформулировать действие: чинить, откатывать, наблюдать или уточнять данные.

