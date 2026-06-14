# Клиентские конфигурации

## naive-client-config.json

См. пример: [../../examples/naive-client-config.example.json](../../examples/naive-client-config.example.json)

Минимальный формат:

```json
{
  "listen": "socks://127.0.0.1:10808",
  "proxy": "https://user:pass@proxy.example.com:443"
}
```

После запуска `naive` локально появляется `SOCKS5` на `127.0.0.1:10808`.

## URI-формат

Стандартная строка для Android-клиентов семейства `SagerNet`:

```text
naive+https://user:pass@host:port?padding=1#tag
```

Пример:

```text
naive+https://user:pass@proxy.example.com:443?padding=1#NaiveProxy
```

## Что значит padding=1

`padding=1` включает режим padding, на котором и строится один из ключевых механизмов `NaiveProxy` для маскировки длины и формы трафика на `HTTP/2`-туннеле.

Практическое правило:

- если клиент умеет этот параметр, его нужно включать;
- если конкретный клиент URI игнорирует, лучше переходить на JSON-конфиг.

## Проверка клиента

```sh
curl --socks5-hostname 127.0.0.1:10808 https://ifconfig.me
```

Ожидаемый результат: внешний IP VPS.
