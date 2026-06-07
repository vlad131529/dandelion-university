# DNS IP TCP UDP и TLS для веба

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать задержки, handshake, HTTPS, preconnect, проблемы с доменами, CDN и почему первый запрос может быть дорогим.

## Что понять

- DNS lookup
- IP
- TCP
- UDP
- TLS
- HTTPS
- handshake
- round trip
- latency
- connection reuse
- preconnect
- CDN edge
- certificate

## Практика

- открыть waterfall и найти DNS/TCP/TLS
- сравнить первый и повторный запрос
- добавить preconnect для внешнего домена
- объяснить путь от URL до первого байта

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Understanding_latency
2. https://developer.mozilla.org/en-US/docs/Glossary/TLS
3. https://developer.mozilla.org/en-US/docs/Web/HTTP
