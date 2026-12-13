# EstateHub — полное досье проекта

Дата актуализации: 13 декабря 2026 года. Ветка: `main`. Текущий commit: `11600c05beba16f19b88a0ac95808102368ae49e`. Статус: функциональный MVP-прототип; переход к production-ready MVP ещё не завершён. География запуска — Самарканд, Узбекистан.

Этот файл предназначен для владельца проекта и следующего разработчика/агента. Он собирает назначение продукта, текущую реализацию, архитектуру, окружения, бизнес-правила, ограничения и план работ. Более подробный операционный handoff находится в `handoff.md`.

## 1. Назначение продукта

EstateHub — маркетплейс квартир первичного и вторичного рынка. Главная доменная сущность — постоянный жилой комплекс. Внутри одного ЖК могут существовать предложения официального застройщика, собственников и агентств, общая проверенная информация, цены, история изменений, отзывы, заявки, просмотры и бронирования.

Основные ценности:

- проверенные продавцы, застройщики, агентства и объявления;
- единый каталог и карта;
- structured filters и поиск обычным языком;
- прозрачная история цены;
- избранное, watchlist и сохранённые предпочтения;
- рекомендации и сравнение квартир;
- чат, заявки и запись на просмотр;
- платное онлайн-бронирование первичной квартиры;
- CRM-кабинет застройщика;
- администрирование проверок, модерации, финансов, тарифов и аудита.

MVP не покрывает полную покупку квартиры: полную оплату, электронную сделку, переход права собственности, ЭЦП, настоящую ипотеку и автоматические юридические гарантии.

## 2. Источники требований

- `PROPERTY_MARKETPLACE_MASTER_MVP_SPEC_v2.0_CODEX.md` — главный источник логики, ролей, состояний, архитектуры и критериев приёмки.
- `PROPERTY_MARKETPLACE_UI_IMPLEMENTATION_SPEC_v1.0.md` — только исходный дизайн, старые enterprise-требования и справочный baseline.
- Переданные изображения — визуальные референсы публичного marketplace, кабинета застройщика и супер-админки.

При конфликте логика v2.0 имеет приоритет над v1.0. Визуальный принцип: светлая покупательская часть и тёмные кабинеты застройщика/администратора.

## 3. Окружения и ссылки

Рабочая закрытая версия: [estatehub-samarkand.daniyarovmuhammad39.chatgpt.site](https://estatehub-samarkand.daniyarovmuhammad39.chatgpt.site). Sites project ID: `appgprj_6a92048d840c8191bf87ceddb16d2ce6`. Доступ owner-only/custom.

Публичный тестовый стенд: [estatehub-samarkand-demo.daniyarovmuhammad39.chatgpt.site](https://estatehub-samarkand-demo.daniyarovmuhammad39.chatgpt.site). Sites project ID: `appgprj_6acdc40437c4819190874130a3581384`. Доступ public, отдельная D1-база.

На demo Site созданы логины `buyer@estatehub.test`, `developer@estatehub.test` и `admin@estatehub.test`. Пароли не хранятся в Git и не включены в этот файл; передаются отдельно и должны быть заменены после публичного тестирования.

GitHub: [github.com/dany19777/estate_hub](https://github.com/dany19777/estate_hub), ветка `main`. Локальная разработка: `http://localhost:3000`.

Push в GitHub и Sites deployment — разные операции. Push в GitHub сам по себе не обновляет Sites.

## 4. Роли

### Покупатель

Поиск, каталог, карта, страницы ЖК и квартир, история цены, избранное, watchlist, недавно просмотренные, saved preferences, рекомендации, сравнение до четырёх объектов, AI-сравнение, заявки, просмотры, чат, уведомления, отзывы, телефонная/identity-проверка, бронирование первичного объекта и профиль.

### Вторичный продавец

Подача объявления, выбор существующего ЖК, характеристики и цена, document reference, очередь проверки, оплата 30-дневной публикации и продление. Непроверенное объявление не публикуется. Online reservation для secondary запрещён.

### Застройщик

Тёмный кабинет с KPI, проектами, ЖК, квартирами/юнитами, лидами, стадиями заявок, бронированиями, сообщениями, отзывами, тарифами и продвижением. Есть базовые organization permissions.

### Супер-администратор

RBAC, пользователи, справочники застройщиков/агентств/владельцев/ЖК, verification queues, moderation, reviews, reports, disputes, refunds, finance, reconciliation, billing, promotions, audit и system health.

Админка сделана как compact fullscreen workspace: боковое меню и верхний bar остаются на месте, в центральной области показывается только выбранный раздел.

## 5. Текущая готовность

| Область | Оценка | Комментарий |
|---|---:|---|
| Покупательский marketplace | 80–85% | Самый полный сценарий; отсутствуют production providers и полный тестовый контур |
| Вторичный продавец | 65–75% | Основной flow есть; документы и renewal production-flow неполные |
| Кабинет застройщика | 60–65% | Базовые объекты, лиды и бронирования есть; CRM и команда неполные |
| Супер-админ | 70–75% | Основные операции есть; системные модули и аналитика неполные |
| Платежи | sandbox | Реального эквайринга нет |
| SMS/OTP | sandbox | Демонстрационный код |
| Identity/KYC | sandbox/manual | Production provider не подключён |
| Локализация | частично | Основной интерфейс русский |
| Автотесты | недостаточно | Полного покрытия acceptance criteria нет |

Ни одна роль не готова на 100% по полному ТЗ v2.0.

## 6. Что уже реализовано

### Публичный marketplace

Главная с примерами запросов; каталог общего, первичного и вторичного рынка; structured filters; natural-language search; согласованные каталог и карта; карта ЖК; страницы ЖК и объявлений; история цены; избранное; watchlist; saved preferences; recently viewed; рекомендации; сравнение до четырёх квартир; объяснимый AI-анализ; заявки; просмотры; чат; уведомления; отзывы, рейтинги, жалобы и ответы; профиль покупателя; secondary seller flow.

### Кабинет застройщика

KPI, ЖК, units, leads, стадии заявок, reservations, messages, reviews, billing, promotions и базовые organization roles.

### Супер-админка

Пользователи и roles, справочники, очереди verification, moderation, reviews, disputes, refunds, finance, reconciliation, billing, promotions, audit и system health.

## 7. Бизнес-инварианты

1. Primary и secondary рынок разделены коммерчески и логически.
2. ЖК — постоянная master-сущность, а не удаляемый child одной организации.
3. Застройщик не меняет независимое secondary listing.
4. Непроверенное secondary listing не публикуется.
5. Online reservation доступен только primary market.
6. Перед первым платным резервированием требуется усиленная buyer verification.
7. Payment hold длится пять минут, confirmed reservation — 72 часа.
8. Бронь фиксирует квартиру и цену; второй активный hold невозможен.
9. Extension требует причины и audit event.
10. Платежи, callbacks и refunds должны быть идемпотентны.
11. AI не является источником истины для цены, наличия, ownership, verification или reservation state.
12. Критические admin overrides серверно авторизуются и аудируются.
13. Verification documents нельзя отдавать публично.

## 8. Страницы

Основные маршруты: `/`, `/catalog`, `/complex/[slug]`, `/listing/[id]`, `/compare`, `/profile`, `/seller`, `/developer`, `/admin`, `/login`, `/account`.

Внутренняя навигация должна работать в текущей вкладке. Новые независимые вкладки не используются.

## 9. API namespaces

Общие: `/api/session`, `/api/complexes`, `/api/complexes/[slug]`, `/api/listings/[id]`, `/api/leads`, `/api/reservations`, `/api/reservations/[id]/confirm`, `/api/reviews`, `/api/seller/listings`.

Buyer: `/api/buyer/favorites`, `/watchlist`, `/preferences`, `/recently-viewed`, `/recommendations`, `/comparisons`, `/comparison-analysis`, `/inquiries`, `/messages`, `/viewings`, `/reservations`, `/disputes`, `/notifications`, `/verification`, `/phone-verification`.

Developer: `/api/developer/complexes`, `/units`, `/leads`, `/messages`, `/reservations`, `/reviews`, `/billing`, `/promotions`.

Admin: `/api/admin/users`, `/directory`, `/verifications`, `/moderation`, `/reviews`, `/disputes`, `/finance`, `/billing`, `/promotions`, `/audit`.

Каждый новый endpoint должен валидировать вход, проверять permission на сервере, не доверять скрытой UI-кнопке и создавать audit event для критического действия.

## 10. Архитектура и стек

- TypeScript, React 19, Vinext/Vite;
- Cloudflare Workers и Cloudflare D1/SQLite;
- SQL migrations в `drizzle/`;
- Tailwind CSS 4 и `app/globals.css`;
- Shadcn/Base UI primitives в `components/ui/`;
- Lucide React, Leaflet/OpenStreetMap, Recharts;
- pnpm и OpenAI Sites hosting;
- modular monolith с доменными границами.

Основные директории: `app/` — страницы и API; `components/` — UI; `hooks/` — клиентские hooks; `lib/` — auth/database/domain adapters; `db/` — schema/seeds; `drizzle/` — migrations; `public/` — favicon/OG; `.openai/hosting.json` — Sites bindings.

## 11. База данных и миграции

Migrations идут от `0000` до `0019` и покрывают marketplace core, identity/RBAC, CRM, reservations, buyer preferences/comparisons/chat, identity verification, payments, disputes, billing, promotions, phone verification, secondary flow, reviews, notifications/watchlist, geography, complex content и recently viewed.

Ключевые сущности: geography; organizations и memberships; users и platform roles; verification cases; complexes/buildings/sections/floors/units; listings и price history; media; publication workflows; CRM customers/leads/viewings/activities; reservations/outcomes/disputes; payment operations; billing; promotions; buyer preferences; chat; reviews; notifications; phone verification; audit events.

Новые изменения схемы добавляются новой migration. Опубликованные migrations не переписывать. Критические состояния защищать транзакциями, индексами, уникальными ограничениями и server authorization.

## 12. Авторизация и runtime values

Рабочая Sites-версия использует identity, передаваемую платформой. Demo Site использует password-auth.

Файлы demo-auth: `app/login/page.tsx`, `app/api/auth/login/route.ts`, `app/api/auth/logout/route.ts`, `lib/password-auth.ts`, `lib/password.ts`, `scripts/create-test-accounts.mjs`.

Platform roles: `SUPERADMIN`, `PLATFORM_ADMIN`, `MODERATOR`, `VERIFICATION_SPECIALIST`, `FINANCE_OPERATOR`, `SUPPORT`, `CONTENT_MANAGER`.

Organization roles: `OWNER`, `ADMIN`, `HEAD_OF_SALES`, `MANAGER`, `CONTENT_MANAGER`, `FINANCE`, `ANALYST`.

Ключевые runtime values: `DB` — D1 binding; `ESTATEHUB_BOOTSTRAP_ADMIN_EMAIL` — bootstrap SUPERADMIN; `ESTATEHUB_TEST_ACCOUNTS` — secret demo Site; `NEXT_PUBLIC_SITE_URL` — metadata base URL.

Не коммитить `.env`, `.dev.vars`, credentials, токены, реальные документы и локальное состояние базы.

## 13. Sandbox-интеграции

`lib/payment-provider.ts` использует `SandboxPaymentProvider`; `lib/identity-provider.ts` — `SandboxManualIdentityProvider`. Phone OTP и email/SMS/push delivery также имеют sandbox-поведение.

Интерфейс и доменные переходы можно демонстрировать, но это не production-финансы и не production-KYC. Перед коммерческим запуском нужны реальный SMS, identity/KYC, эквайринг, подписанные callbacks, retries, reconciliation, refunds, защищённые uploads, malware scanning, уведомления и monitoring.

## 14. Визуальные правила

- Buyer pages — светлые и просторные, с синим accent EstateHub.
- Developer и admin — тёмные data-heavy dashboards.
- Admin — compact fullscreen workspace.
- Публичный верхний bar сохраняется на buyer-страницах.
- Навигация работает в текущей вкладке.
- Обычный scroll над картой прокручивает страницу; zoom карты выполняется контролами или pinch-жестом.
- Mobile CTA и touch targets должны оставаться доступными.

## 15. Команды

Основные команды: `pnpm install`, `pnpm dev`, `pnpm build`, `pnpm format`, `pnpm lint`.

Перед завершением изменения выполнить `pnpm format`, `pnpm build` и `git diff --check`. После изменения Site отдельно пройти GitHub push и Sites save/deploy.

## 16. Оставшиеся работы

### P0 — обязательно для MVP

1. Реальный SMS OTP без demo-кода.
2. Identity/KYC или защищённый manual-review upload workflow.
3. Реальный payment provider для reservation fee, billing и refunds.
4. Callback signatures, idempotency, retry и reconciliation.
5. Integration tests конкурентного резервирования.
6. CRM: unified customer, routing, pipeline, tasks, SLA и escalation.
7. Team management и UI organization roles.
8. Защищённые uploads документов и медиа.
9. Expiry/renewal для secondary listings.
10. Полноценные RU/UZ/EN.
11. Автотесты критических acceptance criteria v2.0.

### P1 — до публичного запуска продукта

Аудит кнопок и состояний; production notifications; MFA и session hardening; rate limits; logs/monitoring/alerting; backup/restore drill; funnel analytics; attribution; SEO; accessibility; cross-browser/mobile/load tests; demo-data cleanup; privacy policy, оферта и операционные инструкции.

### P2 — полномасштабный продукт

Нативные iOS/Android, ипотечный marketplace, банковские интеграции, рассрочка, ЭЦП и digital deal, полная оплата квартиры, телефония, WhatsApp/Telegram, CRM/ERP integrations, 3D/AR, аренда, коммерческая недвижимость и новые города.

## 17. Критерии завершения MVP

Нужно подтвердить тестами поиск и открытие ЖК; одинаковые фильтры каталога и карты; раздельные primary/secondary flows; блокировку непроверенных secondary listings; историю цены; сравнение до четырёх квартир; AI explanation на фактических данных; телефонную и identity gates; пяти минутный atomic hold; 72-часовую reservation; блокировку второго hold; фиксированные цену и доступность; разные reservation outcomes; идемпотентные платежи и refunds; unified CRM customer; routing/SLA; синхронное состояние buyer/developer/admin; server authorization; audit; loading/empty/error/permission states; responsive; SEO/deep links; локализацию и автотесты.

## 18. Правила следующему агенту

- Логика v2.0 важнее v1.0.
- Не смешивать primary и secondary flows.
- Не разрешать developer изменять независимые secondary listings.
- Не показывать reservation для secondary listings.
- Не раскрывать verification documents.
- Не считать скрытие UI-кнопки механизмом безопасности.
- Не делать AI источником истины по цене, наличию, ownership или reservation.
- Каждое admin override-действие аудировать.
- Сохранять светлый buyer и тёмный dashboard language.
- Не переписывать опубликованные migrations.
- Перед production-публикацией проверять `project_id` и audience.
- Не коммитить секреты и plaintext credentials.
- После значимого изменения выполнять build и `git diff --check`.

## 19. Definition of Done

EstateHub готов к production-ready MVP, когда реальные SMS, identity, payment и notification providers работают; критические критерии v2.0 подтверждены автотестами; buyer/developer/superadmin journeys проходят end-to-end; RBAC, ownership, audit и privacy проверены; demo-индикаторы отсутствуют в production; проведены security, load, accessibility и recovery проверки; подготовлены инструкции поддержки, модерации и финансов; владелец принял все три роли.

## 20. Связанные документы

- `handoff.md` — предыдущий подробный операционный handoff;
- `PROPERTY_MARKETPLACE_MASTER_MVP_SPEC_v2.0_CODEX.md` — активная логика и acceptance criteria;
- `PROPERTY_MARKETPLACE_UI_IMPLEMENTATION_SPEC_v1.0.md` — визуальный baseline;
- `db/schema.ts` — схема базы данных;
- `drizzle/*.sql` — история миграций;
- `.openai/hosting.json` — Sites project и bindings;
- `package.json` — зависимости и команды.
