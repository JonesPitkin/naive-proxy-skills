# NIDOX Integration

## Куда помещается skill внутри nidox-vpn-skills

В составе мета-репозитория `nidox-vpn-skills` основной skill логично размещается как отдельный пакет:

```text
nidox-vpn-skills/
└── naive-proxy-skills/
    ├── README.md
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/
    ├── examples/
    └── skills/
        └── naive-proxy-caddy/
```

Если потребуется встроенный режим без отдельного standalone-пакета, рабочий каталог skill-а:

```text
nidox-vpn-skills/naive-proxy-skills/skills/naive-proxy-caddy/
```

## Обязательные зависимости

- `network-fundamentals`
- `naive-proxy-caddy`
- `nidox-vpn-detection-defense-skill` как рекомендуемый финальный аудит

Дополнительно по сценарию:

- `sing-box-skills`
- `podkop-skills`
- `cloudflare-skills`

## Проверки перед публикацией

1. Убедиться, что в examples и docs нет реальных секретов.
2. Убедиться, что нет реальных production-доменов, IP, логинов и паролей.
3. Проверить, что все source-ссылки актуальны и сохранены в `references/`.
4. Проверить, что `README.md`, `SKILL.md` и `agents/openai.yaml` согласованы между собой.
5. Проверить, что `naive-proxy-caddy` не смешивается с `3x-ui` и везде требует аудит `443/tcp`.
6. Проверить, что release files и changelog отражают текущее состояние репозитория.

## Какие документы должны присутствовать

- `README.md`
- `SKILL.md`
- `agents/openai.yaml`
- `references/`
- `examples/`
- `SKILL_DEPENDENCIES.md`
- `NIDOX_INTEGRATION.md`
- `RELEASE_v1.x.x.md`
- `CHANGELOG.md`
- `skills/naive-proxy-caddy/` со specialist docs

## Интеграционная цель

Роль этого репозитория в экосистеме NIDOX — закрыть нишу `NaiveProxy + Caddy` как отдельного transport и publication pattern, не смешивая его с `3x-ui` и не подменяя им `Reality`, `Hysteria2` или CDN-схемы там, где они подходят лучше.
