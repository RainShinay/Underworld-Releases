# Underworld Releases


Здесь лежат только файлы, которые скачивают пользователи: установщик, portable-архив, контрольные суммы и манифест автообновления. Исходный код приложения — в репозитории [RainShinay/Underworld](https://github.com/RainShinay/Underworld), сайт и API — закрытые.

## Скачать

| Файл | Что это |
|---|---|
| `Underworld_x64.exe` | Установщик для Windows 10/11 x64. Ставится в `Program Files`, при установке нужны права администратора. |
| `Underworld_x64-portable.7z` | Portable-версия: распакуйте в любую папку и запустите `Underworld.exe`. Ничего не устанавливается. |
| `SHA256SUMS.txt` | SHA-256 обоих файлов — для проверки после скачивания. |
| `latest.yml` | Манифест автообновления. Приложение читает его само; руками не трогайте. |

Скачивать лучше со страницы [Releases](https://github.com/RainShinay/Underworld-Releases/releases) — там у каждого файла есть своя версия и подпись.

## Проверка файла

PowerShell:

```powershell
Get-FileHash .\Underworld_x64.exe -Algorithm SHA256 | Format-List
```

Сравните `Hash` со строкой из `SHA256SUMS.txt`. Если не совпало — файл повреждён или подменён, скачайте заново.

## Подпись Windows

Установщик не подписан платным сертификатом. SmartScreen может показать «Неизвестный издатель»: «Подробнее» → «Выполнить в любом случае». SHA-256 в `SHA256SUMS.txt` — единственная гарантия целостности.

## Zapret (обход блокировок)

Бандл zapret — это архивы от [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube). Приложение скачивает их само и проверяет, что это архив с `bin/winws.exe` или `bin/winws2.exe`. Если скачать не удалось, положите zip в `%APPDATA%\underworld\runtime` вручную.

## Права

Файлы распространяются как есть. Автор: RainShinay. Вопросы — в Telegram-боте [@UnderworldAppLAN_bot](https://t.me/UnderworldAppLAN_bot).
