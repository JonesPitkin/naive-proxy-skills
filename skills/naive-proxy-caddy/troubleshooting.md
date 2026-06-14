# Troubleshooting

## Базовые команды

```sh
systemctl status caddy
systemctl restart caddy
journalctl -u caddy -f
cat /etc/caddy/credentials.txt
ss -tlnp | grep :443
dig +short example.com
curl -v https://example.com
curl --socks5-hostname 127.0.0.1:10808 https://ifconfig.me
```

## ACME 403 / сертификат не выпускается

Проверить:

- домен указывает на VPS;
- `Cloudflare` выключен как orange-cloud;
- `80/tcp` доступен в момент выпуска сертификата;
- на `443/tcp` действительно слушает нужный `Caddy`.

## Домен не указывает на VPS

Проверить:

```sh
dig +short example.com
curl -4 ifconfig.me
```

Если ответы не совпадают, сначала исправить `A`-запись.

## Cloudflare включен как orange-cloud

Базовая схема `NaiveProxy` требует `DNS only`.

Если в Cloudflare включен прокси-режим, отключить `Proxied` и дождаться обновления DNS.

## 80/tcp закрыт во время выпуска сертификата

Без доступного `80/tcp` `ACME HTTP-01` часто не пройдет. На первичном выпуске сертификата порт должен быть доступен извне.

## 443/tcp занят другим сервисом

Проверить:

```sh
ss -tlnp | grep :443
```

Типовые конфликтующие сервисы:

- `3x-ui`
- `nginx`
- `apache2`
- другой `caddy`

## Caddy не стартует

Проверить:

```sh
systemctl status caddy
journalctl -u caddy -n 100
```

Типовые причины:

- неверный `Caddyfile`;
- конфликт порта;
- бинарник `Caddy` собран без нужного плагина;
- проблемы с разрешениями или `systemd unit`.

## naive client не слушает 127.0.0.1:10808

Проверить:

- корректен ли `naive-client-config.json`;
- действительно ли запущен `naive`;
- нет ли локального конфликта порта `10808`.

## Неправильные user/pass

- сверить значения в `/etc/caddy/credentials.txt`;
- убедиться, что клиент использует тот же домен и те же credentials;
- при ротации credentials обновить все клиенты.

## QR не импортируется в Exclave

- проверить корректность URI;
- убедиться, что нет спецсимволов без корректного URL-encoding;
- при повторяющейся ошибке импортировать вручную или перейти на JSON.

## Karing импортирует URI, но соединение не работает

Практическое решение:

- не полагаться на URI import;
- использовать `sing-box outbound JSON`.

## xcaddy build no space left on device

Проверить свободное место:

```sh
df -h
du -sh /root /tmp /var/tmp
```

Затем очистить временные build-артефакты и повторить сборку на VPS с достаточным диском.
