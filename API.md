# TACOS 360 — REST API Documentation

Base URL: `https://api.grandestacostx.com/api` (also accepts `/api/v1`).  
Format: `application/json` (UTF-8).  
Authentication: `HttpOnly`, `SameSite`, `Secure` PHP session cookies (`withCredentials: true`).  
CSRF Protection: Send `X-CSRF-Token` (returned by `/auth/login`, `/auth/me`, `/auth/customer/me`) on every authenticated `POST`, `PUT`, `PATCH`, or `DELETE` request.

## Authentication
| Method | Endpoint | Auth | Notes |
| --- | --- | --- | --- |
| `GET` | `/auth/setup-status` | Public | Returns `{ "configured": boolean }` |
| `POST` | `/auth/setup-admin` | Public (only when 0 admins exist) | Creates initial `super_admin` with `password_hash` |
| `POST` | `/auth/login` | Public (rate-limited) | Staff login with `password_verify` + lockout |
| `GET` | `/auth/me` | Staff session | Returns active staff profile + `csrf_token` |
| `POST` | `/auth/register` | Public (rate-limited) | Customer registration |
| `POST` | `/auth/customer/login` | Public (rate-limited) | Customer login |
| `GET` | `/auth/customer/me` | Customer session | Returns customer profile + `csrf_token` |
| `POST` | `/auth/forgot-password` | Public (rate-limited) | Non-enumerating response; creates 30-min hashed token |
| `POST` | `/auth/reset-password` | Public (rate-limited) | Consumes valid unexpired reset token |
| `POST` | `/auth/logout` | Session | Destroys session & clears cookie |

## Storefront Public Endpoints
| Method | Endpoint | Notes |
| --- | --- | --- |
| `GET` | `/health` | Health probe |
| `GET` | `/bootstrap?location={slug}` | Active location, locations, settings (no secrets), banners, Menudo status |
| `GET` | `/menu?location={slug}` | Active categories & products (`include_archived=1` for staff) |
| `GET` | `/orders/track/{token}` | Public order status by tracking token |
| `POST` | `/orders` | Transactional order creation; honors `Idempotency-Key`; recalculates all prices, coupons & tax server-side |
| `POST` | `/reservations` | Creates reservation with server-side slot capacity conflict check |
| `POST` | `/support/tickets` | Opens a customer support ticket |
| `GET` | `/reviews` | Published reviews only |
| `POST` | `/ai/chat` | TACORA AI (rate-limited; server-side API key; verified-only order lookup) |

## Protected CRM / ERP Endpoints (RBAC Enforced Server-Side)
| Method | Endpoint | Required Permission |
| --- | --- | --- |
| `GET` | `/dashboard/overview?range=daily\|weekly\|monthly\|yearly` | `dashboard.view` |
| `GET` | `/orders?status=&limit=&offset=` | `orders.view` or `kitchen.view` |
| `PATCH` | `/orders/{id}/status` | `orders.manage` or `kitchen.manage` (triggers idempotent recipe deduction on configured status) |
| `GET` | `/customers` | `customers.view` |
| `DELETE` | `/menu/{id}` | `menu.manage` (soft-archives if referenced by `order_items`) |
| `DELETE` | `/categories/{id}` | `categories.manage` (returns `409` if active products exist) |
| `GET` | `/inventory` | `inventory.view` |
| `POST` | `/inventory/transactions` | `inventory.manage` (`inventory.adjust_negative` required for negative override) |
| `GET` | `/reservations` | `reservations.view` |
| `GET` | `/support/tickets` | `support.view` |
| `GET` | `/notifications` | `notifications.view` |
| `POST` | `/notifications/read-all` | `notifications.view` |

## Webhooks
| Method | Endpoint | Verification |
| --- | --- | --- |
| `POST` | `/webhooks/payments` | Verified via HMAC-SHA256 `X-Webhook-Signature` using `PAYMENT_WEBHOOK_SECRET` |

## Error Response Contract
```json
{
  "message": "Human-readable message",
  "errors": {
    "field_name": "Field-specific validation message"
  }
}
```
