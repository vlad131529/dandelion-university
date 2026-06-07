# HTTP/2, HTTP/3 и приоритеты ресурсов

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать multiplexing, connection limits, resource hints и почему старые советы про объединение всех файлов уже не всегда верны.

## Что понять

- HTTP/1.1
- HTTP/2
- HTTP/3
- multiplexing
- head-of-line blocking как идея
- QUIC как транспорт для HTTP/3
- connection coalescing
- resource hints
- preload
- prefetch
- preconnect
- fetchpriority

## Практика

- посмотреть protocol в Network
- найти h2 или h3
- сравнить много мелких ресурсов в HTTP/2
- добавить preload только для критичного ресурса

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/HTTP
2. https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/preload
3. https://web.dev/articles/fetch-priority
