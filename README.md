<div align="center">

# Spixy — свой лаунчер для Minecraft-сервера без кода

**Конструктор лаунчеров, сайт сервера, донат-магазин и RCON — в одной платформе.**
Собери брендированный `.exe`-лаунчер с модами и автообновлением за несколько минут — без программирования и без VPS.

[**spixy.site**](https://spixy.site) · [Видео-демонстрация](https://youtu.be/YNBeOg4bV5E) · [Гайды](https://spixy.site/guides) · [О проекте](https://spixy.site/about) · [Discord](https://discord.gg/QGbT6HYPs9)

*Spixy is a no-code platform for Minecraft server owners: a custom branded launcher (.exe), a server website with a donation store, RCON panel and Discord player login — built in minutes. [English section below](#english).*

</div>

---

## ⚠️ Официальные источники / Official sources

Spixy распространяется **только** с этих адресов:

| | |
|---|---|
| 🌐 Сайт и дашборд | **https://spixy.site** |
| 📦 Этот репозиторий | **https://github.com/Spixy-launchers/spixy** |
| 💬 Discord | **https://discord.gg/QGbT6HYPs9** |
| ✉️ Почта | **spixyworld.on@gmail.com** |

**Spixy — облачный сервис.** Конструктор лаунчера работает в браузере на
spixy.site: устанавливать ничего не нужно, Java для работы конструктора **не
требуется**. Скачивается только готовый `.exe`, который вы собрали сами, и берётся
он из вашего дашборда или из ваших собственных GitHub-релизов.

> **Мы никогда не просим скачать Spixy архивом (`.zip`) со стороннего сайта или
> из чужого репозитория.** Если вы видите такое предложение — особенно вместе с
> оговоркой «Windows покажет предупреждение, это нормально» — это не Spixy.
> Не запускайте файл и сообщите нам в [Discord](https://discord.gg/QGbT6HYPs9).
> Подробнее: [SECURITY.md](SECURITY.md).

---

## Что такое Spixy

Spixy — облачная платформа (SaaS) для владельцев Minecraft-серверов. Вместо того
чтобы писать собственный лаунчер на C#, Java или Python — это недели работы и
нужен программист — вы собираете его в веб-дашборде мышкой за несколько минут.
Кроме лаунчера сервис даёт сайт проекта, донат-магазин с автовыдачей, RCON-панель
и аккаунты игроков. Есть бесплатный тариф навсегда, карта не нужна.

## Как это работает

1. **Создай сборку** — выбери версию Minecraft и загрузчик (Forge, Fabric, NeoForge, Quilt), добавь моды из Modrinth/CurseForge или свои `.jar`. Можно импортировать целый модпак-архив.
2. **Добавь серверы** — один лаунчер может содержать несколько серверов проекта.
3. **Оформи лаунчер** — название, логотип, цвета, фон, премиум-шаблоны интерфейса. На выходе — готовый Windows `.exe` под твой бренд, со своей иконкой файла.
4. **Раздай игрокам** — Spixy хранит и раздаёт сборку сам. Поменял мод — игрокам при следующем запуске докачается **только этот файл**. Пересобирать `.exe` и рассылать архивы не нужно.

## Возможности

| | |
|---|---|
| 🚀 **Лаунчер-конструктор** | Брендированный `.exe` без кода: логотип, цвета, шаблоны интерфейса |
| 🔄 **Автообновление сборки** | Пофайловые обновления по воздуху — без перекачивания и пересборки |
| 🧩 **Моды и модпаки** | Modrinth и CurseForge с авто-зависимостями, свои `.jar`, импорт архивов |
| 🌐 **Сайт сервера** | Конструктор сайта: шаблоны, живой статус серверов, свой поддомен |
| 💰 **Донат-магазин** | Оплата картой (₽/$/€), мгновенная автовыдача через RCON, кошелёк и промокоды |
| 🖥 **RCON-панель** | Команды на сервер прямо из браузера, без консоли хостинга |
| 👥 **Аккаунты игроков** | Вход через Discord или логин+пароль (Discord как 2FA), роли, баны |
| 📊 **Аналитика** | Запуски, игроки, продажи — с экспортом отчёта |
| 🔒 **Защита сборки** | Манифесты подписаны Ed25519, привязка устройств; бан отзывает доступ к файлам |
| 🌍 **RU / EN** | Интерфейс сайта, дашборда и лаунчера на русском и английском |

## Spixy или свой лаунчер на коде?

| | Свой лаунчер | Spixy |
|---|---|---|
| Время до первого `.exe` | Недели разработки | ~5 минут |
| Нужен программист | Да | Нет |
| Хостинг файлов сборки | Свой VPS/S3, свои деньги | Входит в сервис |
| Обновления у игроков | Писать самому | Пофайлово, из коробки |
| Сайт и донат-магазин | Отдельный проект | Входит в сервис |
| Поддержка Forge/Fabric/NeoForge/Quilt | Каждый — своя интеграция | Из коробки |
| Стоимость старта | Зарплата разработчика | 0 ₽ на Free |

## Эксклюзивные моды

Собственные моды Spixy для Forge 1.20.1, настраиваются из дашборда без правки
конфигов на сервере — изменения применяются вживую:

- **Приваты** — регионы, роли, матрица прав, визуализация границ в мире.
- **Кланы** — территории, войны, задания, улучшения, клановый чат и топ.
- **Миникарта** — карта с рендером местности, вейпоинты, темы, оверлей клановых территорий.

## Тарифы

- **Free — 0 ₽ навсегда**: 1 сервер, сборка до 200 МБ, лаунчер с брендингом Spixy. Карта не нужна.
- **Pro — $15/мес (~1000 ₽)**: до 5 серверов, 5 ГБ, сайт с донат-магазином, аккаунты игроков, RCON, аналитика, без брендинга Spixy. Пробный день бесплатно.
- **Pro навсегда — разово $300 (25 000 ₽)**: всё из Pro без ежемесячной оплаты.
- **Enterprise**: безлимит, White Label, API — по запросу.

## Частые вопросы

**Нужно ли что-то устанавливать, чтобы собрать лаунчер?**
Нет. Конструктор — это веб-приложение, оно открывается в браузере на
[spixy.site](https://spixy.site). Java, отдельный клиент или свободное место на
диске для работы конструктора не нужны. Скачивается только готовый `.exe`.

**Это open-source?**
Нет, Spixy — облачный сервис (SaaS). Этот репозиторий — витрина проекта.
Генерируемые лаунчеры раздаются через [spixy.site](https://spixy.site) и
GitHub-релизы владельцев.

**Как игроки получают обновления модов?**
Автоматически. Владелец меняет файлы в сборке и жмёт «Опубликовать» — лаунчер
каждого игрока при следующем запуске сверяет файлы и докачивает только
изменившиеся, а удалённые моды убирает. От игрока не требуется ничего.

**Лаунчер сломается после обновления Minecraft?**
Нет: версию игры и загрузчик фиксирует владелец сборки. Игроки получают
обновления только когда владелец их публикует.

**Нужен ли свой сервер или VPS для раздачи сборки?**
Нет. Файлы сборки хранит и раздаёт Spixy. Арендовать VPS под раздачу не нужно —
это одна из основных причин, по которой сервис существует.

**Можно ли принимать донат и выдавать покупки автоматически?**
Да. Донат-магазин принимает оплату картой в рублях, долларах и евро, а покупка
выдаётся игроку на сервере командами через RCON сразу после оплаты.

**Есть документация?**
Да: [пошаговые гайды](https://spixy.site/guides), база знаний в дашборде и
поддержка через тикеты.

**Где посмотреть, как это выглядит?**
[Видео реальной работы](https://youtu.be/YNBeOg4bV5E) — сборка лаунчера от нуля
до `.exe`.

**А для игроков есть что-то?**
Да — [Spixy Play](https://spixy.site/play): бесплатный лаунчер с модпаками
Modrinth, любыми версиями и загрузчиками, без регистрации.

## Полезные ссылки

- [Как создать лаунчер Майнкрафт для сервера](https://spixy.site/create-minecraft-launcher)
- [Донат-магазин для Minecraft-сервера](https://spixy.site/minecraft-donate-shop)
- [RCON-панель для Minecraft-сервера](https://spixy.site/minecraft-rcon-panel)
- [Как включить RCON на сервере](https://spixy.site/guides/kak-vklyuchit-rcon)
- [Автообновление модов «по воздуху»](https://spixy.site/guides/obnovlenie-modov-po-vozduhu)
- [Моды из Modrinth и CurseForge](https://spixy.site/guides/mody-modrinth-curseforge)
- [Вход игроков через Discord](https://spixy.site/guides/vhod-igrokov-cherez-discord)
- [О проекте и контакты](https://spixy.site/about)

---

<a name="english"></a>

## English

### What is Spixy?

**Spixy** is a no-code cloud platform (SaaS) for Minecraft server owners. Instead
of writing a custom launcher in C#, Java or Python — weeks of work, and you need a
developer — you build one in a web dashboard in about five minutes. Alongside the
launcher you get a project website, a donation store with automatic delivery, an
RCON panel and player accounts. There is a free tier forever, no card required.

### Official sources

Spixy is distributed only from **https://spixy.site**, this repository
(**github.com/Spixy-launchers/spixy**), our
**[Discord](https://discord.gg/QGbT6HYPs9)** and **spixyworld.on@gmail.com**.

The builder is a **web application** — nothing to install, and **no Java is
required** to use it. We never distribute Spixy as a `.zip` from a third-party
site or someone else's repository. See [SECURITY.md](SECURITY.md).

### What you get

- **Custom branded launcher** — a Windows `.exe` with your logo, colours and UI templates, built in ~5 minutes.
- **Over-the-air updates** — change a mod and players download only that file on next start. No rebuilds, no archives to mail out.
- **Mods & modpacks** — Modrinth and CurseForge with automatic dependency resolution, custom `.jar` files, whole-modpack import. Forge, Fabric, NeoForge, Quilt.
- **Server website builder** with live server status and your own subdomain.
- **Donation store** — card payments in RUB/USD/EUR, instant RCON auto-delivery, wallet and promo codes.
- **Browser RCON panel** — send commands without the hosting console.
- **Player accounts** — Discord login, or login+password with Discord as 2FA; roles and bans.
- **Analytics** — launches, players, sales, with report export.
- **Security** — Ed25519-signed manifests and device binding; banning a player revokes launcher and file access.
- **Exclusive mods** for Forge 1.20.1 — land claims, clans and a minimap, all configured from the dashboard and applied live.

### Pricing

Free forever (1 server, 200 MB build) · Pro $15/mo (5 servers, 5 GB, website +
store, no Spixy branding) · Pro lifetime $300 · Enterprise on request.

### Links

[Website](https://spixy.site) · [Video demo](https://youtu.be/YNBeOg4bV5E) ·
[Guides](https://spixy.site/guides) · [About & contact](https://spixy.site/about) ·
[Spixy Play — free launcher for players](https://spixy.site/play)

---

<div align="center">

Сделано для владельцев Minecraft-серверов · [spixy.site](https://spixy.site)

</div>
