# EvalForgeAI — Commercial Architecture & Coding Standards

## Project Overview
EvalForgeAI is a B2B commercial platform for LLM evaluation, RAG quality analytics, agent diagnostics, and statistical intelligence. All new code and refactoring must adhere to multi-tenant enterprise SaaS standards.

## Core Commercial & Architectural Rules

### 1. Strict Multi-Tenancy & RBAC
- Every database table, dataset, evaluation run, trace, and API key MUST be scoped to an `organization_id` (tenant).
- Never query or mutate evaluation records without verifying `organization_id` ownership from the authenticated session or API key.
- Enforce Role-Based Access Control (`admin`, `developer`, `annotator`, `viewer`) on all backend endpoints and frontend route guards.

### 2. API-First & CI/CD Compatibility
- Expose all evaluation triggers, dataset uploads, and result queries via versioned REST endpoints (`/api/v1/...`) using strict request/response schemas (e.g., Pydantic for Python / Zod for TypeScript).
- Support programmatic authentication via hashed organization API keys (`Authorization: Bearer ef_live_...`) in addition to user session tokens.
- Return standardized exit-code-friendly summary payloads (pass/fail thresholds, regression deltas) so evaluations can block CI/CD pipelines.

### 3. Asynchronous Batch Execution
- Never run batch LLM-as-a-judge or RAG evaluations synchronously inside HTTP request handlers.
- Dispatch evaluation jobs to a background worker queue with job status tracking (`queued`, `running`, `completed`, `failed`), progress percentages, and per-item retry logic with exponential backoff for LLM rate limits.

### 4. Enterprise Security & Data Privacy
- Never log raw user prompts, RAG context documents, or LLM API keys in plaintext application logs.
- Implement a PII redaction middleware/utility before sending evaluation payloads to external LLM judge providers.
- Store customer-provided LLM provider keys encrypted at rest.

### 5. Usage Metering & Billing Hooks
- Emit a structured usage event (`organization_id`, `eval_run_id`, `metric_count`, `tokens_used`, `timestamp`) upon completion of every evaluation job to support quota enforcement and metered billing.
- Check organization plan limits before queuing new evaluation runs and return HTTP `402 Payment Required` or `429 Too Many Requests` with clear upgrade metadata when exceeded.

### 6. Human-in-the-Loop (HITL) Auditability
- Every automated evaluation result schema must support human overrides (`human_score`, `human_notes`, `reviewed_by`, `reviewed_at`) alongside automated judge scores so domain experts can audit and export compliance reports.

## Code Quality & Testing
- Use strict static typing across both backend (Python type hints) and frontend (TypeScript strict mode, no `any`).
- Every new API endpoint or tenant-isolation rule must include unit/integration tests verifying that Tenant A cannot access Tenant B's data.
