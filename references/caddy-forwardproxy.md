# Caddy Forwardproxy Naive Fork

Источник: <https://github.com/klzgrad/forwardproxy/tree/naive>

## Что важно для skill-а

- `forward_proxy` работает внутри `Caddy`.
- Критичные поддирективы:
  - `basic_auth`
  - `hide_ip`
  - `hide_via`
  - `probe_resistance`
- Для proxy requests адрес сайта должен начинаться с `:443`.
- `probe_resistance` имеет смысл только вместе с `basic_auth`.
- При включении `probe_resistance` сайт должен выглядеть как обычный `Caddy`/web origin для посторонних.
- Нужно внимательно относиться к порядку директив и к тому, как обслуживается cover site.

## Практический вывод

Для `NaiveProxy` skill должен отдавать приоритет конфигурациям, где:

- `:443` объявлен первым;
- есть credentials;
- есть `probe_resistance`;
- есть обычный cover/mask response;
- логирование не раскрывает лишнюю активность пользователей.
