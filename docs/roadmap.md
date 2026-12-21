# Development Roadmap

Post-`1.0.0` implementation plan for `library-management-api`, ordered by actual codebase dependencies so foundational cleanup, tests, and schema refactors land before new endpoints, security, and API documentation.

> **Baseline:** Tagged `1.0.0` on Java 25 / Spring Boot 4.1.1, then upgraded to Spring Boot 4.2.1.

---

## Phase 0 — Baseline, Safety Net & Automation

Establish an up-to-date, clean, and automatically tested foundation before changing domain models or adding new features.

- [x] **Upgrade Spring Boot `4.1.1 → 4.2.1`** — Bring dependencies, security fixes, and Spring Data MongoDB up to date before adding tests, Spring Security, and OpenAPI.
- [ ] **#17 — Logging and code cleanup** — Replace `System.out.println` in `LoanService` with SLF4J logging, remove unused imports across DTOs/models/services (retaining `UserDTO`, which is extended by `CustomerDTO` and `EmployeeDTO`), and remove commented-out legacy `Map`-based PATCH code.
- [ ] **#25 — Add unit test coverage (base suite)** — Introduce JUnit 5 + Mockito unit tests covering core services and domain logic (`./mvnw test` with no live MongoDB dependency) so business logic changes are fast to verify.
- [ ] **#27 — Add API and MongoDB integration tests with Testcontainers** — Spin up a real MongoDB container via `@ServiceConnection` to verify HTTP endpoints, validation, `GlobalExceptionHandler`, unique indexes, polymorphic `Book` serialization, and MongoDB queries end-to-end.
- [ ] **#28 — Set up GitHub Actions CI workflow** — Automatically compile and run unit + Testcontainers tests on every push to `main` and pull request, and add a CI status badge to `README.md`.

---

## Phase 1 — Data Model Fixes & Structural Refactors

Resolve date handling and document relationships before introducing new search queries, mappers, or endpoints that depend on them.

- [ ] **#21 — Fix date timezone handling** — Resolve the `LocalDate` UTC timezone offset mismatch between the API and MongoDB.
- [ ] **#20 — Refactor Employee–Section relationship** — Replace free-text `Employee.section` with `sectionId` referencing `Section`, remove `Section.employeeIds`, and add `EmployeeRepository.findBySectionId`. *(Unblocks #18.)*
- [ ] **#18 — Fix `SectionService` empty list validation** — Allow `[]` on `PATCH` to intentionally clear `bookIds` while keeping `null` as "no change". *(Follows #20.)*
- [ ] **#7 — Customer and employee deletion safety / deactivation** — Decide between blocking deletion when loan history exists vs. soft delete via an `active` flag, and enforce it consistently before adding search queries and authentication.

---

## Phase 2 — Domain Business Rules

Harden validation, immutability, and deletion invariants across core entities.

- [ ] **#4 — Protect immutable book fields and lock updates while on loan** — Prevent modifying `isbn` or `type` on `PUT`/`PATCH`, reject mismatched book DTO subtypes on `PATCH`, and align the on-loan update guard with the multi-copy inventory model (`totalCopies` / `availableCopies`).
- [ ] **#5 — Safe book deletion** — Guard against deleting books with active loans (block when all copies are on loan; handle partial copies safely) and remove deleted book IDs from any referencing `Section.bookIds`.
- [ ] **#6 — Protect immutable customer and employee fields** — Prevent modifying `customerId` and `gender` on customers and `employeeId` on employees. *(Defer the `ADMIN`-only role-change restriction to Phase 4 once authentication exists.)*

---

## Phase 3 — Search Queries, Real-World Identifiers & Mappers

Make the API ergonomic for real library workflows and cleanly separate DTO conversion from service business logic.

- [ ] **#16 — Add custom search queries to repositories** — Add query methods and `GET` endpoints across `LoanRepository` (`findByCustomerId`, `findByBookId`, `findByReturnedFalse`), `BookRepository` (`findByAvailableTrue`), `CustomerRepository` (`findByCustomerId`), and `SectionRepository`.
- [ ] **#11 — Add ISBN-based book operations** — Add `BookRepository.findByIsbn` and `/books/isbn/{isbn}` (`GET`, `PUT`, `PATCH`, `DELETE`) endpoints inheriting the rules from #4 and #5. *(Unblocks #12.)*
- [ ] **#12 — Loan creation by ISBN and `customerId`** — Accept human-readable `isbn` and `customerId` (`CUST0001`) when creating loans while resolving and storing internal MongoDB IDs. *(Depends on #11 and #16.)*
- [ ] **#19 — Add mapper layer for DTO-to-model conversion** — Introduce dedicated mappers (`BookMapper`, `CustomerMapper`, `EmployeeMapper`, `LoanMapper`, `SectionMapper`) once domain models and DTOs have stabilized.

---

## Phase 4 — Security & Authorization

Lock down the API with stateless authentication first, then enforce role-based permissions.

- [ ] **#24 — Add authentication to secure API endpoints** — Add Spring Security, BCrypt password hashing on the `User` hierarchy, `POST /auth/login` issuing signed JWTs, and consistent `401`/`403` handling via `GlobalExceptionHandler`. *(Unblocks #8 and the role-change guard in #6.)*
- [ ] **#8 — Wire up role-based access control** — Finalize and enforce `ADMIN`, `LIBRARIAN`, and `ASSISTANT` permissions across endpoints/services (including the `ADMIN`-only employee role-change rule from #6).

---

## Phase 5 — API Documentation, Packaging & Final Polish

Document the complete, secured API surface, containerize the stack, and polish the repository entry point.

- [ ] **#15 — Add Swagger/OpenAPI documentation** — Add a Spring Boot 4–compatible `springdoc-openapi-starter-webmvc-ui`, configure JWT bearer auth in Swagger UI, permit `/swagger-ui/**` and `/v3/api-docs/**` in `SecurityFilterChain`, add `@Operation`/`@ApiResponse` annotations where needed, and verify `/swagger-ui.html`.
- [ ] **#29 — Dockerize the API with `Dockerfile` and `docker-compose`** — Add a multi-stage Java 25 `Dockerfile` and `docker-compose.yml` (API + MongoDB + externalized environment variables) so `docker compose up` starts the full stack.
- [ ] **#30 — Overhaul `README.md` with setup guide, design decisions, and Swagger screenshot** — Polish the project overview, local & Docker run instructions, testing instructions, architecture/design decisions, CI status badge, and embedded Swagger UI screenshot.
