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

## Status

| Component | Status |
| --- | --- |
| Documentation | ✅ Complete |
| Examples | ✅ Complete |
| Android Clients | ✅ Complete |
| Sing-box Integration | ✅ Complete |
| Podkop Integration | ✅ Complete |
| Security Guide | ✅ Complete |
| Troubleshooting | ✅ Complete |
| NIDOX Integration | ✅ Complete |
| Detection Defense Audit | ⚠ Recommended |

- `Documentation` — базовые и specialist docs для архитектуры, установки, сравнения и интеграции готовы.
- `Examples` — примеры `Caddyfile`, `naive-client-config.json` и `sing-box outbound` подготовлены в placeholder-виде.
- `Android Clients` — выделен отдельный раздел по `Exclave`, `NekoBox` и related clients.
- `Sing-box Integration` — описан отдельный `naive` outbound и client-side integration workflow.
- `Podkop Integration` — подготовлен отдельный документ по использованию `NaiveProxy` вместе с `Podkop` и `OpenWrt`.
- `Security Guide` — сформулированы правила по credentials, backup, firewall и operational hygiene.
- `Troubleshooting` — есть отдельный документ с типовыми ошибками и командами диагностики.
- `NIDOX Integration` — добавлены dependency map, integration notes и release-ready корневые документы.
- `Detection Defense Audit` — аудит остается рекомендуемым финальным слоем перед production-внедрением.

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

## Skill Dependencies

```text
network-fundamentals
        ↓
naive-proxy-caddy
        ↓
nidox-vpn-detection-defense-skill
```

- `network-fundamentals` является базовым источником сетевых знаний: DNS, порты, TLS, reverse proxy, маршрутизация, firewall и host-side диагностика.
- `naive-proxy-caddy` использует этот фундамент для настройки `NaiveProxy`, `Caddy`, mask site, клиентских конфигов и preflight-аудита.
- Перед внедрением в реальную инфраструктуру рекомендуется аудит через `nidox-vpn-detection-defense-skill`, чтобы отдельно проверить detection surface, publication mistakes и operational risks.

Подробности вынесены в [SKILL_DEPENDENCIES.md](./SKILL_DEPENDENCIES.md).

## Место NaiveProxy в экосистеме NIDOX

```text
Network Fundamentals
        ↓
Sing-box
        ↓
NaiveProxy
        ↓
Podkop
        ↓
Detection Defense Audit
```

- `Network Fundamentals` дает базовую модель того, как работают адресация, DNS, TLS, сокеты, порты, NAT и диагностика сетевых проблем.
- `Sing-box` выступает как клиентский и routing-layer инструмент, через который `NaiveProxy` часто используется как `outbound` или upstream-прокси.
- `NaiveProxy` закрывает сценарии HTTPS/HTTP2-маскировки на VPS и дает браузероподобный transport profile.
- `Podkop` использует `sing-box` и помогает встроить `NaiveProxy` в маршрутизацию на `OpenWrt`, в том числе для selective proxy-сценариев.
- `Detection Defense Audit` завершает цепочку и нужен для финальной проверки operational security перед реальным внедрением.

## Related NIDOX Skills

- `network-fundamentals`
  Назначение: базовый слой сетевых знаний.
  Когда используется: при разборе DNS, TLS, портов, reverse proxy, routing и firewall.
  Почему связан с NaiveProxy: без этого слоя невозможно безопасно объяснять preflight-аудит и публикацию `NaiveProxy`.
- `podkop-skills`
  Назначение: маршрутизация и policy logic на `OpenWrt`.
  Когда используется: когда `NaiveProxy` нужно встроить в роутерную схему через `Podkop`.
  Почему связан с NaiveProxy: `Podkop` может использовать `NaiveProxy` как transport через `sing-box`.
- `sing-box-skills`
  Назначение: конфигурация transport-ов, outbounds, routing и client logic.
  Когда используется: когда нужен `naive` outbound, JSON-конфиг или сложная маршрутизация.
  Почему связан с NaiveProxy: `sing-box` часто выступает клиентским слоем для `NaiveProxy`.
- `cloudflare-skills`
  Назначение: DNS, edge, TLS, proxy/CDN и публикация через Cloudflare.
  Когда используется: когда домен пользователя обслуживается через Cloudflare или нужно объяснить ограничения edge-публикации.
  Почему связан с NaiveProxy: помогает корректно объяснить, почему `Cloudflare Proxied` не подходит для обычной схемы `NaiveProxy`.
- `nidox-vpn-detection-defense-skill`
  Назначение: финальный аудит detection surface и publication risks.
  Когда используется: перед production-внедрением VPN или proxy-схемы.
  Почему связан с NaiveProxy: позволяет отдельно проверить следы публикации, ошибки маскировки и transport-side риски.

## NIDOX Ecosystem Map

```text
network-fundamentals
        ↓
sing-box-skills
        ↓
naive-proxy-skills
        ↓
podkop-skills
        ↓
nidox-vpn-detection-defense-skill
```

- `network-fundamentals` формирует базовую сетевую модель.
- `sing-box-skills` добавляет transport и routing layer для клиентской стороны.
- `naive-proxy-skills` закрывает VPS-side pattern `NaiveProxy + Caddy`.
- `podkop-skills` помогает встроить эту схему в `OpenWrt` и домашнюю маршрутизацию.
- `nidox-vpn-detection-defense-skill` выполняет финальный контроль operational и detection-рисков.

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
├── ARCHITECTURE.md
├── ROADMAP.md
├── SKILL_DEPENDENCIES.md
├── NIDOX_INTEGRATION.md
├── CHANGELOG.md
├── RELEASE_v1.0.0.md
├── RELEASE_v1.1.0.md
├── RELEASE_v1.2.0.md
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
│       ├── comparison.md
│       ├── podkop-integration.md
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

- Основные внешние источники собраны в [references/official-sources.md](./references/official-sources.md).
- Дополнительные source-backed notes:
  [references/naive-caddy-installer.md](./references/naive-caddy-installer.md),
  [references/caddy-forwardproxy.md](./references/caddy-forwardproxy.md),
  [references/denpiligrim-naive-proxy.md](./references/denpiligrim-naive-proxy.md).

Детализация и ссылки сохранены в каталоге [references/](./references/).

## Архитектура и планы

- Архитектурное описание: [ARCHITECTURE.md](./ARCHITECTURE.md)
- План развития: [ROADMAP.md](./ROADMAP.md)
- Release notes текущей подготовки: [RELEASE_v1.2.0.md](./RELEASE_v1.2.0.md)
- История изменений: [CHANGELOG.md](./CHANGELOG.md)

## Статус репозитория

- Статус: `v1.2.0` prepared, not published
- Язык: `Russian`
- Формат: standalone NIDOX skill package
- Production changes: только после ручного аудита конфликтов и сетевого окружения
