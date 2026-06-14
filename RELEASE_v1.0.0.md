# Release v1.0.0

Дата подготовки: `2026-06-14`

## Что вошло

- standalone-репозиторий `naive-proxy-skills`;
- корневой entrypoint `SKILL.md`;
- primary skill `naive-proxy-caddy`;
- русскоязычные инструкции по install, config, Android clients, `sing-box`, troubleshooting, security и audit;
- examples без реальных секретов;
- MIT License;
- source-backed references по `NaiveProxy`, `Caddy`, `forwardproxy naive fork`, `naive-caddy-installer` и guide от DenPiligrim.

## Границы релиза

- Репозиторий не устанавливает `NaiveProxy` сам по себе.
- Релиз предназначен как skill-пакет и документационная база для Codex.
- Все production-изменения на VPS должны начинаться с аудита конфликтов `80/tcp` и `443/tcp`.

## Известные ограничения

- Источник DenPiligrim рендерится нестабильно для неинтерактивного извлечения; в references сохранена ссылка и подтвержденный краткий тезис из поисковой выдачи.
- Матрица Android-клиентов зафиксирована как operational guidance, а не как vendor-guaranteed compatibility contract.

## Тег релиза

Рекомендуемый tag: `v1.0.0`
