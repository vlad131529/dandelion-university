# HTTP caching CDN и ETag

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать, почему пользователь видит старый JS, почему 304 быстрее, как работают immutable assets и зачем нужны хеши в именах файлов.

## Что понять

- browser cache
- shared cache
- CDN cache
- Cache-Control
- max-age
- no-cache
- no-store
- immutable
- ETag
- Last-Modified
- 304 Not Modified
- cache busting
- hashed filenames
- stale-while-revalidate

## Практика

- найти Cache-Control у JS и картинки
- поймать 200 from disk cache и 304
- объяснить разницу no-cache и no-store
- проверить hashed asset после сборки

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
2. https://developer.mozilla.org/docs/Web/HTTP/Reference/Headers/Cache-Control
3. https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag
