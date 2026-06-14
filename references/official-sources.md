# Official Sources

Этот файл фиксирует канонические источники для `naive-proxy-skills`.

## Основные источники

1. `NaiveProxy`
   - URL: <https://github.com/klzgrad/naiveproxy>
   - Что подтверждает:
     архитектуру `NaiveProxy`, модель `HTTPS/HTTP2`, пример `Caddyfile`, базовый `config.json`, роль padding и требование использовать актуальные client releases.

2. `Caddy Documentation`
   - URL: <https://caddyserver.com/docs/>
   - Что подтверждает:
     общую модель `Caddy`, `Caddyfile`, TLS, reverse proxy, automatic HTTPS и правила конфигурации.

3. `forwardproxy naive fork`
   - URL: <https://github.com/klzgrad/forwardproxy/tree/naive>
   - Что подтверждает:
     `forward_proxy`, `basic_auth`, `probe_resistance`, `hide_ip`, `hide_via`, ограничения по адресам сайта и важность порядка обработки.

4. `naive-caddy-installer`
   - URL: <https://github.com/Ieveltyanna/naive-caddy-installer>
   - Что подтверждает:
     практический install flow для `Debian/Ubuntu`, preflight-проверки, non-interactive запуск, формат выдаваемых клиентских конфигов и operational команды.

5. `DenPiligrim guide`
   - URL: <https://denpiligrim.ru/guides/naive-proxy>
   - Что подтверждает:
     дополнительный русскоязычный operational guide по `NaiveProxy`.

## Политика использования

- Для version-sensitive решений сначала смотреть upstream `NaiveProxy`, `Caddy` и `forwardproxy`.
- `naive-caddy-installer` использовать как проверенный operational reference, но не как единственный источник истины.
- Если сторонний guide расходится с upstream, приоритет у upstream.
