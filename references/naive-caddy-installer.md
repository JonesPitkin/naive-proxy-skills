# naive-caddy-installer

Источник: <https://github.com/Ieveltyanna/naive-caddy-installer>

## Что полезно для skill-а

- Поддерживаются `Debian 12`, `Ubuntu 22.04+` и `Ubuntu 24.04`.
- Предусмотрен one-command install:

```sh
wget -qO- https://raw.githubusercontent.com/Ieveltyanna/naive-caddy-installer/main/setup.sh | sudo bash
```

- Поддержан non-interactive режим:

```sh
wget -qO- https://raw.githubusercontent.com/Ieveltyanna/naive-caddy-installer/main/setup.sh | \
  sudo NAIVE_DOMAIN=proxy.example.com NAIVE_MASK_SITE=https://example.com bash
```

- Скрипт проверяет:
  `root`, архитектуру, публичный `IPv4`, `A`-запись домена, занятость `80/tcp` и `443/tcp`.
- В `README` отдельно указано:
  `Cloudflare orange-cloud` ломает и `ACME`, и `NaiveProxy` tunnel.
- В operational flow есть:
  `systemctl status caddy`, `systemctl restart caddy`, `journalctl -u caddy -f`, `cat /etc/caddy/credentials.txt`.
- Скрипт пишет:
  `/etc/caddy/credentials.txt`, `/root/naive-client-config.json`, `/root/naive-singbox.json`.
- В качестве маски использован `reverse_proxy` к внешнему HTTPS-сайту.

## Что переносим в пакет

- preflight-аудит до установки;
- поддержка ручного и installer-mode сценария;
- примеры URI и `sing-box` JSON;
- рекомендации по подбору `mask site`;
- предупреждение про конфликты `443/tcp`.
