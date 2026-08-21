# UAE Restaurant POS Cloud — Multi-Tenant Architecture & System Design

> **Document Version:** 1.0  
> **Author:** Senior Engineering Reference  
> **Stack:** Java 21 · Spring Boot 3.5 · MySQL · React 19 (Vite) · Liquibase  
> **Tenancy Model:** Database-per-Tenant (inherited and extended from SchoolManagement platform)  
> **Last Updated:** 2026-08-21

---

## Table of Contents

1. [Executive Overview](#1-executive-overview)
2. [Multi-Tenancy Strategy](#2-multi-tenancy-strategy)
3. [Tenant Lifecycle Flow](#3-tenant-lifecycle-flow)
4. [Request Routing Flow](#4-request-routing-flow)
5. [Backend Folder Structure](#5-backend-folder-structure)
6. [Frontend Folder Structure](#6-frontend-folder-structure)
7. [Database Architecture](#7-database-architecture)
8. [Module System & Subscriptions](#8-module-system--subscriptions)
9. [Key Design Patterns](#9-key-design-patterns)
10. [Security & RBAC Model](#10-security--rbac-model)
11. [Offline Architecture](#11-offline-architecture)
12. [UAE Compliance Layer](#12-uae-compliance-layer)
13. [Infrastructure & Deployment](#13-infrastructure--deployment)
14. [Implementation Phases](#14-implementation-phases)
15. [Open Engineering Questions](#15-open-engineering-questions)
16. [SchoolManagement → Restro Reference Map](#16-schoolmanagement--restro-reference-map)

---

## 1. Executive Overview

UAE Restaurant POS Cloud is a **multi-tenant SaaS ERP platform** purpose-built for UAE restaurant operations. It runs on top of the same battle-tested multi-tenant foundation as the **SchoolManagement** platform, carrying forward its `database-per-tenant` isolation model, `TenantContext → TenantRoutingDataSource → HikariCP pool` chain, and Liquibase-driven schema provisioning.

The system manages multiple tenants (restaurant groups / franchise owners) on a **single application instance**, where each tenant gets their own isolated MySQL database, scoped at `tenant_id` level, with individual branches (stores) scoped further by `store_id` within that database.

```
Platform (one JVM)
 ├── Master DB         ← tenant registry, billing, super-admin
 └── Tenant DB [T1]   ← restro_pizza_palace_uae
      ├── store_id=1   (Branch: Dubai Mall)
      ├── store_id=2   (Branch: Abu Dhabi)
      └── store_id=3   (Branch: Sharjah)
 └── Tenant DB [T2]   ← restro_burger_king_uae
      └── store_id=1   (Branch: JBR)
```

---

## 2. Multi-Tenancy Strategy

### 2.1 Approach: Database-Per-Tenant

| Strategy | Isolation | Cost | Our Choice |
|---|---|---|---|
| Shared Schema (tenant_id column) | Low | Low | ❌ |
| Schema-per-tenant | Medium | Medium | ❌ |
| **Database-per-tenant** | **High** | **Higher** | **✅** |

**Why Database-Per-Tenant for a Restaurant POS?**

- **UAE Regulatory Compliance (FTA, PDPL):** Invoice records, VAT logs, and customer PII must be strictly isolated. Cross-tenant data leakage in a shared-schema model is a compliance catastrophe.
- **Performance Isolation:** A busy franchise chain should not degrade a small café's billing terminal.
- **Audit Trails:** Each tenant's GL entries, shift logs, and void records live independently — forensic investigations stay tenant-scoped.
- **Backup & Restore Granularity:** A single tenant's database can be backed up, restored, or migrated without touching others.

### 2.2 Inherited Architecture from SchoolManagement

The following core components are **directly ported and adapted** from the SchoolManagement platform:

| Component | SchoolManagement Class | Restro System Equivalent |
|---|---|---|
| Tenant Registry | `MasterTenant` | `MasterTenant` (adapted) |
| ThreadLocal Context | `TenantContext` | `TenantContext` |
| DataSource Router | `TenantRoutingDataSource` | `TenantRoutingDataSource` |
| DataSource Pool Registry | `TenantDataSourceRegistry` | `TenantDataSourceRegistry` |
| Schema Migrations | `TenantSchemaManager` (Liquibase) | `TenantSchemaManager` (Liquibase) |
| Auth + Tenant Resolution | `AuthFilter` | `AuthFilter` (extended for POS roles) |
| Dual JPA Config | `MasterJpaConfig` + `TenantJpaConfig` | `MasterJpaConfig` + `TenantJpaConfig` |
| Module Subscriptions | `ServiceModule` enum | `ServiceModule` enum (POS modules) |

### 2.3 Key Differences from SchoolManagement

| Concern | SchoolManagement | Restro System |
|---|---|---|
| Branch scoping | Single school per tenant | Multiple stores per tenant (`store_id`) |
| Roles | School roles (ADMIN, TEACHER…) | POS roles (SUPER_ADMIN, POS_MANAGER, POS_CASHIER, POS_WAITER, POS_KITCHEN, POS_FINANCE) |
| Offline mode | Not required | **Critical** — full offline billing with IndexedDB sync |
| Compliance | Education regulations | UAE FTA VAT, PDPL, e-invoicing mandate |
| Real-time | Notification channels | KDS order streaming (WebSocket/SSE) |
| Fiscal documents | N/A | Tax Invoice, Simplified Invoice, Credit Note (immutable) |

---

## 3. Tenant Lifecycle Flow

```
┌──────────────────────────────────────────────────────────────────────┐
│                      TENANT ONBOARDING FLOW                          │
└──────────────────────────────────────────────────────────────────────┘

 STEP 1 — Super Admin POSTs to /api/master/tenants
    {
      "tenantId":        "pizza_palace_uae",
      "companyName":     "Pizza Palace UAE LLC",
      "dbName":          "restro_pizza_palace_uae",
      "host":            "db.restrocloud.ae",
      "serviceModules":  ["POS","ACCOUNTING","HRMS","CRM"],
      "subscriptionTier":"GROWTH",
      "vatTrn":          "100XXXXXXXXX03",
      "region":          "UAE"
    }

 STEP 2 — MasterTenantServiceImpl saves record to master DB

 STEP 3 — TenantDataSourceRegistry.addDataSource() fires:
    a. Creates HikariCP pool  →  jdbc:mysql://host/restro_pizza_palace_uae
    b. Passes DataSource to TenantSchemaManager.updateSchema()
    c. Liquibase runs db.changelog-tenant.xml with contexts=
       "core,pos,accounting,hrms,crm"
    d. All module tables created atomically in the new DB

 STEP 4 — TenantInitializationServiceImpl seeds:
    a. Default POS roles & permissions
    b. Default UAE Chart of Accounts template
    c. Default VAT tax rate (5%)
    d. First store record
    e. Tenant super-admin user account

 STEP 5 — Post-provisioning
    - Welcome email dispatched with login credentials
    - Subdomain provisioned: pizza-palace.restrocloud.ae
    - Tenant status set ACTIVE in master_tenant
```

---

## 4. Request Routing Flow

Every HTTP request goes through this chain before reaching any controller:

```
HTTP Request
     │
     ▼
┌─────────────────────────────────────┐
│  LoggingFilter                      │  Structured MDC request/response log
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  RateLimitFilter                    │  Per-tenant rate limiting (Redis)
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  AuthFilter                         │
│  (extends OncePerRequestFilter)     │
│                                     │
│  1. Extract JWT Bearer token        │
│  2. Decode tenantId claim from JWT  │
│  3. TenantContext.setTenantId()  ───┼── ThreadLocal set for this thread
│  4. Load role + permissions from DB │
│  5. Set Spring SecurityContext      │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  TenantRoutingDataSource            │
│  .determineCurrentLookupKey()    ───┼── Reads TenantContext.getTenantId()
│  Picks correct HikariCP pool        │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Controller → Service →             │
│  Repository → Tenant MySQL DB       │  All JPA queries go to tenant-specific DB
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  finally: TenantContext.clear()     │  CRITICAL — ThreadLocal must be cleaned
└─────────────────────────────────────┘
```

### 4.1 Tenant Identification Methods

| Method | Mechanism | Use Case |
|---|---|---|
| **JWT Claim** (primary) | `tenantId` embedded in JWT payload | All authenticated API calls |
| **Subdomain** (public) | `pizza-palace.restrocloud.ae` | QR ordering, public menu |
| **X-Tenant-Id Header** | Master admin sends target tenant | Super-admin impersonation |

---

## 5. Backend Folder Structure

```
restro-system/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── .mvn/
├── documents/
│   ├── POS Requiremen.pdf
│   └── ARCHITECTURE.md                   ← This file
│
└── src/
    ├── test/
    └── main/
        ├── resources/
        │   ├── application.yml
        │   ├── application-prod.yml
        │   └── db/
        │       └── changelog/
        │           ├── db.changelog-master.xml      ← Master DB migrations
        │           ├── db.changelog-tenant.xml      ← Tenant DB root (context-aware)
        │           └── tenant/
        │               ├── core/
        │               │   ├── V001__create_users.xml
        │               │   ├── V002__create_roles_permissions.xml
        │               │   └── V003__create_stores.xml
        │               ├── pos/
        │               │   ├── V001__create_sales.xml
        │               │   ├── V002__create_products.xml
        │               │   ├── V003__create_payments.xml
        │               │   ├── V004__create_pos_shifts.xml
        │               │   ├── V005__create_shift_events.xml
        │               │   ├── V006__create_tables_floor_plan.xml
        │               │   ├── V007__create_kds_tickets.xml
        │               │   └── V008__create_credit_notes.xml
        │               ├── accounting/
        │               │   ├── V001__create_chart_of_accounts.xml
        │               │   ├── V002__create_journal_entries.xml
        │               │   └── V003__create_posting_rules.xml
        │               ├── hrms/
        │               │   ├── V001__create_employees.xml
        │               │   ├── V002__create_shift_assignments.xml
        │               │   └── V003__create_attendance.xml
        │               ├── crm/
        │               │   ├── V001__create_customers.xml
        │               │   └── V002__create_loyalty.xml
        │               └── inventory/
        │                   ├── V001__create_products_inventory.xml
        │                   └── V002__create_stock_movements.xml
        │
        └── java/
            └── com/
                └── restrosystem/
                    └── backend/
                        │
                        ├── RestroSystemApplication.java
                        │
                        ├── master/                             ← MASTER DATABASE LAYER
                        │   ├── entity/
                        │   │   ├── MasterTenant.java           ← Tenant registry record
                        │   │   ├── TenantDetails.java          ← Restaurant profile (TRN, address)
                        │   │   ├── TenantDocuments.java        ← Trade license, VAT cert uploads
                        │   │   ├── SubscriptionDetails.java    ← Tier, billing cycle, plan
                        │   │   └── MasterUser.java             ← Platform super-admins
                        │   ├── enums/
                        │   │   ├── ServiceModule.java          ← POS, ACCOUNTING, HRMS, CRM, INVENTORY
                        │   │   ├── SubscriptionTier.java       ← STARTER, GROWTH, ENTERPRISE
                        │   │   └── Permission.java
                        │   ├── repository/
                        │   │   ├── MasterTenantRepository.java
                        │   │   ├── TenantDetailsRepository.java
                        │   │   ├── TenantDocumentsRepository.java
                        │   │   └── MasterUserRepository.java
                        │   ├── dtos/
                        │   │   ├── requests/
                        │   │   │   ├── MasterTenantRequest.java
                        │   │   │   ├── MasterTenantUpdateRequest.java
                        │   │   │   └── TenantDetailsRequest.java
                        │   │   └── response/
                        │   │       ├── MasterTenantResponse.java
                        │   │       └── TenantDetailsResponse.java
                        │   ├── services/
                        │   │   ├── interfaces/
                        │   │   │   └── MasterTenantService.java
                        │   │   └── implementation/
                        │   │       └── MasterTenantServiceImpl.java
                        │   └── controller/
                        │       └── MasterTenantController.java
                        │
                        ├── config/                             ← INFRASTRUCTURE CONFIG
                        │   ├── MasterDataSourceConfig.java    ← Master DB HikariCP bean
                        │   ├── MasterJpaConfig.java           ← Master EMF + TX manager (@Primary)
                        │   ├── MasterLiquibaseConfig.java     ← Runs master migrations on boot
                        │   ├── TenantDataSourceConfig.java   ← Tenant routing DataSource bean
                        │   ├── TenantJpaConfig.java           ← Tenant EMF + TX manager
                        │   ├── TenantContext.java             ← ThreadLocal<String> tenant holder
                        │   ├── TenantRoutingDataSource.java  ← AbstractRoutingDataSource impl
                        │   ├── TenantDataSourceRegistry.java ← ConcurrentHashMap of HikariDS pools
                        │   ├── TenantSchemaManager.java      ← Programmatic Liquibase per tenant
                        │   ├── TenantStartupConfig.java      ← Pre-warm all active tenants on boot
                        │   ├── SecurityConfig.java           ← Spring Security + JWT config
                        │   ├── RedisConfig.java              ← Cache + rate limiting + pub/sub
                        │   ├── WebSocketConfig.java          ← KDS real-time streaming
                        │   ├── AuditConfig.java              ← @CreatedBy / @LastModifiedBy
                        │   └── UserPrincipal.java            ← Auth principal (email + userId)
                        │
                        ├── apiGateway/                        ← FILTER CHAIN
                        │   ├── AuthFilter.java               ← JWT decode + TenantContext.set()
                        │   ├── LoggingFilter.java            ← MDC structured request logging
                        │   └── RateLimitFilter.java          ← Per-tenant Redis sliding window
                        │
                        ├── util/
                        │   ├── JwtUtil.java                  ← Token sign/verify/extract claims
                        │   ├── AuditUtil.java
                        │   └── CurrencyUtil.java             ← AED integer cents (no floats)
                        │
                        └── modules/                           ← TENANT DATABASE LAYER
                            │
                            ├── core/                          ← FOUNDATION (always enabled)
                            │   ├── entity/
                            │   │   ├── AuditableEntity.java  ← Base: createdAt, updatedAt, createdBy
                            │   │   ├── User.java             ← Tenant users
                            │   │   ├── Role.java             ← PosRole-mapped roles
                            │   │   └── Store.java            ← Branch / store record
                            │   ├── enums/
                            │   │   ├── PosRole.java          ← SUPER_ADMIN, POS_MANAGER, POS_CASHIER,
                            │   │   │                              POS_WAITER, POS_KITCHEN, POS_FINANCE
                            │   │   └── Permission.java
                            │   ├── repository/
                            │   │   ├── UserRepository.java
                            │   │   ├── RoleRepository.java
                            │   │   └── StoreRepository.java
                            │   ├── dtos/
                            │   │   ├── requests/
                            │   │   └── response/
                            │   ├── services/
                            │   │   ├── interfaces/
                            │   │   │   └── TenantInitializationService.java
                            │   │   └── implementation/
                            │   │       └── TenantInitializationServiceImpl.java
                            │   └── controller/
                            │       └── AuthController.java
                            │
                            ├── pos/                           ← POS MODULE (Phase 1+)
                            │   ├── entity/
                            │   │   ├── Sale.java             ← Unified order record
                            │   │   ├── SaleItem.java
                            │   │   ├── Payment.java          ← Multi-payment per sale
                            │   │   ├── CreditNote.java       ← Immutable refund document
                            │   │   ├── PosShift.java         ← Till / cash session [NEW]
                            │   │   ├── ShiftEvent.java       ← Append-only till log [NEW]
                            │   │   ├── TableRecord.java      ← Floor plan table [NEW]
                            │   │   ├── KdsTicket.java        ← Kitchen display ticket [NEW]
                            │   │   └── VoidApproval.java     ← Manager approval log [NEW]
                            │   ├── enums/
                            │   │   ├── SaleStatus.java       ← PENDING, ACTIVE, COMPLETED, VOID, PARKED
                            │   │   ├── OrderType.java        ← DINE_IN, TAKEAWAY, DELIVERY, QR
                            │   │   ├── SalesSource.java      ← POS, TALABAT, DELIVEROO, CAREEM, NOON
                            │   │   ├── PaymentMethod.java    ← CASH, CARD, QR_PAY, APPLE_PAY
                            │   │   ├── ShiftEventType.java   ← OPEN, SALE, DROP, HANDOVER, CLOSE, VARIANCE
                            │   │   ├── InvoiceType.java      ← TAX_INVOICE, SIMPLIFIED_INVOICE
                            │   │   └── KdsStatus.java        ← PENDING, ACKNOWLEDGED, READY, SERVED
                            │   ├── repository/
                            │   │   ├── SaleRepository.java
                            │   │   ├── PosShiftRepository.java
                            │   │   ├── ShiftEventRepository.java
                            │   │   ├── KdsTicketRepository.java
                            │   │   └── VoidApprovalRepository.java
                            │   ├── dtos/
                            │   │   ├── requests/
                            │   │   │   ├── SaleRequest.java
                            │   │   │   ├── SyncSaleRequest.java      ← Offline batch sync
                            │   │   │   ├── ShiftOpenRequest.java
                            │   │   │   ├── ShiftCloseRequest.java
                            │   │   │   └── VoidApprovalRequest.java
                            │   │   └── response/
                            │   │       ├── SaleResponse.java
                            │   │       ├── InvoiceResponse.java      ← Tax / Simplified invoice
                            │   │       └── ShiftSummaryResponse.java
                            │   ├── services/
                            │   │   ├── interfaces/
                            │   │   │   ├── SaleService.java
                            │   │   │   ├── BillingService.java       ← VAT, invoice generation
                            │   │   │   ├── ShiftService.java
                            │   │   │   ├── KdsService.java
                            │   │   │   └── OfflineSyncService.java
                            │   │   └── implementation/
                            │   │       ├── SaleServiceImpl.java
                            │   │       ├── BillingServiceImpl.java
                            │   │       ├── ShiftServiceImpl.java
                            │   │       ├── KdsServiceImpl.java
                            │   │       └── OfflineSyncServiceImpl.java
                            │   └── controller/
                            │       ├── SaleController.java
                            │       ├── BillingController.java
                            │       ├── ShiftController.java
                            │       ├── KdsController.java
                            │       └── OfflineSyncController.java
                            │
                            ├── menu/                          ← MENU ENGINE
                            │   ├── entity/
                            │   │   ├── Category.java         ← name_en, name_ar
                            │   │   ├── Product.java          ← name_en, name_ar, price_cents
                            │   │   ├── ProductVariant.java
                            │   │   ├── Modifier.java         ← add-ons, combos
                            │   │   └── TaxRate.java          ← 5% VAT, exempt, zero-rated flags
                            │   ├── services/
                            │   │   └── implementation/
                            │   │       └── MenuServiceImpl.java
                            │   └── controller/
                            │       └── MenuController.java
                            │
                            ├── accounting/                    ← ACCOUNTING MODULE
                            │   ├── entity/
                            │   │   ├── ChartOfAccount.java
                            │   │   ├── JournalEntry.java
                            │   │   ├── JournalEntryLine.java
                            │   │   └── PostingRule.java
                            │   ├── services/
                            │   │   └── implementation/
                            │   │       ├── GLPostingEngine.java      ← Event → Journal Entry
                            │   │       └── PostingRulesFactory.java
                            │   └── controller/
                            │       └── AccountingController.java
                            │
                            ├── hrms/                          ← HRMS MODULE
                            │   ├── entity/
                            │   │   ├── Employee.java
                            │   │   ├── EmployeeShiftAssignment.java  ← Schedule (NOT till session)
                            │   │   └── AttendanceRecord.java         ← Biometric check-in/out
                            │   ├── services/
                            │   │   └── implementation/
                            │   │       └── HrmsServiceImpl.java
                            │   └── controller/
                            │       └── HrmsController.java
                            │
                            ├── crm/                           ← CRM MODULE
                            │   ├── entity/
                            │   │   └── Customer.java          ← loyaltyPoints, pdplConsentAt, deletedAt
                            │   ├── services/
                            │   │   └── implementation/
                            │   │       └── CustomerServiceImpl.java
                            │   └── controller/
                            │       └── CustomerController.java
                            │
                            ├── inventory/                     ← INVENTORY MODULE
                            │   ├── entity/
                            │   │   ├── StockMovement.java
                            │   │   ├── PurchaseOrder.java
                            │   │   └── PurchaseOrderItem.java        ← quantityReceived [Phase 0 fix]
                            │   ├── services/
                            │   │   └── implementation/
                            │   │       └── InventoryServiceImpl.java
                            │   └── controller/
                            │       └── InventoryController.java
                            │
                            ├── delivery/                      ← DELIVERY AGGREGATION (Phase 2)
                            │   ├── entity/
                            │   │   └── DeliveryOrder.java
                            │   ├── adapters/
                            │   │   ├── TalabatWebhookAdapter.java
                            │   │   ├── DeliverooWebhookAdapter.java
                            │   │   ├── CareemWebhookAdapter.java
                            │   │   └── NoonFoodWebhookAdapter.java
                            │   └── controller/
                            │       └── DeliveryController.java
                            │
                            └── reporting/                     ← REPORTING MODULE
                                ├── entity/
                                │   └── SalesForecast.java
                                ├── services/
                                │   └── implementation/
                                │       └── ReportService.java        ← SQL aggregations (not Java List)
                                └── controller/
                                    └── ReportController.java
```

---

## 6. Frontend Folder Structure

```
frontend/
├── index.html
├── vite.config.js
├── package.json
├── public/
│   └── icons/
│
└── src/
    ├── main.jsx
    ├── App.jsx                              ← Router root + tenant bootstrap
    │
    ├── api/
    │   ├── axiosInstance.js                 ← JWT + tenantId request interceptor
    │   ├── offlineQueue.js                  ← IndexedDB queue for offline sales
    │   └── syncManager.js                   ← Replay offline queue on reconnect
    │
    ├── auth/
    │   ├── AuthContext.jsx                  ← JWT decode → role, tenantId, storeId
    │   ├── ProtectedRoute.jsx               ← Role-gated route wrapper
    │   └── RoleRouter.jsx                   ← Post-login landing screen by PosRole
    │
    ├── store/                               ← Zustand state slices
    │   ├── tenantStore.js                   ← Active tenant config, branding, locale
    │   ├── shiftStore.js                    ← Active PosShift for this terminal
    │   ├── cartStore.js                     ← In-progress sale / cart items
    │   └── offlineStore.js                  ← Pending offline transactions count
    │
    ├── components/
    │   ├── ui/
    │   │   ├── StateWrapper.jsx             ← Empty / Loading / Error / Offline / PermissionDenied
    │   │   ├── BilingualText.jsx            ← Renders name_en / name_ar by locale
    │   │   ├── RtlContainer.jsx             ← dir="rtl" wrapper for Arabic UI
    │   │   ├── ReceiptPrinter.jsx           ← ESC/POS hardware print bridge
    │   │   └── ApprovalModal.jsx            ← Manager PIN / approval dialog
    │   ├── layout/
    │   │   ├── Sidebar.jsx                  ← Role-scoped navigation items
    │   │   ├── BranchSelector.jsx           ← Multi-branch dropdown
    │   │   └── OfflineBanner.jsx            ← Live connectivity status indicator
    │   └── charts/
    │       └── SalesChart.jsx
    │
    ├── pages/
    │   ├── auth/
    │   │   └── SignIn.jsx
    │   ├── dashboard/
    │   │   └── OperationsDashboard.jsx      ← Owner / Manager / Ops (branch-scoped)
    │   ├── billing/
    │   │   ├── BillingTerminal.jsx          ← SalesView refactored (gated by PosShift)
    │   │   ├── CheckoutModal.jsx            ← Payment + invoice type selection
    │   │   └── CreditNoteView.jsx           ← Refund / credit note creation
    │   ├── shift/
    │   │   ├── ShiftOpen.jsx                ← Float declaration screen
    │   │   ├── ShiftClose.jsx               ← Cash count + variance + manager approval
    │   │   └── ShiftHandover.jsx            ← Mid-shift cashier handover
    │   ├── tables/
    │   │   ├── TableFloorPlan.jsx           ← Visual floor map [New — Phase 1]
    │   │   └── TableDetail.jsx
    │   ├── kds/
    │   │   └── KitchenDisplay.jsx           ← Real-time ticket board (WebSocket/SSE)
    │   ├── delivery/
    │   │   └── DeliveryHub.jsx              ← Unified order queue [Phase 2]
    │   ├── menu/
    │   │   ├── MenuManagement.jsx           ← Products, categories, modifiers
    │   │   └── BranchMenuOverride.jsx       ← Branch-specific pricing
    │   ├── customers/
    │   │   └── CustomersView.jsx            ← PDPL-compliant customer list
    │   ├── reports/
    │   │   ├── ReportsLayout.jsx
    │   │   ├── DailySalesReport.jsx
    │   │   ├── VatSummaryReport.jsx         ← FTA filing format [Phase 2]
    │   │   ├── CashVarianceReport.jsx       ← Sourced from ShiftEvent log
    │   │   └── StaffPerformanceReport.jsx
    │   ├── qr/
    │   │   └── QrOrderPage.jsx              ← Public self-ordering [Phase 2]
    │   └── settings/
    │       ├── BranchControl.jsx            ← Multi-branch management
    │       └── ComplianceSettings.jsx       ← TRN, VAT config, e-invoicing
    │
    └── hooks/
        ├── useTenantConfig.js
        ├── useShift.js                      ← Gate billing terminal on open shift
        ├── useOnlineStatus.js               ← navigator.onLine + event listeners
        └── useOfflineSync.js               ← Trigger batch sync on reconnect
```

---

## 7. Database Architecture

### 7.1 Master Database (`restro_master`)

Managed by `MasterJpaConfig` + `MasterDataSourceConfig`. Contains platform-level data only — never tenant business data.

```sql
-- Tenant registry (mirrors SchoolManagement MasterTenant, UAE-extended)
master_tenant (
  id               CHAR(36)      PK,
  tenant_id        VARCHAR(100)  UNIQUE NOT NULL,   -- "pizza_palace_uae"
  company_name     VARCHAR(255)  NOT NULL,
  host             VARCHAR(255)  NOT NULL,
  db_name          VARCHAR(255)  NOT NULL,           -- "restro_pizza_palace_uae"
  port             VARCHAR(10)   NOT NULL,
  username         VARCHAR(100)  NOT NULL,
  password         VARCHAR(255)  NOT NULL,           -- AES-256 encrypted
  service_modules  JSON,                             -- ["POS","ACCOUNTING","HRMS"]
  subscription_tier ENUM('STARTER','GROWTH','ENTERPRISE'),
  is_active        BOOLEAN       DEFAULT TRUE,
  is_suspended     BOOLEAN       DEFAULT FALSE
)

-- Restaurant identity + UAE compliance fields
tenant_details (
  id                   CHAR(36)     PK,
  master_tenant_id     CHAR(36)     FK → master_tenant,
  company_name         VARCHAR(255),
  vat_trn              VARCHAR(20),                  -- UAE TRN: 100XXXXXXXXX03
  trade_license_no     VARCHAR(100),
  time_zone            VARCHAR(50)  DEFAULT 'Asia/Dubai',
  country              VARCHAR(100) DEFAULT 'UAE',
  contact_person_name  VARCHAR(255),
  contact_person_email VARCHAR(255),
  contact_person_phone VARCHAR(50),
  address              TEXT,
  city                 VARCHAR(100),
  is_active            BOOLEAN
)

-- Platform super-admins
master_user (
  id       CHAR(36)     PK,
  email    VARCHAR(255) UNIQUE,
  password VARCHAR(255),
  role     ENUM('SUPER_ADMIN','SUPPORT')
)
```

### 7.2 Tenant Database (`restro_{tenant_id}`)

Managed by `TenantJpaConfig` + `TenantRoutingDataSource`. Each tenant = isolated DB.

```sql
-- ── CORE MODULE ─────────────────────────────────────────────────────────

stores (
  id         CHAR(36) PK,
  name       VARCHAR(255) NOT NULL,
  address    TEXT,
  city       VARCHAR(100),
  is_active  BOOLEAN DEFAULT TRUE,
  created_at DATETIME
)

users (
  id         CHAR(36) PK,
  email      VARCHAR(255) UNIQUE,
  password   VARCHAR(255),
  full_name  VARCHAR(255),
  store_id   CHAR(36) FK → stores,    -- branch scoping
  role_id    CHAR(36) FK → roles,
  is_active  BOOLEAN DEFAULT TRUE
)

roles (
  id   CHAR(36) PK,
  name ENUM('SUPER_ADMIN','POS_MANAGER','POS_CASHIER',
            'POS_WAITER','POS_KITCHEN','POS_FINANCE')
)

-- ── POS MODULE ───────────────────────────────────────────────────────────

sales (
  id                CHAR(36)    PK,
  order_id          VARCHAR(100) UNIQUE,          -- client-supplied idempotency key
  invoice_no        VARCHAR(50)  UNIQUE,           -- sequential per-store
  invoice_type      ENUM('TAX_INVOICE','SIMPLIFIED_INVOICE'),
  store_id          CHAR(36)    FK → stores,
  cashier_id        CHAR(36)    FK → users,
  waiter_id         CHAR(36)    FK → users,
  pos_shift_id      CHAR(36)    FK → pos_shifts,  -- links to open shift
  customer_id       CHAR(36)    FK → customers,
  order_type        ENUM('DINE_IN','TAKEAWAY','DELIVERY','QR'),
  table_id          CHAR(36)    FK → table_records,
  sales_source      ENUM('POS','TALABAT','DELIVEROO','CAREEM','NOON_FOOD'),
  sales_source_ref  VARCHAR(255),
  subtotal_cents    BIGINT      NOT NULL,          -- integer AED fils always
  vat_amount_cents  BIGINT      NOT NULL,
  discount_cents    BIGINT      DEFAULT 0,
  total_cents       BIGINT      NOT NULL,
  status            ENUM('PENDING','ACTIVE','COMPLETED','VOID','PARKED'),
  parent_sale_id    CHAR(36)    FK → sales,        -- split bill self-reference
  delivery_address  TEXT,
  driver_id         CHAR(36),
  dispatched_time   DATETIME,
  created_at        DATETIME,
  updated_at        DATETIME
)

-- NEW — PosShift: till/cash session (PRD Section 17)
pos_shifts (
  id                   CHAR(36)  PK,
  store_id             CHAR(36)  FK → stores,
  cashier_id           CHAR(36)  FK → users,
  opening_float_cents  BIGINT    NOT NULL,
  opened_at            DATETIME  NOT NULL,
  closed_at            DATETIME,
  status               ENUM('OPEN','CLOSED'),
  created_at           DATETIME
)

-- NEW — ShiftEvent: append-only till log (PRD Section 17)
-- NEVER update; only INSERT. PosShift state is derived by replaying these.
shift_events (
  id           CHAR(36)  PK,
  shift_id     CHAR(36)  FK → pos_shifts,
  event_type   ENUM('OPEN','SALE','DROP','HANDOVER','CLOSE','VARIANCE'),
  amount_cents BIGINT    NOT NULL,
  reason_code  VARCHAR(100),
  actor_id     CHAR(36)  FK → users,
  notes        TEXT,
  created_at   DATETIME  NOT NULL
)

-- NEW — CreditNote: immutable refund document (PRD Section 7.1)
-- Sale invoice is NEVER modified. Refunds create a new CreditNote.
credit_notes (
  id              CHAR(36)    PK,
  credit_note_no  VARCHAR(50) UNIQUE,
  parent_sale_id  CHAR(36)    FK → sales,
  store_id        CHAR(36)    FK → stores,
  issued_by       CHAR(36)    FK → users,
  amount_cents    BIGINT      NOT NULL,
  reason          TEXT,
  created_at      DATETIME    NOT NULL
)
```

---

## 8. Module System & Subscriptions

Mirrors SchoolManagement's `ServiceModule` enum. Each module maps to:
- **Entity packages** — JPA only scans subscribed module packages
- **Liquibase contexts** — Schema tables only created for enabled modules

```java
public enum ServiceModule {

    // Foundation — always provisioned for every tenant
    CORE(true, "com.restrosystem.backend.modules.core.entity"),

    // POS Module — minimum for Starter tier
    POS(false,
        "com.restrosystem.backend.modules.pos.entity",
        "com.restrosystem.backend.modules.menu.entity",
        CORE),

    // Accounting — required for UAE VAT compliance
    ACCOUNTING(false, "com.restrosystem.backend.modules.accounting.entity", CORE),

    // HRMS — attendance + shift-gate integration
    HRMS(false, "com.restrosystem.backend.modules.hrms.entity", CORE),

    // CRM — loyalty, customer PDPL management
    CRM(false, "com.restrosystem.backend.modules.crm.entity", CORE),

    // Inventory — stock deduction, recipes, low-stock alerts
    INVENTORY(false, "com.restrosystem.backend.modules.inventory.entity", CORE),

    // Delivery — Talabat/Deliveroo/Careem/Noon (Phase 2, Growth+ only)
    DELIVERY(false, "com.restrosystem.backend.modules.delivery.entity", POS),

    // Reporting — extends across all modules
    REPORTING(false, "com.restrosystem.backend.modules.reporting.entity", CORE);
}
```

### Subscription Tier → Module Matrix

| Module | STARTER | GROWTH | ENTERPRISE |
|---|---|---|---|
| CORE (Users, Roles, Stores) | ✅ | ✅ | ✅ |
| POS (Billing, Shift, Table, KDS) | ✅ | ✅ | ✅ |
| ACCOUNTING (GL, VAT Posting) | ✅ | ✅ | ✅ |
| HRMS (Employees, Attendance) | ✅ | ✅ | ✅ |
| INVENTORY (Stock, Recipes) | ✅ | ✅ | ✅ |
| CRM (Loyalty, Customer PDPL) | — | ✅ | ✅ |
| DELIVERY (Talabat, Deliveroo, Careem) | — | ✅ | ✅ |
| REPORTING — Basic | ✅ | ✅ | ✅ |
| REPORTING — Advanced (VAT export) | — | ✅ | ✅ |
| Multi-Branch Dashboard | — | — | ✅ |
| Franchise Royalty Tools | — | — | ✅ |
| Open APIs (`/v1/`) | — | — | ✅ |

---

## 9. Key Design Patterns

### 9.1 TenantContext — ThreadLocal Isolation

```java
// Set at the start of every request in AuthFilter
TenantContext.setTenantId("pizza_palace_uae");

// Automatically routes ALL JPA calls within this thread to the correct DB
// Must be cleared in finally block — never leaks across requests
TenantContext.clear();
```

> ⚠️ **Critical:** Any async thread (`@Async`, scheduled tasks, WebSocket handlers)
> spawned from a request thread does **NOT** inherit ThreadLocal state.
> You MUST capture `TenantContext.getTenantId()` before the thread boundary
> and re-set it inside the spawned thread. Failure = cross-tenant data corruption.

### 9.2 Idempotent Sales — Offline Foundation

```java
// orderId is client-generated UUID — stamped by the device before connectivity drops.
// Server: if sale already exists for this orderId+storeId → return existing record.
@Transactional
public SaleResponse createSale(SaleRequest req) {
    return saleRepository
        .findByOrderIdAndStoreId(req.getOrderId(), req.getStoreId())
        .map(this::toResponse)
        .orElseGet(() -> {
            shiftService.requireOpenShift(req.getCashierId(), req.getStoreId());
            // ... build and persist new Sale ...
        });
}
```

### 9.3 Shift-Gated Billing (New — PRD Section 17)

```java
// PosShift.status MUST be OPEN for cash-tender sales.
// This gate does not exist today. It is new work.
shiftService.requireOpenShift(cashierId, storeId);
// ShiftNotOpenException → HTTP 409 → frontend blocks BillingTerminal
```

### 9.4 Append-Only ShiftEvent Log

```
Rule: NEVER update PosShift columns directly.
      ALWAYS insert a new ShiftEvent row.

Derived state:
  expectedCash = openingFloat + SUM(SALE events) - SUM(DROP events)
  variance     = countedCash  - expectedCash
  
Audit: Full cash history is replayable forever.
```

### 9.5 Immutable CreditNote + No Hard Deletes

```
Sale invoice → NEVER modified after issuance (immutable fiscal record)
Refund       → Creates a new CreditNote with parentSaleId reference
Void         → Manager-approved VoidApproval record → Sale.status = VOID
Production rule: No hard DELETE on any financial or audit record. Ever.
```

### 9.6 All Money in Integer Cents

```java
// NEVER use double or float for monetary values.
// ALWAYS store and compute in integer cents (AED fils = 1/100 AED).
long totalCents = subtotalCents + vatCents - discountCents;
// Display only: "AED " + String.format("%.2f", totalCents / 100.0)
```

---

## 10. Security & RBAC Model

### 10.1 JWT Structure

```json
{
  "sub":      "cashier@pizza-palace.ae",
  "tenantId": "pizza_palace_uae",
  "userId":   "uuid-here",
  "role":     "POS_CASHIER",
  "storeId":  "uuid-branch",
  "iat":       1724200000,
  "exp":       1724286400
}
```

### 10.2 POS Role Hierarchy

```
SUPER_ADMIN                   ← Platform master (tenantId = "MASTER" in JWT)
  └── POS_ADMIN               ← Franchise owner — all branches, all actions
        └── POS_MANAGER       ← Branch manager — approves voids, closes shifts
              ├── POS_CASHIER ← Billing terminal, cash handling, shift open/close
              ├── POS_WAITER  ← Table floor plan, order taking, KDS view
              └── POS_FINANCE ← Reports & Analytics read-only (no order editing)

POS_KITCHEN                   ← KDS only — no pricing, payment, or void access
```

### 10.3 Controller-Level RBAC

```java
@PreAuthorize("hasAuthority('POS_MANAGER') or hasAuthority('SUPER_ADMIN')")
@PostMapping("/shifts/{id}/approve-close")
public ResponseEntity<ShiftSummaryResponse> approveShiftClose(...) { ... }

@PreAuthorize("hasAuthority('POS_CASHIER') or hasAuthority('POS_MANAGER')")
@PostMapping("/sales")
public ResponseEntity<SaleResponse> createSale(...) { ... }

@PreAuthorize("hasAuthority('POS_KITCHEN')")
@GetMapping("/kds/tickets")
public ResponseEntity<List<KdsTicketResponse>> getKdsTickets(...) { ... }
```

---

## 11. Offline Architecture

> Scope: Browser-based POS terminal (no native mobile app in Phase 1)

```
ONLINE MODE
  BillingTerminal → POST /api/pos/sales → Backend → Tenant MySQL DB

OFFLINE MODE  (navigator.onLine = false)
  BillingTerminal → offlineQueue.js (IndexedDB)
    Stores: { orderId, saleRequest, timestamp, tenantId, storeId }
  OfflineBanner shown to cashier
  Receipts printed locally (cached product data)

ON RECONNECT
  useOfflineSync.js detects connectivity restored
    POST /api/pos/sales/sync
      Body:     Array<SaleRequest>  (each has client-generated orderId)
      Server:   each processed through idempotent SaleService.createSale()
      Response: Array<{ orderId, status: "created"|"duplicate"|"conflict" }>
    Conflicts → flagged in UI for manual cashier review
    Successes → removed from IndexedDB queue
```

### Conflict Resolution Rules

| Data Type | Strategy |
|---|---|
| Table state | Last-active-session wins |
| Stock deduction | Sum across all devices; alert on negative (never block retroactively) |
| Order line items | Merge non-conflicting lines; flag conflicting for manual review |
| Cash / Shift events | Append-only log — no conflicts possible; always appended on sync |

---

## 12. UAE Compliance Layer

### 12.1 VAT

| FTA Requirement | Implementation |
|---|---|
| 5% standard VAT | `TaxRate` entity per tenant, default 5% |
| TRN on all tax docs | `TenantDetails.vatTrn` printed on Tax Invoice |
| Tax Invoice (B2B / ≥ AED 10,000) | `InvoiceType.TAX_INVOICE` — full buyer detail required |
| Simplified Invoice (B2C / < AED 10,000) | `InvoiceType.SIMPLIFIED_INVOICE` |
| VAT-exempt / zero-rated items | `Product.taxCategory` flag |
| Credit notes | `CreditNote` entity — immutable, linked via `parentSaleId` |
| VAT summary export | FTA-formatted report (Phase 2) |

### 12.2 Data Residency

- All FTA-relevant transaction + invoice records → **UAE region only** (AWS me-central-1 or Azure UAE North)
- 10-year archival once Phase 3 ASP e-invoicing goes live

### 12.3 PDPL

- `Customer.pdplConsentAt` — explicit consent timestamp at profile creation
- `Customer.deletedAt` — soft-delete + field anonymization (right to be forgotten)
- Configurable retention period for inactive customer profiles

### 12.4 Bilingual (Arabic / English)

- All user-facing entity fields carry both `name_en` and `name_ar` columns
- Frontend locale setting → `BilingualText.jsx` renders correct language
- RTL layout: `RtlContainer.jsx` wraps Arabic screens with `dir="rtl"`

---

## 13. Infrastructure & Deployment

```
                ┌────────────────────────────────┐
                │  Cloudflare / AWS CloudFront    │
                │  (CDN + WAF + DDoS protection)  │
                └───────────────┬────────────────┘
                                │
            ┌───────────────────▼────────────────────┐
            │       Load Balancer (AWS ALB)           │
            │   *.restrocloud.ae → tenant routing     │
            └───────────────────┬────────────────────┘
                                │
            ┌───────────────────▼────────────────────┐
            │      Spring Boot Application            │
            │      (Java 21 · Spring Boot 3.5)        │
            │                                         │
            │  ┌────────────────────────────────┐    │
            │  │  Master DB Pool (HikariCP)      │    │
            │  │  → restro_master                │    │
            │  └────────────────────────────────┘    │
            │                                         │
            │  ┌────────────────────────────────┐    │
            │  │  TenantDataSourceRegistry       │    │
            │  │  ConcurrentHashMap              │    │
            │  │  ├── pizza_palace_uae → Pool    │    │
            │  │  ├── burger_king_uae  → Pool    │    │
            │  │  └── ...              → Pool    │    │
            │  └────────────────────────────────┘    │
            └───────────────────┬────────────────────┘
                                │
    ┌───────────────────────────┼───────────────────────────┐
    │                           │                           │
┌───▼─────────┐        ┌────────▼──────┐          ┌────────▼──────┐
│  Master DB   │       │ Tenant DB [1] │          │ Tenant DB [N] │
│ restro_master│       │ restro_pizza_ │          │ restro_...    │
│ (AWS RDS)    │       │ palace_uae    │          │               │
└─────────────┘        └──────────────┘          └───────────────┘

    ┌──────────────────────────────────────────────────────┐
    │                  Redis Cluster                        │
    │  - JWT session blacklist                              │
    │  - Per-tenant rate limiting (sliding window)          │
    │  - KDS real-time pub/sub (order → kitchen display)    │
    └──────────────────────────────────────────────────────┘
```

---

## 14. Implementation Phases

### Phase 0 — Bug Fixes (Before Any Feature Work)

- [ ] `Sale.totalCents` delivery-charge exclusion bug fix
- [ ] Sequential per-store invoice numbering (replace random UUID fragment)
- [ ] `Sale.orderId` idempotency on `POST /api/pos/sales`
- [ ] `PurchaseOrderItem.quantityReceived` never written — fix receiving flow

### Phase 1 — Starter Tier (MVP)

- [ ] Multi-tenant infrastructure setup (this architecture)
- [ ] Billing Engine: VAT invoicing, TRN display, Tax/Simplified invoice, Credit notes
- [ ] Cash & Shift Management: `PosShift` + `ShiftEvent` model (PRD Section 17)
- [ ] Manager approval gate for void/discount/refund above configurable threshold
- [ ] Arabic/English bilingual UI + RTL support
- [ ] Offline Mode: IndexedDB queue + `POST /api/pos/sales/sync` endpoint
- [ ] Table Management + KDS real-time integration
- [ ] `POS_WAITER` + `POS_KITCHEN` role additions
- [ ] Role-based login routing + `StateWrapper` refactor

### Phase 2 — Growth Tier

- [ ] QR Ordering (public self-serve)
- [ ] Loyalty & Promotions (accrual/redemption logic)
- [ ] Delivery Aggregation: Talabat, Deliveroo, Careem, Noon Food webhooks
- [ ] Multi-Branch Dashboard with branch-comparison reports
- [ ] VAT summary export for FTA filing
- [ ] Staff performance + cash variance reports

### Phase 3 — Enterprise Tier

- [ ] Open APIs with `/v1/` versioning
- [ ] Predictive insights (real ML model, not static `sales_forecasts` table)
- [ ] Franchise royalty tools
- [ ] E-invoicing ASP integration (PINT-AE transmission to FTA, before mandate deadline)

---

## 15. Open Engineering Questions

| # | Question | Owner | Needed By |
|---|---|---|---|
| 1 | Which UAE acquirer/payment gateway for Phase 1? (affects PCI SAQ type) | Product + Finance | Before Phase 1 sprint |
| 2 | Which ASP for Phase 3 e-invoicing? Any tenant above AED 50M threshold already? | Product + Compliance | Before Phase 3 scoping |
| 3 | Default variance/approval thresholds for shift close and void/refund? | Product + Finance Controller | Before Section 17 build |
| 4 | AWS me-central-1 vs Azure UAE North — final hosting region decision? | Engineering Lead | Before infra setup |
| 5 | Waiter/Kitchen: existing React web app on handheld browser OR dedicated native app? | Product + Engineering | Before Phase 1 sprint |
| 6 | Cash & Shift: POS team only, or joint ownership with HRMS + Accounting teams? | Engineering Lead + Product | Before Section 17 build |
| 7 | New `POS_FINANCE` role OR scope `POS_ADMIN` as read-only? | Product | Before Phase 1 RBAC build |
| 8 | PDPL: default data retention period for inactive customer profiles? | Compliance Advisor | Before CRM build |
| 9 | Certified hardware list: first receipt printers, cash drawers, KDS displays? | Product + Hardware Partner | Before Phase 1 QA |

---

## 16. SchoolManagement → Restro Reference Map

| SchoolManagement File | Restro System File | Action |
|---|---|---|
| `TenantContext.java` | `TenantContext.java` | **Copy as-is — identical** |
| `TenantRoutingDataSource.java` | `TenantRoutingDataSource.java` | **Copy as-is — identical** |
| `TenantDataSourceRegistry.java` | `TenantDataSourceRegistry.java` | **Copy as-is — identical** |
| `TenantSchemaManager.java` | `TenantSchemaManager.java` | **Copy as-is — identical** |
| `TenantDataSourceConfig.java` | `TenantDataSourceConfig.java` | **Copy as-is — identical** |
| `MasterTenant.java` | `MasterTenant.java` | Add `vatTrn`, `subscriptionTier`, UAE fields |
| `TenantDetails.java` | `TenantDetails.java` | Replace school fields with restaurant profile |
| `MasterJpaConfig.java` | `MasterJpaConfig.java` | Update package scan to `com.restrosystem.*` |
| `TenantJpaConfig.java` | `TenantJpaConfig.java` | Update scan + add all new modules |
| `AuthFilter.java` | `AuthFilter.java` | Extend for POS roles + store-scoped filtering |
| `ServiceModule.java` | `ServiceModule.java` | Replace school modules with POS modules |
| `TenantInitializationServiceImpl.java` | `TenantInitializationServiceImpl.java` | Seed UAE COA, 5% VAT, POS roles, first store |
| `TenantStartupConfig.java` | `TenantStartupConfig.java` | **Copy as-is** |
| `LoggingFilter.java` | `LoggingFilter.java` | **Copy as-is** |
| `RateLimitFilter.java` | `RateLimitFilter.java` | **Copy as-is** |

---

*This document is the single source of truth for the Restro System architecture.*  
*Update it before starting any build that touches the tenancy model, module system, or data isolation strategy.*
