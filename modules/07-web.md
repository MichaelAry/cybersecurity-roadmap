[← Python для автоматизации](06-python.md) · [Карта](../README.md) · [TypeScript и серверное приложение →](08-backend.md)

# 07. Браузер, HTML, JavaScript и HTTP

Разработка · Недели 16–18 · 75 ч при интенсивном темпе

Страница и API могут иметь разные origin даже на одном компьютере. Origin определяется схемой, хостом и портом. Понятие site используется в других механизмах браузера, например при выборе cookies.

## Поурочные задания

- [Неделя 16 · HTML, DOM и асинхронность](../weeks/16.md)
- [Неделя 17 · HTTP и кеш](../weeks/17.md)
- [Неделя 18 · Origin, site и хранилища](../weeks/18.md)

В каждой неделе есть чтение, основная работа, сравнение вариантов и самопроверка. Практика ниже объединяет результаты этих занятий. Повторно выполнять одинаковые шаги не нужно.

## Что изучать по порядку

1. HTML, формы, DOM, CSS, JS, замыкания, прототипы, Event Loop, Promise, fetch.
2. Методы HTTP, коды статуса, заголовки, MIME, multipart, кеш, ETag, Vary, HTTP/1.1–3.
3. Cookie, Web Storage, IndexedDB, Service Workers, iframe, postMessage, Same-Origin Policy.

## Практика

1. Сделай статическую страницу со списком заметок из локального JSON. Выводи заголовки через textContent.
2. В DevTools опиши первый и повторный запрос. Отметь, где ответ пришёл из кеша, если кеш использовался.
3. Сравни два адреса localhost на разных портах и объясни решение браузера по origin.

**Что сохранить** — страница и аннотированная таблица запросов.

## Самопроверка

- [ ] Отличаешь ответ 304 от 200, сетевой сбой от HTTP-ошибки и область действия cookie от origin.
- [ ] Могу без подсказки ответить на вопрос «Почему fetch требует отдельной проверки response.ok при HTTP 404?»
- [ ] В [отчёте](../TEMPLATES.md) указаны условия, наблюдение и границы вывода.

## Материалы

Начни с [MDN Learn](https://developer.mozilla.org/en-US/docs/Learn_web_development). Остальные источники открывай по мере выполнения упражнения.

- [JavaScript RU](https://learn.javascript.ru/)
- [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

[Календарь](../PLAN.md) · [Отметить прогресс в своей копии](../PROGRESS.md)

[← Python для автоматизации](06-python.md) · [Карта](../README.md) · [TypeScript и серверное приложение →](08-backend.md)
