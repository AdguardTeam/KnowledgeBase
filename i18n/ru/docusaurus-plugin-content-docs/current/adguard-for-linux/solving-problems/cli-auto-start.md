---
title: Автоматический запуск AdGuard для Linux
sidebar_position: 1
---

Если вы хотите, чтобы AdGuard CLI запускался автоматически, настройте его как службу systemd. Это позволяет запускать защиту AdGuard либо при входе в систему, либо при запуске системы. Выберите вариант, который лучше всего соответствует вашим потребностям.

## Запускать AdGuard CLI при входе в систему

Чтобы AdGuard CLI автоматически запускался при входе в систему, создайте пользовательскую службу systemd.

1. Создайте файл службы `~/.config/systemd/user/adguard-cli.service` и добавьте в него следующую конфигурацию:

```ini
[Unit]
Description=AdGuard CLI
After=network.target

[Service]
Type=forking
WorkingDirectory=/opt/adguard-cli
ExecStart=/opt/adguard-cli/adguard-cli start
ExecStop=/opt/adguard-cli/adguard-cli stop
Restart=always
TimeoutStartSec=0
TimeoutStopSec=0
StandardOutput=journal
RemainAfterExit=yes

[Install]
WantedBy=default.target
```

1. Выполните следующие команды, чтобы включить службу:

```sh
systemctl --user daemon-reload
systemctl --user enable --now adguard-cli
```

## Запускать AdGuard CLI при запуске системы

Если вы хотите, чтобы защита AdGuard запускалась при старте системы, создайте службу системного уровня.

1. Создайте файл службы `/etc/systemd/system/adguard-cli.service` и добавьте в него следующую конфигурацию:

````ini
[Unit]
Description=AdGuard CLI
After=network.target

[Service]
Type=forking
WorkingDirectory=/opt/adguard-cli
ExecStart=/opt/adguard-cli/adguard-cli start
ExecStop=/opt/adguard-cli/adguard-cli stop
Restart=always
TimeoutStartSec=0
TimeoutStopSec=0
StandardOutput=journal
RemainAfterExit=yes
User=username

[Install]
WantedBy=multi-user.target

В параметре `User=username` замените `username` на имя пользователя Linux.

1. Выполните следующие команды, чтобы включить службу:

```sh
systemctl daemon-reload
systemctl enable --now adguard-cli
````
