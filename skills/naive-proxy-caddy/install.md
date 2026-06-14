# Установка

## Поддерживаемые системы

- `Debian 12`
- `Ubuntu 22.04`
- `Ubuntu 24.04`

## Preflight перед любой установкой

Проверить:

```sh
id -u
hostname -I
dig +short example.com
ss -tlnp | grep -E ':80|:443'
curl -4 ifconfig.me
```

Если домен находится в `Cloudflare`, убедиться, что используется `DNS only` / grey-cloud.

## Обязательный аудит конфликтов

Если `443/tcp` уже занят:

- не устанавливать `NaiveProxy` поверх существующего сервиса;
- определить владельца порта;
- предложить безопасный вариант:
  отдельный VPS, миграция reverse proxy, ручная переконфигурация текущего `Caddy`.

Особенно внимательно проверять:

- `3x-ui`
- `Nginx`
- `Apache`
- другой `Caddy`
- Docker/Podman ingress-контейнеры

## Ручная установка по шагам

1. Обновить только индекс пакетов:

```sh
apt update
```

2. Установить рабочие зависимости без автоматического `apt upgrade`:

```sh
apt install -y curl wget git jq qrencode dnsutils build-essential
```

3. Установить актуальный `Go` и `xcaddy`.

4. Собрать `Caddy` с naive fork:

```sh
go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
~/go/bin/xcaddy build --with github.com/caddyserver/forwardproxy=github.com/klzgrad/forwardproxy@naive
```

5. Подготовить:

- `/etc/caddy/Caddyfile`
- `/etc/caddy/credentials.txt`
- `systemd` unit для `caddy`

6. Открыть только необходимые порты по пользовательскому указанию.

7. Запустить и проверить:

```sh
systemctl daemon-reload
systemctl enable --now caddy
systemctl status caddy
```

## Установка через naive-caddy-installer

Интерактивный режим:

```sh
wget -qO- https://raw.githubusercontent.com/Ieveltyanna/naive-caddy-installer/main/setup.sh | sudo bash
```

Non-interactive режим:

```sh
wget -qO- https://raw.githubusercontent.com/Ieveltyanna/naive-caddy-installer/main/setup.sh | \
  sudo NAIVE_DOMAIN=proxy.example.com NAIVE_MASK_SITE=https://example.com bash
```

## Выбор mask site

Mask site должен быть похож на обычный публичный HTTPS-сайт:

- лучше `TLS 1.3`;
- лучше `ALPN h2`;
- желательно сертификат `Let's Encrypt`;
- сайт должен выглядеть естественно для открытого интернета;
- не использовать бездумно массово известные шаблонные домены, которые уже ассоциируются с `NaiveProxy`.

### RealiTLScanner

Для подбора более похожего TLS-окружения можно использовать `RealiTLScanner` с другой машины, а не с самого VPS:

```sh
wget https://github.com/XTLS/RealiTLScanner/releases/latest/download/RealiTLScanner-linux-64
chmod +x RealiTLScanner-linux-64
./RealiTLScanner-linux-64 --addr <YOUR_VPS_IP>
```

Практическое правило:

- искать `feasible=true`;
- предпочитать `tls="TLS 1.3"`;
- предпочитать `alpn=h2`;
- желательно `cert-issuer="Let's Encrypt"`.

## После установки

Проверить:

```sh
systemctl status caddy
ss -tlnp | grep :443
curl -v https://example.com
```

Если сертификат не выпускается, переходить в [troubleshooting.md](troubleshooting.md).
