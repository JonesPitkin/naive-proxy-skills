# SKILL_DEPENDENCIES

```yaml
requires:
  - network-fundamentals
recommended:
  - podkop-skills
  - sing-box-skills
optional:
  - cloudflare-skills
audit:
  - nidox-vpn-detection-defense-skill
```

## Пояснение

### requires

- `network-fundamentals`
  Обязательная база по DNS, TCP/UDP, TLS, reverse proxy, портам, routing и базовой сетевой диагностике. Без этого слоя `naive-proxy-caddy` рискует давать operational guidance без фундаментального контекста.

### recommended

- `podkop-skills`
  Рекомендуемы, когда `NaiveProxy` нужно использовать не только как standalone VPS proxy, но и как часть маршрутизации на `OpenWrt` через `Podkop`.
- `sing-box-skills`
  Рекомендуемы для задач, где нужен `naive` outbound, клиентский JSON, selective routing или интеграция `NaiveProxy` в более широкую transport-схему.

### optional

- `cloudflare-skills`
  Полезны для объяснения, почему `Cloudflare Proxied` не подходит для базовой схемы `NaiveProxy`, и для проверки DNS/TLS-side ограничений, если домен живет в Cloudflare.

### audit

- `nidox-vpn-detection-defense-skill`
  Рекомендуемый финальный аудиторский слой перед production-внедрением в реальную инфраструктуру NIDOX или пользовательский VPS.
