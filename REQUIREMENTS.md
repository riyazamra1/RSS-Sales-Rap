# RSS Sales Manager — Product Requirements

## 1. Product purpose
RSS Sales Manager is the sales-representative order, inventory and administration system for Razeen Secure Solution, supporting CCTV, networking, electronics, computer hardware and accessories.
Mobile-first for field sales representatives and desktop-ready for administrators. GitHub is the source of truth and must remain synchronized with Lovable.

## 2. User roles and access
- Administrator: full control of company settings, users, sales representatives, inventory, orders, reports and configuration.
- Sales Representative: access permitted inventory/customer information, create orders and view own orders and statuses.
- Accountant: access financial and order information explicitly granted by the administrator.
- Enforce role and record permissions in backend/database policies, not only by hiding UI controls.
- Admin can create, edit, deactivate and manage sales reps and assign permissions, limits and access.
- Direct URL access or backend calls must not bypass authorization.

## 3. Authentication and account recovery
- Separate sales-rep and administrator login entry points.
- Sign-in, sign-up and submit actions must not cause unintended page refreshes.
- Show Forgot password? on both login screens.
- Clicking it reveals an email-entry field on the same screen; no separate forgot-password page.
- Validate email and show progress, success and useful error states.
- Send a real Supabase recovery email with production redirect /SalesManager/reset-password.
- Reset link lets user set and confirm a new password, then return to sign-in.
- Do not claim recovery works from a successful build alone. Verify click, request, email delivery and completed password change on deployed environment.

## 4. Sales order workflow
1. Sales representative creates an order on mobile.
2. Order is durably saved to backend and synchronized to Google Sheets.
3. Administrator reviews order on desktop.
4. Administrator marks it INVOICED when invoiced.
5. Updated status synchronizes back to the application.
6. Sales representative sees updated status in My Orders.
Required statuses: NEW, PROCESSING, INVOICED, COMPLETED, CANCELLED.
- Sales reps view details and current status of their own orders.
- Persist order items, quantities, prices, customer details, totals, creator and timestamps.
- Prevent duplicate submissions and duplicate sync writes.
- Validate stock and user-specific order limits server-side.
- Restrict and audit status changes by role.
- Show success only after durable save succeeds.

## 5. Customers and inventory
- Admin can create, edit and deactivate customers and inventory items.
- Inventory supports item identity, SKU/code where used, description, price and stock quantity.
- Sales reps select permitted customers and available inventory.
- Validate stock server-side; prevent overselling and concurrent-update corruption.
- Keep audit trail for inventory adjustments and order-related stock changes.

## 6. Google Sheets integration
- Admin-managed Google Sheets connection and configuration.
- Spreadsheet ID, worksheet names and mappings must be configurable, not hard-coded.
- Synchronize Customers, Products/Inventory, Orders and order-status updates.
- Report sync state and actionable errors; never silently discard failed writes.
- Make retries idempotent and safe.
- Never expose service credentials or private tokens in browser code, repository files or logs.
- Support manual sync; document scheduled/background sync accurately.

## 7. Offline and reliability
- When offline order entry is enabled, use a durable local pending queue.
- Distinguish pending, syncing, synced and failed records.
- Retry safely after reconnection without duplicate orders.
- Do not describe the app as fully offline-capable until implemented and tested.

## 8. Administration and reporting
- Company settings and admin-controlled configuration.
- User management, role assignment, sales-rep permissions and order limits.
- Order, customer, inventory and sales views appropriate to each role.
- Reports use persisted production data, not demo/sample records.
- Remove demo/sample data from production screens and workflows.

## 9. UX and accessibility
- Responsive mobile sales-rep experience and professional desktop admin experience.
- Every visible button, link, form, menu and action must work.
- Provide loading, empty, success and failure states.
- Clear validation; prevent accidental double submission.
- Preserve entered data when recoverable requests fail.
- Keyboard accessibility, labels and meaningful status announcements.

## 10. Security and data integrity
- Enforce Supabase Row Level Security and backend authorization for sensitive data.
- Keep secrets in GitHub/Cloudflare/Supabase secret stores; never commit them.
- Validate inputs and business rules server-side.
- Use transactional or concurrency-safe operations for order creation and stock changes.
- Keep audit history for sensitive admin and order-status changes.

## 11. Hosting and deployment
- Production base path: https://rssapps.net/SalesManager/.
- Keep Vite, TanStack Router, static assets, PWA manifest and Worker routing aligned to the base path.
- After deployment verify HTML, JS/CSS chunks, deep links, server functions, auth redirects and Google Sheets operations on production hostname.
- Passing typecheck/build or successful Worker upload is not proof of end-to-end functionality.
- Deploy only after explicit authorization when a change is prepared for review.

## 12. Acceptance criteria
- UI and backend behavior implemented.
- Authorization and data-integrity rules enforced.
- TypeScript and production build pass; relevant automated tests pass.
- Actual workflow verified in suitable test or production environment.
- Documentation accurately describes implemented and incomplete features.

## 13. Known implementation boundary
The existing DEPLOYMENT.md states that several customer/order/inventory/report screens still use sample data and that durable order writes, atomic stock updates, offline order queueing, Orders Google Sheets sync and scheduled background sync were not implemented at the time of that document. Track these as unfinished; do not mark complete without evidence.