# Changelog

Все заметные изменения в AIKit фиксируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/)
и использует [Semantic Versioning](https://semver.org/lang/ru/).

Начиная с 0.2.0 секции версий пишет `scripts/bump-version.py` после слияния в `main` — из сообщений коммитов.
`[Unreleased]` — для ручных заметок, автоматика его не трогает.

## [Unreleased]

### Added
- Support analytics and release candidate evidence triage for local review. No release is published by this entry.

## [1.8.0] - 2026-11-30

### Added
- codex: добавлен выбор моделей агентов для DeepSeek

## [1.7.2] - 2026-11-28

### Changed
- codex: модель Sol обновлена до GPT-6.2

## [1.7.1] - 2026-11-28

### Fixed
- workflows: убраны повторные согласования запуска агентов

## [1.7.0] - 2026-11-24

### Added
- profiles: добавлен профиль Minecraft Plugins

## [1.6.1] - 2026-11-24

### Fixed
- profiles: усилено ревью и уточнена работа агентов

## [1.6.0] - 2026-11-19

### Added
- mappet-scripts: добавлен профиль скриптов EOC

## [1.5.1] - 2026-11-18

### Fixed
- update: исправлено обновление в песочнице Windows

## [1.5.0] - 2026-11-18

### Added
- vue-nuxt: добавлены требования к читаемости и конвенциям агентов

## [1.4.0] - 2026-11-17

### Added
- упрощён анализ MVP и настроено согласование агентов Codex

## [1.3.0] - 2026-11-13

### Added
- plugins: добавлено обновление AIKit в подключённых проектах

## [1.2.1] - 2026-11-13

### Fixed
- plugins: ограничено включение AIKit подключёнными проектами

## [1.2.0] - 2026-11-12

### Added
- profiles: добавлен пресет Nuxt Fullstack

## [1.1.1] - 2026-11-01

### Fixed
- antigravity: исключено удаление runtime плагина aikit при установке из него самого

## [1.1.0] - 2026-11-01

### Added
- scripts: добавлен скрипт обновления агентов и упрощена документация установки

## [1.0.0] - 2026-11-01

### Added
- skills: implement-feature и improve-aikit начинают работу с обновлённой базовой ветки

### Changed
- **Несовместимо.** skills: удалён флаг --worktree из implement-feature и связанной обвязки
- codex: тестеры переведены на gpt-6.1-terra, у всех агентов усилие medium вместо high
- product: из шаблона PRODUCT.md убраны доменная модель и роадмап
- profiles: отформатированы файлы правил профилей

## [0.10.0] - 2026-10-31

### Added
- antigravity: добавлена поддержка плагинов и адаптера для Google Antigravity

## [0.9.0] - 2026-10-29

### Added
- codex: разделены правила runtime и исправлены критические настройки
- codex: добавлено единое обновление плагинов и агентов
- codex: добавлена диагностика готовности проекта
- codex: добавлены нативные агенты и скиллы
- codex: разделены хуки и усилены проверки прогонов

## [0.8.1] - 2026-10-22

### Fixed
- deck: запуск Gradle на Windows, обновление по всем scope и кнопка открытия деки

## [0.8.0] - 2026-10-22

### Added
- deck: версии кита и профилей в шапке, результат обновления тостом

## [0.7.0] - 2026-10-22

### Added
- deck: блок «Действия проекта» и кнопки обновления кита и профиля

## [0.6.0] - 2026-10-22

### Added
- skills: флаги --no-test и --no-review в implement-feature и fix-bug

## [0.5.0] - 2026-10-21

### Added
- plugins: команда $aikit:update-agents обновляет агентов Codex

## [0.4.0] - 2026-10-21

### Added
- models: уровень Codex у архитектора forge-1-12-java снижен до medium (#36)

## [0.3.4] - 2026-10-21

### Changed
- agents: снижен расход токенов агентов, задан effort

## [0.3.3] - 2026-10-21

### Fixed
- plugins: runtime в plugin-init.json хранится списком и не затирается повторным запуском (#34)

## [0.3.2] - 2026-10-21

### Changed
- product: из шаблона PRODUCT.md убраны аудитория, метрики и контакты команды (#33)

## [0.3.1] - 2026-10-21

### Changed
- skills: правило .cmd для npx и npm распространено на команды профиля

## [0.3.0] - 2026-10-21

### Added
- hooks: отметки запусков хуков, --status и проверка готовности в setup

### Fixed
- hooks: лаунчер Codex на Windows передаёт событие Python 3.9+, если python в PATH старый

## [0.2.0] - 2026-10-21

### Added
- plugins: у плагинов Claude Code и Codex и записей маркетплейса есть `version` из `VERSION` — установленные плагины обновляются при её росте.
- release: версия растёт автоматически после слияния в `main` — `scripts/bump-version.py` выбирает major, minor или patch по Conventional Commits и пишет эту секцию.
- hooks: при старте сессии плагин один раз на версию сообщает, что в `main` вышла новая версия AIKit; проверка раз в сутки в фоне, отключается `AIKIT_NO_UPDATE_CHECK=1` или `update_check: false`.
- С 0.1.0: маркетплейс плагинов и `/aikit:setup`, хуки, общий `/implement-feature` по контракту профиля, командная память, панель AIKit Deck, эвалы, уровни моделей агентов — подробно в `docs/roadmap.md`.

### Changed
- **Несовместимо.** С 0.1.0 переработаны контракт профиля и состав кита: удалены python-профили, адаптер GLM, `/workflow` и часть агентов ядра.

## [0.1.0] - 2026-04-20

### Added
- Формализован spec layer для manifests и schemas.
- Введены adapter manifests, package/install flows и conformance matrix для Claude, Codex, GLM и OpenCode.
- Введён canonical memory model с `.aikit/memory/` и Claude mirror.
- Введён workflow policy engine с fixtures для `intent` и `next_action`.
- Добавлен `aikit-maintainer` и operational planning layer через roadmap и execution log.

### Changed
- `attach.sh` и `update.sh` теперь опираются на root `VERSION` как основной source of truth для версии AIKit.
- Multi-runtime архитектура стала first-class частью репозитория, а не только направлением в prose.
