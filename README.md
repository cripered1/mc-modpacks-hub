# Friends Modpack Hub

Единый репозиторий автообновлений сборок Minecraft и клиента **Friends Modpack Hub**.

---

## 🚀 Быстрый старт для друзей (установка 1 раз — дальше всё обновляется само)

- **Актуальная версия клиента:** `Friends Modpack Hub v3.3.2`
- **Скачать архив:** [`FriendsModpackHub.zip` (v3.3.2)](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.3.2/FriendsModpackHub.zip)
- **SHA-256 архива:** `a2c0da653771132a17b3b2fb7ec7ee1b5a29d9a38fd07d290918c664e81f19b0`
- **Что нового в Hub v3.3.2:** Автоматическое резервное копирование Workshop_RU_Translations.zip в .hub-backups/ перед перезаписью или удалением при синхронизации.

1. Скачайте [`FriendsModpackHub.zip`](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.3.2/FriendsModpackHub.zip) и **полностью распакуйте папку** `FriendsModpackHub` в удобное место (например, `D:\Games\FriendsModpackHub` или на Рабочий стол — не запускайте из архиватора).
2. Запустите `Friends Modpack Hub.exe` (или `Запустить_ModpackHub.bat` — Python и дополнительные программы **не нужны**).
3. Выберите нужную сборку → нажмите **«⬇ Установить / Обновить»** → нажмите **«▶ Играть»**.

> **Автообновление без пересылки ZIP:** после первой установки `Friends Modpack Hub` сам проверяет `catalog.json` при запуске. Новые версии **самого Hub** скачиваются, проверяются по `SHA-256` и перезапускаются в 1 клик, а обновления **сборок** докачивают только изменённые файлы (ваши миры `saves/`, метки `xaero/`, скриншоты и `options.txt` защищены от перезаписи).

---

## 📦 Активные сборки (1)

| Сборка | ID | Minecraft | Загрузчик | Версия | ОЗУ | Обновлено | Манифест |
|---|---|---|---|---|---|---|---|
| **Oritech 26.1.2 · Co-op** | `oritech-26.1.2` | `26.1.2` | NeoForge 26.1.2.130 | `v1.1.2` | 6 ГБ | 2026-12-05 | [`manifest.json`](packs/oritech-26.1.2/manifest.json) |

### Oritech 26.1.2 · Co-op (`oritech-26.1.2`)
- **Описание:** Техно-сборка вокруг Oritech
- **Последнее изменение (`v1.1.2`):** ### Что исправлено в v1.1.2
- **Русификатор и гайд Oritech (Oracle Index):** полностью восстановлены все 191 файл книги гайда Oritech и 9127 строк перевода (70 пространств имён, включая доперевод Particle Rain, Fzzy Config и Phonon).
- **Dream Displays (YouTube и видео):** добавлен JVM-флаг `-Djava.net.useSystemProxies=true` — игра автоматически использует системный прокси Windows (NekoBox/v2rayN/Clash), если он включён, и работает напрямую без него.
- **AnimatedFrames (бесшовные GIF/Tenor):** добавлен лёгкий клиентский мод `workshop_media_fixes-1.0.0.jar` — локальное кеширование коротких зацикленных GIF/клипов до 25 МБ и бесшовный цикл `-stream_loop -1` без пауз в конце анимации и без повторного запуска `yt-dlp`.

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

<sub>Сгенерировано автоматически: MC-Пульт v3.3.0 · Обновлено: 2026-12-05T11:52:41Z</sub>
