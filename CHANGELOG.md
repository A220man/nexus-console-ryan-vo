# Changelog

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.1 — work-in-progress checkpoint

### Fixed
- Fixed `update_contact` endpoint to check for duplicate emails before updating, consistent with `update_company` endpoint behavior. Now raises HTTP 422 with detail "Contact with this email already exists" when updating a contact's email to one that is already in use.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.1 — work-in-progress checkpoint

### Fixed
- Fixed `update_company` endpoint to check for duplicate domains before updating, consistent with `create_company` endpoint behavior. Now raises HTTP 422 with detail "Company with this domain already exists" when updating a company's domain to one that is already in use.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

### Added
- AI enrichment engine with deterministic offline provider for contacts and companies
- LLM enrichment provider framework (OpenAI-compatible, Anthropic, Gemini)
- Enrichment job queue with status tracking (pending, running, completed, failed)
- REST API endpoints for enrichment jobs (create, bulk create, list, get, run, apply, preview)
- Comprehensive test suite for enrichment (10 tests passing)

### Fixed
- Fixed `test_preview_enrichment_company` - offline provider now always infers name/domain from domain field
- Offline enrichment returns inferred suggestions regardless of input data completeness

### Known Issues
- Test isolation issues in contact/company/opportunity tests (database not cleaned between tests)
- Pydantic Url type serialization warnings
- SQLAlchemy connection pool warnings

Partial code published for continued development. Known issues: STATUS.md.
## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

### Added
- Core domain models: Contact, Company, Opportunity with full relationships
- Pydantic schemas for all entities (create, update, response, list with pagination)
- CRUD API endpoints for contacts, companies, opportunities with filtering and search
- Async SQLAlchemy 2.0 database configuration with connection pooling
- Alembic migration setup with offline mode support (SQLite for generation)
- Database indexes for common query patterns

### Changed
- Backend app structure: added models/, schemas/, api/ modules
- Updated main.py to include new API routers

### Fixed
- Alembic env.py: offline mode uses SQLite URL to avoid requiring live PostgreSQL

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-10-21

### Added
- FastAPI backend with health check endpoint (`/api/health`)
- React + TypeScript + Vite frontend with health status display
- Dockerfiles for backend and frontend with non-root users
- docker-compose.yml with PostgreSQL, backend, and frontend services
- .env.example with all configuration options
- Backend tests for health endpoints (pytest + httpx)
- Frontend tests for HealthStatus component (vitest + testing-library)
- README with architecture diagram, quick start, and API reference
- MIT License with author attribution

### Infrastructure
- PostgreSQL 16 with health checks
- Nginx reverse proxy for frontend with API proxying
- Health checks on all services
- Development ports bound to 127.0.0.1
