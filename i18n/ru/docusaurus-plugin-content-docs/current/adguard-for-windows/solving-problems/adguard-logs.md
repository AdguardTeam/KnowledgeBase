---
title: Как собирать логи AdGuard
sidebar_position: 4
---

:::info

В этой статье рассказывается об AdGuard для Windows — многофункциональном блокировщике рекламы, который защищает ваше устройство на системном уровне. Чтобы увидеть, как он работает, [скачайте приложение AdGuard](https://agrd.io/download-kb-adblock).

:::

:::note

Данные и файлы в логах обрабатываются в соответствии с [Политикой конфиденциальности AdGuard](https://adguard.com/en/privacy.html).

:::

Для анализа и диагностики различных проблем службе поддержки могут понадобиться файлы журнала AdGuard. Эти файлы содержат записи обо всех ошибках, которые произошли с программой за последнее время. This article explains how to change the logging level, collect the logs, and send them to support.

AdGuard для Windows предлагает два уровня ведения журнала: *По умолчанию* и *Отладка*. Для устранения большинства неполадок достаточно уровня *«Отладка»*, но он может замедлить работу приложения.

## Отладочные логи {#debug-logs}

В большинстве случаев журналы отладки предоставляют службе поддержки достаточно информации, чтобы выявить и устранить проблему.

1. Go to *Settings* → *Support* → *Logs*.

1. In the *Logging level* dropdown, select *Debug*.

    ![Logging level dropdown on the Logs screen *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/version_8/solving_problems/export_logs_debug_dropdown.png)

1. Воспроизведите ошибку. Запишите точное время — это поможет нашей службе поддержки найти соответствующие записи в журнале и быстрее решить проблему.

1. Click *Export logs and system info*.

1. In the system dialog, choose the folder where you want to save the archive.

1. Once the export is complete, you’ll see a notification with the archive file name, for example *Logs exported to adguard_logs_4.0.688_2303_144521.zip*. Click *Show in folder* to open the folder where it was saved.

    :::note

    После экспорта журналов снова установите для уровня ведения журнала значение *По умолчанию*. Уровень *отладки* замедляет работу приложения.


:::

1. If the export fails, you’ll see *Failed to export logs. Try again or contact support*.

1. Отправьте архив на адрес **support@adguard.com**, опишите проблему и укажите время, когда вам удалось её воспроизвести.

## Трейсовые логи {#trace-logs}

Иногда служба поддержки может попросить вас предоставить журналы *трассировки*. Трассировочное журналирование фиксирует больше подробностей, чем отладочное журналирование, и доступно только через командную строку.

1. Exit AdGuard by right-clicking the AdGuard icon in the tray menu and choosing *Exit AdGuard*.

    ![Exit AdGuard *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/version_8/solving_problems/exit_adguard.png)

    If prompted to keep the service running in the background, make sure to stop it — the service must not be running when you start AdGuard with trace logging.

1. Откройте консоль (наберите `cmd` в стартовой панели).

1. Запустите AdGuard с включённым журналированием трассировки:

    ```text
    C:\"Program Files"\Adguard\Adguard.exe /trace
    ```

1. Воспроизведите ошибку. Запишите точное время — это поможет нашей службе поддержки найти соответствующие записи в журнале и быстрее решить проблему.

1. Go to *Settings* → *Support* → *Logs*.

1. Click *Export logs and system info*.

    Не беспокойтесь, если файл журнала имеет большой размер: нам нужно как можно больше подробностей, чтобы решить вашу проблему.

1. In the system dialog, choose the folder where you want to save the archive.

1. Once the export is complete, you’ll see a notification with the archive file name. Click *Show in folder* to open the folder where it was saved.

1. After exporting the trace logs, close AdGuard and restart it normally to return to the default logging level.

## Diagnostic report {#diagnostic-report}

When contacting support through the form in *Settings* → *Support* → *Contact support*, you can include a diagnostic report that automatically attaches application logs together with other system information.

The diagnostic report includes:

- Информация о системе
- Список запущенных процессов
- Подробная информация о настройках AdGuard, включая фильтры и расширения
- Журналы приложений

To use this option, check the *Add diagnostic report* checkbox before sending your message.

![Diagnostic report option *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/version_8/solving_problems/add_report.png)

:::note

AdGuard стремится защищать вашу конфиденциальность. Мы строго следуем нашей [Политике конфиденциальности](https://adguard.com/privacy/windows.html) и не собираем никакой личной информации о пользователях. Перед отправкой логов в поддержку проверьте, не содержит ли файл дополнительную информацию, которую вы не хотите передавать. Если в файле осталась личная информация, рекомендуем удалить её.

:::
