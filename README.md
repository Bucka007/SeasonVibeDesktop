![SeasonVibeDesktop — winter, spring, summer and autumn](assets/seasons-banner.jpg)

- [Русская инструкция](docs/README.ru.md)
- [English guide](docs/README.en.md)

# SeasonVibeDesktop

Немного сезонной атмосферы прямо на рабочем столе.

[![Download for Windows](assets/download-windows.svg)](https://github.com/Bucka007/SeasonVibeDesktop/releases/latest/download/SnowxzSetup.exe)

**[Все загрузки / All downloads](https://github.com/Bucka007/SeasonVibeDesktop/releases/latest)**

## О проекте

SeasonVibeDesktop добавляет живые эффекты поверх рабочего стола Windows. Сейчас доступна **зима**: снег оседает на окнах, сугробы постепенно тают, а экран можно покрыть морозными узорами. Приложение и установщик пока используют имя **Snowxz**.

- Катайте снеговиков и бросайте снежки — на экране остаются тающие следы.
- Выращивайте ёлочки, украшайте окна гирляндами и вызывайте сани Деда Мороза.
- Чистите снег машинкой или замените её своей картинкой.
- Протирайте запотевшее стекло мышью или очищайте весь экран одной кнопкой.
- Настраивайте снег, ветер, светлую и тёмную темы, автозапуск и энергосбережение.

**Установка:** скачайте `SnowxzSetup.exe`, запустите установщик и откройте настройки через снежинку в трее. Весна, лето и осень в текущую сборку пока не включены.

**Технологии:** Rust, нативный Win32, Direct3D 11, Direct2D и DirectComposition.

**Один установщик для разных ПК.** Программа автоматически подбирает детализацию эффектов и нагрузку частиц по фактическому времени кадров, затем восстанавливает качество при появлении запаса. Профилей под названия видеокарт нет; энергосбережение включается отдельно.

## About the project

SeasonVibeDesktop brings animated seasonal effects to your Windows desktop. The current release includes **winter**: snow settles on windows, snowdrifts slowly melt, and frost grows across your screen. The app and installer currently use the name **Snowxz**.

- Build snowmen and throw snowballs that leave melting screen marks.
- Grow Christmas trees, decorate windows with string lights and summon Santa's sleigh.
- Clear snow with a snowplow and customize its image.
- Wipe frost away with your mouse or clear the whole screen with one button.
- Adjust snowfall, wind, light/dark themes, startup and energy saving.

**Install:** download `SnowxzSetup.exe`, run the installer and open settings from the snowflake icon in the system tray. Spring, summer and autumn are not enabled in this build.

**Built with:** Rust, native Win32, Direct3D 11, Direct2D and DirectComposition.

**One installer for different PCs.** Effect detail and particle workload adapt to measured frame times and recover when performance headroom returns. There are no GPU-name profiles; energy saving remains a separate option.
