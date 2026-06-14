# Architecture

## Компоненты

### Клиент

Клиентом может быть:

- `naive` CLI на desktop;
- Android-клиент семейства `Exclave` / `NekoBox`;
- `sing-box` с `type: naive`;
- `Podkop` на `OpenWrt`, использующий `sing-box` как transport-layer.

Роль клиента:

- установить `HTTPS/HTTP2`-туннель к серверу;
- передать корректные credentials;
- получить локальный proxy endpoint или встроиться в routing policy.

### NaiveProxy

`NaiveProxy` дает transport-модель, которая использует Chromium-like network behavior и padding для более естественного `HTTPS/HTTP2`-профиля.

Роль `NaiveProxy`:

- принять proxy request от клиента;
- использовать `CONNECT`-туннель;
- маскировать трафик под обычный браузерный профиль;
- передать запросы к целевым ресурсам.

### Caddy

`Caddy` выступает server-side frontend.

Роль `Caddy`:

- слушать `443/tcp`;
- обслуживать TLS;
- принимать `forward_proxy` запросы;
- скрывать proxy через `probe_resistance`;
- отдавать cover/mask сайт для посторонних посетителей.

### TLS

`TLS` нужен для:

- защиты transport-сессии;
- выдачи обычного публичного `HTTPS`-профиля;
- маскировки под реальный web origin.

### Домен

Домен нужен как публичная точка входа:

- должен иметь `A`-запись на VPS;
- не должен проходить через `Cloudflare Proxied` в обычной схеме `NaiveProxy`;
- должен совпадать с ожиданиями клиента и сертификата.

### Сертификаты

Сертификаты обычно выпускаются через `ACME`.

Практические требования:

- `80/tcp` доступен на момент первичного выпуска;
- `443/tcp` свободен для `Caddy`;
- домен уже указывает на нужный VPS.

### Маскировочный сайт

Mask site нужен, чтобы для постороннего наблюдателя origin выглядел как обычный HTTPS-сайт.

Практические свойства mask site:

- правдоподобный публичный HTTPS-профиль;
- желательно `TLS 1.3`;
- желательно `ALPN h2`;
- не использовать шаблонные и слишком узнаваемые примеры без анализа.

## Базовая схема

```text
[Client]
   |
   | HTTPS / HTTP2 + auth
   v
[Caddy + forwardproxy@naive on VPS]
   |
   | proxy tunnel
   v
[Internet targets]
```

## Схема с cover site

```text
                    +----------------------+
                    |  Visitor without     |
                    |  valid credentials   |
                    +----------+-----------+
                               |
                               v
                        [Mask / Cover Site]

[Naive Client] ---> [Caddy + NaiveProxy Frontend] ---> [Target Internet]
```

## Схема с sing-box

```text
[App / Device]
      |
      v
[sing-box]
      |
      | naive outbound
      v
[Caddy + forwardproxy@naive]
      |
      v
[Internet]
```

## Схема с Podkop

```text
[Devices]
    |
    v
[OpenWrt + Podkop]
    |
    v
[sing-box routing]
    |
    | naive outbound
    v
[NaiveProxy on VPS]
    |
    v
[Internet]
```

## Взаимодействие с sing-box

`sing-box` может:

- использовать `NaiveProxy` как `outbound`;
- выбирать его через selector или policy;
- направлять через него только часть трафика.

Это делает `NaiveProxy` полезным не только как standalone client/server pair, но и как часть более крупной transport-схемы.

## Взаимодействие с Podkop

`Podkop` полезен, когда:

- `NaiveProxy` нужен на роутере, а не только на одном устройстве;
- требуется selective routing;
- нужно встроить `naive` outbound в `OpenWrt`-политику.

## Практический вывод

Архитектура `NaiveProxy + Caddy` хорошо вписывается в NIDOX как отдельный VPS transport pattern. Она особенно сильна там, где нужен `HTTPS/HTTP2`-профиль, но ее нужно рассматривать вместе с `sing-box`, `Podkop` и финальным audit-layer, а не как изолированный конфиг-файл.
