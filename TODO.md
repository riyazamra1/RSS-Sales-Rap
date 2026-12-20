# RSS Sales Manager — Implementation Roadmap
This roadmap tracks REQUIREMENTS.md. Do not mark tasks complete based only on a successful build or deployment.

## P0 — Authentication and production reliability
- [ ] Verify Forgot password opens inline email panel on sales-rep and admin login screens.
- [ ] Verify panel, email field and submit control work after hydration.
- [ ] Verify Supabase reset request, production redirect and actual email delivery.
- [ ] Verify reset link opens /SalesManager/reset-password, updates password and permits sign-in.
- [ ] Investigate any remaining login, signup or submit page-refresh behavior.
- [ ] Verify production assets, deep links and server functions under /SalesManager/.
- [ ] Add automated tests for login, admin login, signup and password recovery where supported.

## P1 — Durable sales orders
- [ ] Design production order schema and required indexes/constraints.
- [ ] Implement durable order and order-item writes.
- [ ] Implement server-side validation, duplicate protection and transactional stock checks.
- [ ] Implement Sales Rep mobile order-entry workflow.
- [ ] Implement My Orders, details and statuses NEW, PROCESSING, INVOICED, COMPLETED, CANCELLED.
- [ ] Implement admin order review and role-protected status changes.
- [ ] Ensure reps see admin status changes after synchronization.

## P1 — Inventory and customers
- [ ] Replace sample customer and inventory data with persisted backend data.
- [ ] Implement admin customer create/edit/deactivate.
- [ ] Implement admin inventory create/edit/deactivate and stock adjustment.
- [ ] Implement rep customer/item selection with permission and stock validation.
- [ ] Add audit history for inventory adjustments and stock movements.

## P1 — Google Sheets
- [ ] Implement secure admin configuration for Google Sheets.
- [ ] Confirm worksheet and column mappings.
- [ ] Synchronize Customers and Products/Inventory.
- [ ] Synchronize Orders and order items.
- [ ] Synchronize admin order-status changes back to app.
- [ ] Add retry-safe idempotent sync and visible errors.
- [ ] Add scheduled/background sync only with a verified server-side mechanism.

## P2 — Offline operation
- [ ] Define offline order behavior and durable local queue storage.
- [ ] Implement pending/syncing/synced/failed states.
- [ ] Implement safe retry and duplicate prevention after reconnection.
- [ ] Test interrupted, repeated and concurrent sync scenarios.

## P2 — Administration and reporting
- [ ] Complete sales-rep management and account activation/deactivation.
- [ ] Implement per-rep permissions and order limits.
- [ ] Complete company settings and application configuration.
- [ ] Replace sample dashboards/reports with persisted production data.
- [ ] Verify role-based access for admin, sales rep and accountant.

## P3 — Quality and release
- [ ] Remove remaining demo/sample content from production workflows.
- [ ] Add automated tests for order, stock, role and sync workflows.
- [ ] Run typecheck, production build and relevant tests on every PR.
- [ ] Perform production smoke test after authorized deployment.
- [ ] Update DEPLOYMENT.md when implementation boundaries change.
- [ ] Update this roadmap only when a task is implemented and verified.

## Active issue
- [ ] PR #17: native inline Forgot Password disclosure. CI previously passed; PR remains unmerged and live site behavior has not been verified.