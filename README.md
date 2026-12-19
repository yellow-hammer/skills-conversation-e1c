# Навыки для «1С:Конвертация данных»

Навыки помогают разрабатывать правила обмена в [КД2](https://its.1c.ru/db/content/metod8dev/src/developers/dataexchange/universal%20exchange/i8102943.htm) и [КД3](https://its.1c.ru/db/content/metod8dev/src/developers/dataexchange/universal%20exchange_3.0/i8105846.htm), проверять регистрацию изменений и находить причины ошибок синхронизации.

## Установка

Запустите команду в корне проекта. Выберите нужные навыки и агентов.

```sh
npx skills add yellow-hammer/skills-data-conversion
```

Для [Skills CLI](https://github.com/vercel-labs/skills) нужны Git и Node.js 22.20 или новее. Cursor и Codex используют одну папку `.agents/skills/`. При выборе Claude Code утилита по умолчанию создаёт в `.claude/skills/` символические ссылки на оригиналы.

## Что входит в набор

Навыки описывают порядок работы над задачей. [Правила](rules/) задают требования к изменениям в файлах с подходящей маской. Для их применения вызывать навык не требуется. Skills CLI устанавливает только навыки.

| Навык | Для каких задач | Правила |
| --- | --- | --- |
| [1c-kd2](skills/1c-kd2/SKILL.md) | Создание и разбор XML для универсального обмена, настройка обработчиков и поиск дублей | [Правила обмена КД2](rules/kd2-exchange.mdc) |
| [1c-kd3](skills/1c-kd3/SKILL.md) | Обмен через EnterpriseData, встраивание менеджера в конфигурацию и отладка отправки и получения | [Модуль менеджера](rules/kd3-manager.mdc) |
| [1c-exchange-registration](skills/1c-exchange-registration/SKILL.md) | Регистрация изменений на узлах плана обмена, проверка отборов и состава получателей | [Правила регистрации](rules/exchange-registration.mdc) |

[Сравнение КД2 и КД3 на примере переноса контрагентов](skills/1c-kd3/references/compare.md)

## Лицензия

MIT, см. [LICENSE](LICENSE).
