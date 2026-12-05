# pi-switch-dock

[EN](#english) · [RU](#русский)

## English

A USB dock for Nintendo Switch Lite built around a Raspberry Pi 4. Switch Frame
Tap sends video and audio over USB; the Pi outputs them to an HDMI display.

Instructions regarding the hardware (Power Delivery charging + data) and the enclosure can be found in the "Accessories" section on [4pda](https://4pda.to/forum/index.php?showtopic=875829&view=findpost&p=146136758).

### Requirements

- Raspberry Pi 4 running Raspberry Pi OS Lite Trixie, 64-bit.
- Switch Lite with [Switch Frame Tap](https://github.com/TomasUribe/switch-frame-tap) installed.
- A USB data cable.
- An HDMI display, connected and switched on.
- SSH access to the Pi and internet access for installation and updates.

Gameplay uses USB. The network is used for administration and downloads.
Switch software is installed and updated separately.

### Installation

Run on the Pi:

```sh
curl -fsSL https://raw.githubusercontent.com/vault-boy-13/pi-switch-dock/refs/heads/main/install.sh | sudo bash
```

This bootstrap selects the latest published stable release and runs the
installer from that same tag. Project tools are downloaded from the release
assets; upstream source is fetched separately and checked against its pinned
SHA256.

The installer prepares dependencies, USB, HDMI and the Lite Dock startup screen.
The receiver is compiled on the Pi, which may take several minutes.
Initial setup installs a GPIO18 fan-control service. Fan control requires an
optional add-on board; the dock works without it. The fan stays off below
55 °C, then runs at 25% from 55 °C, 45% from 60 °C, 80% from 65 °C and 100%
from 70 °C. Cooling thresholds use hysteresis (50/58/63/68 °C). There is no
full-speed startup kick; full speed is reserved for 70 °C and above. If the
temperature sensor cannot be read, the fan runs at its 25% minimum.
Setup also enables an HDMI-CEC service that advertises the name **Lite Dock**
when the Pi boots. Whether the TV uses that name in its source menu depends on
the TV and its CEC settings.

If the installer requests a reboot:

```sh
sudo reboot
```

After rebooting, reconnect over SSH and finish installation:

```sh
sudo pi-switch-dock-update
```

The receiver starts automatically at boot. The HDMI output is detected during
installation; keep using the same connector when updating.

### Updates and rollback

Check for an update:

```sh
sudo pi-switch-dock-update --check
```

Install an update:

```sh
sudo pi-switch-dock-update
```

Updates come from stable releases of `vault-boy-13/pi-switch-dock`.
When upgrading directly from v0.7.23, use the new release client once after
v0.7.26 is published as stable. It verifies the expanded archive and installs
the new updater.

```sh
dock_client_dir=$(mktemp -d)
curl -fsSL https://raw.githubusercontent.com/vault-boy-13/pi-switch-dock/v0.7.26/release_client.py \
  -o "$dock_client_dir/release_client.py" &&
sudo python3 "$dock_client_dir/release_client.py" update v0.7.26
```

For explicit candidate testing, use
`sudo pi-switch-dock-update --candidate v0.7.26` (add `--check` to preview).
Candidates must be published prereleases; ordinary updates ignore them.
If the version is already installed, the command makes no changes.
To force a rebuild of the selected release:

```sh
sudo pi-switch-dock-update --reinstall
```

Restore the saved previous version:

```sh
sudo pi-switch-dock-rollback
```

A rollback archive is created during updates. Rollback restores the receiver
and its preferences; the startup screen and boot settings are preserved.

### Display and startup screen

For displays above 1080p, the receiver selects an advertised 1080p120 mode,
otherwise 1080p60. The display handles scaling; capture quality is preserved.

At 1080p, direct DRM scanout remains active across 30/60 fps content. The
dock automatically smooths wired playback using decoder-ready timestamps
and limits each scheduling wait to one HDMI refresh.

The Pi advertises **Lite Dock** as its HDMI-CEC OSD name. Some TVs still show
their own source label (such as PC); that label is controlled by the TV.

The English **Lite Dock / Starting dock...** screen and quiet boot settings
are installed once. Receiver updates, rebuilds and rollback leave them unchanged.
The startup screen closes when the receiver starts.

### Diagnostics

Receiver status:

```sh
systemctl status switch-frame-tap-viewer --no-pager
```

Check the HDMI-CEC name service after an update or reboot:

```sh
sudo systemctl start lite-dock-cec-name.service
sudo journalctl -u lite-dock-cec-name.service -b --no-pager
```

Live receiver logs:

```sh
sudo journalctl -u switch-frame-tap-viewer -f
```

Startup screen logs:

```sh
sudo journalctl -u lite-dock-splash -b --no-pager
```

Receiver backups are stored in `/root/pi-switch-dock/backups/`;
original boot files are in `/var/lib/lite-dock-splash/backup/`.

### Acknowledgments

Thanks to Tomas Uribe for [Switch Frame Tap](https://github.com/TomasUribe/switch-frame-tap),
the original project that pi-switch-dock is based on.

pi-switch-dock was created with AI assistance. AI tools helped develop the
scripts, patches, startup screen and documentation.

Release preparation: [RELEASING.md](RELEASING.md).
License: [GPL-2.0-only](LICENSE). Attribution: [NOTICE](NOTICE).

### Nintendo trademarks and copyrights

Nintendo, Nintendo Switch and Nintendo Switch Lite are trademarks of Nintendo
Co., Ltd. Copyrights in Nintendo software and other proprietary materials
belong to their respective rights holders. Product names are used to identify
compatible hardware.

pi-switch-dock is an independent community project, not affiliated with,
sponsored by or endorsed by Nintendo. This repository does not include
Nintendo firmware, games, keys or other proprietary Nintendo software.
The project's GPL license does not grant rights to Nintendo materials.

## Русский

USB-док для Nintendo Switch Lite на базе Raspberry Pi 4. Switch Frame Tap
передаёт видео и звук по USB, а Pi выводит их на HDMI-дисплей.

Инструкция по аппаратной части (Power delivery зарядка + data) и корпусу расположена в разделе "Аксессуары" на [4pda](https://4pda.to/forum/index.php?showtopic=875829&view=findpost&p=146136758).

### Требования

- Raspberry Pi 4 с Raspberry Pi OS Lite Trixie, 64 бит.
- Switch Lite с установленным [Switch Frame Tap](https://github.com/TomasUribe/switch-frame-tap).
- USB-кабель с передачей данных.
- Подключённый и включённый HDMI-дисплей.
- Доступ к Pi по SSH и интернет для установки и обновлений.

Игровой поток передаётся по USB. Подключение к сети нужно для администрирования
и скачивания файлов. Программы на Switch устанавливаются и обновляются отдельно.

### Установка

Выполните на Pi:

```sh
curl -fsSL https://raw.githubusercontent.com/vault-boy-13/pi-switch-dock/refs/heads/main/install.sh | sudo bash
```

Этот загрузчик выбирает последний опубликованный стабильный релиз и запускает
установщик из того же тега. Инструменты проекта скачиваются из assets релиза;
исходники upstream загружаются отдельно и проверяются по закреплённому SHA256.

Установщик подготовит зависимости, USB, HDMI и заставку Lite Dock.
Приёмник собирается на Pi; это может занять несколько минут.
При первой настройке устанавливается служба управления вентилятором на GPIO18.
Для её работы нужна дополнительная плата управления вентилятором; она
устанавливается опционально, док работает и без неё. До 55 °C вентилятор
выключен; далее — 25% от 55 °C, 45% от 60 °C, 80% от 65 °C и 100% от 70 °C.
При остывании действуют пороги гистерезиса 50/58/63/68 °C. При запуске
вентилятор не разгоняется до 100%; полная скорость включается только от 70 °C.
Если датчик температуры недоступен, вентилятор работает на минимальных 25%.
Установщик также включает службу HDMI-CEC, которая при загрузке Pi сообщает
телевизору имя **Lite Dock**. Будет ли это имя отображаться в меню источников,
зависит от телевизора и его настроек CEC.

Если установщик попросит перезагрузку:

```sh
sudo reboot
```

После перезагрузки снова подключитесь по SSH и завершите установку:

```sh
sudo pi-switch-dock-update
```

Приёмник запускается автоматически при включении Pi. HDMI-выход определяется
при установке; используйте тот же разъём при обновлении.

### Обновление и откат

Проверить наличие обновления:

```sh
sudo pi-switch-dock-update --check
```

Установить обновление:

```sh
sudo pi-switch-dock-update
```

Обновления берутся из стабильных релизов `vault-boy-13/pi-switch-dock`.
Для прямого перехода с v0.7.23 после публикации стабильной v0.7.26
однократно запустите клиент из нового тега. Он проверит расширенный пакет
и установит новый updater.

```sh
dock_client_dir=$(mktemp -d)
curl -fsSL https://raw.githubusercontent.com/vault-boy-13/pi-switch-dock/v0.7.26/release_client.py \
  -o "$dock_client_dir/release_client.py" &&
sudo python3 "$dock_client_dir/release_client.py" update v0.7.26
```

Для явной проверки кандидата используйте
`sudo pi-switch-dock-update --candidate v0.7.26` (`--check` для проверки наличия).
Кандидат должен быть опубликован как prerelease; обычное обновление его пропускает.
Если версия уже установлена, команда ничего не меняет.
Для принудительной повторной сборки выбранного релиза:

```sh
sudo pi-switch-dock-update --reinstall
```

Вернуться к сохранённой предыдущей версии:

```sh
sudo pi-switch-dock-rollback
```

Архив отката создаётся при обновлении. Откат восстанавливает приёмник и его
настройки; заставка и загрузочные настройки сохраняются.

### Экран и заставка

Для дисплеев выше 1080p приёмник выбирает заявленный дисплеем режим 1080p120,
иначе 1080p60. Масштабирование выполняет дисплей; качество захвата не меняется.

При 1080p прямой DRM scanout работает на 30 и 60 FPS. Док автоматически
сглаживает USB-поток по времени готовности кадров и ограничивает ожидание
одним обновлением HDMI.

Pi сообщает имя **Lite Dock** через HDMI-CEC. Некоторые телевизоры всё равно
показывают собственную метку входа, например PC; она настраивается на телевизоре.

Английская заставка **Lite Dock / Starting dock...** устанавливается один раз
вместе с настройкой тихой загрузки. Обновление, повторная сборка и откат приёмника
её не меняют. При запуске приёмника заставка закрывается.

### Диагностика

Состояние приёмника:

```sh
systemctl status switch-frame-tap-viewer --no-pager
```

Проверить службу имени HDMI-CEC после обновления или перезагрузки:

```sh
sudo systemctl start lite-dock-cec-name.service
sudo journalctl -u lite-dock-cec-name.service -b --no-pager
```

Логи приёмника в реальном времени:

```sh
sudo journalctl -u switch-frame-tap-viewer -f
```

Логи заставки:

```sh
sudo journalctl -u lite-dock-splash -b --no-pager
```

Резервные копии приёмника находятся в `/root/pi-switch-dock/backups/`,
исходные загрузочные файлы — в `/var/lib/lite-dock-splash/backup/`.

### Благодарности

Спасибо Tomas Uribe за [Switch Frame Tap](https://github.com/TomasUribe/switch-frame-tap) —
оригинальный проект, на котором основан pi-switch-dock.

pi-switch-dock создан с помощью ИИ: при разработке скриптов, патчей, заставки
и документации использовались инструменты ИИ.

Подготовка релизов: [RELEASING.md](RELEASING.md).
Лицензия: [GPL-2.0-only](LICENSE), сведения об авторстве: [NOTICE](NOTICE).

### Товарные знаки и авторские права Nintendo

Nintendo, Nintendo Switch и Nintendo Switch Lite — товарные знаки Nintendo
Co., Ltd. Авторские права на программное обеспечение Nintendo и другие
проприетарные материалы принадлежат соответствующим правообладателям.
Названия продуктов используются для обозначения совместимого оборудования.

pi-switch-dock — независимый проект сообщества, не связанный с Nintendo,
не спонсируемый и не одобренный ею. Репозиторий не содержит прошивку, игры,
ключи или другое проприетарное программное обеспечение Nintendo.
Лицензия GPL проекта не предоставляет прав на материалы Nintendo.

