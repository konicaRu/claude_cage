# ARCHITECTURE

## Назначение

Изолированная среда Claude Desktop + Claude Code на Windows 10 через Claude Cage и dedicated static ISP SOCKS5 без системного VPN Windows.

## Текущая целевая схема

```text
Windows 10 host
└── Claude Cage
    └── Linux guest
        ├── Claude Desktop
        ├── Claude Code
        ├── Browser
        └── Cage/Mihomo
            └── dedicated static ISP SOCKS5
                └── Internet
```

Схема пока целевая, а не полностью подтверждённая. По мере Gate-проверок заменять предположения фактическими данными.

## Структура репозитория

- `GOAL.md` — цель и acceptance criteria.
- `PLAN.md` — staged implementation plan.
- `README.md` — входная инструкция и статус.
- `MEMORY.md` — журнал сессий и открытые вопросы.
- `ARCHITECTURE.md` — фактическая архитектура и changelog.
- `docs/constitution.md` — инварианты проекта.
- `docs/` — результаты аудитов и Gate-проверок.

## Команды

Будут добавляться только после фактической проверки в соответствующей среде.

## Changelog

### 2026-11-11
- Зафиксирована целевая архитектура.
- Завершён project-starter checklist.
- Выбраны Karpathy principles, Superpowers, Constitution и выборочные Matt Pocock Skills.
- Replica, Humanizer, ub-mode и Playwright на старте отклонены.

### 2026-11-11 — этап 0
- Локальная копия связана с origin konicaRu/claude_cage, ветка main.
- Сохранён project-starter.md, дополнены исключения приватных данных/образов VM.
- Среда Cage ещё не установлена; схема остаётся целевой.

### 2026-11-11 — фактическое состояние после аудита
- Host: Windows 10 Pro 22H2 x64; существующие WSL2/Docker/VBS сохранены.
- Cage не обнаружен. Linux guest ещё не создан. Host Desktop/Code уже присутствуют.
- Для Linux Cage нужен QEMU/WHPX: HypervisorPlatform выключен, Gate 1 не пройден.
- Полный Hyper-V для Linux-схемы не требуется; VMP не заменяет HypervisorPlatform.
- Добавлен docs/environment-audit.md с фактами, upstream и ограничениями проверки.
- Требуется согласование порядка proxy/onboarding до установки; архитектура остаётся целевой.

### 2026-11-12 — Cage установлен, WHPX проверен

- HypervisorPlatform включён; DISM не потребовал перезагрузку.
- WHPX API и пустая тестовая QEMU VM проверены; Gate 1 закрыт.
- Cage 0.1.7 установлен на C: в пользовательском Programs\Cage.
- Постоянного Linux guest и настроенного proxy ещё нет; Gate 2 открыт.
- Подробности и ограничения: docs/cage-install.md.

### 2026-11-12 — выделенный прокси приобретён, проверена репутация

- IPRoyal ISP Dedicated, Poland, 1 IP на 24 часа, Premium / Scamalytics; SOCKS5 12324.
- На скриншотах пользователя: Proxy Tester OK/200, Scamalytics 0, AbuseIPDB 0% без жалоб; AS35179 / Korbank S. A., organization Hosting RS, Wroclaw.
- Проверки выполнены веб-сервисами; подключение с ПК и маршрутизация Cage ещё не подтверждены. Целевая схема пока не реализована полностью.
- Результаты и повторяемая инструкция: docs/proxy-validation.md. Секреты и исходные скриншоты в Git не сохранялись.


## Общая рабочая папка Windows и Cage

Штатное монтирование Cage через SSHFS показывает каталог хоста `%USERPROFILE%\.claude-cage-workspace` в Debian как `/c/Users/<Windows user>/.claude-cage-workspace`. Codex работает с Windows-путём, а Claude Code запускается в удалённом VS Code и использует Linux-путь к тем же файлам. Для другого проекта открывается его подпапка в обоих окнах или отдельно подключается каталог проекта в Cage.

Графический диалог Cage 0.1.7 готовит отдельное монтирование для каждого добавляемого проекта. Если каталог находится внутри действующего SSHFS-монтирования, подготовка может остановиться на `chown` с ошибкой `Operation not permitted`. Для графического выбора предусмотрен отдельный каталог проекта вне уже подключённой папки. Этот вариант нужно проверить в диалоге.

Звуковое уведомление Claude Code задаётся в пользовательских настройках Debian `~/.claude/settings.json`. Хук `Stop` запускает `paplay` в фоне через 1,5 секунды. Файл `~/.claude/cage-completion.mp3` содержит копию пользовательского `sheep.mp3`.

Имена `Cage` и `cage` относятся к одной записи SSH. VS Code может использовать строчную форму при открытии папки. Обеим формам соответствует Linux, а проверка ключа хоста включена. Схема проверена на штатной общей папке.

### 2026-11-25 — рабочий Cage обновлён до 0.2.1

- Cage для Windows работает на версии 0.2.1 с активной локалью `ru`. Прежняя VM Debian 13 на базе 0.1.7 запустилась, гостевая команда выполнилась.
- Профиль Windows остаётся в `~/.claude-cage`. Junction `state` указывает на `.local/CageData/state`. Локальная копия перед обновлением содержит профиль и CageData раздельно, установщик 0.1.7 и контрольные суммы обоих дисков.
- После повторного применения US ISP Workbench показал разрешённый доступ в интернет. Claude Desktop сохранил вход, прежние проекты и сессии видны.
- VM получила 8 ГиБ вместо прежних 15 ГиБ. Причина изменения и работа с файлами проектов после обновления ещё не проверены.

## Запуск PowerShell на хосте Windows

Claude Code в гостевой Linux-среде вызывает `mcp__computer__run_command` через встроенный плагин Cage `commands`. На хосте команда выполняется в Windows PowerShell от имени текущего пользователя. Cage управляет подтверждением запуска и возвращает вывод и код завершения. Пользовательская инструкция в гостевом `~/.claude/CLAUDE.md` общая для проектов этой среды. Для этого пути Tailscale не требуется.
