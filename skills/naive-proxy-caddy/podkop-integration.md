# Podkop Integration

## Назначение

Этот документ объясняет, как использовать `NaiveProxy` совместно с `Podkop`, `sing-box` и `OpenWrt`.

## Архитектура Podkop

`Podkop` на `OpenWrt` использует `sing-box` как routing и transport engine. Практически это означает:

- маршрутизация задается через секции `Proxy`, `VPN`, `Block` и `Exclusion`;
- фактический transport часто оформляется как `sing-box outbound`;
- `NaiveProxy` может быть одним из upstream-транспортов, если клиентская сторона умеет `type: naive`.

## Использование sing-box

В сценарии `Podkop + NaiveProxy` `sing-box` отвечает за:

- создание `naive` outbound;
- привязку этого outbound к policy или selector;
- маршрутизацию нужных доменов, IP или устройств через `NaiveProxy`.

## Поддержка outbound типа naive

Если используется `sing-box`, типовой outbound выглядит так:

```json
{
  "type": "naive",
  "tag": "naive-upstream",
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

## Использование NaiveProxy как upstream

Типовой flow:

1. `Podkop` принимает трафик на роутере.
2. `sing-box` применяет routing rules.
3. Нужный трафик уходит в `naive` outbound.
4. `NaiveProxy` на VPS принимает `HTTPS/HTTP2`-туннель и проксирует его дальше.

## Примеры маршрутизации

### Весь selected traffic через NaiveProxy

- отдельные домены отправляются в `naive-upstream`;
- остальной трафик остается `direct`.

### Отдельные устройства через NaiveProxy

- устройство или подсеть назначаются на policy с `naive` outbound;
- остальные клиенты используют другой tunnel или `direct`.

### Fallback-сценарий

- `NaiveProxy` используется как один из outbounds в selector;
- при проблемах можно быстро переключиться на `direct`, `Reality` или другой transport.

## Типовые ошибки

- `sing-box` не поддерживает ожидаемый формат naive-конфига в конкретной сборке;
- домен `NaiveProxy` не резолвится на роутере;
- `OpenWrt`-устройство не тянет ресурсоемкую схему;
- неправильно задан `server_name` в TLS;
- credentials не совпадают с `Caddy`;
- на VPS `443/tcp` уже занят другим сервисом.

## Диагностика

### sing-box check

```sh
sing-box check -c /etc/sing-box/config.json
```

### sing-box run

```sh
sing-box run -c /etc/sing-box/config.json
```

### Проверка маршрутов

Типовая логика проверки:

1. Проверить, что конфиг валиден.
2. Проверить, что `naive` outbound поднимается без TLS/auth ошибок.
3. Проверить, что нужный домен реально попадает в правильное routing rule.
4. Проверить публичный IP для клиента или устройства после применения policy.

Примеры прикладной проверки:

```sh
nslookup example.org 127.0.0.1
curl --proxy http://127.0.0.1:port https://ifconfig.me
logread -f
```

## Использование NaiveProxy на OpenWrt

### Общая идея

На `OpenWrt` `NaiveProxy` обычно используется не как standalone сервер, а как клиентский upstream-транспорт через `sing-box`.

### Cudy WR3000S и OpenWrt

Для роутеров уровня `Cudy WR3000S` важно учитывать:

- доступную RAM;
- flash storage;
- совместимость версии `OpenWrt`;
- нагрузку от `sing-box` и дополнительных routing rules.

Практический вывод:

- сам `NaiveProxy` server лучше держать на VPS;
- роутер использовать как routing point с `Podkop` и `sing-box`;
- перед внедрением на роутере проверять нагрузку, версии пакетов и устойчивость `DNS`/routing слоя.

## Когда такая интеграция особенно полезна

- когда `NaiveProxy` нужен только для части трафика;
- когда пользователь уже использует `Podkop` на `OpenWrt`;
- когда нужен transport diversity: например, часть трафика через `NaiveProxy`, часть через другой outbound.
