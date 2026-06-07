# Secrets management

Предмет: [[02 Предметы/28 Front Ops/00 Карта предмета|Front Ops]]

## Зачем фронтендеру

Чтобы не утекали токены, ключи и доступы через frontend bundle, CI logs, env-файлы и preview окружения.

## Что понять

- secret
- public variable
- CI secret
- masked secret
- protected secret
- rotation
- least privilege
- secret scanning
- env file риск
- logs leak
- frontend cannot keep secret
- token scope
- temporary credentials

## Практика

- разделить public env и secrets
- найти места возможной утечки секрета
- описать rotation токена
- проверить, что secret не печатается в logs

## Минимальный результат

Ты можешь объяснить тему на уровне рабочего фронтенд-проекта, найти соответствующие конфиги или команды и диагностировать типовую поломку.



