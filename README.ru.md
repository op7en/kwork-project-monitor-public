# Kwork Project Monitor

[English](README.md)

Персональный Telegram-бот отслеживает в Gmail письма с подборками проектов
Kwork. Он извлекает проекты, применяет правила фильтрации из кода и отправляет
подходящие проекты и проекты для ручной проверки в личный чат владельца.

## Возможности

- Мониторинг новых писем по явной команде владельца и ручной запуск прохода
  из Telegram.
- Доступ к Gmail API только на чтение через OAuth 2.0 с проверкой разрешений
  и аккаунта.
- Разбор поддерживаемого HTML-шаблона рассылки Kwork и классификация
  проектов по правилам.
- Дедупликация проектов и сохранение состояния мониторинга между
  перезапусками.

## Технологический стек

Node.js, TypeScript, grammY, клиентская библиотека Google APIs и SQLite через
`node:sqlite`. Для разбора HTML используются `node-html-parser` и `css-tree`,
для тестов — Vitest.

## Архитектура и интеграции

1. Клиент Gmail обменивает токен обновления на токен доступа, требует
   разрешение `gmail.readonly`, отклоняет более широкие или
   неизвестные разрешения Gmail и сверяет почтовый ящик с настройками.
   Монитор находит новые письма через Gmail History API по сохранённому
   курсору. Перед загрузкой тела письма он проверяет точную тему и адрес
   отправителя по заголовкам.
   [Клиент Gmail](src/gmail/client.ts) · [Проход мониторинга](src/monitor/pass.ts)
2. Парсер извлекает проекты из таблицы поддерживаемой рассылки Kwork. Фильтр
   присваивает каждому проекту статус `match`, `review` или `exclude` по
   правилам из кода. [Парсер](src/kwork/parser.ts) · [Правила](src/filters/rules.ts)
3. Бот получает события через long polling Telegram Bot API и обрабатывает
   команды только в личном чате владельца. Он отправляет
   карточки со статусами `match` и `review` и пропускает `exclude`. [Бот](src/bot/bot.ts)
4. Хранилище SQLite сохраняет курсор Gmail, состояние мониторинга и результаты
   доставки в `.local-state/`. ID проекта резервируется до отправки.
   Ошибки и неоднозначные результаты доставки сохраняются со
   статусом `delivery_unknown` без автоматической повторной отправки.
   [Хранилище SQLite](src/monitor/store.ts)

## Конфигурация и запуск

Требуются Node.js 24.x или 26+ и npm. В корне репозитория установите
зависимости и создайте локальный `.env`, если его ещё нет.
[Шаблон конфигурации](.env.example)

```sh
npm ci
test -e .env || cp .env.example .env
```

| Переменная | Назначение |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | Токен бота, выданный BotFather. |
| `TELEGRAM_OWNER_ID` | Числовой Telegram ID владельца. |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` | Учётные данные OAuth 2.0 клиента Google. |
| `GMAIL_REFRESH_TOKEN` | Токен обновления для этого клиента с разрешением `gmail.readonly`. |
| `GMAIL_EXPECTED_ACCOUNT_EMAIL` | Адрес авторизованного аккаунта Gmail. |
| `MONITOR_INTERVAL_MINUTES` | Интервал опроса. По умолчанию 5 минут. |
| `MONITOR_MAX_MESSAGES`, `MONITOR_MAX_SENDS` | По умолчанию до 100 писем в окне истории и мягкий лимит в 10 попыток отправки за проход. Лимит отправки проверяется между письмами. |

Храните `.env` и каталог локального состояния вне Git.

### Gmail OAuth 2.0

1. Включите Gmail API в проекте Google Cloud и настройте экран согласия OAuth.
   Если приложение использует режим External Testing, добавьте нужный аккаунт
   Gmail в список тестовых пользователей.
2. Для OAuth Playground создайте клиент типа Web application и укажите
   `https://developers.google.com/oauthplayground` как разрешённый URI
   переадресации. В Playground выберите **Use your own OAuth credentials**,
   запросите офлайн-доступ с разрешением
   `https://www.googleapis.com/auth/gmail.readonly`, авторизуйте нужный
   почтовый ящик и обменяйте код на токен обновления.
   [Google OAuth Playground](https://developers.google.com/oauthplayground/)
3. Заполните четыре переменные Gmail в `.env`. Команда `npm run gmail:check`
   проверит аккаунт и выполнит поиск по метаданным ограниченной выборки писем.
   Она обращается к Gmail и не требует токен Telegram.

Для внешних приложений в режиме Testing токен обновления для Gmail истекает
через семь дней. [Срок действия токенов Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2#expiration)

### Запуск бота

Для разработки используйте `npm run dev` с перезапуском при изменениях.
Для запуска собранного приложения выполните `npm run build`, затем
`npm run start`. Запускайте один экземпляр на токен бота и хранилище SQLite.

В личном чате владельца отправьте `/monitor on`. При первом включении бот
сохранит текущий курсор истории Gmail и начнёт отслеживать следующие письма.
Команда `/monitor status` показывает состояние, `/projects` запускает проход
при включённом мониторинге, а `/monitor off` отключает его. Если срок действия
курсора Gmail истёк, мониторинг приостанавливается. Пока он выключен, команда
`/monitor baseline confirm` установит новый курсор и пропустит накопившиеся
письма.

## Тестирование

Тесты используют синтетические письма, имитируют вызовы Gmail и Telegram и
работают с временными базами SQLite. Они покрывают проверку разрешений OAuth
и аккаунта, разбор MIME и HTML, доступ из личного чата, дедупликацию и
восстановление после перезапуска. Реальные учётные данные не нужны.

```sh
npm test
npm run typecheck
npm run lint
npm run build
npm run parser:check
node deploy/offline-smoke.mjs
```

В Linux тест CLI проверки конфигурации требует, чтобы тестовый файл принадлежал
root. Если тесты запускаются от обычного пользователя, используйте одноразовый
контейнер Docker. Выполните из корня репозитория в Linux после установки
зависимостей.

```sh
image=$(sed -n 's/^ARG NODE_IMAGE=//p' Dockerfile)
docker run --rm --network none --user 0:0 \
  --mount "type=bind,src=$PWD,dst=/checkout,readonly" "$image" \
  sh -ec 'mkdir /tmp/test
    cp -R /checkout/src /checkout/tests /checkout/node_modules /checkout/package.json /checkout/tsconfig.json /checkout/vitest.config.ts /tmp/test/
    cd /tmp/test
    npm test'
```
