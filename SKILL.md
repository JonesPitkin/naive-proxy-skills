---
name: naive-proxy-skills
description: Главный entrypoint standalone-репозитория NIDOX по NaiveProxy через Caddy. Использовать для маршрутизации задач по архитектуре, установке, preflight-аудиту, клиентским конфигам, диагностике и безопасной эксплуатации skill-а naive-proxy-caddy.
---

# Naive Proxy Skills

Используй этот корневой skill как entrypoint, когда задача связана с `NaiveProxy`, но еще не зафиксирован рабочий шаг.

## Назначение

Репозиторий содержит один primary skill:

- `naive-proxy-caddy` — установка, аудит конфликтов, конфигурация `Caddy`, клиентские настройки, Android, `sing-box`, troubleshooting и security.

## Правило выбора

Если задача связана с любым из пунктов ниже, переходи в `skills/naive-proxy-caddy/SKILL.md`:

- нужно объяснить архитектуру `NaiveProxy`;
- нужно подготовить или проверить `Caddyfile`;
- нужно провести preflight-аудит `80/tcp`, `443/tcp`, DNS и `Cloudflare`;
- нужно подготовить `naive-client-config.json`, URI или `sing-box` outbound;
- нужно диагностировать `ACME`, `Caddy`, credentials, Android import или ошибки клиента.

## Обязательные ограничения

- Не смешивай этот skill с `3x-ui`.
- Не предлагай blind install на VPS с уже занятым `443/tcp`.
- Если используется домен в `Cloudflare`, сначала требуй `DNS only` / grey-cloud.
- Не публикуй реальные секреты в ответах, примерах и git-истории.

## Что читать дальше

- Основной workflow: [skills/naive-proxy-caddy/SKILL.md](skills/naive-proxy-caddy/SKILL.md)
- Источники: [references/official-sources.md](references/official-sources.md)
- Release note: [RELEASE_v1.0.0.md](RELEASE_v1.0.0.md)
