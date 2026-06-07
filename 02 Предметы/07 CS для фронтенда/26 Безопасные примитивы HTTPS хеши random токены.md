# Безопасные примитивы: HTTPS, хеши, random, токены

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать базовые слова безопасности без попытки стать криптографом: HTTPS, хеш, подпись, secure random, токены и Web Crypto.

## Что понять

- HTTPS
- TLS
- hash
- salt как идея
- signature как идея
- JWT как формат токена
- secure random
- crypto.getRandomValues
- SubtleCrypto
- почему не писать свою криптографию
- секреты не живут во фронтенде

## Практика

- сгенерировать random bytes через crypto.getRandomValues
- посчитать SHA-256 через SubtleCrypto
- объяснить разницу hash и encryption
- разобрать почему frontend не может хранить секретный ключ

## Минимальный результат

Ты можешь объяснить тему простыми словами, показать ее в браузере или DevTools и назвать типичную фронтенд-ошибку, которую эта тема помогает найти.

## Источники

1. https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues
2. https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto
3. https://developer.mozilla.org/en-US/docs/Glossary/HTTPS
