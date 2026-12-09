# Changelog

Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/).  
Версии соответствуют monorepo и Docker-образу `antirek/mms3`.

---

## [Unreleased]

---

## [0.0.96] — 2026-12-09

### Fixed

- **OpenTelemetry (#16314):** экспорт OTLP logs (`BatchLogRecordProcessor({ exporter })`), `otelRegister` первым импортом (mongoose/amqplib spans у workers), ignore `/health`/`/readyz` в HTTP traces; W3C в OutboxEvent/AMQP (follow-up QA).

### Docker

```text
antirek/mms3:0.0.96
```

---

## [0.0.95] — 2026-11-24

### Added

- **Pack search (#17022):** денормализованный `lastMessageSearchText` на `UserDialogActivity`; `getUserPacks` фильтрует по `lastMessageContent`.
- **OpenTelemetry (#16314):** OTLP/gRPC SDK gate, доменные метрики и health gauge в процессах MMS3 (без смены business API / cross-service trace).

### Docker

```text
antirek/mms3:0.0.95
```

---

## [0.0.94] — 2026-10-29

### Fixed

- **Counters (#16517):** `DialogStats.messageCount` больше не считается дважды при пересчёте member/pack (`applyHotMessageCount`, `recalculateSlice`).
- **Soft-delete response:** `deletedAt` форматируется строкой `"ms.micros"` после `sanitize`.

### Docker

```text
antirek/mms3:0.0.94
```

---

## [0.0.93] — 2026-10-23

Timestamps: HTTP/Rabbit string µs; gRPC int64 unix microseconds.

### Changed

- **HTTP / Rabbit / Controlo egress:** расширен `TIMESTAMP_FIELDS` (`deletedAt`, `editedAt`, `updatedAt`, `statusTime`, `reactionTime`, operational `*At`, …) → строки `"ms.micros"`.
- `sanitizeResponse(data, { keepId: true })` — Controlo DB Explorer list форматирует timestamps, сохраняя `_id`.
- `bulkCreate` results `createdAt` — string; хелперы `toApiTimestampString` / `toGrpcMicros` / `fromGrpcMicros`.
- **Integrator gRPC:** все `*_at` в proto `double` → **`int64` unix microseconds** (breaking). В JS `toGrpcMicros` отдаёт decimal **string** (~1.7e18 > `MAX_SAFE_INTEGER`).
- Docs / Swagger: канон storage Number / HTTP string / gRPC int64 µs.

### Docker

```text
antirek/mms3:0.0.93
```

---

## [0.0.92] — 2026-10-23

Sanitize Update.data при записи в Mongo (Controlo / µs timestamps).

### Fixed

- `persistUpdate` прогоняет `data` через `sanitizeResponse` до Mongo: nested `createdAt` → строки `"ms.micros"` (6 знаков), без mongoose `_id` / `__v` / ObjectId buffer (Controlo JSON модалка).
- `removeIdFields`: cross-realm plain-object check (Jest/VM `structuredClone`), корректный ObjectId (`ObjectId` / `ObjectID`).

### Docker

```text
antirek/mms3:0.0.92
```

---

## [0.0.91] — 2026-10-23

Integrator gRPC / Tenant gRPC, фильтры диалогов и полный payload в MessageUpdate.

### Changed

- **Rename User gRPC → Integrator gRPC** (external contract for amax / server↔server):
  - Proto: `package chat3.integrator`, service `Chat3IntegratorService`, file `chat3_integrator.proto`
  - Packages: `@chat3/integrator-grpc-server`, `@chat3/integrator-grpc-client-ts`, `@chat3/integrator-grpc-proto`
  - Client class: `Chat3IntegratorClient` (was `Chat3GrpcClient`)
  - Compose/script: `integrator-grpc-server` / `start:integrator-grpc-server`
- `Chat3TenantService` остаётся отдельным service в том же proto-пакете (FQN: `chat3.integrator.Chat3TenantService`)
- `WatchUpdates`: `Update.data` кодируется как protobuf `Struct`
- `createMessageUpdate` для `message.create` / `changed` / `deleted` всегда догружает полный payload сообщения из БД (в т.ч. `createdAt`), даже если в event уже есть частичная `message`-секция

### Added

- `Chat3TenantService`: `CreateTenant` / `EnsureTenant` / `GetTenant` / `ListTenants` / `DeleteTenant` (+ app-services; REST thin)
- Закрытие product gaps Integrator gRPC и peer catch-up на bulk_read
- Фильтр диалогов по `lastMessage.senderId` (unanswered)
- Сортировка `sort=(lastMessageAt,desc)` для `GetUserDialogs`
- Peer `MessageStatus` в `GetDialogMessages`

### Docker

```text
antirek/mms3:0.0.91
```

---

## [0.0.90] — 2026-10-05

Пакетная запись исторических сообщений в диалог (#16179).

### Добавлено

- `POST /api/dialogs/{dialogId}/messages/bulkCreate` — до 50 сообщений за вызов. Элемент = тело `createMessage` (`senderId`, `content`, `type`, `meta`, `quotedMessageId`, `topicId`) плюс обязательный `sentAt` и опциональный `status` отправителя.
- `sentAt` нормализуется в `Message.createdAt` формата `unixtimestamp.microseconds`; pre-save не затирает явно заданный `createdAt`.
- Без `message.create` / unread / `message.status.changed`. Счётчики `DialogStats.messageCount` и `UserStats.totalMessagesCount` растут прямым `$inc` только на `created`. `lastMessageAt` двигается только вперёд.
- Идемпотентность через unique meta-index тенанта (`DUPLICATE_INDEX` → `duplicate`). Сервис дописывает `meta.historical: true`.

### Docker

```text
antirek/mms3:0.0.90
```

---

## [0.0.89] — 2026-09-30

Инкремент счётчиков сообщений без полного скана (#16074) и HTTP health по C-09 (#16029).

### Изменено

- `message.create` и `message.deleted` меняют `UserStats.totalMessagesCount` и `DialogStats.messageCount` через `$inc`. Перед инкрементом пишется `MessageCountClaim` (`tenantId` + `eventId`): повтор того же события счётчики не двигает. `system.*` входит в счётчик. Горячий путь не вызывает `Message.countDocuments`.
- Полный пересчёт этих полей остаётся в `recalculateUserStats` и `POST /api/init/full-recalculate-stats`.
- `GET /health` больше не отвечает 503 по RabbitMQ и не отдаёт url брокера. Это liveness: всегда 200, `{ "status": "ok", "version" }`. `GET /livez` — тот же ответ.
- `GET /ready` и `GET /readyz`: tenant-api проверяет Mongo (ping, 1 с) и флаг RabbitMQ, 200 или 503. controlo проверяет только Mongo. Эти пути, вместе с `/health` и `/livez`, не пишутся в ApiJournal и описаны в OpenAPI с пустым security.

### Docker

```text
antirek/mms3:0.0.89
```

---

## [0.0.88] — 2026-09-28

counter-worker не пишет повторный `update.dialog`, который уже создаёт update-worker.

### Изменено

- Для `dialog.member.add`, `dialog.member.remove` и `dialog.member.changed` counter-worker больше не вызывает `createDialogMemberUpdate` с тем же ключом. `UserStatsUpdate` остаётся.
- Для `message.create`, смены статуса и `bulk_read` `DialogMemberUpdate` из counter-worker сохраняется: там другой `entityId`.

### Docker

```text
antirek/mms3:0.0.88
```

---

## [0.0.87] — 2026-09-28

Кнопка Controlo удаляет дубликаты `updates`, чтобы можно было собрать уникальный индекс.

### Добавлено

- Init page: «Удалить дубликаты updates». В группе `(tenantId, eventId, userId, updateType, entityId)` остаётся опубликованный документ, иначе самый ранний `createdAt`.
- После очистки один раз создаётся уникальный индекс `tenantId_1_eventId_1_userId_1_updateType_1_entityId_1`.

### Docker

```text
antirek/mms3:0.0.87
```

---

## [0.0.86] — 2026-09-28

Unread без полного скана истории диалога и фоновый markAllRead (#16023). В тот же образ вошли gRPC/AMQP изменения после 0.0.85.

### Изменено

- Горячие события `message.create` / `message.deleted` / `message.status.changed` / `dialog.messages.bulk_read` меняют сохранённый unread без aggregate по всей истории.
- Полный пересчёт — один проход по окну `createdAt` после `lastSeenAt`, без `$lookup` в `messagestatuses`.
- HTTP markAllRead / markPackAllRead ставят `DialogReadTask`; MessageStatus пишет dialog-read-worker (пачка 50, пауза 25 мс). В ответе `processedMessageCount` = 0.
- Первое `updateLastMessageAt` не проставляет `lastSeenAt = now`.
- tenant-api не логирует полный query.

### Улучшено (Users/Dialogs/Members gRPC parity)

- Membership gate: actor must be member for `AddDialogMembers` / `RemoveDialogMember` / `UpdateDialogMeta`
- `GetDialog`: при `user_id` — `member` (unread/activity/joined_at) + `stats` (member/message/topic counts)
- `GetUserDialogs`: `tenant_id`, `created_at`, `members_count`, `stats`, `joined_at`
- `ListDialogMembers`: опциональный `user_id` gate + `members[]` с `joined_at`

### Добавлено (WatchUpdates multiplex)

- Proto / integrator-grpc-server / client-ts: bidi `WatchUpdates` — динамический bind/unbind personal updates на одной AMQP queue
- Active-set filter + ack-кадры (`watch.ack` / `unwatch.ack` / `watch.error`); idle = keep stream
- Docs: corp-chat `MULTIPLEXED_WATCH.md`

### Добавлено (dialog read/meta gRPC)

- app-services / proto / integrator-grpc-server / client: `GetDialog`, `ListDialogMembers`, `UpdateDialogMeta`
- Proto auth comment: credential = `x-api-key`; `x-tenant-id` = scope (без allowlist)

### Добавлено (SubscribeTenantUpdates / watch scopes)

- `SubscribeTenantUpdates(tenant_ids[])` — firehose; пустой список = wildcard all tenants
- AMQP binds: personal / per-tenant / `update.*.*.*.*.*`
- Docs: corp-chat `WATCH_UPDATES.md` (BFF watch/unwatch=cancel + refcount)

### Изменено (AMQP updates: tenant в routing key)

- Routing key: `update.{category}.{tenantId}.{userType}.{userId}.{segment}` (ось = `(tenantId, userId)`)
- SubscribeUpdates / `ensureUserUpdatesQueue`: bind `update.*.{tenantId}.{userType}.{userId}.*`
- Defense-in-depth: drop messages с чужим `tenantId` на consume
- **Breaking** для внешних AMQP-подписчиков со старым bind без `tenantId` — [MIGRATION_UPDATES_TENANT_ROUTING.md](./docs/MIGRATION_UPDATES_TENANT_ROUTING.md)

### Добавлено (gRPC provisioning для local-chat)

- app-services: `upsertUser`, `getUser`, `createDialog`, `findDialogByMeta`, `addDialogMembers`, `removeDialogMemberService`
- Proto / integrator-grpc-server / client: `UpsertUser`, `GetUser`, `CreateDialog`, `FindDialogByMeta`, `AddDialogMembers`, `RemoveDialogMember`
- Dialog meta остаётся opaque: продуктовые конвенции (например 1:1 keys) — на стороне интегратора
- Fix: `GetUserDialogs` отдаёт `meta` как protobuf Struct
- Docs: `./scripts/gen-grpc-docs.sh` → `docs/grpc/` (HTML+MD); CI workflow `grpc-docs.yml`
- Proto comments for Chat3IntegratorService RPCs

### Docker

```text
antirek/mms3:0.0.86
```

---

## [0.0.85] — 2026-09-12

Integrator gRPC API: общий слой `@chat3/app-services`, `integrator-grpc-server` / TS-клиент, REST thin поверх тех же use-case.

### Добавлено

- **`@chat3/app-services`** — доменный use-case слой (auth, typing, status, reaction, soft-delete, sendMessage, markAllRead, list dialogs/messages) для REST и gRPC.
- **`@chat3/integrator-grpc-server`** — gRPC API интегратора (MVP RPC + `SubscribeUpdates` через AMQP), plaintext, `user_id` в теле RPC.
- **`@chat3/integrator-grpc-client-ts`** + **`@chat3/proto`** (`chat3_integrator.proto`).
- Утилиты в shared: `queryParser`, `userDialogMessageFilterUtils`, `dialogMemberActivityUtils`.

### Изменено

- Controllers tenant-api / `apiAuth` тонко делегируют в app-services; HTTP API совместим.
- Docker-образ: сборка и копирование `app-services` и `integrator-grpc-server`.
- Удалён устаревший `alwaysStrict: false` в корневом `tsconfig`.

### Docker

```text
antirek/mms3:0.0.85
```

---

## [0.0.84] — 2026-08-31

Fix Controlo path-gateway на базе `6f03c43` (#15601): SPA base, HTML rewrite, control-api URLs.

### Исправлено

- **Path-gateway Controlo:** router/`CONTROLO_PUBLIC_PATH` в config; `express.static` с `index: false`; rewrite относительных Vite assets; `getControlApiUrl` для events/updates; `controloPublicPath` helper; тесты `publicPath` / `publicPathServe`. FDR-0003.

### Docker

```text
antirek/mms3:0.0.84
```

---

## [0.0.83] — 2026-08-31

Controlo под path-gateway (`CONTROLO_PUBLIC_PATH`, #15601); ESLint: ignore локальных скриптов и чистка unused.

### Добавлено

- **`CONTROLO_PUBLIC_PATH`** — runtime base path для Controlo UI за path-gateway: `normalizePublicPath`, rewrite SPA `index.html`, config.js/Swagger через `CONTROL_APP_URL`, relative Vite base. FDR-0003.

### Изменено

- **ESLint:** ignore `scripts/**` и `*.mjs`; `performance` в globals; убраны unused imports/vars в tenant-api, utils, controlo-ui.

### Docker

```text
antirek/mms3:0.0.83
```

---

## [0.0.82] — 2026-08-25

Редактирование сообщений с историей версий (#15519), модалки в Controlo UI, TTL retention для ApiJournal (#15522).

### Добавлено

- **`PUT /api/messages/:messageId/edit`** — смена content; предыдущий текст в **`MessageVersion`**; на `Message` — `edited` / `editedAt` / `editedBy`.
- **`GET /api/messages/:messageId/versions`** — последние 20 версий.
- **SDK** (`@chat3/tenant-api-client`): helpers edit / versions.
- **Controlo UI:** модалки Править / Удалить (soft-delete) в таблице сообщений User Dialogs.
- **ApiJournal TTL 60 дней** — `expireAt` + Mongo TTL index (`JOURNAL_LOG_TTL_SECONDS`), FDR-0002.

### Docker

```text
antirek/mms3:0.0.82
```

---

## [0.0.81] — 2026-08-24

Soft-delete сообщений (#15507): флаг `deleted`, API, событие `message.deleted`, пересчёт unread без soft-deleted.

### Добавлено

- **`Message.deleted` / `deletedAt` / `deletedBy`** — soft-delete без физического удаления.
- **`PATCH /api/messages/:messageId`** — `{ deleted: boolean, deletedBy? }`; идемпотентно; undelete сбрасывает поля.
- **Событие `message.deleted`** — в enum Event, outbox, update-worker (`MessageUpdate`), counter-worker.
- Soft-deleted **исключаются** из unread (`deleted: { $ne: true }` в A12 / recalculate).
- **SDK:** helper в `@chat3/tenant-api-client`; Controlo UI labels; FDR-0001.
- Тесты: `messageController.patchMessageDeleted`, counter/processUpdateEvent fixtures.

### Docker

```text
antirek/mms3:0.0.81
```

---

## [0.0.80] — 2026-06-18

Pack unread после outbound + `markAllReadForAllUsers`: инвариант P1/P4, fix drift stats (C1), monotonic WS для `UserStatsUpdate`.

### Исправлено

- **C1 — drift stats при mark all read:** `dialog.messages.bulk_read` теперь эмитится не только при `processedCount > 0`, но и когда до операции `UserDialogStats.unreadCount > 0` (сообщения уже помечены read, счётчик в БД «залип»). Затронуты `markDialogMessagesAsReadUntil` и `runDialogReadTask` (`dialogReadTaskUtils.ts`).
- **WS ordering:** stale `UserStatsUpdate` после `message.create` больше не должен «откатывать» бейдж 0→1 после markAllRead — в payload добавлены monotonic-поля; клиенты могут использовать `shouldApplyUserStatsUpdate` из `@chat3/utils`.

### Добавлено

- **`UserStats.statsVersion`** — монотонный счётчик, `$inc` при пересчёте в counter-worker.
- **`shouldApplyUserStatsUpdate(local, incoming)`** в `@chat3/utils` — фильтрация устаревших WS-апдейтов по `statsVersion` / `lastUpdatedAt` / `packs.messages.lastUpdatedAt`.
- В **`UserStatsUpdate`** (`update.user`): поля `user.stats.statsVersion`, `user.stats.lastUpdatedAt`, `user.stats.packs.messages.lastUpdatedAt`.
- **Интеграционные тесты:**
  - P1-I1–I5: inbound dialog A + outbound dialog B + `markAllReadForAllUsers` → pack contact unread = 0 (`markPackAllReadForAllUsers.integration.test.js`);
  - P1-I2: drift stats + markAllRead (`markAllRead.integration.test.js`);
  - P4-I1/I2/R1: markAllRead → `dialog.member.remove` не восстанавливает pack contact unread (`markAllReadThenMemberRemove.integration.test.js`);
  - monotonic UserStatsUpdate (`userStatsUpdateMonotonic.integration.test.js`).
- **Unit-тесты:** `dialogReadTaskUtils.test.js`, `userStatsUpdateMonotonic.test.js`.

### Изменено (контракт / документация)

- **Swagger** `POST /packs/:packId/markAllReadForAllUsers` и `POST /users/:userId/packs/:packId/markAllRead`: явно описаны membership (только member-dialogs), async stats после HTTP 200, `?memberType=user`.
- **`INTEGRATORS_COUNTERS_MIGRATION.md`:** §3.4 mark all read (membership, drift, Q1 partial membership), §5.3 stale UserStatsUpdate.
- **`COUNTERS_EVENTS.md`:** строка `dialog.messages.bulk_read`, примечание к `dialog.member.remove` после markAllRead.

### Для интеграторов (message-server)

| Тема | Действие |
|------|----------|
| Pack unread после outbound | Refetch `GET /users/:userId/packs/:packId` после markAllRead; не полагаться только на WS |
| Stale WS | Применять `shouldApplyUserStatsUpdate` к `UserStatsUpdate` |
| Membership | Operator должен быть member в диалоге с inbound **или** принять partial pack unread |
| `meta.attention` | По-прежнему **не** снимается markAllRead — на стороне приложения (P2) |

Подробнее: [docs/proposal/MESSAGE_SERVER_PACK_CENTRIC_MMS3_GUIDE.md](docs/proposal/MESSAGE_SERVER_PACK_CENTRIC_MMS3_GUIDE.md).

### Docker

```text
antirek/mms3:0.0.80
```

---

## [0.0.79] — 2026-06-06

Кратко (предыдущий релиз):

- Join boundary: unread только для сообщений с `createdAt >= DialogMember.createdAt`.
- `dialog.member.remove`: пересчёт `UserStats` и `UserPackUnreadBySenderType` через counter-worker.
- `GET /api/messages`: слияние фильтров `createdAt` (`$gte` + `$lt`) в queryParser.

---

[0.0.92]: https://github.com/antirek/chat3/compare/3334d0a...546d49d
[0.0.91]: https://github.com/antirek/chat3/compare/d4385f1...3334d0a
[0.0.90]: https://github.com/antirek/chat3/compare/a405c0e...d4385f1
[0.0.89]: https://github.com/antirek/chat3/compare/94fe543...a405c0e
[0.0.88]: https://github.com/antirek/chat3/compare/108349c...94fe543
[0.0.87]: https://github.com/antirek/chat3/compare/15f1969...5c16cb8
[0.0.86]: https://github.com/antirek/chat3/compare/c2bd723...309e0f7
[0.0.85]: https://github.com/antirek/chat3/compare/80076ae...c2bd723
[0.0.84]: https://github.com/antirek/chat3/compare/6818eff...80076ae
[0.0.83]: https://github.com/antirek/chat3/compare/3561ba7...6818eff
[0.0.82]: https://github.com/antirek/chat3/compare/e195759...3561ba7
[0.0.81]: https://github.com/antirek/chat3/compare/bf857d3...e195759
[0.0.80]: https://github.com/antirek/chat3/compare/8eb2024...bf857d3
[0.0.79]: https://github.com/antirek/chat3/commit/8eb20240f32b4353685ebdc07bc108ad3be6db06
