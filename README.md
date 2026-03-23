# aes-packages

Shared reusable packages monorepo for AES v12.

## Packages

| Package | Name | Description |
|---------|------|-------------|
| `packages/ui` | `@aes/ui` | Core UI components (Button, Input, Dialog, Table, Toast, Badge, Card, Tabs, EmptyState, LoadingState, ErrorState) |
| `packages/auth` | `@aes/auth` | Authentication utilities (RoleGuard, OrgSwitcher, auth middleware, useAuth hook) |
| `packages/layouts` | `@aes/layouts` | Page layout components (SidebarLayout, TopNavLayout, AuthLayout) |
| `packages/workflows` | `@aes/workflows` | Workflow state management (StatusBadge, TransitionDropdown, WorkflowStepper, useStateMachine) |
| `packages/integrations` | `@aes/integrations` | Third-party integrations (Stripe, Paystack, Resend, Novu) |
| `packages/notifications` | `@aes/notifications` | Notification UI and hooks (Inbox, NotificationPreferences, useNotifications) |
| `packages/audit` | `@aes/audit` | Audit logging (logAuditEvent, AuditLogViewer, event schema) |
| `packages/test-patterns` | `@aes/test-patterns` | Test utilities (helpers, fixture generators, mock factories, Convex test utils) |

## Structure

```
packages/
  ui/           Core design system components
  auth/         Auth guards, hooks, middleware
  layouts/      Page layout shells
  workflows/    State machine and workflow UI
  integrations/ Stripe, Paystack, Resend, Novu
  notifications/ In-app notification system
  audit/        Audit event logging and viewer
  test-patterns/ Shared test utilities
```

## Development

```bash
npm install
npm run build
npm run typecheck
```
