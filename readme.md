<div align="center">

# 🔐 VPNBot

**Telegram-бот для управления VPN-серверами прямо из чата**

VLESS · WireGuard · NaiveProxy · OpenConnect · Amnezia · MTProto · AdGuard · PAC

[![Platform](https://img.shields.io/badge/platform-Ubuntu%2022%2F24%20%7C%20Debian%2011%2F12-blue)](#)
[![Upstream](https://img.shields.io/badge/upstream-mercurykd%2Fvpnbot-green)](https://github.com/mercurykd/vpnbot)
[![Docker](https://img.shields.io/badge/deploy-Docker%20Compose-2496ED)](#)

</div>

---

## ✨ Возможности

| Протокол / сервис | Описание |
|---|---|
| **VLESS** | Reality или WebSocket — современный транспорт с маскировкой |
| **WireGuard** | Классический быстрый туннель (+ AmneziaWG с обфускацией) |
| **NaiveProxy** | Хромиум-совместимое проксирование |
| **OpenConnect (ocserv)** | Cisco AnyConnect-совместимый VPN |
| **MTProto** | Прокси для Telegram с фейковым SNI |
| **AdGuard Home** | DNS-блокировка рекламы для всех клиентов |
| **PAC** | Автоматическая настройка прокси в браузере |
| **SSL** | Автоматические сертификаты Let's Encrypt |

Управление клиентами, подписками, мониторинг и рестарты — всё **внутри Telegram-бота**.

## 🚀 Установка

```shell
wget -O- https://raw.githubusercontent.com/nikitalogq/vpnbot/master/scripts/init.sh | sh -s YOUR_TELEGRAM_BOT_KEY master
```

## 🛠 Управление

```shell
make r        # перезапуск стека
make backup   # сохранить настройки в ./backup.json
make restore  # восстановить из ./backup.json
```

### Автозапуск

```shell
crontab -e
@reboot cd /root/vpnbot && make r
```

## 🐳 Docker

`xray` · `nginx` · `php` · `wireguard` · `adguard` · `hysteria` · `warp` · `mtproto` · `naive` · `dnstt` · `openconnect` · `shadowsocks`

Каждый сервис — отдельный контейнер со своей конфигурацией в `config/`.

## 📌 Требования

- Ubuntu 22.04/24.04 или Debian 11/12
- Домен с A-записью на сервер
- Токен бота от [@BotFather](https://t.me/BotFather)
- Docker + Docker Compose

## 🌿 Ветки

| Ветка | Что это |
|---|---|
| `master` | чистый апстрим (синхронизируется с оригиналом) |
| **`obed`** | **расширенная сборка**: умные подписки (сборка ссылок по всем нодам с проверкой юзера), чистка слабых нод из подписок, xudp для Discord voice, корректные коды ошибок API и другие усиления |

## 🙏 Кредиты

Форк проекта [mercurykd/vpnbot](https://github.com/mercurykd/vpnbot) — вся база и идеи оттуда. Жми звёздочку оригиналу ⭐
