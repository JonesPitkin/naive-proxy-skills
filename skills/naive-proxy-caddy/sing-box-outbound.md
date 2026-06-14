# sing-box outbound

Некоторые клиенты плохо импортируют `naive+https://` URI. Для таких случаев лучше использовать JSON-конфиг.

См. пример: [../../examples/sing-box-outbound.example.json](../../examples/sing-box-outbound.example.json)

## Пример outbound

```json
{
  "type": "naive",
  "tag": "NaiveProxy",
  "server": "proxy.example.com",
  "server_port": 443,
  "username": "user",
  "password": "pass",
  "tls": {
    "enabled": true,
    "server_name": "proxy.example.com",
    "utls": {
      "enabled": true,
      "fingerprint": "chrome"
    }
  }
}
```

## Что здесь важно

- `type` должен быть `naive`;
- `server_name` должен совпадать с доменом сертификата;
- `utls.fingerprint = chrome` полезен для более реалистичного клиентского TLS-профиля;
- реальные credentials не должны попадать в git.

## Когда выбирать JSON вместо URI

- клиент импортирует URI, но не поднимает соединение;
- у клиента нестабильный parser;
- нужно явно контролировать TLS-параметры;
- используется `Karing` или другой клиент, где naive URI работает неустойчиво.
