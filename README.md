# RepairBrain AI

**Рабочее пространство для диагностики и ремонта электроники · Windows x64**

[Скачать RepairBrain 1.0.13](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/download/v1.0.13/RepairBrain-Setup.exe) • [Последняя версия и история обновлений](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/latest)

![Рабочее пространство RepairBrain AI 1.0.13](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/download/v1.0.13/RepairBrain-Release-Workspace.png)

## Возможности

- Интерактивный BoardView: поиск компонентов, выводов и цепей, подсветка контактов и дорожек при наличии геометрии.
- Плата, схема и PDF в одном рабочем пространстве с регулируемыми панелями.
- Поиск ремонтной документации по модели устройства или маркировке платы, автоматическая распаковка доступных архивов.
- Инспектор компонентов и журнал замеров.
- ИИ-помощник для диагностики: собственный ключ Gemini или локальная Ollama.

## Интерфейс

### BoardView и инспектор

![Подсветка цепи и инспектор компонента](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/download/v1.0.13/RepairBrain-CAD.png)

### Плата и схема рядом

![Разделённое рабочее пространство](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/download/v1.0.13/RepairBrain-Split.png)

### Поиск схем и плат

![Поиск документации по модели Samsung A505](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/download/v1.0.13/RepairBrain-Search.png)

Поиск зависит от наличия файлов в источниках: часть материалов требует входа на сайт или доступна только онлайн. PDF не считается интерактивным BoardView.

## Установка

1. Скачайте `RepairBrain-Setup.exe` со страницы [последнего релиза](https://github.com/sdcgsdjkc/RepairBrain-Releases/releases/latest).
2. Запустите установщик в Windows x64.
3. При необходимости добавьте свой ключ Gemini в настройках или настройте Ollama.

Манифест обновлений подписан Ed25519 и содержит SHA-256 установщика. Установщик пока не подписан Windows Authenticode, поэтому Windows может показать предупреждение SmartScreen.

Репозиторий предназначен для официальных установщиков и манифестов RepairBrain. Проект основан на [TRACE Boardviewer](https://github.com/cryptorevel/trace-boardviewer) (MIT).
