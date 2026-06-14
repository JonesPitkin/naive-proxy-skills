# Caddyfile

## Базовые принципы

- `:443` должен быть указан первым.
- Нужны `basic_auth`, `hide_ip`, `hide_via` и `probe_resistance`.
- Для посторонних пользователей должен открываться обычный cover/mask сайт.
- `Caddy` может либо reverse-proxy-ить внешний mask site, либо отдавать локальный статический сайт.

## Рекомендуемый шаблон

См. пример: [../../examples/Caddyfile.example](../../examples/Caddyfile.example)

```caddyfile
{
  order forward_proxy before file_server
  log {
    exclude http.log.error
  }
}

:443, proxy.example.com {
  tls admin@example.com
  encode gzip zstd

  route {
    forward_proxy {
      basic_auth naiveuser strongpassword
      hide_ip
      hide_via
      probe_resistance
    }

    reverse_proxy https://example.com {
      header_up Host {upstream_hostport}
      header_up X-Forwarded-Host {host}
    }
  }
}
```

## Что здесь важно

- `route` помогает явно задать поведение внутри одного site block.
- `probe_resistance` скрывает сам факт наличия proxy для обычных запросов.
- `reverse_proxy` на mask site дает правдоподобный HTTP-ответ для посторонних.
- `exclude http.log.error` уменьшает лишнее логирование чувствительных событий.

## Когда не использовать этот шаблон без изменений

- Если на сервере уже есть production `Caddy`.
- Если `443/tcp` обслуживает другой сервис.
- Если нужен локальный cover site вместо внешнего `reverse_proxy`.
- Если сертификат должен выпускаться не через стандартный public `ACME` flow.
