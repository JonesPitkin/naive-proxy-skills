# naive-proxy-skills

`naive-proxy-skills` — standalone skill-пакет NIDOX для Codex по установке, настройке, диагностике и безопасной эксплуатации `NaiveProxy` через `Caddy`.

## Назначение

Пакет нужен для задач, где требуется:

- развернуть `NaiveProxy` на `Debian 12`, `Ubuntu 22.04` или `Ubuntu 24.04`;
- настроить `Caddy` с `forwardproxy naive fork`;
- подготовить маскировочный HTTPS-сайт и клиентские конфиги;
- провести безопасный preflight-аудит перед установкой;
- диагностировать проблемы с `ACME`, `Caddy`, DNS, портами и клиентами Android или `sing-box`.

⚠️ Для использования в составе `nidox-vpn-skills` этот skill должен проходить аудит через `nidox-vpn-detection-defense-skill`.

## Архитектура

`NaiveProxy` работает поверх `HTTPS` и `HTTP/2`. Серверная часть строится на `Caddy` и `github.com/klzgrad/forwardproxy@naive`. Один `Caddy` на `:443` одновременно:

- принимает proxy-туннель клиента с корректными `basic_auth` credentials;
- скрывает наличие proxy через `probe_resistance`;
- обслуживает обычный cover/mask сайт для посторонних посетителей;
- выпускает и обновляет TLS-сертификат.

## Когда использовать NaiveProxy

- Когда нужен `HTTPS/HTTP2`-профиль трафика, близкий к обычному браузерному.
- Когда есть VPS с публичным `IPv4`, домен и прямой доступ к `80/tcp` и `443/tcp`.
- Когда нужен простой стек: один домен, один `Caddy`, один прокси-сервис на `443`.
- Когда важна совместимость с `naive` client, `Exclave`, `NekoBox` и `sing-box`.

## Когда НЕ использовать NaiveProxy

- Когда `443/tcp` уже занят production-сервисом и перенос опасен.
- Когда нужен `Cloudflare CDN` в обычной orange-cloud схеме.
- Когда нет домена с `A`-записью на VPS.
- Когда нельзя открыть `80/tcp` хотя бы на время первичного выпуска сертификата.
- Когда пользователю больше подходит другой transport: `VLESS + Reality`, `Hysteria2`, `WebSocket CDN` или multi-user panel.

## Конфликт с 3x-ui

`NaiveProxy + Caddy` обычно занимает `443/tcp`. Поэтому этот пакет не смешивает `NaiveProxy` с `3x-ui` и требует обязательного аудита конфликтов перед установкой.

Если на сервере уже есть:

- `3x-ui`;
- `Nginx`;
- `Apache`;
- другой `Caddy`;
- контейнер или reverse proxy на `443`;

Codex сначала должен:

1. проверить `ss -tlnp | grep :443`;
2. определить, кто владеет `80/tcp` и `443/tcp`;
3. предложить безопасную схему:
   отдельный VPS, перенос сервиса на другой хост или полная ручная миграция публикации.

Blind install недопустим.

## Отличие от VLESS / Reality / Hysteria2 / WebSocket CDN

- `NaiveProxy` опирается на `HTTPS/HTTP2` и поведение Chromium stack.
- `VLESS / Reality` строится вокруг Xray-транспортов и другой модели маскировки.
- `Hysteria2` использует `UDP/QUIC`, а не классический `HTTP/2`.
- `WebSocket CDN` обычно опирается на CDN-терминацию и другую edge-модель.
- `NaiveProxy` в обычной схеме не предполагает `Cloudflare` в роли публичного прокси между клиентом и origin.

## Почему Cloudflare CDN не подходит для NaiveProxy в обычной схеме

- `orange-cloud` ломает обычный `ACME HTTP-01` flow и мешает прямой публикации origin.
- `NaiveProxy` ожидает прямой `HTTPS/HTTP2`-туннель до origin `Caddy`.
- Cloudflare как reverse proxy меняет сетевое окружение и мешает ожидаемому туннелю.
- Для базовой схемы нужен `DNS only` / grey-cloud.

## Быстрый старт

1. Прочитать корневой [SKILL.md](./SKILL.md).
2. Перейти в [skills/naive-proxy-caddy/SKILL.md](./skills/naive-proxy-caddy/SKILL.md).
3. Сначала выполнить [audit-checklist.md](./skills/naive-proxy-caddy/audit-checklist.md).
4. Затем выбрать:
   ручную установку по [install.md](./skills/naive-proxy-caddy/install.md) или инсталлятор `naive-caddy-installer`.
5. Подготовить клиентский конфиг по [client-config.md](./skills/naive-proxy-caddy/client-config.md) и [sing-box-outbound.md](./skills/naive-proxy-caddy/sing-box-outbound.md).

## Требования

- `Debian 12`, `Ubuntu 22.04` или `Ubuntu 24.04`
- `root`-доступ
- публичный `IPv4`
- домен с `A`-записью на VPS
- открытые `80/tcp` и `443/tcp`
- `Cloudflare DNS only`, если домен размещен в Cloudflare

## Схема портов

| Порт | Назначение | Обязательность |
| --- | --- | --- |
| `80/tcp` | `ACME HTTP-01` во время первичного выпуска сертификата | Обязателен на старте |
| `443/tcp` | `Caddy` + `NaiveProxy` + mask site | Обязателен |
| `10808/tcp` | локальный `SOCKS5` на клиенте `naive` | Локальный, не публикуется на сервере |

## Предупреждения

- Не устанавливать пакет поверх существующего сервиса на `443/tcp` без отдельного аудита.
- Не включать `Cloudflare Proxied` / orange-cloud.
- Не коммитить реальные домены, IP, логины, пароли и `client config`.
- Не выполнять автоматический `apt upgrade` на рабочем сервере без согласования.
- Не менять `firewall` без явного указания пользователя.
- Перед любыми изменениями на VPS подготовить snapshot или backup.

## Структура репозитория

```text
naive-proxy-skills/
├── README.md
├── LICENSE
├── SKILL.md
├── RELEASE_v1.0.0.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── official-sources.md
│   ├── naive-caddy-installer.md
│   ├── denpiligrim-naive-proxy.md
│   └── caddy-forwardproxy.md
├── skills/
│   └── naive-proxy-caddy/
│       ├── SKILL.md
│       ├── install.md
│       ├── caddyfile.md
│       ├── client-config.md
│       ├── android-clients.md
│       ├── sing-box-outbound.md
│       ├── troubleshooting.md
│       ├── security.md
│       └── audit-checklist.md
└── examples/
    ├── Caddyfile.example
    ├── naive-client-config.example.json
    └── sing-box-outbound.example.json
```

## Источники

- [NaiveProxy](https://github.com/klzgrad/naiveproxy)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [forwardproxy naive fork](https://github.com/klzgrad/forwardproxy/tree/naive)
- [naive-caddy-installer](https://github.com/Ieveltyanna/naive-caddy-installer)
- [DenPiligrim guide](https://denpiligrim.ru/guides/naive-proxy)

Детализация и ссылки сохранены в каталоге [references/](./references/).

## Статус проекта

- Статус: `v1.0.0`
- Язык: `Russian`
- Формат: standalone NIDOX skill package
- Production changes: только после ручного аудита конфликтов и сетевого окружения

## Roadmap v1.1

- Добавить отдельный specialist skill для миграции с существующего reverse proxy.
- Добавить more explicit decision tree для выбора mask site.
- Добавить варианты local static cover site и remote reverse-proxy cover site.
- Уточнить матрицу совместимости Android-клиентов по версиям.
