# CvantoGames — Releases

Здесь публикуются только готовые версии **CvantoGames Launcher** и игровой
сборки **CvantoGames** для Minecraft 1.21.1 (NeoForge 21.1.268).
Исходного кода в этом репозитории нет.

## Установить лаунчер

**Прямая ссылка на установщик:**

https://github.com/NeoFarmer/CvantoGames-Releases/releases/latest/download/CvantoGamesLauncher-Setup.exe

1. Скачайте `CvantoGamesLauncher-Setup.exe` и запустите его.
2. Пройдите русский мастер установки («Далее → Установить → Запустить»).
3. Лаунчер установится в `%LOCALAPPDATA%\Programs\CvantoGames` — права
   администратора не нужны. Появятся ярлыки на рабочем столе и в меню «Пуск».
4. При первом запуске лаунчер сам установит сборку 3.3.0. Интернет для этого
   не нужен: Java 21, моды, шейдеры и кастомное меню уже внутри установщика.
5. Когда сборка будет готова, нажмите **«Играть»**.

Твои миры, настройки и личные файлы хранятся отдельно — в
`%APPDATA%\CvantoGames`. Удаление или переустановка лаунчера их не затрагивает.

**Требования:** Windows 10/11 x64, около 2 ГБ свободного места, 4 ГБ ОЗУ
(для пресета «Эконом»). Для комфортной игры рекомендуется 6–8 ГБ ОЗУ.

## Что входит

- **CvantoGames Launcher 1.5.0** — Blockbound-дизайн, красивый экран загрузки,
  пресеты оптимизации, краш-меню и просмотр логов.
- **Сборка CvantoGames 3.3.0** — 153 мода, Create Aeronautics, шейдеры
  MakeUp Ultra Fast 9.6b / 9.5g, BSL, Photon, Complementary, русская
  локализация, собственное главное меню и экран загрузки.
- **Java 21** и всё необходимое для запуска.
- Исправленный **CreateBetterFps 1.1.6** для Sodium 0.8.15.

## Все версии и прямые ссылки

[Список релизов](https://github.com/NeoFarmer/CvantoGames-Releases/releases)

Установщик всегда доступен по короткой ссылке:

`https://github.com/NeoFarmer/CvantoGames-Releases/releases/latest/download/CvantoGamesLauncher-Setup.exe`

В каждом релизе также лежат:

| Файл | Назначение |
|---|---|
| `CvantoGamesLauncher-Setup.exe` | установщик для Windows (рекомендуется) |
| `CvantoGamesLauncher-<версия>-win64.zip` | переносная полная версия |
| `CvantoGamesLauncher-<версия>-update.zip` | самообновление лаунчера |
| `CvantoGames-Pack-3.3.0.zip` | полный пакет игровой сборки |
| `CvantoGames-Patch-3.2.0-to-3.3.0.zip` | патч для игроков с 3.2.0 |
| `update.json`, `launcher-update.json` | манифесты канала обновлений |
| `SHA256SUMS.txt` | контрольные суммы файлов релиза |

## Обновления

Лаунчер сам проверяет новые версии в этом репозитории через GitHub Releases.
Установленная версия может обновляться и сама, и через повторный запуск
установщика. Все данные игрока при этом сохраняются.

## Безопасность

Сверяйте скачанный установщик с `SHA256SUMS.txt` из того же релиза. Файлы
содержат только готовые сборки и лицензии сторонних модов; исходного кода
здесь нет.

## Другие ссылки

- [Все релизы](https://github.com/NeoFarmer/CvantoGames-Releases/releases)
- [Сборка CvantoGames 1.21.1](https://github.com/NeoFarmer/CvantoGames-Releases/releases/latest)
- Серверные сборки (Windows/Linux) и рекомендации по серверным модам лежат
  рядом с лаунчером в папке `CvantoGames` на рабочем столе.
