# Android-клиенты

## Рекомендуемые варианты

- `Exclave + Naive plugin`
- `NekoBox / NekoRay / SagerNet family`

## Exclave + Naive plugin

Рекомендуемый flow:

1. Установить `Exclave`.
2. Установить `Naive plugin`.
3. Импортировать URI или QR.
4. Подключиться и проверить внешний IP.

## NekoBox / NekoRay / SagerNet family

Обычно эти клиенты умеют URI формата:

```text
naive+https://user:pass@host:port?padding=1#tag
```

## Важные предупреждения

- Некоторые клиенты плохо импортируют `naive URI`.
- Если импорт URI нестабилен, использовать JSON-конфиг.
- Для `Karing` и части клиентов на базе `sing-box` надежнее импортировать `outbound JSON`, а не URI.

## Типовые проблемы

- `QR` не импортируется в `Exclave`.
- `Karing` импортирует URI, но соединение не работает.
- Локальный клиент не поднимает `127.0.0.1:10808`.

Для диагностики использовать [troubleshooting.md](troubleshooting.md).
