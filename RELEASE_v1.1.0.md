# Release v1.1.0

Дата подготовки: `2026-06-14`

## Что вошло

- интеграция с экосистемой NIDOX на уровне зависимостей и integration docs;
- `SKILL_DEPENDENCIES.md` с required/recommended/optional/audit слоями;
- `NIDOX_INTEGRATION.md` для включения в `nidox-vpn-skills`;
- `comparison.md` со сравнением `NaiveProxy`, `VLESS Reality`, `VLESS WebSocket CDN` и `Hysteria2`;
- `podkop-integration.md` для `Podkop`, `sing-box` и `OpenWrt`-сценариев;
- обновленный `README.md` с dependency map и ролью `NaiveProxy` в NIDOX.

## Проверки перед публикацией

- структура репозитория соответствует текущему стилю NIDOX;
- реальные секреты не обнаружены;
- реальные production IP и credentials не используются;
- основной operational skill по-прежнему требует аудит `80/tcp` и `443/tcp`;
- автоматическая публикация не выполнялась.

## Рекомендуемый commit

```text
docs: align naive-proxy-skills with NIDOX ecosystem v1.1.0
```

## Рекомендуемый tag

```text
v1.1.0
```
