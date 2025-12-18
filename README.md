# Анализ архитектуры BFF: Next.js → NestJS

> **Документ подготовлен:** 2025-12-18
> **Проект:** hyper-builder
> **Цель:** Оценка целесообразности миграции BFF слоя с Next.js на NestJS

---

## Рекомендации Solution Architect 

### Проблемы текущей архитектуры (по мнению SA):

1. **Next.js провоцирует смешивание слоёв** — в сложных проектах бизнес-логика "растекается" по API routes
2. **Отсутствие структуры** — нет OOP, DI, модульной системы
3. **Спагетти-код** — особенно в маппинге данных для DataSource
4. **Сложность тестирования** — логика размазана по разным слоям

### Предложение SA:

> "Переход на NestJS даст структуру (OOP, DI, Modules), которая убьёт спагетти-код. Позволит элегантно реализовать паттерны маппинга (Strategy/Factory) для DataSource. Упростит тестирование сложной логики."

### План миграции от SA (Strangler Pattern):

1. **Инициализация** — поднять NestJS рядом с Next.js (в монорепозитории с Nx/Turborepo)
2. **Shared Logic** — вынести типы и интерфейсы в общую библиотеку
3. **Вынос "боли"** — начать с самой запутанной части (например, каталог машин)
4. **Проксирование** — Next.js API routes проксируют запросы в NestJS
5. **Постепенный переход** — по одной сущности переносить логику
6. **Финал** — Next.js остаётся только для Frontend (SSR), API routes удаляются

### Целевая архитектура по SA:

```
Frontend (Next.js): Только View. "Глупый и быстрый".
Backend (NestJS): Мозг системы. Маппинг, валидация, интеграция с Порталом.
```

---

## Executive Summary

**Вердикт: Миграция на NestJS рекомендуется, но поэтапно (Strangler Pattern).**

- Текущая архитектура лучше типичного Next.js проекта — есть разделение слоёв
- Критическая проблема: mapping логика находится в frontend схемах блоков
- NestJS даст DI, модульность и лучшую тестируемость
- Рекомендуемый подход: начать с подготовки в Next.js, затем постепенная миграция

---

## Резюме моего мнения

**Вердикт: Solution Architect прав, но с оговорками.**

Миграция на NestJS обоснована, но не срочна. Текущая архитектура лучше, чем типичный "спагетти-код" Next.js проекта — у вас уже есть separation of concerns. Однако масштабирование упирается в потолок возможностей Next.js API routes.

---

## Текущее состояние проекта

### Сильные стороны (неожиданно хорошо):

1. **Middleware Composition** — `flowRight([withCatcher, withContext, withAuth])` — чистый паттерн
2. **Разделение слоёв** — Controllers / Services / Utils чётко разграничены
3. **Централизованная обработка ошибок** — `HttpBaseError` иерархия
4. **Кэширование** — `withCache` с TTL и дедупликацией
5. **Type Safety** — хорошее использование TypeScript

### Критические проблемы:

| Проблема | Файл | Влияние |
|----------|------|---------|
| **Mapping логика в frontend** | `Catalog.schema.ts`, `JobLister.schema.ts` | API routes импортируют из frontend слоя |
| **Frontend делает слишком много** | `useBuilder.ts` (250+ строк) | Бизнес-логика в UI |
| **N+1 запросов** | Page load = 3 отдельных запроса | Latency, сложность |
| **Инлайн логика в API routes** | `/api/catalog/index.ts` | Query parsing, mapping в handler |
| **Hardcoded definitions** | `ALLOWED_CATALOG_DEFINITIONS` | Нет конфигурации |
| **Отсутствие тестов API** | Тесты только для utils | Нет интеграционных тестов |

### Архитектурные нарушения:

```
/pages/api/catalog/index.ts
  ↓
import { mapCatalogItem } from '../../../frontend/components/blocks/Catalog/Catalog.schema'
```

API route импортирует из `frontend/components/blocks/` — это circular dependency waiting to happen.

---

## Сравнение: Остаться на Next.js vs Перейти на NestJS

### Вариант 1: Рефакторинг в Next.js

**Что можно сделать:**
- Вынести mapping в `/backend/mappers/`
- Создать `/backend/domain/` для бизнес-логики
- Добавить агрегирующие endpoints (page/full)
- Внедрить Jest integration tests

**Плюсы:**
- Нет миграционных рисков
- Команда уже знает Next.js
- Быстрее в краткосрочной перспективе

**Минусы:**
- Next.js не предоставляет DI container из коробки
- Нет модульной системы — всё плоское
- Тестирование API routes неудобно
- При росте команды — конфликты в общих файлах

### Вариант 2: Миграция на NestJS (Strangler Pattern)

**Что даёт NestJS:**
- **DI контейнер** — чистое внедрение зависимостей
- **Модули** — изоляция доменов (CatalogModule, JobModule, PageModule)
- **Guards/Interceptors** — middleware на стероидах
- **Testing utilities** — `@nestjs/testing` с моками
- **OpenAPI/Swagger** — автогенерация документации
- **Validation Pipes** — class-validator вместо Joi

**Плюсы:**
- Масштабируемая архитектура
- Лучше тестируемость
- Принудительная структура (команда не может нарушить)
- Enterprise-grade паттерны

**Минусы:**
- Время на миграцию
- Обучение команды
- Дублирование кода в переходный период
- Риск "переусложнения" простых вещей

---

## Моя рекомендация

### Стратегия: "Progressive NestJS Migration"

**Не** переписывайте всё. **Не** делайте big bang. Вместо этого:

### Фаза 1: Подготовка (2-4 недели)

1. **Вынести mapping из frontend в backend**
   ```
   /backend/mappers/catalog.mapper.ts
   /backend/mappers/job.mapper.ts
   /backend/mappers/common.mapper.ts
   ```

2. **Создать shared types библиотеку**
   ```
   /packages/shared-types/
     src/
       catalog.types.ts
       job.types.ts
       page.types.ts
   ```

3. **Добавить агрегирующие endpoints в Next.js**
   - `GET /api/pages/:id/full` — одним запросом вместо трёх

### Фаза 2: Инициализация NestJS (1-2 недели)

```
/services/api/  (новый NestJS сервис)
  src/
    modules/
      catalog/
      jobs/
      pages/
    common/
      mappers/
      guards/
      interceptors/
```

- Используйте тот же monorepo (Yarn Workspaces уже есть)
- NestJS будет отдельным сервисом рядом с `services/builder`

### Фаза 3: Миграция "боли" (постепенно)

**Приоритет миграции по сложности:**

1. **Catalog API** — самый запутанный, 549 строк в `catalog.ts`
   - Агрегации, фильтры, маппинг — идеально для Strategy pattern

2. **Job List API** — аналогично Catalog

3. **DataSource API** — сложная логика с QUERY/PROPERTY patterns

4. **Page Management** — CRUD, но с permissions и merge logic

### Фаза 4: Проксирование

В Next.js API routes заменяем логику на proxy:

```typescript
// /pages/api/catalog/index.ts (было 100+ строк)
export default async function handler(req, res) {
  const response = await fetch(`${NEST_API_URL}/catalog`, {
    method: req.method,
    headers: req.headers,
    body: req.body,
  });
  return res.status(response.status).json(await response.json());
}
```

### Фаза 5: Финал

- Next.js остаётся только для SSR/SSG
- API routes удаляются
- Frontend → NestJS напрямую

---

## Критические файлы для миграции

| Файл | Строк | Приоритет | Причина |
|------|-------|-----------|---------|
| `backend/utils/catalog.ts` | 549 | HIGH | Монолит с агрегациями |
| `frontend/components/utils/common.ts` | 475 | HIGH | mapItemData — core mapping |
| `Catalog.schema.ts` | 830 | HIGH | Mapping в неправильном месте |
| `JobLister.schema.ts` | 780 | HIGH | Mapping в неправильном месте |
| `backend/services/portal.ts` | 200+ | MEDIUM | Repository pattern needed |
| `hooks/builder/useBuilder.ts` | 250+ | MEDIUM | Бизнес-логика в frontend |

---

## Что НЕ переносить в NestJS

1. **SSR/SSG логика** — оставить в Next.js
2. **Простые CRUD endpoints** — если работают, не трогать
3. **Auth flows** — если используете NextAuth, оставить
4. **Static file serving** — Next.js справляется лучше

---

## Технический план миграции Catalog Module

### NestJS структура:

```
/services/api/src/modules/catalog/
├── catalog.module.ts
├── catalog.controller.ts
├── catalog.service.ts
├── catalog.repository.ts
├── mappers/
│   ├── catalog-item.mapper.ts
│   └── aggregation.mapper.ts
├── dto/
│   ├── catalog-query.dto.ts
│   └── catalog-response.dto.ts
├── interfaces/
│   └── catalog-item.interface.ts
└── __tests__/
    ├── catalog.service.spec.ts
    └── catalog.controller.spec.ts
```

### Пример Service:

```typescript
@Injectable()
export class CatalogService {
  constructor(
    private readonly catalogRepo: CatalogRepository,
    private readonly catalogMapper: CatalogItemMapper,
    @Inject('CACHE_MANAGER') private cache: Cache,
  ) {}

  async getCatalog(query: CatalogQueryDto): Promise<CatalogResponseDto> {
    const cacheKey = this.buildCacheKey(query);
    const cached = await this.cache.get(cacheKey);
    if (cached) return cached;

    const rawItems = await this.catalogRepo.search(query);
    const mappedItems = rawItems.map(item =>
      this.catalogMapper.toDto(item, query.language)
    );

    await this.cache.set(cacheKey, mappedItems, { ttl: 7200 });
    return { items: mappedItems, total: rawItems.total };
  }
}
```

---

## Ответ на аргументы Solution Architect

> "Next.js провоцирует смешивание слоёв"

**Частично согласен.** Но в вашем проекте уже есть хорошее разделение. Проблема не в Next.js, а в том, что mapping логика оказалась в schema файлах блоков.

> "NestJS даст OOP, DI, Modules"

**Согласен.** DI — главное преимущество. Модульность поможет при росте команды.

> "Strangler Pattern — правильный подход"

**Полностью согласен.** Big bang rewrite = самоубийство. Только постепенная миграция.

> "Frontend должен стать глупым и быстрым"

**Согласен частично.** `useBuilder.ts` действительно перегружен. Но полностью "глупый" frontend — это миф. React Query, оптимистичные обновления, локальный state — это нормально.

---

## Рекомендуемый Timeline

| Неделя | Задача |
|--------|--------|
| 1-2 | Audit и документирование текущего API |
| 3-4 | Вынос mapping в `/backend/mappers/` |
| 5-6 | Создание shared-types пакета |
| 7-8 | Инициализация NestJS сервиса |
| 9-12 | Миграция Catalog Module |
| 13-16 | Миграция Job Module |
| 17+ | Постепенная миграция остального |

---

## Контекст проекта (из ответов)

- **Deployment:** Docker Compose
- **Опыт команды с NestJS:** Только изучали (pet-проекты, курсы)
- **Приоритет бизнеса:** Баланс 50/50 (фичи + рефакторинг)

### Корректировка плана с учётом контекста:

**Docker Compose упрощает миграцию:**
- NestJS сервис добавляется как ещё один контейнер
- Общий network между Next.js и NestJS
- Простое проксирование через внутренний DNS

**Отсутствие production опыта с NestJS:**
- Заложить время на обучение (+ 2-3 недели)
- Начать с простого модуля (не Catalog!)
- Рекомендую начать с Pages CRUD — понятная логика, уже хорошо структурирована

**Баланс 50/50:**
- Идеально для Strangler Pattern
- Каждую неделю: 2-3 дня фичи, 2 дня миграция
- Первые 4 недели: подготовка в Next.js (без NestJS) — это не блокирует фичи

---

## Пересмотренный Timeline

| Неделя | Задача | % времени |
|--------|--------|-----------|
| 1-2 | Вынос mapping в `/backend/mappers/` | 40% |
| 3-4 | Создание shared-types пакета + агрегирующие endpoints | 50% |
| 5-6 | **Обучение NestJS** + инициализация сервиса | 60% |
| 7-8 | Миграция Pages Module (простой CRUD) | 50% |
| 9-12 | Миграция Catalog Module | 50% |
| 13+ | Постепенная миграция остального | 40% |

---

## Заключение

**Да, миграция на NestJS оправдана**, но:
- Не срочно (проект работает)
- Только Strangler Pattern
- Начать с самой "больной" части (Catalog)
- Фиксить mapping location можно уже сейчас в Next.js

**Главный риск:** Начать миграцию и бросить на полпути. Лучше не начинать, чем получить два полуработающих BFF.

---

## Приложение A: Детальный анализ текущей архитектуры

### Структура Backend слоя

```
services/builder/src/
├── pages/api/                           # HTTP Endpoints (Next.js API routes)
│   ├── catalog/index.ts                # Catalog с маппингом (ПРОБЛЕМА: импорт из frontend)
│   ├── job-list/index.ts               # Jobs с маппингом (ПРОБЛЕМА: импорт из frontend)
│   ├── pages/index.ts                  # Page CRUD
│   ├── pages/[pageId]/
│   │   ├── index.ts
│   │   ├── settings.ts
│   │   └── articles.ts
│   ├── blocks/index.ts                 # Block CRUD
│   ├── locations/index.ts              # Location retrieval
│   └── public/search/index.ts          # Public search
│
├── backend/
│   ├── controllers/                     # Бизнес-логика (хорошо!)
│   │   ├── pages.ts                    # addNewPage, updatePage, deletePage
│   │   ├── blocks.ts                   # addOrUpdateBlock с Joi validation
│   │   ├── articles.ts
│   │   └── auth/
│   │
│   ├── services/                        # Portal SDK wrappers
│   │   ├── portal.ts                   # getDefinition, getItems, searchItems, createItem
│   │   └── auth.ts
│   │
│   ├── utils/                           # Cached data retrieval (хорошо!)
│   │   ├── api.ts                      # retrieveDefinition, retrieveItems с withCache
│   │   ├── catalog.ts                  # getCatalog, getJobList (549 строк!)
│   │   └── common.ts
│   │
│   ├── helpers/                         # Middleware HOF pattern (хорошо!)
│   │   ├── withAuth.ts                 # JWT авторизация
│   │   ├── withContext.ts              # Request context
│   │   ├── withCatcher.ts              # Error handling
│   │   └── withCache.ts                # TTL кэширование
│   │
│   ├── lib/ctx.ts                      # Global request context
│   │
│   └── errors/                          # Custom HTTP errors (хорошо!)
│       └── HttpBaseError.ts            # HttpNotFoundError, HttpForbiddenError, etc.
```

### Middleware Pattern (flowRight)

**Файл:** `services/builder/src/pages/api/pages/index.ts`

```typescript
import flowRight from 'lodash-es/flowRight';
import withCatcher from '../../../backend/helpers/withCatcher';
import withContext from '../../../backend/helpers/withContext';
import withAuth from '../../../backend/helpers/withAuth';

export default flowRight([withCatcher, withContext, withAuth])(handler);
```

Этот паттерн хорошо работает, но NestJS Guards/Interceptors будут элегантнее.

### Проблемное место: Mapping в Frontend

**Текущий код (ПЛОХО):**

```typescript
// services/builder/src/pages/api/catalog/index.ts
import { mapCatalogItem, catalogItemMapping } from
  '../../../frontend/components/blocks/Catalog/Catalog.schema';
```

**Должно быть:**

```typescript
// services/builder/src/pages/api/catalog/index.ts
import { mapCatalogItem, catalogItemMapping } from
  '../../../backend/mappers/catalog.mapper';
```

### Файлы для немедленного рефакторинга

| Файл | Проблема | Решение |
|------|----------|---------|
| `frontend/components/blocks/Catalog/Catalog.schema.ts` | Содержит `mapCatalogItem()`, `catalogItemMapping` | Перенести в `backend/mappers/catalog.mapper.ts` |
| `frontend/components/blocks/JobLister/JobLister.schema.ts` | Содержит `mapJobItem()`, `TMappedJobItem` | Перенести в `backend/mappers/job.mapper.ts` |
| `frontend/components/utils/common.ts` | Содержит `mapItemData()` - core mapping | Перенести в `backend/mappers/common.mapper.ts` |
| `pages/api/catalog/index.ts` | Импортирует из frontend | Обновить импорты |
| `pages/api/job-list/index.ts` | Импортирует из frontend | Обновить импорты |

---

## Приложение B: Admin Panel (Builder) Analysis

### Frontend делает слишком много работы

**Файл:** `services/builder/src/frontend/hooks/builder/useBuilder.ts` (250+ строк)

Содержит:
- Block insertion logic
- Block cloning with property mapping
- Block sorting and moving
- Active blocks synchronization

Это должно быть на backend:
- POST `/api/pages/:id/blocks/:blockId/insert?position=after&referenceId=x`
- Backend handles position calculation
- Returns updated block list

### N+1 Problem

**Текущий flow загрузки страницы:**
```
GET /api/pages/:id          → page data
GET /api/pages/:id/settings → settings + dataSources
GET /api/pages/:id/articles → articles
```

**Должно быть:**
```
GET /api/pages/:id/full → { page, settings, articles, permissions }
```

### Property Transformations

**Файл:** `frontend/hooks/builder/useBlockUpdate.tsx`

```typescript
// Frontend добавляет rowId, columnId для UI
// Потом stripпает их перед отправкой на сервер
transformBlockToServer() - removes UI artifacts
  - Omits 'entityId', 'customData'
  - Strips row/column IDs
```

Это антипаттерн. Backend должен возвращать готовые к использованию данные.

---

## Приложение C: Shared Infrastructure

### Dependencies

```json
{
  "react": "18.3.1",
  "next": "13.5.3",
  "zustand": "5.0.3",
  "@tanstack/react-query": "5.8.7",
  "swr": "2.2.5",
  "joi": "17.13.3",
  "@hypercharge/portal-lambda-sdk": "enterprise CMS SDK"
}
```

### Monorepo Structure

```
hyper-builder/
├── packages/           # Shared packages (место для shared-types)
├── services/
│   ├── builder/       # Next.js app (текущий BFF)
│   └── worker/        # Background worker
└── utils/             # Shared utilities
```

Yarn Workspaces уже настроены — NestJS сервис можно добавить в `services/api/`.


