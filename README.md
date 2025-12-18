# Architectural Analysis: BFF Layer Evolution (Next.js → NestJS)

* **Author:** Ruslan Novikov (Tech Lead / Solution Architect)
* **Date:** December 18, 2025
* **Project:** `hyper-builder`
* **Status:** Analysis & Roadmap
* **Objective:** Assess the feasibility and necessity of migrating the Backend-for-Frontend (BFF) layer from Next.js API Routes to NestJS.

---

## 1. Executive Summary

**Verdict:** Migration to NestJS is architecturally sound and recommended for the long term, but should follow a **Strangler Fig Pattern** approach. Immediate "Big Bang" migration is not required.

The current architecture is superior to a standard Next.js project (separation of concerns exists), but scalability is hitting a ceiling due to complex data mapping logic leaking into the frontend domain.

**Recommendation:**

1. **Immediate Action:** Refactor the current Next.js codebase to strictly separate mapping logic from UI schemas.
2. **Long-term Strategy:** Introduce NestJS for complex domains (like Catalog/DataSource) when the team is ready.

---

## 2. Current State Audit

I conducted a deep dive into the `services/builder` codebase. Here is the assessment of the current Next.js implementation.

### 2.1. Strengths (The Good)

Surprisingly, the project avoids many common Next.js pitfalls:

* **Middleware Composition:** The usage of `flowRight([withCatcher, withContext, withAuth])` demonstrates a clean, functional approach to cross-cutting concerns.
* **Layer Separation:** There is a distinct effort to separate `Controllers`, `Services`, and `Utils`.
* **Type Safety:** TypeScript is used effectively across the board.
* **Caching:** The `withCache` HOF with TTL and deduplication is well-implemented.

### 2.2. Critical Issues (The Bad)

The primary architectural violation is the leakage of business logic into the Frontend layer and the lack of a proper Dependency Injection (DI) system.

| Issue | Location | Impact |
| --- | --- | --- |
| **Mapping Logic in UI** | `Catalog.schema.ts`, `JobLister.schema.ts` | Backend API routes import logic from `frontend/components`. **Circular Dependency Risk.** |
| **Fat Frontend** | `useBuilder.ts` (250+ lines) | Heavy business logic (block cloning, positioning) resides in React hooks. |
| **N+1 Requests** | Page Load | Loading a page requires 3 separate round-trips (`data`, `settings`, `articles`). |
| **Inline Logic** | `/api/catalog/index.ts` | Query parsing and mapping happen directly in the route handler. |
| **Hardcoded Config** | `ALLOWED_CATALOG_DEFINITIONS` | Lack of configuration management. |

### 2.3. The "Spaghetti" Root Cause

The most significant violation is illustrated below. The API layer depends on the View layer:

```typescript
// ❌ BAD: services/builder/src/pages/api/catalog/index.ts
import { mapCatalogItem } from '../../../frontend/components/blocks/Catalog/Catalog.schema';

```

---

## 3. Solution Analysis: Next.js vs. NestJS

### Option A: Refactoring within Next.js

* **Pros:** No infrastructure changes, team is already familiar with the stack, faster immediate results.
* **Cons:** Next.js does not provide a DI container "out of the box." Testing API routes remains difficult. Modularity depends entirely on developer discipline.

### Option B: Migration to NestJS

* **Pros:**
* **Strict Structure:** Modules, Controllers, and Services are enforced.
* **Dependency Injection:** Solves the spaghetti code issue by decoupling services.
* **Testability:** Unit testing complex logic (like the Portal mapper) becomes trivial with mocked dependencies.
* **DTOs & Validation:** `class-validator` ensures data integrity before it hits business logic.


* **Cons:** Learning curve, setup time, code duplication during the transition.

---

## 4. Architectural Recommendation: The "Strangler Fig" Pattern

As a Solution Architect, I advise against a complete rewrite. Instead, I propose a **Progressive Migration Strategy**. We will "strangle" the legacy logic by gradually moving complex domains to a new structure.

### Phase 1: Preparation (Immediate - In Next.js)

*Goal: Stop the bleeding and fix architectural violations without changing the stack.*

1. **Extract Mappers:** Move all mapping logic from `frontend/components` to `backend/mappers`.
2. **Shared Types:** Create a `packages/shared-types` library to decouple Frontend and Backend type definitions.
3. **Aggregation:** Implement a `GET /api/pages/:id/full` endpoint in Next.js to reduce N+1 fetches.

### Phase 2: Initialization (Future)

*Goal: Introduce NestJS infrastructure alongside the existing app.*

1. Initialize a NestJS service (`services/api`) in the existing Monorepo.
2. Set up the "Anti-Corruption Layer" (ACL) to handle communication with the external "Portal" service.

### Phase 3: Migration (The "Pain" Points)

*Goal: Move the most complex logic first.*

Priority order for migration:

1. **Catalog API:** The most complex module (filters, aggregations, heavy mapping). Perfect candidate for NestJS.
2. **DataSource API:** Complex dynamic field mapping.
3. **Page Management:** CRUD operations.

---

## 5. Technical Implementation Plan (Draft)

When we move to NestJS, the structure for the **Catalog Module** will look like this, leveraging the **Strategy Pattern** for the DataSource mappings:

```typescript
// services/api/src/modules/catalog/catalog.service.ts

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

    // 1. Get raw data from Portal (Infrastructure Layer)
    const rawItems = await this.catalogRepo.search(query);

    // 2. Map data using pure Domain Logic
    const mappedItems = rawItems.map(item =>
      this.catalogMapper.toDto(item, query.language)
    );

    await this.cache.set(cacheKey, mappedItems, { ttl: 7200 });
    return { items: mappedItems, total: rawItems.total };
  }
}

```

---

## 6. Timeline & Roadmap

Since we are prioritizing feature velocity, we will adopt a **50/50 approach**: 50% feature work, 50% refactoring.

| Week | Phase | Focus |
| --- | --- | --- |
| **1-2** | **Cleanup** | Refactor `Catalog.schema.ts` and `JobLister.schema.ts`. Move mappers to `/backend`. |
| **3-4** | **Optimization** | Create Shared Types package. Implement Aggregation Endpoints in Next.js. |
| **TBD** | **Init NestJS** | *On hold until Phase 1 & 2 are complete.* |

---

## 7. Conclusion

**Migration to NestJS is the correct architectural choice for the future**, but it is not an emergency.

The current bottleneck is not the framework (Next.js), but the code organization. By treating the Next.js API routes as a strict Backend layer (introducing Mappers, DTOs, and proper Service layers now), we can achieve 80% of the benefits immediately. We will migrate to NestJS when the complexity of the "Portal" integration outweighs the maintenance cost of a separate service.

---

*Document prepared by **Ruslan Novikov**.*
