[Карта](README.md) · [Все платформы](RESOURCES.md) · [Занятия](PLAN.md)

# Читательский маршрут

Сначала посмотри на ожидаемый результат недели. Отведи чтению два подхода по 60–90 минут. После каждого закрой материал, нарисуй схему или объясни пример своими словами. Если пример не получается, вернись к конкретному разделу. В одной неделе достаточно одного основного текста.

## По направлениям

Эта полка дополняет основную подборку. Номера недель в таблицах ниже относятся к сохранённому календарю. В карте можно переходить напрямую к интересующей области.

| Направление | Литература | Главный вопрос |
|---|---|---|
| [Память](topics/02.md) | Randal Bryant, David O’Hallaron · Computer Systems: A Programmer’s Perspective | Как представление чисел и распределение памяти влияют на корректность? |
| [Алгоритмы](topics/03.md) | Pat Morin · [Open Data Structures](https://opendatastructures.org/) | Что определяет стоимость операции при росте данных? |
| [Linux](topics/07.md) | Brian Ward · How Linux Works | Как связаны запуск служб, файловые системы и процессы? |
| [Сети](topics/11.md) | W. Richard Stevens, Kevin Fall · TCP/IP Illustrated, Volume 1 | Что происходит при задержках и потере связи? |
| [HTTP](topics/13.md) | Ilya Grigorik · [High Performance Browser Networking](https://hpbn.co/) | Как браузер расходует время на установку связи? Для HTTP/3 сверяйся с [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114). |
| [Распределённые системы](topics/18.md) | Maarten van Steen, Andrew Tanenbaum · [Distributed Systems](https://www.distributed-systems.net/index.php/books/ds4/) | Какие выводы можно сделать при частичном отказе? |
| [Архитектура](topics/20.md) | Saltzer, Schroeder · [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) | Как обосновать разделение привилегий? |
| [Модели угроз](topics/21.md) | Izar Tarandach, Matthew Coles · Threat Modeling: A Practical Guide for Development Teams | Как обновлять модель вместе с архитектурой? |
| [Идентичность](topics/29.md) | Justin Richer, Antonio Sanso · OAuth 2 in Action | Как разделить клиента и ресурс? Современные рекомендации проверяй по [RFC 9700](https://www.rfc-editor.org/info/rfc9700/). |
| [Данные](topics/37.md) | OWASP · [Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Где заканчивается валидация и начинается безопасная обработка данных? |
| [API](topics/41.md) | Arnaud Lauret · The Design of Web APIs | Как определить контракт и совместимость версий? |
| [Надёжность](topics/60.md) | Michael Nygard · Release It! | Как локализовать отказ зависимости? |
| [Конфиденциальность](topics/62.md) | NIST · [Privacy Engineering](https://www.nist.gov/itl/applied-cybersecurity/privacy-engineering) | Как связать свойства данных и требования к системе? |

## Открытые книги, конспекты и руководства

### Старт · система и инструменты

| Недели | Язык | Текст | Что читать и закрепить |
|---|---|---|---|
| 01–04 | RU | [Основы программирования на Python · Яндекс](https://education.yandex.ru/handbook/python) | После знакомства с терминалом открой раздел о вводе, выводе и типах. Вернись к коллекциям на неделе 13. |
| 02–03 | EN | [CS50x · конспект вводной лекции](https://cs50.harvard.edu/x/notes/0/) | Binary, ASCII и Unicode. Вручную предскажи размер строки до измерения. |
| 02–05 | EN | [Think Python · Allen Downey](https://allendowney.github.io/ThinkPython/) | Начни с выражений и функций. На неделе 13 вернись к словарям и файлам. |
| 03–06 | EN | [Operating Systems: Three Easy Pieces · Remzi и Andrea Arpaci-Dusseau](https://pages.cs.wisc.edu/~remzi/OSTEP/) | The Process, Address Spaces, Files and Directories. Нарисуй, какие данные переживут завершение процесса. |
| 04–06 | EN | [The Linux Command Line · William Shotts](https://linuxcommand.org/tlcl.php) | Navigation, Redirection, Permissions, Processes. После каждого раздела воспроизведи один пример в своей папке. |
| 07–08 | RU | [Знакомство с PowerShell · Microsoft](https://learn.microsoft.com/ru-ru/powershell/scripting/learn/ps101/00-introduction) | Объекты, свойства, конвейер. Сделай две версии одного отчёта, для человека и для импорта. |
| 08 | RU | [Pro Git · Scott Chacon, Ben Straub](https://git-scm.com/book/ru/v2) | Главы 1–3. Восстанови историю изменения учебного отчёта. |

### Сети, разработка и данные

| Недели | Язык | Текст | Что читать и закрепить |
|---|---|---|---|
| 09–12 | EN | [Computer Networking: Principles, Protocols and Practice · Olivier Bonaventure](https://www.computer-networking.info/) | Сопоставь уровни и протоколы. Проследи два отдельных соединения через прокси. |
| 13–15 | RU | [Основы алгоритмов · Яндекс](https://education.yandex.ru/handbook/algorithms) | Сложность и структуры данных. Оцени, что зависит от размера журнала, а что от числа категорий. |
| 14–15 | EN | [Automate the Boring Stuff with Python · Al Sweigart](https://automatetheboringstuff.com/) | Работа с файлами и организация данных. Отдели ввод и вывод от вычисления статистики. |
| 15, 49 | EN | [Introductory Statistics 2e · OpenStax](https://openstax.org/books/introductory-statistics-2e/pages/3-introduction) | Условная вероятность и таблицы сопряжённости. Объясни разницу между precision и recall. |
| 16–18 | RU | [Современный учебник JavaScript · Илья Кантор и соавторы](https://learn.javascript.ru/) | Промисы, DOM, события и сетевые запросы. Проследи состояния формы при ошибке. |
| 16–19 | EN | [Eloquent JavaScript · Marijn Haverbeke](https://eloquentjavascript.net/) | Asynchronous Programming, The Document Object Model, HTTP and Forms. Выбери один пример и добавь пустое состояние. |
| 19–21 | EN | [TypeScript Handbook · TypeScript Team](https://www.typescriptlang.org/docs/handbook/intro.html) | Narrowing, More on Functions, Object Types. Проверь внешнее значение типа unknown. |
| 22–23 | RU | [PostgreSQL. Основы языка SQL · Postgres Professional](https://postgrespro.ru/education/books/sqlprimer) | Соединения, группировка, ограничения и транзакции. Сравни COUNT(*) и COUNT по ключу связи. |
| 22–23 | RU | [PostgreSQL изнутри · Егор Рогов](https://postgrespro.ru/education/books/internals) | После базового SQL прочитай о версиях строк и изоляции. Нарисуй два перекрывающихся чтения. |

### Безопасность приложений

| Недели | Язык | Текст | Что читать и закрепить |
|---|---|---|---|
| 24–25 | EN | [Security Engineering · Ross Anderson](https://www.cl.cam.ac.uk/archive/rja14/book.html) | Начни с моделей безопасности и человеческого фактора. Зафиксируй два организационных допущения. |
| 24–43 | EN | [Building Secure and Reliable Systems · Google](https://google.github.io/building-secure-and-reliable-systems/raw/toc.html) | Выборочно прочитай о наименьших привилегиях, восстановлении и безопасной поставке. Привяжи принцип к одной строке ревью. |
| 28–39 | EN | [OWASP Developer Guide](https://devguide.owasp.org/) | Design и Implementation. Сопоставь контроль доступа, валидацию и журналирование с этапами разработки. |
| 33–39 | EN | [Secure Coding Practices · OWASP Developer Guide](https://devguide.owasp.org/en/04-design/02-web-app-checklist/) | При ревью выбери три применимых пункта и сохрани отдельное доказательство по каждому. |

### Поставка, эксплуатация и приватность

| Недели | Язык | Текст | Что читать и закрепить |
|---|---|---|---|
| 40–43 | EN | [Software Engineering at Google · Winters, Manshreck, Wright](https://abseil.io/resources/swe-book) | Code Review, Testing Overview, Continuous Integration. Раздели ответственность рецензента и автоматизации. |
| 44–50 | EN | [Site Reliability Engineering · Google](https://sre.google/sre-book/table-of-contents/) | Service Level Objectives и Monitoring Distributed Systems. Определи индикатор для одной операции. |
| 48–50 | EN | [The Site Reliability Workbook · Google](https://sre.google/workbook/table-of-contents/) | Alerting on SLOs, Incident Response, Postmortem Culture. Напиши план учебного оповещения. |
| 51 | EN | [NIST Privacy Framework](https://www.nist.gov/privacy-framework) | Для каждой копии данных обозначь цель обработки и момент пересмотра срока хранения. |

## Расширенная полка

Часть книг платная. Выбирай по возникшему вопросу. Сначала сверяй оглавление конкретного издания, поскольку нумерация глав и библиотеки в примерах меняются. Точные настройки бери из действующей документации используемой версии.

| Когда | Автор и книга | Зачем читать | Практический результат |
|---|---|---|---|
| 02–03 | Charles Petzold · Code | Представление информации и логические схемы | Объяснение связи бита, регистра и инструкции |
| 03–06 | Michael Kerrisk · The Linux Programming Interface | Процессы, дескрипторы, права | Схема наследования открытых файлов |
| 07–08 | Pavel Yosifovich и соавторы · Windows Internals, Part 1, 7th ed. | Процессы, потоки и модель безопасности | Сопоставление SID, токена и проверки доступа |
| 09–12 | James Kurose, Keith Ross · Computer Networking: A Top-Down Approach | Транспорт и прикладные протоколы | Разбор причин тайм-аута по уровням |
| 13–15 | Luciano Ramalho · Fluent Python | Итераторы и структуры данных после базового Python | Потоковая сводка событий |
| 16–18 | Marijn Haverbeke · Eloquent JavaScript | События браузера и асинхронность | Переходы между загрузкой, ошибкой и готовностью |
| 19–21 | Dan Vanderkam · Effective TypeScript | Типы и границы внешних данных | Решение, где требуется проверка во время выполнения |
| 22–23 | Martin Kleppmann · Designing Data-Intensive Applications | Транзакции, репликация, согласованность | Разбор устаревшего чтения после смены роли |
| 24–25 | Adam Shostack · Threat Modeling: Designing for Security | Потоки и границы доверия | Сравнение двух вариантов интеграции |
| 26–27 | David Wong · Real-World Cryptography | Назначение стандартных механизмов, управление ключами | Карточка выбора готовой библиотеки |
| 28–30 | Yvonne Wilson, Abhishek Hingnikar · [Solving Identity Management in Modern Applications](https://link.springer.com/book/10.1007/978-1-4842-8261-8) | Разделение идентичности и локальных полномочий | Схема клиента, провайдера и ресурса |
| 31–34 | Tanya Janca · Alice and Bob Learn Secure Coding | Защитные приёмы при разработке | Три правила для ревью собственной функции |
| 35–37 | Neil Madden · API Security in Action | Контроль доступа и API | Матрица клиентских и серверных полей |
| 38–39 | Tanya Janca · Alice and Bob Learn Application Security | Организация AppSec в команде | План внедрения одной проверки |
| 40–41 | Liz Rice · Container Security | Полномочия и изоляция процессов | Разделение гарантий сборки и запуска |
| 42–43 | Jez Humble, David Farley · Continuous Delivery | Воспроизводимая поставка и продвижение артефактов | Обоснование контрольных точек выпуска |
| 44–45 | Kief Morris · Infrastructure as Code | Контроль изменений окружения | Ревью плана инфраструктуры |
| 46–47 | Brendan Burns и соавторы · Kubernetes: Up and Running | Модель контроллеров и сервисов | Объяснение выбора готовых реплик |
| 48–50 | Charity Majors, Liz Fong-Jones, George Miranda · Observability Engineering | Контекст событий и телеметрия | Переход от метрики к конкретному запросу |
| 51 | NIST · AI Risk Management Framework | Контекст применения и ответственность | Владелец каждого решения о выдаче данных |

## Карточка прочитанного

- Источник, редакция, раздел, дата.
- Какой вопрос я хотел решить?
- Какое свойство я могу теперь объяснить без текста?
- Где в учебной работе оно проявляется?
- Какие допущения автора отличаются от моей среды?
- Какой короткий опыт проверит вывод?

Контрольное чтение через неделю — воспроизведи вывод по карточке и объясни, когда он перестаёт быть верным.
