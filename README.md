# awg-full-vm

Полноценные (full) IPK-сборки **awg-manager** для Keenetic + Entware.

В одном пакете — актуальный бинарник менеджера с встроенным фронтендом и всеми вложенными компонентами (WDTT, FreeTurn, обфускаторы, usque, awgm-box, ядровые модули, хуки). UI сразу видит подсистемы как установленные, без попыток скачать что-либо с зеркал.

| | |
|---|---|
| Релиз с IPK | [Releases](https://github.com/rndnaame/awg-full-vm/releases) |
| Установщик (меню) | [`install-compressed.sh`](https://github.com/rndnaame/awg-compressed/blob/main/install-compressed.sh) → пункт **[6]** |
| Базовые / сжатые сборки | [rndnaame/awg-compressed](https://github.com/rndnaame/awg-compressed) |

**Требования:** Entware, `opkg`, root. **Свободно на `/opt`:** 60–120 МБ (в зависимости от архитектуры).

---

## Что внутри (2.21.5+home14-full)

- **awg-manager 2.21.5+home14-full** — актуальный бинарник с встроенным фронтендом  
  (QR-вход VK, баннер переключения WDTT на VK-аккаунт, без анимации на страницах маршрутизации),  
  с вшитыми точными SHA256-пинами всех вложенных бинарников.  
  Обновлённые пакеты с исправлениями по **awgm-xhttpd**.

- **WDTT:**  
  `wdtt-client 1.4.6-vk2` (билд с поддержкой `-vk-creds-file` и фиксом часового пояса роутера tzfix) +  
  `wdtt-server 1.4.0-7`.

- **FreeTurn:**  
  `freeturn-client 4.2.1-1` + `freeturn-server 4.2.1-1`  
  (на aarch64 — официальные бинарники по пинам; на mipsel/mips — пересобраны из v4.2.1 с патчами awgmctl/tzfix/vkauth, проверены тестами и `--awgm-protocol`).

- **Обфускаторы WG:**  
  `awgm-wg-obfuscator-phobos 20260906-1`,  
  `awgm-wg-obfuscator-clusterm 1.6-1`.

- **WARP & sing-box:**  
  `usque 4.2.1` (`/opt/sbin/usque`),  
  `sing-box` (awgm-box v48 в `/opt/etc/awg-manager/singbox/awgm-box`).

- **Ядро и служебные бинарники:**  
  `awg`, `awgm-warpscout`, `awgmautolist` + `S99awgmautolist`,  
  `awgm-xhttpd`, `awgm-fpc`,  
  модули ядра (`amneziawg-*.ko`, `awg_proxy*.ko`, `awgm_relay*.ko`),  
  `S99awg-manager` и NDM-хуки.

- **Чистые version-манифесты** (UI сразу показывает все подсистемы как установленные, `updateAvailable: false`):  
  `wdtt-version.json`, `freeturn-version.json`,  
  `obf-phobos-version.json`, `obf-clusterm-version.json`.

---

## Отличия от обычных / UPX сборок

| | Обычный / UPX (awg-compressed) | Full (этот репозиторий) |
|---|---|---|
| Размер IPK | ~8–28 МБ | ~57–65 МБ |
| Место на роутере | меньше | **60–120 МБ** |
| Вложенные компоненты | скачиваются отдельно / по требованию | **вшиты** + SHA256-пины |
| WDTT / FreeTurn / обфускаторы / usque / awgm-box | отдельно или позже | уже внутри |
| UI «обновления» | может предлагать скачать с зеркал | манифесты с `updateAvailable: false` |
| Когда ставить | экономия места, точечное обновление | «поставил и забыл», офлайн/туннель, полный набор сразу |

---

## Архитектуры

| ARCH | Файл |
|------|------|
| aarch64 | `awg-manager_*_aarch64-3.10-kn.ipk` |
| mipsel | `awg-manager_*_mipsel-3.4-kn.ipk` |
| mips | `awg-manager_*_mips-3.4-kn.ipk` |

Проверка:

```sh
opkg print-architecture
# или
grep -E '^arch |^src' /opt/etc/opkg.conf
```

---

## Установка

### Через меню (рекомендуется)

```sh
curl -sL https://raw.githubusercontent.com/rndnaame/awg-compressed/main/install-compressed.sh | sh
```

Пункт **[6] AWG-Manager full** (требует 60–120 МБ свободной памяти на `/opt`).

### Вручную

1. Скачать IPK своей архитектуры из [Releases](https://github.com/rndnaame/awg-full-vm/releases).
2. На роутере:

```sh
opkg update
opkg install ./awg-manager_*.ipk
# при необходимости:
# opkg install --force-reinstall ./awg-manager_*.ipk
# opkg install --force-downgrade ./awg-manager_*.ipk
```

Зависимости (`ip-full`, `wireguard-tools`, `conntrack` и т.п.) установщик подтягивает сам; при ошибках можно `--force-depends`.

---

## SHA256

См. `SHA256SUMS.txt` в релизе. Проверка:

```sh
sha256sum -c SHA256SUMS.txt
```

---

## Связанные репозитории

- [rndnaame/awg-compressed](https://github.com/rndnaame/awg-compressed) — UPX-сборки + интерактивный установщик  
- [hoaxisr/awg-manager](https://github.com/hoaxisr/awg-manager) — исходники менеджера  
- [hoaxisr/awgm-box](https://github.com/hoaxisr/awgm-box) — sing-box / awgm-box  
- Зеркало: [repo.hoaxisr.ru](http://repo.hoaxisr.ru)
