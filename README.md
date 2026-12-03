# Исследовательское тестирование DemoQA Book Store

Учебный проект: поверхностное, black-box архитектурное и функциональное исследование публичного сайта [DemoQA Book Store](https://demoqa.com).

## Состав проекта

- [demoqa-exploratory-testing-final.pptx](demoqa-exploratory-testing-final.pptx) — презентация с результатами и выводами.
- [docs/test-cases.md](docs/test-cases.md) — 14 тест-кейсов, ожидаемые и фактические результаты.
- [docs/test-report.md](docs/test-report.md) — статистика, область проверки, выводы и рекомендации.
- [docs/bug-report.md](docs/bug-report.md) — дефект пустой выдачи каталога (BR-01).
- [docs/performance.md](docs/performance.md) — время отображения интерфейса и прямой замер HTTP API.

## Результаты

Выполнено 14 из 14 выбранных сценариев: 13 пройдены, один выявил дефект BR-01. API-проверка подтвердила создание временного пользователя, выдачу токена и доступ к ресурсу пользователя по Bearer-токену. Для неверных учётных данных токен не выдаётся. Временная тестовая учётная запись удалена; пароль и токен не сохранены.

Показатель 100% означает выполнение выбранных тест-кейсов (14/14), а не полное покрытие всех требований или исходного кода.

## Как воспроизвести

1. Откройте страницы [Login](https://demoqa.com/login), [Register](https://demoqa.com/register), [Profile](https://demoqa.com/profile) и [Book Store](https://demoqa.com/books).
2. Выполните UI-сценарии из docs/test-cases.md.
3. Для API-сценариев используйте POST /Account/v1/User, POST /Account/v1/GenerateToken и GET /Account/v1/User/{userID} на https://demoqa.com. Создавайте только временную тестовую учётную запись и удаляйте её после прогона.

## Среда и ограничения

- Дата проверки: 03.12.2026.
- UI: Chromium, удалённая среда; API: HTTPS, прямые запросы из Python.
- Исследование выполнено методом чёрного ящика; серверный код недоступен.
- Метрики и их ограничения описаны в docs/performance.md; браузерные показатели и HTTP-замеры нельзя напрямую сравнивать.
- Секреты тестовой учётной записи в репозиторий не добавлялись.

## Репозиторий

Публичный GitHub: https://github.com/ArtAndree/demoqa-exploratory-testing
