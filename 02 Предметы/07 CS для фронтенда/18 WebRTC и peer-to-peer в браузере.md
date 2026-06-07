# WebRTC и peer-to-peer в браузере

Предмет: [[02 Предметы/07 CS для фронтенда/00 Карта предмета|CS для фронтенда]]

## Зачем фронтендеру

Чтобы понимать видеозвонки, аудио, демонстрацию экрана, peer-to-peer передачу данных и почему для WebRTC все равно часто нужен сервер для сигналинга.

## Что понять

- peer-to-peer соединение
- signaling
- ICE
- STUN
- TURN
- NAT traversal
- media stream
- tracks
- getUserMedia
- getDisplayMedia
- RTCPeerConnection
- RTCDataChannel
- offer и answer
- ICE candidates
- permissions в браузере
- задержка и качество сети
- fallback через TURN
- отличие WebRTC от WebSocket
- где WebRTC уместен во фронтенде
- где WebRTC слишком сложен

## Практика

- описать поток подключения двух клиентов через signaling
- получить media stream с камеры или микрофона в маленькой песочнице
- разобрать, зачем нужен STUN/TURN
- сравнить WebRTC DataChannel и WebSocket для обмена сообщениями
- выписать браузерные permission-состояния для камеры, микрофона и экрана

## Минимальный результат

Ты можешь объяснить архитектуру простого WebRTC-звонка: браузеры, signaling-сервер, STUN/TURN, media stream и основные точки отказа.
