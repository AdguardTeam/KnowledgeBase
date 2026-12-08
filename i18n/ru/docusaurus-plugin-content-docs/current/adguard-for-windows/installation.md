---
title: Установка
sidebar_position: 2
---

:::info

В этой статье рассказывается об AdGuard для Windows — многофункциональном блокировщике рекламы, который защищает ваше устройство на системном уровне. Чтобы увидеть, как он работает, [скачайте приложение AdGuard](https://agrd.io/download-kb-adblock)

:::

## Системные требования

- **Версия ОС:** Microsoft Windows 10 или выше
- **Оперативная память:** не менее 6 ГБ
- **Процессор:** 2-ядерный, 2,0 ГГц (или быстрее)
- **Свободное место на диске:** не менее 4 ГБ

## Установка AdGuard

1. Откройте [сайт AdGuard](https://adguard.com) и нажмите *Загрузить*. Вы также можете скачать программу установки со [страницы скачивания](https://adguard.com/download.html?auto=1) — загрузка начнётся автоматически.

    ![Скачайте AdGuard *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/website_ru.png)

1. После завершения скачивания откройте файл *adguardInstaller.exe*.

    ![Downloaded file *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/download_en.png)

1. Вы увидите окно Контроля учётных записей, запрашивающее разрешение вносить изменения в ваш компьютер. Нажмите *Да*.

    ![Разрешите изменения *mobile](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/allow-changes.png)

1. Choose the folder where you want AdGuard to be installed and click *Save*.

    ![Выберите папку *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/installer1_en.png)

    Если вы хотите выбрать другое место, нажмите *Обзор*, выберите папку и нажмите *ОК*. Вы также можете установить AdGuard в новую папку, нажав *Создать папку* и введя её имя. Чтобы добавить ярлык AdGuard на рабочий стол Windows, установите флажок *Создать ярлык на рабочем столе*. Затем нажмите *Установить*, чтобы начать установку.

    ![Начните установку *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/installer2_en.png)

1. Дождитесь завершения установки и нажмите *Готово*.

    ![Полная установка *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/installation_completed.png)

    Вы установили AdGuard. При запуске приложения вам будет предложено принять наши документы о конфиденциальности и настроить защиту в соответствии с вашими предпочтениями.

    ![Welcome on board *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/welcome.png)

    ![Настройка защиты *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/setup.png)

## Как удалить AdGuard для Windows {#uninstall}

### Обычный способ

Если вам необходимо удалить или переустановить AdGuard, сделайте следующее:

Откройте *меню «Пуск»*, затем выберите *Параметры*. В открывшемся окне нажмите *Приложения* → *Установленные приложения*. Выберите *AdGuard* из списка установленных приложений, нажмите на меню с тремя точками и выберите *Удалить*. После удаления приложения перезагрузите компьютер.

![Удаление *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/win11_uninstall_adguard.png)

:::note

Программа удаления автоматически создаёт резервную копию ваших настроек в папке `C:\ProgramData\Adguard\Backups`. Если вы планируете переустановить AdGuard позже, вы сможете использовать эту резервную копию для восстановления своих настроек. Дополнительную информацию см. в статье [Как создать резервную копию и восстановить настройки AdGuard](/adguard-for-windows/solving-problems/backup-and-restore).

:::

### Продвинутый способ {#advanced}

Если по какой-либо причине обычное удаление не работает, вы можете попробовать продвинутый способ. Прежде всего, вам нужно [загрузить инструмент удаления](https://static.adtidy.org/windows/uninstaller/uninstall_utility.zip), созданный нашими разработчиками. Extract the archive to any folder on your PC and run **Adguard.UninstallUtility.exe**, then allow the app to make changes to your device.

1. Выберите *Блокировщик рекламы AdGuard* и *Стандартный* тип удаления, затем нажмите *Удалить*.

    ![Стандартное удаление *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/advanced_uninstall_standard.png)

1. Дождитесь завершения удаления и перезагрузите компьютер.

    ![Удаление завершено *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/uninstall_complete.png)

:::caution

Следующие шаги выполняйте только в том случае, если первых двух шагов по каким-то причинам оказалось недостаточно. Мы настоятельно рекомендуем связаться с нашей командой поддержки, прежде чем использовать шаги 3–4 расширенной инструкции по удалению.

:::

1. Выберите *AdGuard Ad Blocker* и *Extended*. В появившемся окне нажмите *Да, продолжить*, а затем — *Удалить*.

    ![Предупреждение о расширенном удалении *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/uninstall_extended.png)

1. Дождитесь завершения удаления и перезагрузите компьютер.

    ![Запрос на перезапуск *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/installation/installation_new/restart_prompt.png)

AdGuard успешно удалён!

### Запуск инструмента удаления в консольном режиме

Вы также можете использовать аргументы командной строки для удаления AdGuard для Windows.

1. Откройте командную строку, введя `cmd` в меню «Пуск».
1. Используйте `/console`, чтобы запустить программу удаления в консольном режиме, без интерактивного интерфейса. Все параметры командной строки ниже будут игнорироваться, если режим `/console` не активирован.
1. Используйте `/adblocker`, чтобы удалить AdGuard для Windows. Это должно выглядеть так:

    ```text
    Adguard.UninstallUtility.exe /console /adblocker
    ```

1. Также можно использовать `/advanced`, чтобы принудительно запустить деинсталлятор в режиме *Расширенный*, и `/settings`, чтобы принудительно удалить пользовательские настройки вместе с приложением.

:::note

Для успешного удаления необходимо использование параметров `/console` и `/adblocker`. Параметры `/advanced` и `/settings` являются необязательными.

:::
