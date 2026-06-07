# Текстовые кодировки ASCII Unicode UTF-8

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать кракозябры, emoji, длину строки, байты в запросе, TextEncoder/TextDecoder и проблемы с legacy-данными.

## Что понять

- ASCII
- Unicode
- code point
- UTF-8
- UTF-16 внутри JavaScript-строк
- surrogate pair
- emoji и длина строки
- нормализация Unicode
- mojibake
- TextEncoder и TextDecoder

## Практика

- закодировать строку через TextEncoder
- сравнить string.length и количество символов для emoji
- разобрать пример битой кодировки
- проверить Unicode normalization

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/API/Encoding_API
2. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
3. https://unicode.org/standard/standard.html
