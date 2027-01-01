# Команды line

Глобальные флаги: `--profile/-P`, `--url`, `--text` (или `--human`), `--timeout 30s`, `--retries 3`.
Вывод JSON; ошибки JSON в stderr; коды выхода: 0, 1 отказ, 2 аргументы, 3 доступ, 4 не найдено,
5 конфликт, 6 сеть, 7 настройки.

| Команда | Ручка API | Что делает |
|---------|-----------|------------|
| `auth login [--device-name N] [--rights read,send,admin] [--client-hint C] [--no-browser]` | POST /authorizations, /tokens | вход устройства: ссылка и код в stderr, ключ сохраняется сам; коды 3 отказ, 8 истёк |
| `auth set [--file] [--set-url U]` | — | ключ из stdin в связку ОС / файл 0600 |
| `auth status` | GET /connections | профиль, адрес, источник ключа, принят ли |
| `auth profiles` / `use <p>` / `remove` | — | профили на машине |
| `connection list [--deleted]` | GET /connections | подключения: состояние, can_send |
| `connection get <key>` | GET /connections/{id}, /logins/{id} | состояние и шаг входа |
| `connection add <telegram\|max\|whatsapp> [--phone] [--title] [--way qr\|phone] [--no-link]` | POST /connections, /logins/{id}/actions | завести вход, выдать ссылку |
| `connection login-link <key>` | POST /logins/{id}/actions (share_link) | публичная ссылка входа, живёт сутки |
| `connection poll <key>` / `code <key> <код>` / `password <key>` | GET, PATCH /logins/{id} | ход и шаги входа |
| `connection relogin <key> [--phone]` | POST /logins | войти снова в ту же запись |
| `connection reconnect <key>` | POST /connections/{id}/actions | поднять канал из сессии |
| `connection signout <key> --yes` | POST /connections/{id}/actions | выйти из аккаунта |
| `chat list [--connection] [--query] [--phone] [--parent] [--sort] [--limit] [--cursor]` | GET /chats | диалоги; `--query` — имя или номер |
| `chat get <диалог>` | GET /chats/{chat_id} | карточка диалога |
| `chat import <key> (--file F \| --chat-id ...)` | POST /chats/actions (import) | завести известные чаты бота |
| `message list <диалог> [--limit] [--before] [--cursor]` | GET /messages?chat_id= | лента, от старых к новым |
| `message send <диалог> \| <key> --phone N [--text\|--text-file] [--file]... [--known-only] [--reply-to] [--wait D]` | POST /messages (+POST /media) | отправить |
| `message status <message_id>` | GET /messages/{id} | судьба отправки |
| `message press <сообщение> --payload <код>\|--button <ряд:кнопка>` | POST /messages/{id}/actions (press_button) | нажать кнопку CALLBACK под сообщением бота (место с нуля) |
| `bot start <key> --bot <имя\|номер> [--payload <метка>]` | POST /chats/actions (bot_start) | «Старт» чужого бота от личного MAX: бот получает bot_started с меткой; в ответе bot.chat_external_id |
| `media upload <файл>` | POST /media | положить файл, получить media_id |
| `media download --message <сообщение> [-n N] -o файл` | GET /messages/{id}/attachments/{n} | скачать вложение, в том числе лежащее у мессенджера; `-n` — номер в альбоме с нуля |
| `media download <media_id\|url> -o файл [--force] [--url-only]` | GET /media/{id} | скачать файл со склада Линии или по url из ленты |
| `contact find <номер\|имя>` | GET /contacts?phone= / GET /chats?q= | найти человека |
| `contact get <id>` / `check <номер> --connection K` | GET /contacts/{id} / POST /contacts/actions (check) | карточка / есть ли номер в мессенджере |
| `search <текст> [--chat] [--connection] [--limit] [--messages=false]` | GET /messages?q=, /chats?q= | поиск по всей переписке и именам |
| `limits` | GET /me?include=limits | пределы частоты ключа |

`<диалог>` — `id` из `chat list` либо пара `<key> <chat_id>` (`connection_id` и `external_id`).
`<сообщение>` — `id` вида `msg_…` либо тройка `<key> <chat_id> <external_id>`. Пара и тройка стоят
лишнего запроса.

Повторы: GET/DELETE/PUT — на 429/5xx и сбоях сети с паузой и `Retry-After`; POST — на 429,
а на 5xx/сеть только с `Idempotency-Key` (send, add, upload, bot start, import, login-link и relogin ставят его сами).
