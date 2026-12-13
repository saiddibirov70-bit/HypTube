# 🎈 HypTube

Патчи для YouTube на Android со встроенным обходом DPI-блокировок.

HypTube — изменённая версия [Morphe Patches](https://github.com/MorpheApp/morphe-patches). Это неофициальный проект, он не связан с Morphe, YouTube или Google.

## Что изменено

- Встроенный обход DPI для доменов YouTube, без отдельного приложения и удалённого сервера
- Клиент **Android VR** для видеопотоков выбран по умолчанию
- Название HypTube, новые значки и пиксельный воздушный шарик в настройках
- Патч **Network proxy** включён по умолчанию

## Установка

1. Скачайте файл `.mpp` из раздела **Releases**.
2. Установите [Morphe Manager](https://morphe.software).
3. Добавьте `.mpp` в источники патчей как локальный файл.
4. Пропатчите APK **YouTube 21.35.448**, отметив патч **Network proxy**.
5. Установите приложение. Для входа в Google-аккаунт нужен **MicroG-RE**.

## Обход DPI

Переключатель находится в настройках HypTube → **Network proxy** → **Обход DPI**. Обычный прокси при этом должен быть выключен.

Обход работает не у всех провайдеров. Он не шифрует трафик, не скрывает IP-адрес и не помогает при блокировке по IP или DNS.

## Сборка

Исходный код лежит в `hyptube.zip`, в папке `hyptube/hyptube-patches`. Сборка запускается через **Actions → Build**, готовый файл появится в **Artifacts**.

## Лицензия

GNU GPL v3 с дополнительными условиями раздела 7. Тексты `LICENSE` и `NOTICE` находятся в папке `hyptube/hyptube-patches` внутри архива.

Основа проекта — работа авторов [Morphe](https://github.com/MorpheApp/morphe-patches) и [ReVanced](https://github.com/ReVanced). Изменения HypTube внесены в декабре 2026 года.
