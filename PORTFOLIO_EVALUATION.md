# Portfolio Evaluation / Оценка на IT портфолиото

**Начална оценка (baseline): 2026-12-15**  
**Последна оценка: 2026-12-15 (R5 — пета оценка за деня)**  
**Обхват:** 13 подбрани активни лични проекта (11 public, 2 private), Umera ERP отделно; GitHub инвентар 15 достъпни репозитория (11 public, 4 private). Двата SoftUni проекта са private и извън класацията. DrawAsPro вече е реализиран и включен. Happy Bar & Grill остава извън класацията.

Този файл е дългосрочен запис на оценките на проектите. Целта е да проследява реалния напредък, а не само текущото класиране. Началните оценки са пренесени без промяна от оценката в ChatGPT на 15.12.2026 г. След нея собственикът съобщи, че е изтрил AirFlow-ETL и Apache-Airflow; те са изключени от текущото класиране.

### Методика (скала 0–10)

- **IT стойност:** сложност, оригиналност, практически инженерни умения, релевантност за опитни Python Backend / Software / Data / AI Engineers, доказана функционалност.
- **Технологичен стек:** приложимост, дълбочина и обосновано използване на технологиите, а не просто броят им.
- **Представяне:** README, архитектура, документация, инструкции, демонстрация, достъпност и яснота за ограниченията.
- **Класиране:** низходящо по IT стойност, не по средноаритметичен резултат. При равенство — стек, представяне, име.
- Оценките са експертни, субективни оценки, не автоматично измерени KPI. 0 означава липса на реализирано съдържание; 5 — базов/учебен проект; 7 — солиден инженерен проект; 9 — отличителен, убедително документиран проект; 10 — изключително силни и проверими доказателства по съответния критерий.

**Ограничения на baseline:** статичен преглед на репозитории, README, структура и избрани части от кода; не са стартирани всички тестове, не са проверени функционално всички live приложения. Част от репозиториите са частни; техният код не е достъпен за всеки работодател. Този файл не съдържа секрети, конфигурационни стойности или копия на частен код.

**Обхват и ограничения на R2:** потвърдени 15 лични репозитория и прегледан HEAD на всички тях плюс Umera ERP. Weather Route е продължение на Weather Forecast; старият идентификатор остава в историческия baseline. Проверени са избрани файлове, актуален workflow и резултатите от CI. Не са стартирани самостоятелно всички тестове или браузърни сценарии; не е проверен Cloudflare production deployment. Сайтът все още показва изтрития AirFlow ETL в изходния код, въпреки че не е в актуалния GitHub инвентар.

**Обхват и ограничения на R3:** проверени последните commits на 15 лични репозитория и Umera ERP. Всички HEAD освен Weather Route и самия регистър Portfolio съвпадат с R2. Weather Route има Android Java/WebView проект със saved trips, system sharing, store assets и privacy policy, и мърджнат PR #1 с JavaScript functional tests, browser E2E, autocomplete и resilience. 11 Python и 13 JavaScript теста са успешно изпълнени в CI; първият browser job е блокиран от несъвместимост с Ubuntu 26.04, коригирана чрез Ubuntu 24.04. Последваща проверка потвърди успешно изпълнение на E2E в CI на същия feature commit след корекцията; deployment след мърджа остава непотвърден. Не е изпълнен native Android build/device test; няма доказателство за публикуване в Google Play. Няма повторно изпълнение на останалите приложения.

**Обхват и ограничения на R4:** проверени visibility и последните commits на 15 достъпни лични репозитория. SoftUni-Python е private; SoftUni-Machine-Learning все още public, въпреки намерението да бъде скрито; React-Happy-Bar-and-Grill връща 404 и липсва в инвентара. Draw-As-Pro ([roadmap](https://github.com/kalinpetrovbg/Draw-As-Pro/blob/main/ROADMAP.md)) съдържа само план, без код — не се оценява до реализация. Weather Route [main CI и deploy](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49528276221) са успешни. HEAD на останалите активни проекти е непроменен освен записа R3 в Portfolio. Сайтът все още съдържа карти към изтритите Happy Bar & Grill и AirFlow ETL; сертификатите са локални файлове в Portfolio. Не са преизпълнени всички приложения, не е проверен native Android build или Cloudflare deployment. Оценката е за подбраното професионално портфолио, не само публичния GitHub списък; Umera ERP е отделно, оценката му е пренесена от R3.

**Обхват и ограничения на R5:** проверени visibility и текущите HEAD на 13 активни проекта; MovieML използва production branch. Десет активни проекта са непроменени спрямо R4. DrawAsPro и AskMyPDF имат успешни main CI/deploy, проверени са README, избрани реализации и тестове. Portfolio source и JSON са обновени; Cloudflare deployment не е проверен независимо. Не са преизпълнени всички приложения; локалните LLM inference и OpenAI реални заявки не са проверени, профилният backend не е хостнат според наличните доказателства. Umera ERP оценката е пренесена от R4, без нов одит.

## 1. Класация по стойност за IT портфолио

Скалата е 0–10. Визуалните ленти са закръглени до половин точка.

| # | Проект | Стойност | Оценка / 10 | Δ IT |
|---:|---|---|---:|---:|
| 1 | DiagonalDB | `████████████████████` | **9.8** | 0.0 |
| 2 | MovieML | `███████████████████░` | **9.4** | 0.0 |
| 3 | LearniKal | `██████████████████░░` | **9.2** | 0.0 |
| 4 | Weather Route | `██████████████████░░` | **9.1** | 0.0 |
| 5 | DrawAsPro | `██████████████████░░` | **9.1** | N/A |
| 6 | Kalin-Bet | `██████████████████░░` | **9.0** | 0.0 |
| 7 | AskMyPDF | `██████████████████░░` | **9.0** | +1.0 |
| 8 | Football Manager | `█████████████████░░░` | **8.6** | 0.0 |
| 9 | RandomDB | `██████████████░░░░░░` | **6.8** | 0.0 |
| 10 | Job Hunt Scraper | `█████████████░░░░░░░` | **6.5** | 0.0 |
| 11 | Umera-Webpage | `█████████████░░░░░░░` | **6.3** | 0.0 |
| 12 | VisitTurkey | `███████████░░░░░░░░░` | **5.5** | 0.0 |
| 13 | Portfolio | `███████████░░░░░░░░░` | **5.5** | +0.3 |

AskMyPDF е продължение на PDF-RAG-Chat, а DrawAsPro получава първа оценка. Архивите не участват в класацията.

## 2. Подробна сравнителна таблица

Δ е разликата спрямо R4 в точки. N/A означава първа оценка.

| # | Проект | IT стойност | Δ IT | Стек | Δ стек | Представяне | Δ представяне |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | [DiagonalDB](https://github.com/kalinpetrovbg/DiagonalDB) | 9.8 | 0.0 | 9.8 | 0.0 | 9.7 | 0.0 |
| 2 | [MovieML](https://github.com/kalinpetrovbg/MovieML) | 9.4 | 0.0 | 9.5 | 0.0 | 9.4 | 0.0 |
| 3 | [LearniKal](https://github.com/kalinpetrovbg/LearniKal) | 9.2 | 0.0 | 9.1 | 0.0 | 9.0 | 0.0 |
| 4 | [Weather Route](https://github.com/kalinpetrovbg/Weather-Route) | 9.1 | 0.0 | 9.0 | 0.0 | 9.5 | 0.0 |
| 5 | [DrawAsPro](https://github.com/kalinpetrovbg/Draw-As-Pro) | 9.1 | N/A | 8.8 | N/A | 9.3 | N/A |
| 6 | [Kalin-Bet](https://github.com/kalinpetrovbg/Kalin-Bet) | 9.0 | 0.0 | 9.6 | 0.0 | 7.5 | 0.0 |
| 7 | [AskMyPDF](https://github.com/kalinpetrovbg/Ask-My-PDF) | 9.0 | +1.0 | 9.3 | +0.6 | 9.0 | +2.0 |
| 8 | [Football Manager](https://github.com/kalinpetrovbg/Football-Manager) | 8.6 | 0.0 | 8.5 | 0.0 | 9.0 | 0.0 |
| 9 | [RandomDB](https://github.com/kalinpetrovbg/RandomDB) | 6.8 | 0.0 | 4.0 | 0.0 | 8.0 | 0.0 |
| 10 | [Job Hunt Scraper](https://github.com/kalinpetrovbg/job-hunt-scraper) | 6.5 | 0.0 | 7.0 | 0.0 | 8.2 | 0.0 |
| 11 | [Umera-Webpage](https://github.com/kalinpetrovbg/Umera-Webpage) | 6.3 | 0.0 | 7.8 | 0.0 | 7.5 | 0.0 |
| 12 | [VisitTurkey](https://github.com/kalinpetrovbg/Django-VisitTurkey) | 5.5 | 0.0 | 6.5 | 0.0 | 5.5 | 0.0 |
| 13 | [Portfolio](https://github.com/kalinpetrovbg/Portfolio) | 5.5 | +0.3 | 5.5 | 0.0 | 9.3 | +0.3 |

**Visibility:** Kalin-Bet и Umera-Webpage са private; останалите 11 активни проекта са public.

### Umera ERP — отделна оценка

| Проект | IT стойност | Стек | Представяне |
|---|---:|---:|---:|
| [Umera ERP](https://umera.bg/) | 9.9 | 9.9 | 8.0 |

Umera ERP не е същият проект като Umera-Webpage. Основната ERP система е в отделна GitHub организация. По технически мащаб и сложност заема първо място, ако се включи в общото сравнение. DiagonalDB остава най-оригиналният проект. ERP системата е в активна разработка, а публичното представяне не позволява пълна независима оценка на реализацията.

## 3. Анализ на проектите

### 1. DiagonalDB — 9.8/10

- **Технологии и силни страни:** Rust, собствен database engine, MCP, Python и JavaScript клиенти, persistence, agent coordination, conflict detection, benchmarks, документация и инсталационни пакети.
- **Ограничения:** AgentBench показва намаляване на специфичния приложен код, но целите още не са достигнати; няма категорично доказано производително предимство.
- **Следващи подобрения:** Възпроизводими сравнителни benchmarks, измерени latency/ресурси, независима проверка и ясни граници на приложимост.

### 2. MovieML — 9.4/10

- **Технологии и силни страни:** FastAPI, PostgreSQL, pgvector, TF-IDF, LSA, matrix factorization, hybrid ranking, semantic search, explainability и ML Lab.
- **Ограничения:** Release candidate; производствената готовност и качеството на моделите трябва да се доказват с реални измервания.
- **Следващи подобрения:** Публикувани резултати от temporal holdout, сравнение с baselines, валидиран dataset и production acceptance.

### 3. LearniKal — 9.2/10

- **Технологии и силни страни:** FastAPI, PostgreSQL, OpenAI, AWS EC2, Nginx, HTTPS, authentication, session management, CI/CD и тестове.
- **Ограничения:** Browser portal е beta; нужни са доказателства за качеството на обучението и готовността за реални потребители.
- **Следващи подобрения:** Измерване на качеството на AI оценяването, интеграционни тестове, надеждност и документирани потребителски сценарии.

### 4. Weather Route — 9.1/10

- **Технологии и силни страни:** Python, Streamlit, JavaScript, OSRM, Open-Meteo, OpenStreetMap, Android Java/WebView, Gradle, Node.js, Playwright, GitHub Actions. Геопространствен анализ по очакван час на преминаване, до две междинни точки, алтернативи, сравнение при по-късно тръгване, часови зони и DST, кеширане, двуезичен autocomplete след три символа, keyboard/touch selection, native sharing и локални любими маршрути в Android.
- **Доказателства:** [Android implementation](https://github.com/kalinpetrovbg/Weather-Route/commit/8b767004969cb84c274cea389dc0c6ef8cb0ee22), [PR #1 — merged](https://github.com/kalinpetrovbg/Weather-Route/pull/1), [merge commit](https://github.com/kalinpetrovbg/Weather-Route/commit/336cfd283b7e9dc2f6ce39a9519b50f06048ee7e), [CI — 11 Python + 13 JS tests passed, browser installation failed](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49527564748), [corrected CI — Python, JS, E2E success](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49528158348), [reliability analysis](https://github.com/kalinpetrovbg/Weather-Route/blob/main/docs/reliability.md).
- **Промяна:** 7.8 → 9.1 IT (+1.3; +5.6 baseline); 7.8 → 9.0 стек (+1.2; +4.5 baseline); 9.0 → 9.5 представяне (+0.5; +6.0 baseline). Ранг 7 → 4. Оценката включва Android реализацията и доказаните functional tests, както и успешните browser tests; production deployment и native Android проверките остават отделни.
- **Ограничения:** 9 E2E сценария × 2 viewport конфигурации са успешно изпълнени в CI; не е проверен Android APK/AAB build, native instrumentation или Google Play publication. Публичните услуги са без доказана SLA, няма live traffic, rest stops или гаранция за безопасно пътуване. Не е измерена реалната точност на прогнозите.
- **Следващи подобрения:** потвърден main deployment и native Android build/device tests; паритет Python/JS; измерени latency, availability и forecast accuracy; допълнителни сценарии за прекъсвания, престой и ограничения на доставчиците.

### 5. DrawAsPro — 9.1/10 (първа оценка)

- **Технологии и силни страни:** React, TypeScript, SVG, Zustand, Dagre, IndexedDB, Vite; Smart Insert, автоматичен layout, nested canvases, semantic zoom, sketch recognition, obstacle-aware routing, visual history и selective restore. Импортиране на JSON с проверка на графа и цикли, SVG/PNG/PDF/JSON export.
- **Доказателства:** [код и README](https://github.com/kalinpetrovbg/Draw-As-Pro/tree/92e5027ba30cfe0ef590bd72b80b17210f1e3b1e), [CI и deploy success](https://github.com/kalinpetrovbg/Draw-As-Pro/actions/runs/49555324497), [live editor](https://kalinpetrovbg.github.io/Draw-As-Pro/). Тестовете покриват графови операции, layout, routing, undo/redo, импорт, вложеност, snapshots и presentation traversal.
- **Ограничения:** няма browser E2E suite, измерен мащаб на големи графи, collaboration или пълна accessibility проверка; PDF export е растерен. Не е доказана надеждност при сложни пресичания и големи документи.
- **Следващи подобрения:** Playwright desktop/mobile, export regression tests, performance benchmarks за големи графи, accessibility и browser compatibility.

### 6. Kalin-Bet — 9.0/10

- **Технологии и силни страни:** FastAPI, Streamlit, PostgreSQL, Redis, ClickHouse, Kafka, Prometheus, Grafana и Docker Compose; event-driven архитектура, OLTP/OLAP и observability.
- **Ограничения:** Липсват автоматизирани тестове и публично демо; архитектурната диаграма се нуждае от подобрение; риск за консистентността между PostgreSQL и Kafka.
- **Следващи подобрения:** Transactional Outbox, интеграционни тестове, подобрена диаграма и безопасна демонстрация.

### 7. AskMyPDF (formerly PDF-RAG-Chat) — 9.0/10

- **Технологии и силни страни:** оригиналният Python/Streamlit/FAISS/OpenAI RAG плюс PDF.js, Vite, Web Workers, WebGPU, WebLLM, Transformers.js, локални Fast (Qwen 2.5 0.5B) и Advanced (Qwen 3.5 4B) модели, избор на папки, page provenance, обработка на общи въпроси, контролирани fallback и timeout. Допълнителен FastAPI/SQLite профилен backend със scrypt, криптирани ключове и OpenAI Responses API; тестове за изолация на профили.
- **Доказателства:** [текущ commit](https://github.com/kalinpetrovbg/Ask-My-PDF/commit/6415a5eb422b9e80b246560816534b7598c438f3), [CI и deploy](https://github.com/kalinpetrovbg/Ask-My-PDF/actions/runs/49556787726): 14 JS unit tests, 24 E2E изпълнения passed, 2 skipped по проект, 2 Python unittest метода passed; build и deploy successful. [Live browser edition](https://kalinpetrovbg.github.io/Ask-My-PDF/).
- **Промяна:** IT 8.0 → 9.0 (+1.0), стек 8.7 → 9.3 (+0.6), представяне 7.0 → 9.0 (+2.0); public. Реални нови реализации, не само преименуване.
- **Ограничения:** E2E използва mock model worker, не доказва inference или отговори; собственикът съобщи за забиване на Intel Iris Xe, Fast е олекотен, но няма повторен хардуерен тест. OpenAI account backend не е публикуван на Pages; тестовете mock-ват OpenAI. Реалната достъпност на API model IDs и качеството на RAG не са потвърдени. OCR, security review, account recovery/deletion и production deployment остават отворени.
- **Следващи подобрения:** тестов набор реални PDF въпроси и цитати, WebGPU memory/latency/driver тестове на различни устройства, stop generation, backend deployment с HTTPS и защитено съхранение, реален API smoke test с разрешен ключ.

### 8. Football Manager — 8.6/10

- **Технологии и силни страни:** Python, Flask, SQLAlchemy, PostgreSQL, match simulation engine, multiplayer, tournaments, authentication, PWA, Android TWA и тестове.
- **Ограничения:** Производствената верификация и скалирането остават отделни от наличните тестове; Android build не е равнозначен на публикуване в магазин.
- **Следващи подобрения:** PostgreSQL интеграционни тестове, multiplayer сценарии и production smoke tests.

### 9. RandomDB — 6.8/10

- **Технологии и силни страни:** Изследователска концепция за randomized storage, distributed reconstruction, privacy, threat model и агентно ориентирани интерфейси.
- **Ограничения:** Няма database engine, security proof или benchmarks. Потенциалът не е реализирана функционалност.
- **Следващи подобрения:** Минимален прототип след проверка на изследователските хипотези; експерименти срещу установени криптографски контроли.

### 10. Job Hunt Scraper — 6.5/10

- **Технологии и силни страни:** Python, Scrapy, JSON snapshots, JavaScript, GitHub Actions и GitHub Pages.
- **Ограничения:** Сравнително малък проект; публикуваният snapshot не гарантира актуални обяви.
- **Следващи подобрения:** По-добри тестове за extraction и freshness, документирана разрешена автоматизация.

### 11. Umera-Webpage — 6.3/10

- **Технологии и силни страни:** React, TypeScript, Vite, Cloudflare Workers, Turnstile, Resend, rate limiting и backend тестове.
- **Ограничения:** Оценява се само уебсайтът, не ERP системата; README е до голяма степен стандартен Vite template.
- **Следващи подобрения:** Собствен README, архитектура, проверка на production deployment и контактната форма.

### 12. VisitTurkey — 5.5/10

- **Технологии и силни страни:** Django, authentication, CRUD, потребителски профили и тестове.
- **Ограничения:** Учебен проект; не демонстрира сложността на водещите разработки.
- **Следващи подобрения:** Обновяване на зависимости, security review, инструкции за стартиране и демо.

### 13. Portfolio — 5.5/10

- **Технологии и силни страни:** Responsive HTML/CSS, Cloudflare deployment, собствен домейн и машинночетими данни.
- **Ограничения:** Основната му стойност е представянето на останалите проекти, не техническата сложност на самия сайт.
- **Следващи подобрения:** Синхронизирани карти, актуални линкове, accessibility и измервания на производителността.
- **Ново:** премахнати остарели карти, добавени DrawAsPro, AskMyPDF и KalinBet, обновени лога и линкове; 12 карти, включително Umera ERP, в JSON. IT 5.2 → 5.5, стек 5.5 непроменен, представяне 9.0 → 9.3. Cloudflare production не е проверен независимо. [Source commit](https://github.com/kalinpetrovbg/Portfolio/commit/5183477595929f84f704e3766621c2d27c915ab4).

### Архив: SoftUni ML — 4.8/10 (private, извън активната класация)

- **Технологии и силни страни:** Учебни notebooks: regression, classification, clustering, neural networks и end-to-end ML exam project.
- **Ограничения:** Доказателство за образование, не самостоятелен инженерен продукт.
- **Следващи подобрения:** Ясни резултати и възпроизводимост на най-силния учебен проект.

### Архив: Happy Bar & Grill — 4.0/10 (изтрит според собственика; API 404)

- **Технологии и силни страни:** React и JavaScript frontend.
- **Ограничения:** Стандартен frontend проект, остаряла конфигурация и липсващ README.
- **Следващи подобрения:** Модернизиране на tooling, README, тестове и статично демо при нужда.

### Архив: SoftUni Python — 3.0/10 (private, извън активната класация)

- **Технологии и силни страни:** Архив с Python упражнения, алгоритми и учебни задачи.
- **Ограничения:** Показва развитие, но е с ниска допълнителна стойност за опитен инженер.
- **Следващи подобрения:** Да остане архив на обучението, с кратък индекс на съдържанието.

### Umera ERP — допълнителен анализ

- **Технологии и силни страни:** Python, FastAPI, Next.js, TypeScript, PostgreSQL, ClickHouse, AI и enterprise архитектура. Най-мащабната разработка, която обединява ERP платформа, ERP модули и ERP Store.
- **Ограничения:** в активна разработка; ограничена външна видимост и липса на установена production readiness.
- **Следващи подобрения:** публичен архитектурен обзор и безопасна демонстрация, измерими резултати, ясна граница между реализирани и планирани възможности.

## 4. Цялостна оценка на портфолиото

| Критерий | Baseline | R4 | R5 | Δ R4 | Δ baseline |
|---|---:|---:|---:|---:|---:|
| Технологично разнообразие | 9.8 | 9.8 | 9.8 | 0.0 | 0.0 |
| Оригиналност | 9.5 | 9.5 | 9.5 | 0.0 | 0.0 |
| Инженерна сложност | 9.4 | 9.5 | 9.6 | +0.1 | +0.2 |
| Професионално представяне | 8.5 | 8.9 | 9.2 | +0.3 | +0.7 |
| Завършеност на проектите | 7.5 | 8.2 | 8.4 | +0.2 | +0.9 |
| Обща оценка | 9.0 | 9.3 | 9.4 | +0.1 | +0.4 |

Общата оценка **9.4/10 (+0.1 спрямо R4; +0.4 baseline)** е качествена, не средноаритметична. Новите инженерни реализации в DrawAsPro и AskMyPDF, успешните CI/deploy и по-подреденото публично представяне оправдават умерено повишение. Средната IT оценка на 13 активни проекта е 7.98 спрямо 7.78 в R4; разликата включва добавянето на DrawAsPro и не е чист показател за подобрение на същия набор. Липсват независими production/device тестове и измервания на качество и мащаб.

### Препоръчана подредба на Featured Projects

1. DiagonalDB — Database Engineering & AI Infrastructure
2. Umera ERP — Enterprise Software Engineering
3. MovieML — Machine Learning Engineering
4. LearniKal — AI Application & Cloud Engineering
5. Kalin-Bet — Event-Driven Architecture & Data Engineering
6. Weather Route — Geospatial & Cross-Platform Engineering
7. DrawAsPro — Interactive Graph Editing & Frontend Engineering
8. AskMyPDF — Local AI & Document Intelligence
9. Football Manager — Full-Stack Software Engineering

Частните проекти могат да бъдат представени чрез безопасно публично демо или описание, без публикуване на частен код. Това е препоръка, а не промяна на сайта.

### История на оценките и напредъка

| Дата | Обхват | Обща оценка | Δ обща спрямо предходна | Промени |
|---|---|---:|---:|---|
| 2026-12-15 | 15 лични репозитория + Umera ERP отделно | 9.0 | — | Начална оценка; AirFlow-ETL (1.0/2.0/1.0) и Apache-Airflow (0.0/0.0/0.0) са изключени след съобщеното им изтриване. |
| 2026-12-15 (R2) | 15 лични репозитория + Umera ERP отделно | 9.1 | +0.1 | Weather Forecast → Weather Route; IT +4.3, стек +3.3, представяне +5.5; успешен CI и GitHub Pages deployment. |

| 2026-12-15 (R3) | 15 лични репозитория + Umera ERP отделно | 9.2 | +0.1 | Android, autocomplete, functional tests, resilience, E2E suite passed; main deployment pending verification. |

| 2026-12-15 (R4) | 12 подбрани проекта + Umera ERP отделно | 9.3 | +0.1 | Изключени 3 учебни проекта; Weather Route main CI/deploy success; Draw-As-Pro roadmap-only. |

| 2026-12-15 (R5) | 13 активни проекта + Umera ERP отделно | 9.4 | +0.1 | DrawAsPro първа оценка; AskMyPDF public, локални модели и CI/deploy; Portfolio обновен; SoftUni private. |

#### Неизменяем baseline: 2026-12-15

Тази таблица е исторически snapshot. Не се редактира при бъдещо преоценяване. При всяка нова оценка добавяй нова таблица със същите идентификатори и три оценки под нея, включително непроменените проекти.

| Repository ID | IT стойност | Стек | Представяне |
|---|---:|---:|---:|
| kalinpetrovbg/DiagonalDB | 9.8 | 9.8 | 9.7 |
| kalinpetrovbg/MovieML | 9.4 | 9.5 | 9.4 |
| kalinpetrovbg/LearniKal | 9.2 | 9.1 | 9.0 |
| kalinpetrovbg/Kalin-Bet | 9.0 | 9.6 | 7.5 |
| kalinpetrovbg/Football-Manager | 8.6 | 8.5 | 9.0 |
| kalinpetrovbg/PDF-RAG-Chat | 8.0 | 8.7 | 7.0 |
| kalinpetrovbg/RandomDB | 6.8 | 4.0 | 8.0 |
| kalinpetrovbg/job-hunt-scraper | 6.5 | 7.0 | 8.2 |
| kalinpetrovbg/Umera-Webpage | 6.3 | 7.8 | 7.5 |
| kalinpetrovbg/Django-VisitTurkey | 5.5 | 6.5 | 5.5 |
| kalinpetrovbg/Portfolio | 5.2 | 5.5 | 9.0 |
| kalinpetrovbg/SoftUni-Machine-Learning | 4.8 | 6.8 | 5.5 |
| kalinpetrovbg/React-Happy-Bar-and-Grill | 4.0 | 5.5 | 4.0 |
| kalinpetrovbg/weather-forecast | 3.5 | 4.5 | 3.5 |
| kalinpetrovbg/SoftUni-Python | 3.0 | 4.5 | 4.0 |
| umera-bg/umera (отделно) | 9.9 | 9.9 | 8.0 |

**Исторически snapshot на цялостните критерии (2026-12-15):** Технологично разнообразие 9.8; Оригиналност 9.5; Инженерна сложност 9.4; Професионално представяне 8.5; Завършеност на проектите 7.5; Обща оценка 9.0.

#### Snapshot R2: 2026-12-15 (след baseline)

| Repository ID | IT стойност | Δ предходна IT | Δ baseline IT | Стек | Δ предходна стек | Δ baseline стек | Представяне | Δ предходна представяне | Δ baseline представяне |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| kalinpetrovbg/DiagonalDB | 9.8 | 0.0 | 0.0 | 9.8 | 0.0 | 0.0 | 9.7 | 0.0 | 0.0 |
| kalinpetrovbg/MovieML | 9.4 | 0.0 | 0.0 | 9.5 | 0.0 | 0.0 | 9.4 | 0.0 | 0.0 |
| kalinpetrovbg/LearniKal | 9.2 | 0.0 | 0.0 | 9.1 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/Kalin-Bet | 9.0 | 0.0 | 0.0 | 9.6 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Football-Manager | 8.6 | 0.0 | 0.0 | 8.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/PDF-RAG-Chat | 8.0 | 0.0 | 0.0 | 8.7 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 |
| kalinpetrovbg/Weather-Route (formerly weather-forecast) | 7.8 | +4.3 | +4.3 | 7.8 | +3.3 | +3.3 | 9.0 | +5.5 | +5.5 |
| kalinpetrovbg/RandomDB | 6.8 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |
| kalinpetrovbg/job-hunt-scraper | 6.5 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 | 8.2 | 0.0 | 0.0 |
| kalinpetrovbg/Umera-Webpage | 6.3 | 0.0 | 0.0 | 7.8 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Django-VisitTurkey | 5.5 | 0.0 | 0.0 | 6.5 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/Portfolio | 5.2 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/SoftUni-Machine-Learning | 4.8 | 0.0 | 0.0 | 6.8 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/React-Happy-Bar-and-Grill | 4.0 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 |
| kalinpetrovbg/SoftUni-Python | 3.0 | 0.0 | 0.0 | 4.5 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 |
| umera-bg/umera (отделно) | 9.9 | 0.0 | 0.0 | 9.9 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |

**Исторически snapshot на цялостните критерии (R2):** Технологично разнообразие 9.8; Оригиналност 9.5; Инженерна сложност 9.4; Професионално представяне 8.6; Завършеност на проектите 7.8; Обща оценка 9.1.

<details>
<summary>Проверени HEAD commits за R2 (преди записването на оценката)</summary>

| Repository | HEAD |
|---|---|
| DiagonalDB | [`7c24c4d`](https://github.com/kalinpetrovbg/DiagonalDB/commit/7c24c4d3403b47b17df8c902e16f1acadf694b9b) |
| MovieML | [`80de17d`](https://github.com/kalinpetrovbg/MovieML/commit/80de17dbbedb446fdb896bcffc35eb4fe73280f9) |
| LearniKal | [`ef6f20c`](https://github.com/kalinpetrovbg/LearniKal/commit/ef6f20cd7331f4f10e202005ce4143392297ac8b) |
| Kalin-Bet | [`6e795b0`](https://github.com/kalinpetrovbg/Kalin-Bet/commit/6e795b07568621c2a57dd704d1198a860361fbd3) |
| Football-Manager | [`88e0882`](https://github.com/kalinpetrovbg/Football-Manager/commit/88e0882f09a90ae4eda44d1f0fceb08e031823a7) |
| PDF-RAG-Chat | [`b44bfde`](https://github.com/kalinpetrovbg/PDF-RAG-Chat/commit/b44bfded760dd0d8a08989b4f1fd2d367f8e2b78) |
| Weather-Route | [`f06e6c2`](https://github.com/kalinpetrovbg/Weather-Route/commit/f06e6c2fb9eaee22219a023259b7e0782cc6bb13) |
| RandomDB | [`a1b47e6`](https://github.com/kalinpetrovbg/RandomDB/commit/a1b47e6f0279b65b18d5ffbe31c48cb9b5b15f38) |
| job-hunt-scraper | [`3482865`](https://github.com/kalinpetrovbg/job-hunt-scraper/commit/3482865969f26e0f7a5a970957c3cbf3346a8e5a) |
| Umera-Webpage | [`10d4b92`](https://github.com/kalinpetrovbg/Umera-Webpage/commit/10d4b92801d7b341657fcee2252638fd3f28494f) |
| Django-VisitTurkey | [`b0f2076`](https://github.com/kalinpetrovbg/Django-VisitTurkey/commit/b0f2076d91f41e07336ebd6e79193fb21bcf654b) |
| Portfolio | [`178de86`](https://github.com/kalinpetrovbg/Portfolio/commit/178de8660ed4b191598e28f239495c6a14a60afb) |
| SoftUni-Machine-Learning | [`7b9ffbe`](https://github.com/kalinpetrovbg/SoftUni-Machine-Learning/commit/7b9ffbeb5ab0599e26c1ac02ade1c55b6bcd143d) |
| React-Happy-Bar-and-Grill | [`8176451`](https://github.com/kalinpetrovbg/React-Happy-Bar-and-Grill/commit/8176451a22167b58590fa78e05c47d9a5ae43d2d) |
| SoftUni-Python | [`8492503`](https://github.com/kalinpetrovbg/SoftUni-Python/commit/8492503fb64058f49c5fccd0026994aededb2dbb) |
| umera-bg/umera | [`0ef4283`](https://github.com/umera-bg/umera/commit/0ef4283e9022657ecef232b3ff4733db2697652e) |

</details>

#### Snapshot R3: 2026-12-15 (след R2)

| Repository ID | IT стойност | Δ предходна IT | Δ baseline IT | Стек | Δ предходна стек | Δ baseline стек | Представяне | Δ предходна представяне | Δ baseline представяне |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| kalinpetrovbg/DiagonalDB | 9.8 | 0.0 | 0.0 | 9.8 | 0.0 | 0.0 | 9.7 | 0.0 | 0.0 |
| kalinpetrovbg/MovieML | 9.4 | 0.0 | 0.0 | 9.5 | 0.0 | 0.0 | 9.4 | 0.0 | 0.0 |
| kalinpetrovbg/LearniKal | 9.2 | 0.0 | 0.0 | 9.1 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/Kalin-Bet | 9.0 | 0.0 | 0.0 | 9.6 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Football-Manager | 8.6 | 0.0 | 0.0 | 8.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/PDF-RAG-Chat | 8.0 | 0.0 | 0.0 | 8.7 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 |
| kalinpetrovbg/Weather-Route (formerly weather-forecast) | 9.1 | +1.3 | +5.6 | 9.0 | +1.2 | +4.5 | 9.5 | +0.5 | +6.0 |
| kalinpetrovbg/RandomDB | 6.8 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |
| kalinpetrovbg/job-hunt-scraper | 6.5 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 | 8.2 | 0.0 | 0.0 |
| kalinpetrovbg/Umera-Webpage | 6.3 | 0.0 | 0.0 | 7.8 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Django-VisitTurkey | 5.5 | 0.0 | 0.0 | 6.5 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/Portfolio | 5.2 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/SoftUni-Machine-Learning | 4.8 | 0.0 | 0.0 | 6.8 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/React-Happy-Bar-and-Grill | 4.0 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 |
| kalinpetrovbg/SoftUni-Python | 3.0 | 0.0 | 0.0 | 4.5 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 |
| umera-bg/umera (отделно) | 9.9 | 0.0 | 0.0 | 9.9 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |

**Исторически snapshot на цялостните критерии (R3):** Технологично разнообразие 9.8; Оригиналност 9.5; Инженерна сложност 9.5; Професионално представяне 8.8; Завършеност на проектите 8.1; Обща оценка 9.2.

**HEAD проверка R3:** всички HEAD от R2 са непроменени, с изключение на Weather Route ([336cfd2](https://github.com/kalinpetrovbg/Weather-Route/commit/336cfd283b7e9dc2f6ce39a9519b50f06048ee7e)) и Portfolio ([55c43dd](https://github.com/kalinpetrovbg/Portfolio/commit/55c43dd5b5f619bfc8196ce89c1445ff65c60cd2), запис на R2).

#### Snapshot R4: 2026-12-15 (след R3)

| Repository ID | IT стойност | Δ предходна IT | Δ baseline IT | Стек | Δ предходна стек | Δ baseline стек | Представяне | Δ предходна представяне | Δ baseline представяне |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| kalinpetrovbg/DiagonalDB | 9.8 | 0.0 | 0.0 | 9.8 | 0.0 | 0.0 | 9.7 | 0.0 | 0.0 |
| kalinpetrovbg/MovieML | 9.4 | 0.0 | 0.0 | 9.5 | 0.0 | 0.0 | 9.4 | 0.0 | 0.0 |
| kalinpetrovbg/LearniKal | 9.2 | 0.0 | 0.0 | 9.1 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/Kalin-Bet | 9.0 | 0.0 | 0.0 | 9.6 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Football-Manager | 8.6 | 0.0 | 0.0 | 8.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/PDF-RAG-Chat | 8.0 | 0.0 | 0.0 | 8.7 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 |
| kalinpetrovbg/Weather-Route (formerly weather-forecast) | 9.1 | 0.0 | +5.6 | 9.0 | 0.0 | +4.5 | 9.5 | 0.0 | +6.0 |
| kalinpetrovbg/RandomDB | 6.8 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |
| kalinpetrovbg/job-hunt-scraper | 6.5 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 | 8.2 | 0.0 | 0.0 |
| kalinpetrovbg/Umera-Webpage | 6.3 | 0.0 | 0.0 | 7.8 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Django-VisitTurkey | 5.5 | 0.0 | 0.0 | 6.5 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/Portfolio | 5.2 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/SoftUni-Machine-Learning (извън обхвата; public) | — | — | — | — | — | — | — | — | — |
| kalinpetrovbg/React-Happy-Bar-and-Grill (изтрит/404) | — | — | — | — | — | — | — | — | — |
| kalinpetrovbg/SoftUni-Python (извън обхвата; private) | — | — | — | — | — | — | — | — | — |
| kalinpetrovbg/Draw-As-Pro (нов roadmap-only) | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| umera-bg/umera (отделно) | 9.9 | 0.0 | 0.0 | 9.9 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |

**Исторически snapshot на цялостните критерии (R4):** Технологично разнообразие 9.8; Оригиналност 9.5; Инженерна сложност 9.5; Професионално представяне 8.9; Завършеност на проектите 8.2; Обща оценка 9.3.

**HEAD проверка R4:** всички 12 активни HEAD от R3 са непроменени, освен Portfolio ([c7ed03b](https://github.com/kalinpetrovbg/Portfolio/commit/c7ed03b48ec8377fae761e7c978d3f304cf4102b), запис на R3). Draw-As-Pro [cfd8c24](https://github.com/kalinpetrovbg/Draw-As-Pro/commit/cfd8c240a9826a593b38b5220213c30e8e7d6fe5). Umera ERP оценка пренесена от R3.

#### Snapshot R5: 2026-12-15 (след R4)

| Repository ID | IT стойност | Δ предходна IT | Δ baseline IT | Стек | Δ предходна стек | Δ baseline стек | Представяне | Δ предходна представяне | Δ baseline представяне |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| kalinpetrovbg/DiagonalDB | 9.8 | 0.0 | 0.0 | 9.8 | 0.0 | 0.0 | 9.7 | 0.0 | 0.0 |
| kalinpetrovbg/MovieML | 9.4 | 0.0 | 0.0 | 9.5 | 0.0 | 0.0 | 9.4 | 0.0 | 0.0 |
| kalinpetrovbg/LearniKal | 9.2 | 0.0 | 0.0 | 9.1 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/Weather-Route | 9.1 | 0.0 | +5.6 | 9.0 | 0.0 | +4.5 | 9.5 | 0.0 | +6.0 |
| kalinpetrovbg/Draw-As-Pro | 9.1 | N/A | N/A | 8.8 | N/A | N/A | 9.3 | N/A | N/A |
| kalinpetrovbg/Kalin-Bet | 9.0 | 0.0 | 0.0 | 9.6 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Ask-My-PDF (formerly PDF-RAG-Chat) | 9.0 | +1.0 | +1.0 | 9.3 | +0.6 | +0.6 | 9.0 | +2.0 | +2.0 |
| kalinpetrovbg/Football-Manager | 8.6 | 0.0 | 0.0 | 8.5 | 0.0 | 0.0 | 9.0 | 0.0 | 0.0 |
| kalinpetrovbg/RandomDB | 6.8 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |
| kalinpetrovbg/job-hunt-scraper | 6.5 | 0.0 | 0.0 | 7.0 | 0.0 | 0.0 | 8.2 | 0.0 | 0.0 |
| kalinpetrovbg/Umera-Webpage | 6.3 | 0.0 | 0.0 | 7.8 | 0.0 | 0.0 | 7.5 | 0.0 | 0.0 |
| kalinpetrovbg/Django-VisitTurkey | 5.5 | 0.0 | 0.0 | 6.5 | 0.0 | 0.0 | 5.5 | 0.0 | 0.0 |
| kalinpetrovbg/Portfolio | 5.5 | +0.3 | +0.3 | 5.5 | 0.0 | 0.0 | 9.3 | +0.3 | +0.3 |
| kalinpetrovbg/SoftUni-Machine-Learning (private; архив) | — | — | — | — | — | — | — | — | — |
| kalinpetrovbg/SoftUni-Python (private; архив) | — | — | — | — | — | — | — | — | — |
| kalinpetrovbg/React-Happy-Bar-and-Grill (архив) | — | — | — | — | — | — | — | — | — |
| umera-bg/umera (отделно; пренесена оценка) | 9.9 | 0.0 | 0.0 | 9.9 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |

**Исторически snapshot на цялостните критерии (R5):** Технологично разнообразие 9.8; Оригиналност 9.5; Инженерна сложност 9.6; Професионално представяне 9.2; Завършеност на проектите 8.4; Обща оценка 9.4.

**HEAD проверка R5:** DrawAsPro 92e5027; AskMyPDF 6415a5e; Portfolio 5183477; DiagonalDB 7c24c4d; MovieML production 80de17d; LearniKal ef6f20c; Weather Route 336cfd2; Kalin-Bet 6e795b0; Football Manager 88e0882; RandomDB a1b47e6; Job Hunt Scraper 3482865; Umera-Webpage 10d4b92; VisitTurkey b0f2076. Umera ERP не е одитирана повторно.

#### Регистър на подобренията

| Дата | Проект | Доказателство (commit/PR/release/demo/test) | Промяна | Δ IT | Δ стек | Δ представяне | Обосновка |
|---|---|---|---|---:|---:|---:|---|
| 2026-12-15 | Portfolio scope | Съобщено от собственика | Премахнати два репозитория без реална ETL функционалност | — | — | — | Промяна в обхвата, без преоценяване на останалите проекти. |
| 2026-12-15 (R2) | Weather Route (formerly weather-forecast) | [Features](https://github.com/kalinpetrovbg/Weather-Route/commit/256b13e8ca7b2677eadef06774350ee29024f9d8), [deploy commit](https://github.com/kalinpetrovbg/Weather-Route/commit/f06e6c2fb9eaee22219a023259b7e0782cc6bb13), [CI/deploy success](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49516527518) | Маршрутни прогнози по ETA, алтернативи, междинни точки, тестове, двуезично демо и документация | +4.3 | +3.3 | +5.5 | Разширена функционалност и проверен CI/deploy; ранг 14 → 7. |
| 2026-12-15 (R2) | Portfolio | [Weather Route link/metadata](https://github.com/kalinpetrovbg/Portfolio/commit/178de8660ed4b191598e28f239495c6a14a60afb) | Обновена карта, лого и URL; регистър на оценките | 0.0 | 0.0 | 0.0 | Няма достатъчна промяна за индивидуална преоценка; останала е карта към изтрит AirFlow ETL. |

| 2026-12-15 (R3) | Weather Route | [Android](https://github.com/kalinpetrovbg/Weather-Route/commit/8b767004969cb84c274cea389dc0c6ef8cb0ee22), [PR #1](https://github.com/kalinpetrovbg/Weather-Route/pull/1), [CI](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49527564748) | Android, autocomplete, English default, functional tests, API resilience, Playwright suite | +1.3 | +1.2 | +0.5 | 24 успешно изпълнени Python/JS теста и 18 E2E изпълнения ([CI success](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49528158348)). Ранг 7 → 4. |

| 2026-12-15 (R4) | Portfolio scope | GitHub inventory; owner report | SoftUni извън класацията; Happy Bar & Grill 404; Draw-As-Pro без код | — | — | — | Средна IT стойност на подбраните проекти 7.01 → 7.78; не е кодов напредък. |
| 2026-12-15 (R4) | Weather Route | [Main CI/deploy success](https://github.com/kalinpetrovbg/Weather-Route/actions/runs/49528276221) | Потвърдени verify и deploy | 0.0 | 0.0 | 0.0 | Допълнително доказателство за завършеност, без промяна на кода. |

| 2026-12-15 (R5) | DrawAsPro | [CI/deploy](https://github.com/kalinpetrovbg/Draw-As-Pro/actions/runs/49555324497) | Реализация на редактор v0.2 | N/A | N/A | N/A | Първа оценка 9.1 / 8.8 / 9.3. |
| 2026-12-15 (R5) | AskMyPDF | [CI/deploy](https://github.com/kalinpetrovbg/Ask-My-PDF/actions/runs/49556787726) | Public, локални LLM, профилен backend, PDF/folder extraction и тестове | +1.0 | +0.6 | +2.0 | Реализирани функции и успешен CI; live model inference и backend не са потвърдени. |
| 2026-12-15 (R5) | Portfolio | [commit](https://github.com/kalinpetrovbg/Portfolio/commit/5183477595929f84f704e3766621c2d27c915ab4) | Актуализирани карти, метаданни и лога | +0.3 | 0.0 | +0.3 | Подобрена поддръжка и представяне, без независима проверка на Cloudflare. |
| 2026-12-15 (R5) | Scope | GitHub inventory | И двата SoftUni архива private | — | — | — | По-чист публичен профил. |

#### Правила за бъдеща оценка

1. Прочети този файл преди прегледа и запази baseline и всички предишни snapshots.
2. Провери актуалните репозитории, промените след последния преглед, README, tests/CI, releases, демо и при нужда ключови части от кода. Записвай връзки към доказателства; различавай проверено от заявено.
3. Използвай същата скала, критерии, целева аудитория и точност до една десета. Не повишавай оценка за обещана функционалност, повече редове код или добавени технологии без обоснована стойност. Оценката може и да спадне.
4. За всеки критерий изчисли **Δ предходна = текуща − предходна** и **Δ baseline = текуща − начална**. Например 8.0 → 8.6 = +0.6 точки. Новите проекти получават N/A за липсващи предходни оценки; изтритите се отбелязват като архивирани, без заличаване на историята.
5. Обнови секции 1–3 с текущите оценки и анализ; секция 4 — с текущите цялостни оценки и разликите спрямо baseline. Добави ред в историята, пълен датиран snapshot (включително Umera ERP отделно и всички цялостни критерии) и конкретни доказателства в регистъра за всяка променена оценка.
6. Сравнявай текущия обхват с предходния. Не смесвай промяна от добавяне/изтриване на проекти с подобрение на съществуващ проект. Отбележи непроверените приложения, липсващия достъп и неизпълнените тестове.
7. Запази всичко в същия файл с отделен Git commit за всяко преоценяване. Не създавай нов файл за всяка дата.

#### Шаблон за следващ исторически snapshot

<!-- Попълни при следваща оценка, като копираш всички проекти и цялостни критерии. Не променяй началната таблица. -->

| Repository ID | IT стойност | Δ предходна IT | Δ baseline IT | Стек | Δ предходна стек | Δ baseline стек | Представяне | Δ предходна представяне | Δ baseline представяне |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| YYYY-MM-DD / project | — | — | — | — | — | — | — | — | — |

