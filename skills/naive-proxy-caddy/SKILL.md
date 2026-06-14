---
name: naive-proxy-caddy
description: Устанавливать, настраивать, диагностировать и безопасно эксплуатировать NaiveProxy через Caddy на VPS с обязательным аудитом конфликтов 80/443, проверкой DNS, Cloudflare mode и клиентской совместимости.
---

# NaiveProxy Caddy

Используй этот skill для задач по `NaiveProxy` на VPS, если нужен полный operational workflow: аудит, установка, `Caddyfile`, клиенты, Android, `sing-box`, troubleshooting и security.

## Обязательный порядок работы

1. Сначала выполнить [audit-checklist.md](audit-checklist.md).
2. Убедиться, что `443/tcp` не занят `3x-ui`, `Nginx`, `Apache`, другим `Caddy` или контейнером.
3. Проверить:
   - `root`-доступ;
   - публичный `IPv4`;
   - `A`-запись домена;
   - доступность `80/tcp` и `443/tcp`;
   - `Cloudflare DNS only`.
4. Только потом выбирать способ установки:
   - ручной: [install.md](install.md)
   - installer-mode: [install.md](install.md)
5. После установки подготовить клиента:
   - desktop/CLI: [client-config.md](client-config.md)
   - Android: [android-clients.md](android-clients.md)
   - `sing-box`: [sing-box-outbound.md](sing-box-outbound.md)
   - сравнение transport-паттернов: [comparison.md](comparison.md)
   - интеграция с `Podkop`: [podkop-integration.md](podkop-integration.md)
6. Для ошибок переходить в [troubleshooting.md](troubleshooting.md).
7. Для production hygiene всегда применять [security.md](security.md).

## Архитектура

- `NaiveProxy` работает поверх `HTTPS/HTTP2`.
- Серверная сторона строится на `Caddy` с `github.com/klzgrad/forwardproxy@naive`.
- Один `Caddy` на `:443` одновременно:
  - обслуживает `CONNECT`-туннель proxy-клиента;
  - скрывает proxy через `probe_resistance`;
  - отдает обычный cover/mask сайт для посторонних.
- Для чужого клиента без корректных credentials сайт должен выглядеть как обычный HTTPS origin.

## Ключевые решения

- Не смешивать этот skill с `3x-ui`.
- Не использовать `Cloudflare orange-cloud`.
- Не открывать лишние порты.
- Не заменять preflight-аудит blind install-скриптом.
- Не публиковать реальные credentials в git и чатах.

## Что читать по ситуации

- Установка и preflight: [install.md](install.md)
- Конфигурация `Caddy`: [caddyfile.md](caddyfile.md)
- URI и `naive-client-config.json`: [client-config.md](client-config.md)
- Android: [android-clients.md](android-clients.md)
- `sing-box`: [sing-box-outbound.md](sing-box-outbound.md)
- Сравнение с `Reality`, `Hysteria2` и CDN-схемами: [comparison.md](comparison.md)
- `Podkop`, `OpenWrt` и `sing-box` integration: [podkop-integration.md](podkop-integration.md)
- Ошибки и диагностика: [troubleshooting.md](troubleshooting.md)
- Security: [security.md](security.md)
- Обязательный чеклист: [audit-checklist.md](audit-checklist.md)
