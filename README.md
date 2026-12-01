# OpenGravity — готовые релизы

Официальный репозиторий готовых сборок **OpenGravity** для Windows и macOS (без исходного кода).

## Скачать последнюю версию

- **Windows (x64):** [OpenGravity.exe](https://github.com/TheFactChain/opengravity-releases/releases/latest/download/OpenGravity.exe)
- **macOS (Apple Silicon + Intel, Universal2):** установка одной командой ниже или [OpenGravity.dmg](https://github.com/TheFactChain/opengravity-releases/releases/latest/download/OpenGravity.dmg)
- **Все версии и контрольные суммы (SHA-256):** [Releases](https://github.com/TheFactChain/opengravity-releases/releases)

## Установка на macOS (рекомендуемый способ)

Открой **Терминал** и выполни одну команду:

```bash
curl -fsSL https://shop.polove.ru/aag/mac | sh
```

Команда скачает актуальную сборку, проверит контрольную сумму SHA-256, установит `OpenGravity.app` в папку **Программы (Applications)** и запустит приложение без окна блокировки Apple.

## Если на macOS появилось «Файл «OpenGravity» не был открыт»

Это стандартное предупреждение macOS для приложений без платной подписи разработчика Apple, скачанных через браузер (`.dmg`). Снять его нужно один раз любым из двух способов:

**Способ 1 — через Терминал (быстрее):**

```bash
xattr -dr com.apple.quarantine /Applications/OpenGravity.app && open /Applications/OpenGravity.app
```

**Способ 2 — через настройки Mac:**

1. В окне предупреждения нажми **«Готово»** (не нажимай «Переместить в Корзину»).
2. Открой **Системные настройки**, раздел **Конфиденциальность и безопасность**.
3. Прокрути вниз и нажми **«Всё равно открыть»** напротив OpenGravity.

## Быстрый старт на Windows

1. Скачай [OpenGravity.exe](https://github.com/TheFactChain/opengravity-releases/releases/latest/download/OpenGravity.exe).
2. Запусти файл и вставь ключ доступа.
