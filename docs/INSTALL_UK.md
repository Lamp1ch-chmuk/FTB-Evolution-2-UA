# Як встановити українізатор FTB Evolution 2

[Головна](../README.md) · [Випуски](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases) · [Допомога](#якщо-щось-не-працює)

## Підготуй модпак і файл

1. У лаунчері знайди встановлений **FTB Evolution 2**. Якщо його ще немає, установи модпак через каталог лаунчера або зі сторінки Feed The Beast і запусти один раз. [FTB Evolution 2](https://www.feed-the-beast.com/modpacks/135-ftb-evolution-2).
2. Знайди **версію модпаку** на плитці або в налаштуваннях профілю. На GitHub відкрий випуск **Evolution 2 UA**, в назві або описі якого вказано цю версію FTB Evolution 2. Звір обидва номери на [головній сторінці](../README.md). Навіть якщо версії Minecraft і NeoForge збігаються, моди в різних випусках збірки можуть відрізнятися.
3. У випуску розгорни **Assets** і збережи файл `evolution2-ua-…jar`. Залиш його у форматі `.jar`. Посилання **Source code (zip)** та **Source code (tar.gz)** містять архіви репозиторію. Якщо `.jar` у **Assets** ще немає, публічне завантаження цього випуску поки недоступне. [Випуски Evolution 2 UA](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases).
4. Закрий гру. Якщо українізатор уже був у цьому модпаку, перемісти попередній файл у папку резервної копії **поза** `mods`.

## Вибери свій лаунчер

[Prism Launcher](#prism-launcher) · [FTB App](#ftb-app) · [CurseForge App](#curseforge-app) · [Modrinth App](#modrinth-app) · [ATLauncher](#atlauncher) · [GDLauncher](#gdlauncher) · [MultiMC](#multimc) · [HMCL](#hmcl) · [Minecraft Launcher або інший](#minecraft-launcher-або-інший)

Коли лаунчер відкриє папку профілю, `mods` зазвичай поруч із `config` і `saves`. Якщо бачиш папку `minecraft` або `.minecraft`, відкрий її й знайди `mods` усередині. У встановленому модпаку там уже лежать інші файли `.jar`.

### Prism Launcher

1. Виділи **FTB Evolution 2** і натисни **Edit**.
2. Відкрий **Mods → Add File**. Вибери завантажений `.jar`. Його також можна перетягнути у список модів.
3. Переконайся, що біля **Evolution 2 UA** стоїть позначка. [Довідка Prism Launcher](https://prismlauncher.org/wiki/help-pages/loader-mods/).

### FTB App

1. Відкрий сторінку **FTB Evolution 2**.
2. Біля **Play** натисни **⋮ → Open → Mods Folder**.
3. Скопіюй `.jar` у відкриту папку. Якщо лаунчер блокує додавання модів, у налаштуваннях профілю є **Unlock instance**. [Довідка FTB App](https://docs.feed-the-beast.com/docs/app/Instances/add-mods-to-instance/#installing-manually).

### CurseForge App

1. Відкрий **Minecraft → My Modpacks → FTB Evolution 2**.
2. Натисни **⋯ → Open Folder** у меню профілю.
3. Відкрий `mods` і скопіюй туди `.jar`. Якщо знадобиться знайти профіль вручну, відкрий папку Minecraft у налаштуваннях застосунку й зайди в `Instances`. [Довідка CurseForge](https://support.curseforge.com/support/solutions/articles/9000238895-how-to-move-your-minecraft-modding-folder).

### Modrinth App

Цей спосіб підійде, якщо **FTB Evolution 2** уже встановлено або імпортовано в програму.

1. У бібліотеці відкрий цей профіль і натисни **⋯ → Open folder**.
2. Відкрий `mods` і скопіюй туди `.jar`. [Довідка Modrinth App](https://support.modrinth.com/en/articles/8797641-modrinth-app-storage-folder-location).

### ATLauncher

1. У **Instances** знайди **FTB Evolution 2** і натисни **Edit Mods**.
2. Натисни **Add Mod** і вибери завантажений `.jar`. [Довідка ATLauncher](https://wiki.atlauncher.com/getting-started/managing-content/).

### GDLauncher

1. У бібліотеці натисни правою кнопкою на **FTB Evolution 2** і вибери **More options → Open folder**.
2. У відкритій папці зайди в `instance → mods` і скопіюй туди `.jar`. [Довідка GDLauncher](https://gdlauncher.com/guides/install-mods/#manual-installation).

### MultiMC

1. Вибери встановлений **FTB Evolution 2** і натисни **Minecraft Folder**.
2. У папці гри відкрий `mods` і скопіюй туди `.jar`. [Структура папок MultiMC](https://github.com/MultiMC/Launcher/wiki/Folder-Structure).

### HMCL

1. Відкрий керування встановленим профілем **FTB Evolution 2** і з нього відкрий папку гри.
2. У цій папці відкрий `mods` і скопіюй туди `.jar`. Якщо ввімкнено ізоляцію версій, кожен профіль має свою папку гри. [Довідка HMCL](https://docs.hmcl.net/launcher/isolation.html).

### Minecraft Launcher або інший

Якщо **FTB Evolution 2** уже налаштовано, відкрий **Installations → профіль модпаку → Edit** і знайди **Game Directory**. У вказаній папці зайди в `mods` та скопіюй `.jar`. У Technic та інших лаунчерах шукай **Open Folder**, **Game Folder** чи **Instance Folder** у меню профілю. Якщо маєш лише звичайний Minecraft, спершу встанови оригінальний модпак через лаунчер із підтримкою модпаків, наприклад FTB App або Prism Launcher. [Довідка NeoForge для Minecraft Launcher](https://docs.neoforged.net/user/docs/client/).

## Увімкни українську в грі

1. Запусти **FTB Evolution 2** з того самого профілю.
2. У головному меню відкрий **Options → Language**.
3. Вибери **Українська (Україна)**, натисни **Done** і дочекайся перезавантаження ресурсів.
4. Відкрий **Mods** або **Моди**. У списку має бути **Evolution 2 UA**. У світі відкрий книгу квестів або підказку предмета, щоб побачити переклад.

## Оновлення й видалення

- **Оновити.** Закрий гру. Перевір, що новий випуск підходить для твоєї версії FTB Evolution 2. Збережи старий `.jar` поза `mods`, а новий додай за інструкцією. У профілі має лишитися одна активна версія **Evolution 2 UA**.
- **Видалити.** Закрий гру й перемісти лише файл українізатора з `mods`. Назва старої копії може бути `evolution2-ukrainian-…jar`. Світи, решту модів і конфігурації залиш у їхніх папках. За потреби перемкни мову в самій грі.
- **Після оновлення модпаку.** Лаунчер може залишити старий файл у `mods`. Перед першим запуском заміни його на сумісну версію. Якщо її ще немає, тимчасово перемісти старий файл за межі `mods`.

| Версія FTB Evolution 2 | Український переклад |
| --- | --- |
| **1.13.2** | [`evolution2-ua-0.3.22.jar`](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/download/v0.3.22/evolution2-ua-0.3.22.jar) |
| 1.13.1 | [`evolution2-ua-0.3.21.jar`](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/download/v0.3.21/evolution2-ua-0.3.21.jar) |
| 1.13.0 | [`evolution2-ua-0.3.19.jar`](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/download/v0.3.19/evolution2-ua-0.3.19.jar) |
| 1.12.0 | [`evolution2-ua-0.3.18.jar`](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/download/v0.3.18/evolution2-ua-0.3.18.jar) |

[Опис випуску 0.3.22 для 1.13.2](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/tag/v0.3.22) · [Опис випуску 0.3.21 для 1.13.1](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/releases/tag/v0.3.21)

### Обмін МЕ-комірок у 1.13.2

**Якщо в тебе залишилися ME Infinity Cells**, обміняй їх у версії 1.13.2. Поклади одну стару комірку в сітку крафту без інших предметів. Переконайся, що результат дає той самий ресурс, і забери накопичувач. Для роботи встанови його в блок нескінченних накопичувачів. [Команда FTB попередила про майбутнє вилучення старих комірок](https://www.feed-the-beast.com/modpacks/135-ftb-evolution-2/changelog/100690).

Обмін доступний для 14 видів комірок, зокрема для води й кругляку. Під час оновлення модпаку вони не перетворюються автоматично.

## Якщо щось не працює

| Що бачиш | Що перевірити |
| --- | --- |
| **Evolution 2 UA** відсутній у меню **Mods** | Відкрий папку `mods` через той самий профіль, з якого запускаєш гру. Перевір, що файл закінчується на `.jar`, лежить у `mods` і ввімкнений. |
| Меню або квести англійською | Звір мову **Українська (Україна)** і версії модпаку та українізатора. Якщо лишився конкретний англійський рядок, надішли його в Issues зі знімком екрана. |
| Гра повідомляє про дубль мода | Закрий гру й прибери попередню копію **Evolution 2 UA** з `mods`. Перевір також файли зі старою назвою `evolution2-ukrainian-…jar`. |
| Гра повідомляє про несумісну версію або вилітає | Зістав усі вимоги в описі випуску. Тимчасово прибери українізатор і перевір запуск. У повідомленні про збій додай версії, назву лаунчера й кілька рядків помилки без особистих даних. |
| Частина тексту на сервері англійською | Український переклад ставиться на клієнт. Окремі повідомлення надходять із сервера готовим текстом і можуть лишатися англійською. |
| У мене Bedrock Edition або інший модпак | Цей `.jar` потребує Minecraft Java Edition і конкретного випуску **FTB Evolution 2** з NeoForge. |

[Повідомити про проблему](https://github.com/Lamp1ch-chmuk/FTB-Evolution-2-UA/issues/new?template=bug_report.yml)
