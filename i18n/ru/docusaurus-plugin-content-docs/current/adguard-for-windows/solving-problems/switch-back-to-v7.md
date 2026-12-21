---
title: How to switch back to v7 after updating to v8.0
sidebar_position: 13
---

:::info

В этой статье рассказывается об AdGuard для Windows — многофункциональном блокировщике рекламы, который защищает ваше устройство на системном уровне. [Скачайте приложение AdGuard](https://agrd.io/download-kb-adblock), чтобы увидеть, как оно работает

:::

## How to switch back to v7 after updating to v8.0

В AdGuard для Windows версии 8.0 внесены значительные изменения. Если новый интерфейс покажется вам неудобным или возникнут проблемы, вы можете вернуться к версии 7.

:::note

If you wish to preserve your settings, it’s recommended that you export them before changing versions. You can then import your saved settings after updating the app. The steps needed to do so are listed below.

:::

1. После обновления до версии 8 откройте папку `C:\ProgramData\Adguard\Backups` и найдите ZIP-файл с именем, похожим на `adguard_settings_7.22.5008.0-08-04-2025-13_42_15.276.zip`.

2. Скопируйте этот ZIP-файл в расположение за пределами папки `C:\ProgramData\Adguard`, например на рабочий стол. Это важно, поскольку на следующем этапе папка будет очищена.

3. Удалите версию 8.0 через _Параметры_ → _Приложения_ → _Установленные приложения_. В диалоговом окне деинсталлятора установите флажок, чтобы удалить все пользовательские настройки и данные, не оставив никаких компонентов версии 8.

   ![Удаление \*border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/version_8/solving_problems/uninstall.png)

   :::note

   Пошаговые инструкции см. в статье [Как собрать логи AdGuard](/adguard-for-windows/installation#uninstall).

   :::

4. [Install AdGuard for Windows v7.22.10](https://agrd.io/adguardforwindows7).

5. Закройте версию 7 через системный трей, чтобы отключить фильтрацию.

6. Извлеките содержимое ZIP-файла из шага 2 и замените следующие файлы:

   - `adguard.db` → `C:\ProgramData\Adguard` — основная база данных настроек, включая фильтры и пользовательские правила
   - `agflm_dns.db` → `C:\ProgramData\Adguard\FLM` — база данных DNS-фильтров
   - `agflm_standard.db` → `C:\ProgramData\Adguard\FLM` — стандартная база данных фильтров

7. Запустите AdGuard. Версия 7 запустится с восстановленными предыдущими настройками.
