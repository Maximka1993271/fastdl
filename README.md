# FastDL — Counter-Strike: Source

Публичное HTTP-хранилище ресурсов для выделенного сервера **Counter-Strike: Source**.

## Структура

Папка `cstrike/` повторяет структуру игрового каталога CSS:

- `maps/` — карты и навигационные файлы;
- `materials/` — материалы и текстуры;
- `models/` — модели и связанные файлы;
- `sound/` — звуки.

GitHub Actions публикует **содержимое** `cstrike/` в корень GitHub Pages. Поэтому в URL не нужно добавлять ещё один сегмент `/cstrike`.

## Адрес FastDL

После включения GitHub Pages:

```text
https://maximka1993271.github.io/fastdl/
```

Пример проверки существующего файла карты:

```text
https://maximka1993271.github.io/fastdl/maps/de_dust2_unlimited.bsp.bz2
```

Откройте ссылку после успешного деплоя: сервер должен отдать файл, а не страницу GitHub.

## Включение GitHub Pages — один раз

1. Откройте **Settings → Pages** репозитория.
2. В разделе **Build and deployment** выберите **Source: GitHub Actions**.
3. Сохраните настройки.
4. После изменения файлов в `cstrike/` workflow автоматически проверит архивы BZip2 и опубликует FastDL.

Первый деплой также запускается после добавления workflow. Проверяйте его результат во вкладке **Actions**.

## Настройка игрового сервера CSS

Файл примера находится в `server-config/fastdl.cfg`.

Скопируйте его на игровой сервер в:

```text
<папка_сервера>/cstrike/cfg/fastdl.cfg
```

Добавьте в основной `cstrike/cfg/server.cfg` строку:

```cfg
exec fastdl.cfg
```

В результате сервер загрузит следующие параметры:

```cfg
sv_allowdownload 1
sv_downloadurl "https://maximka1993271.github.io/fastdl/"
```

Перезапустите сервер или выполните `exec server.cfg` из серверной консоли.

## Как добавлять новые ресурсы

FastDL должен содержать те же относительные пути, что и игровой каталог `cstrike/`.

Например, если на игровом сервере есть:

```text
cstrike/maps/my_map.bsp
```

в этом репозитории разместите сжатую копию:

```text
cstrike/maps/my_map.bsp.bz2
```

Для пользовательских материалов, моделей и звуков сохраняйте их исходные подпапки и точное написание имён. Сжатая копия должна называться как исходный файл с добавленным суффиксом `.bz2`.

**Важно:**

- Оригинальные несжатые файлы должны быть установлены и на игровом сервере. Этот репозиторий — HTTP-копия для загрузки клиентами.
- Добавляйте ресурс и на игровой сервер, и в FastDL. Само размещение файла здесь не устанавливает его на сервер.
- Пользовательские звуки и модели должны быть зарегистрированы игровым сервером или соответствующим плагином в таблице загрузок (download table). Один только `sv_downloadurl` не заставляет игру автоматически обнаружить все файлы.
- Соблюдайте регистр имён и не переименовывайте пути без изменения соответствующих ссылок в картах/плагинах. Для новых файлов избегайте пробелов в именах и путях.
- Workflow проверяет целостность всех файлов `.bz2`; публикация остановится, если архив повреждён.

## Ограничения хостинга

GitHub Pages подходит для небольшого публичного FastDL. У GitHub указан мягкий лимит пропускной способности **100 ГБ в месяц**; для крупного сервера с большим количеством загрузок лучше использовать отдельный веб-хостинг или CDN. Подробности: [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).


## Troubleshooting: sounds are not downloading

FastDL only serves files requested by the game client. It does not automatically scan every file in `sound/` and send it to players.

1. Use the FastDL base URL with a trailing slash and **without** an extra `/cstrike`, because this Pages deployment publishes the *contents* of `cstrike/` at the website root.
2. Keep the original sound on the game server at the exact path under `cstrike/sound/` and keep its compressed copy here with the exact same relative path and case, for example `sound/misc/quake/standard/headshot.mp3.bz2`.
3. Make sure the map's `.res` file or the plugin that uses the sound adds the file to the server's download list. For SourceMod plugins, `AddFileToDownloadsTable("sound/path/to/file.mp3")` adds it to the downloadables table; the sound must also be precached/loaded by the plugin as needed. See the [SourceMod API](https://sm.alliedmods.net/new-api/sdktools_stringtables/AddFileToDownloadsTable).
4. On the client, allow custom game files/downloads in the CS:S Multiplayer settings (or verify `cl_allowdownload 1`).
5. Test a precise sound URL in a browser. It should return the BZip2 file, not a 404 page or GitHub HTML page. Example: `https://maximka1993271.github.io/fastdl/sound/misc/quake/standard/headshot.mp3.bz2`.

If maps download correctly but custom plugin sounds do not, the likely problem is the plugin's download/precache configuration, not reinstalling the game.
