# Friends Modpack Hub

Единый репозиторий автообновлений сборок Minecraft и клиента **Friends Modpack Hub**.

---

## 🚀 Быстрый старт для друзей (установка 1 раз — дальше всё обновляется само)

- **Актуальная версия клиента:** `Friends Modpack Hub v3.3.1`
- **Скачать архив:** [`FriendsModpackHub.zip` (v3.3.1)](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.3.1/FriendsModpackHub.zip)
- **SHA-256 архива:** `5fe40c2211e362f683847a417c56fb8e480fa162b5dda85caedee6339ee3905f`
- **Что нового в Hub v3.3.1:** ### Исправления и надёжность самообновления (v3.3.1)
- Исправлена критическая потеря UTF-8 BOM у HubLauncher.ps1 при сборке архива (из-за чего PowerShell 5.1 падал с ParserError на кириллице после автообновления).
- Добавлена жёсткая preflight-проверка UTF-8 BOM и синтаксиса PowerShell 5.1 при сборке ZIP и перед заменой файлов.
- Полностью убрано лишнее окно PowerShell / Windows Terminal после самообновления: скрытый перезапуск через ProcessStartInfo (CreateNoWindow = true) + автоматическое отсоединение видимой консоли при обновлении со старых версий (3.1.0 / 3.2.x).
- Добавлен health-check после перезапуска с автоматическим откатом на предыдущую рабочую версию при сбое запуска.
- Friends Modpack Hub.exe теперь показывает понятное сообщение об ошибке при мгновенном сбое запуска вместо молчаливого закрытия.

1. Скачайте [`FriendsModpackHub.zip`](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.3.1/FriendsModpackHub.zip) и **полностью распакуйте папку** `FriendsModpackHub` в удобное место (например, `D:\Games\FriendsModpackHub` или на Рабочий стол — не запускайте из архиватора).
2. Запустите `Friends Modpack Hub.exe` (или `Запустить_ModpackHub.bat` — Python и дополнительные программы **не нужны**).
3. Выберите нужную сборку → нажмите **«⬇ Установить / Обновить»** → нажмите **«▶ Играть»**.

> **Автообновление без пересылки ZIP:** после первой установки `Friends Modpack Hub` сам проверяет `catalog.json` при запуске. Новые версии **самого Hub** скачиваются, проверяются по `SHA-256` и перезапускаются в 1 клик, а обновления **сборок** докачивают только изменённые файлы (ваши миры `saves/`, метки `xaero/`, скриншоты и `options.txt` защищены от перезаписи).

---

## 📦 Активные сборки (1)

| Сборка | ID | Minecraft | Загрузчик | Версия | ОЗУ | Обновлено | Манифест |
|---|---|---|---|---|---|---|---|
| **Oritech 26.1.2 · Co-op** | `oritech-26.1.2` | `26.1.2` | NeoForge 26.1.2.130 | `v1.1.1` | 6 ГБ | 2026-12-04 | [`manifest.json`](packs/oritech-26.1.2/manifest.json) |

### Oritech 26.1.2 · Co-op (`oritech-26.1.2`)
- **Описание:** Техно-сборка вокруг Oritech
- **Последнее изменение (`v1.1.1`):** ### ⚙️ Конфиги, баланс и механики
- Обновлены конфиги (77): `betterdeserttemples-neoforge-26_1.toml`, `betterdeserttemples/neoforge-26_1/armorstands.json`, `betterdeserttemples/neoforge-26_1/itemframes.json`, `betterdeserttemples/neoforge-26_1/README.txt`, `betterdeserttemples/README.txt` и ещё 72

### 🌐 Русские переводы и витрина
- Обновлён RU-оверлей `Workshop_RU_Translations.zip` (RU-перевод через агента (9 namespaces, 949 строк))
- Обновлены категории, иконки и RU-справки в витрине «Состав сборки»

---

## 🗂️ Структура репозитория

```text
cripered1/mc-modpacks-hub (ветка main)
├── README.md                          # Эта страница (автообновляется из MC-Пульта)
├── catalog.json                       # Каталог всех сборок + версия и SHA-256 Friends Modpack Hub
└── packs/
    └── <pack-id>/
        ├── manifest.json              # Актуальный список файлов сборки и их SHA-256
        └── history/
            └── manifest-vX.Y.Z.json   # Снимки прошлых версий (для выбора версии и отката)

GitHub Releases:
├── hub-vX.Y.Z                         # Релизы клиента FriendsModpackHub.zip (самообновление)
└── <pack-id>-vX.Y.Z                   # Файлы сборок с кросс-сборочной дедупликацией SHA-256
```

<sub>Сгенерировано автоматически: MC-Пульт v3.3.0 · Обновлено: 2026-12-04T16:30:24Z</sub>
