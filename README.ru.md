<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# RS-Key для Waveshare RP2350-One

[English version](README.md)

Прошивка превращает Waveshare RP2350-One в USB-ключ безопасности для входа
по passkey через FIDO2 и WebAuthn. RS-Key также поддерживает аппаратные
SSH-ключи, OpenPGP, PIV и коды OATH TOTP/HOTP через совместимые программы.

Репозиторий основан на [RS-Key из коммита `fe475aff`](https://github.com/TheMaxMur/RS-Key/commit/fe475aff71a77141b03620d7f2d36c32b5105a82).
Образ `board-waveshare-one` в комплекте собран из этого коммита в GitHub
Actions проекта RS-Key. В текущих исходниках обновлены зависимости Rust.
После прошивки Windows распознала плату как `RS-Key Security Key`.
Этот же UF2 можно записать из Linux.

## Сборка прошивки для RP2350-One

Открой последний успешный запуск **RP2350-One firmware** в [GitHub Actions](https://github.com/melo2231/rs-key-rp2350-one/actions/workflows/build-rp2350-one.yml).
Скачай артефакт нужного коммита с файлами `rs-key-waveshare-one.uf2` и
`SHA256SUMS`. При сборке компонуются обе части прошивки TrustZone, а готовый
UF2 проверяется перед загрузкой.

Для локальной сборки в Linux с Nix выполни:

```sh
nix develop -c env BOARD=waveshare-one bash scripts/build.sh
```

Готовый файл появится в `target/trustzone/combined.uf2`. Сборка для платы
запускается при пуше и pull request в `main`. Исходные CI, публикация Pages
и исследовательские проверки доступны отдельно для ручного запуска.

## Как прошить плату

Если на плате уже есть ключи доступа, перед обновлением сохрани резервную
копию или проверь, что есть другой способ войти в аккаунты. При первом запуске
прошивка автоматически переводит доступные данные старого формата в v2.
После миграции плате нужна прошивка с поддержкой v2.

1. Зажми **BOOT** и вставь плату в USB. Отпусти кнопку, когда появится диск
   `RP2350`.
2. Скопируй [`rs-key-waveshare-one-ci-fe475aff.uf2`](release-images/rs-key-waveshare-one-ci-fe475aff.uf2)
   на этот диск. Плата перезагрузится, диск исчезнет.
3. Зарегистрируй тестовый passkey на [WebAuthn.io](https://webauthn.io/).
   В диалоге браузера или системы выбери USB-ключ безопасности, задай PIN,
   если появится запрос, и коротко нажми **BOOT**, когда попросят коснуться
   ключа. Проверь вход с тем же именем.

Текущий UF2 взят из [запуска GitHub Actions проекта RS-Key](https://github.com/TheMaxMur/RS-Key/actions/runs/45074979952).
Его SHA-256 — `ef2721064464139dab5f4b205aedaff38c2c376232695fffa6095e5d913f3227`.
[Образ релиза v0.4.11](release-images/rs-key-v0.4.11-default.uf2), его
[контрольные суммы](release-images/SHA256SUMS) и
[пакет подписи Sigstore](release-images/SHA256SUMS.sigstore.json) оставлены для справки.

## Как управлять ключом через PicoForge

PicoForge — программа для компьютера, которая общается с ключом по USB.
Подключи плату обычным способом и открой **Home → Refresh**.
В **Configuration** находятся настройки устройства, например яркость
светодиода. В **Passkeys** можно управлять PIN FIDO2 и резидентными passkey,
которые хранятся на ключе. [Документация PicoForge](https://docs.librekeys.org/picoforge/picoforge/index.html)

- **Windows:** скачай подходящий `-setup.exe`. Если на странице **Home** нет
  блока **FIDO2 Information**, открой PicoForge через **«Запуск от имени
  администратора»** и снова нажми Refresh. [Установка под Windows](https://github.com/librekeys/picoforge/wiki/Installation#windows)
- **Linux:** скачай AppImage под архитектуру своего процессора, сделай файл
  исполняемым и запусти его из рабочего стола. [Загрузки PicoForge](https://github.com/librekeys/picoforge/releases/latest)

## Как проверить ключ и управлять им под Linux

После перезапуска платы выполни эти команды от обычного пользователя.
В Debian и Ubuntu утилиты входят в пакеты `usbutils` и `fido2-tools`.

```sh
lsusb -d 1209:f1d2
fido2-token -L
```

Первая команда проверяет, увидел ли USB плату с этой версией прошивки.
Вторая должна показать устройство FIDO. Если плата видна по USB, но у
пользователя графического сеанса нет доступа к FIDO, установи правило udev
из корня репозитория. Затем отключи и снова подключи плату.

```sh
sudo install -m 0644 setup/linux/70-rs-key.rules /etc/udev/rules.d/
sudo udevadm control --reload
```

OpenPGP, PIV и OATH используют отдельный интерфейс PC/SC. Для этих функций
проверь, что `pcscd` запущен, а `pcsc_scan` видит считыватель. Некоторым
версиям драйвера CCID нужна запись для `1209:F1D2`. [Настройка PC/SC под Linux](docs/linux.md)

В RS-Key также есть консольные инструменты. Запусти `nix develop` из корня
репозитория, затем попробуй команды ниже. Python-утилиту можно установить
и без Nix. [Установка CLI](tools/README.md)

```sh
rsk status
rsk identify
rsk led --transport fido --get
rsk fido list-passkeys
rsk-tui
```

## Источник ключа доступа на сайте

PicoForge умеет менять имя устройства по USB. Сайт выбирает собственную
подпись для passkey, часто по идентификатору модели FIDO2 (AAGUID), поэтому
смена USB-имени не влияет на эту подпись. Некоторые сайты позволяют
переименовать passkey в настройках аккаунта. [AAGUID и метаданные RS-Key](docs/guides/aaguid-metadata.md)

## Исходники и лицензия

Прошивка основана на коммите TheMaxMur/RS-Key
`fe475aff71a77141b03620d7f2d36c32b5105a82`. Здесь добавлены инструкции
для платы, правила udev для Linux, обновления зависимостей и исходный образ CI.
[Исходный README](README.upstream.md)

RS-Key распространяется под лицензией [AGPL-3.0-only](LICENSE). Авторы и
происхождение проекта указаны в оригинальном файле [NOTICE](NOTICE).
