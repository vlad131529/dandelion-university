# Сжатие gzip Brotli и размеры бандла

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы отличать исходный размер, gzip/brotli transfer size, parse cost и реальную цену JavaScript для пользователя.

## Что понять

- compression
- gzip
- Brotli
- Content-Encoding
- Accept-Encoding
- minification
- tree shaking
- bundle size
- parse/compile cost
- source map size
- compression ratio
- когда JSON хорошо сжимается

## Практика

- сравнить resource size и transfer size
- проверить Content-Encoding
- найти самый дорогой JS chunk
- объяснить почему 500 KB JS хуже 500 KB изображения

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Encoding
2. https://web.dev/learn/performance/optimize-javascript
3. https://web.dev/articles/reduce-network-payloads-using-text-compression
