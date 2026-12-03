# Friends Modpack Hub

Единый репозиторий автообновлений сборок Minecraft и клиента **Friends Modpack Hub**.

---

## 🚀 Быстрый старт для друзей (установка 1 раз — дальше всё обновляется само)

- **Актуальная версия клиента:** `Friends Modpack Hub v3.1.0`
- **Скачать архив:** [`FriendsModpackHub.zip` (v3.1.0)](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.1.0/FriendsModpackHub.zip)
- **SHA-256 архива:** `60cfe49919c2fc8e753d68144fedf8c64a2524f561bedee49afb37bc017bac5f`
- **Что нового в Hub v3.1.0:** Friends Modpack Hub v3.1.0: добавлен лаунчер Friends Modpack Hub.exe с фирменной иконкой (без мигания консоли), обновлённый движок ModpackCore, усиленное самообновление с проверкой SHA-256, защитой от Zip Slip и автоматическим откатом при сбое, единая матрица умного ОЗУ под шейдеры, безопасная чистая переустановка (с сохранением saves/ и xaero/), предпросмотр любых версий из истории и обновлённые темы WCAG AA.

1. Скачайте [`FriendsModpackHub.zip`](https://github.com/cripered1/mc-modpacks-hub/releases/download/hub-v3.1.0/FriendsModpackHub.zip) и **полностью распакуйте папку** `FriendsModpackHub` в удобное место (например, `D:\Games\FriendsModpackHub` или на Рабочий стол — не запускайте из архиватора).
2. Запустите `Friends Modpack Hub.exe` (или `Запустить_ModpackHub.bat` — Python и дополнительные программы **не нужны**).
3. Выберите нужную сборку → нажмите **«⬇ Установить / Обновить»** → нажмите **«▶ Играть»**.

> **Автообновление без пересылки ZIP:** после первой установки `Friends Modpack Hub` сам проверяет `catalog.json` при запуске. Новые версии **самого Hub** скачиваются, проверяются по `SHA-256` и перезапускаются в 1 клик, а обновления **сборок** докачивают только изменённые файлы (ваши миры `saves/`, метки `xaero/`, скриншоты и `options.txt` защищены от перезаписи).

---

## 📦 Активные сборки (1)

| Сборка | ID | Minecraft | Загрузчик | Версия | ОЗУ | Обновлено | Манифест |
|---|---|---|---|---|---|---|---|
| **Oritech 26.1.2 · Co-op** | `oritech-26.1.2` | `26.1.2` | NeoForge 26.1.2.130 | `v1.0.0` | 6 ГБ | 2026-12-03 | [`manifest.json`](packs/oritech-26.1.2/manifest.json) |

### Oritech 26.1.2 · Co-op (`oritech-26.1.2`)
- **Описание:** Техно-сборка вокруг Oritech + Refined Storage + EMI + Xaero + шейдеры Complementary/Solas/BSL
- **Последнее изменение (`v1.0.0`):** Первый официальный релиз сборки Oritech 26.1.2 · Co-op (84 мода, 4 шейдера Complementary/Solas/BSL, настроенные кооп-конфиги: безопасный реактор Oritech, общие бесплатные Waystones, защита Lootr и Carry On, FTB Ultimine с защитой кирки, Target Dummy цифры урона, расширенный Refined Storage и Functional Storage).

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

<sub>Сгенерировано автоматически: MC-Пульт v3.1.0 · Обновлено: 2026-12-03T17:54:24Z</sub>
