# 🎯 Lead Module — Deep Dive Document
> Rentellor Backend | Last Updated: June 2025

---

## 📌 Overview

The **Lead Module** is the heart of Rentellor's monetization model. It tracks when a **seeker (tenant/buyer)** reveals the contact details of a **property owner/broker**, acting as a credit-based paywall for owner contact information.

### Key Concept
> A **Lead** is created when a seeker pays credits to reveal the owner's contact information on a specific property. One seeker can only reveal contact details for a given property **once** (unique constraint).

---

## 🗂️ Module Location

```
modules/lead/
├── controller/          (empty — lead creation happens in property module)
├── entity/
│   ├── Lead.java                    # Core lead entity
│   ├── LeadChannel.java             # Communication tracking
│   └── enums/
│       ├── LeadStatus.java          # OPEN | CONTACTED | CONVERTED | CLOSED
│       ├── LeadChannelType.java     # WHATSAPP | CALL | EMAIL
│       └── LeadChannelDirection.java # INBOUND | OUTBOUND
├── repository/
│   ├── LeadRepository.java          # All lead queries
│   └── LeadChannelRepository.java   # Channel queries
└── service/             (empty — logic split into admin + property modules)
```

---

## 🗄️ Database Schema

### Table: `leads`

| Column | Type | Constraints | Default | Description |
|--------|------|------------|---------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | — | Unique lead ID |
| `property_id` | BIGINT | FK → properties, NOT NULL | — | The property this lead is for |
| `seeker_user_id` | BIGINT | FK → users, NOT NULL | — | User who revealed the contact |
| `owner_user_id` | BIGINT | FK → users, NOT NULL | — | Owner whose contact was revealed |
| `status` | VARCHAR(20) | NOT NULL | `OPEN` | Current lead status |
| `credits_used` | INT | NOT NULL | `0` | Credits deducted for this reveal |
| `contact_revealed_at` | TIMESTAMP | — | NOW() | When contact was revealed |
| `created_at` | TIMESTAMP | NOT NULL | NOW() | Record creation time |

**Unique Constraint:** `(property_id, seeker_user_id)` → A seeker can only reveal a specific property's owner contact ONCE.

### Table: `lead_channels`

| Column | Type | Constraints | Default | Description |
|--------|------|------------|---------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | — | Unique channel event ID |
| `lead_id` | BIGINT | FK → leads, NOT NULL | — | The parent lead |
| `channel` | VARCHAR(20) | NOT NULL | — | `WHATSAPP`, `CALL`, or `EMAIL` |
| `direction` | VARCHAR(10) | NOT NULL | `OUTBOUND` | `INBOUND` or `OUTBOUND` |
| `initiated_at` | TIMESTAMP | NOT NULL | NOW() | When this contact was initiated |

---

## 📊 Lead Status Lifecycle

```
         Contact Revealed
               │
               ▼
           ┌───────┐
           │  OPEN  │  ← Lead created, no further action from seeker
           └───────┘
               │
      Admin/System updates status
               │
       ┌───────┴───────────────────┐
       │                           │
       ▼                           ▼
 ┌──────────┐               ┌──────────┐
 │CONTACTED │               │  CLOSED  │ ← No longer interested
 └──────────┘               └──────────┘
       │
       ▼
 ┌──────────┐
 │CONVERTED │ ← Deal done, property rented/sold
 └──────────┘
```

| Status | Meaning | Who Sets It |
|--------|---------|-------------|
| `OPEN` | Default state on lead creation | System (auto) |
| `CONTACTED` | Seeker has reached out to owner | Admin |
| `CONVERTED` | Successful rental/sale deal | Admin |
| `CLOSED` | Lead abandoned or irrelevant | Admin |

> ⚠️ **Gap:** Currently only Admin can update status. There is no seeker-facing status update endpoint.

---

## 💰 Credit Flow on Lead Creation

When a seeker reveals owner contact info, the following happens atomically:

```
Seeker clicks "Reveal Contact"
         │
         ▼
Check wallet balance ≥ approval_charge (100 credits default)
         │
    ┌────┴────┐
    │  Pass   │  Fail → 402 INSUFFICIENT_CREDITS
    └────┬────┘
         │
         ▼
Deduct credits from seeker's wallet
wallet.balance -= creditsUsed

         │
         ▼
Create CreditTransaction {
  type: LEAD_REVEAL,
  amount: -creditsUsed (negative),
  referenceId: lead.id
}
         │
         ▼
Create Lead {
  property, seeker, owner,
  status: OPEN,
  creditsUsed: amount
}
```

**Credit config** (from `application-local.yml`):
```yaml
app:
  credits:
    approval-charge: 100      # Property submission hold
    approval-hold-charge: 100 # Approval deduction
```

> The lead reveal cost is currently set to `approvalHoldCharge` (100 credits by default).

---

## 🔌 API Endpoints

### Admin Endpoints (require `ROLE_ADMIN` JWT)

Base path: `/api/v1/admin/leads`

#### 1. List All Leads
```
GET /api/v1/admin/leads
```
**Query Parameters:**
| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | `LeadStatus` | No | Filter by status (`OPEN`, `CONTACTED`, `CONVERTED`, `CLOSED`) |
| `from` | `ISO DateTime` | No | Filter from date (e.g. `2025-01-01T00:00:00`) |
| `to` | `ISO DateTime` | No | Filter to date |
| `page` | int | No | Page number (default: 0) |
| `size` | int | No | Page size (default: 10) |

**Response:** `PaginatedResponse<AdminLeadListItemDto>`
```json
{
  "success": true,
  "data": [
    {
      "id": 42,
      "propertyId": 15,
      "propertyTitle": "3BHK in Bandra West",
      "seekerName": "Raj Kumar",
      "ownerName": "Mehta Properties",
      "status": "OPEN",
      "creditsUsed": 100,
      "createdAt": "2025-06-10T14:32:00"
    }
  ],
  "pagination": { "page": 0, "size": 10, "total": 50 }
}
```

#### 2. Get Lead Details
```
GET /api/v1/admin/leads/{id}
```
**Response:** `ApiResponse<AdminLeadDetailDto>`
```json
{
  "success": true,
  "data": {
    "id": 42,
    "status": "OPEN",
    "creditsUsed": 100,
    "contactRevealedAt": "2025-06-10T14:32:00",
    "createdAt": "2025-06-10T14:32:00",
    "propertyId": 15,
    "propertyTitle": "3BHK in Bandra West",
    "seekerId": 7,
    "seekerName": "Raj Kumar",
    "seekerPhone": "+919876543210",
    "seekerEmail": "raj@example.com",
    "ownerId": 3,
    "ownerName": "Mehta Properties",
    "ownerPhone": "+919123456789",
    "ownerEmail": "mehta@example.com"
  }
}
```

#### 3. Update Lead Status
```
PUT /api/v1/admin/leads/{id}/status
```
**Request Body:**
```json
{ "status": "CONTACTED" }
```
**Response:** `ApiResponse<Void>` (204 No Content on success)

**Side Effects:**
- Change is logged to `admin_audit_log` with action `CHANGE_CONFIG`

---

### Dashboard Analytics Endpoints

```
GET /api/v1/admin/dashboard/analytics/leads?from=2025-01-01&to=2025-06-15
```
Returns `List<GraphPointDto>` — count of **CONVERTED** leads grouped by date.

---

### Property Insights (Owner-facing)

```
GET /api/v1/properties/{id}/insights
```
Returns leads grouped by month for a specific property:
```json
{
  "propertyId": 15,
  "totalCreditsSpent": 500,
  "leads": [
    { "month": "2025-05", "count": 12 },
    { "month": "2025-06", "count": 8 }
  ]
}
```
> Only the **owner** of the property can call this endpoint.

---

### Admin Export

```
GET /api/v1/admin/export/leads?status=OPEN&from=...&to=...
```
Downloads a **CSV file** with columns:
```
ID, PropertyID, PropertyTitle, SeekerName, OwnerName, Status, CreatedAt
```

---

## 🏗️ Architecture & Data Flow

```
Frontend (Seeker)
     │
     │ "Reveal Contact" click
     ▼
PropertyController (or similar)
     │
     ├──► WalletService.deductCredits(seekerId, 100, leadId, "Contact reveal")
     │         └──► CreditTransaction (type=LEAD_REVEAL, amount=-100)
     │
     └──► LeadRepository.save(new Lead)
               └──► leads table

Admin Panel
     │
     ├──► AdminLeadController.listLeads()  →  AdminLeadService  →  LeadRepository
     ├──► AdminLeadController.getLeadDetails()
     └──► AdminLeadController.updateLeadStatus()  →  AdminAuditService (logs change)
```

---

## 🔗 Cross-Module Dependencies

| Depends On | Reason |
|-----------|--------|
| `Property` entity | Each lead references a specific property |
| `User` entity (2x) | Both `seeker` and `owner` are FK to users |
| `WalletService` | Deducts credits on lead creation |
| `CreditTransactionRepository` | Records the `LEAD_REVEAL` transaction |
| `AdminAuditService` | Logs all admin status changes |
| `CreditTransactionRepository` | `PropertyInsightsService` sums credits spent per property |

---

## ⚠️ Current Gaps & Missing Features

| # | Gap | Impact | Priority |
|---|-----|--------|----------|
| 1 | **No user-facing lead creation endpoint** — `lead/controller/` is empty | Seekers cannot reveal contacts via API | 🔴 Critical |
| 2 | **No seeker-facing lead list** — seekers can't see their own revealed contacts | Poor UX for seekers | 🔴 High |
| 3 | **No owner-facing lead notification** — owners don't get notified when someone reveals their contact | Missed engagement opportunity | 🟠 Medium |
| 4 | **Status updates are admin-only** — seekers/owners can't self-update status | Manual admin overhead | 🟡 Low |
| 5 | **No duplicate reveal guard on API** — unique constraint is only at DB level | May cause confusing 500 errors without proper error handling | 🟠 Medium |
| 6 | **`LeadChannel` is never populated** — no service writes to `lead_channels` | Channel tracking feature is incomplete | 🟡 Low |
| 7 | **Lead reveal cost is hardcoded** — uses `approvalHoldCharge` setting | Not semantically correct | 🟡 Low |

---

## 📋 Recommended Implementation Plan

### Phase 1: Core User-Facing Lead API

**New endpoint needed:**
```
POST /api/v1/properties/{propertyId}/reveal-contact
```
**Flow:**
1. Check if lead already exists for `(propertyId, seekerId)` → return existing if yes
2. Check seeker wallet balance ≥ reveal cost
3. Deduct credits via `WalletService.deductCredits()`
4. Create `Lead` record
5. Return owner's contact info (phone + whatsapp)

**New endpoint needed:**
```
GET /api/v1/user/leads
```
Returns list of all leads for the authenticated seeker.

### Phase 2: Owner Notifications

When a lead is created, fire a notification to the property owner:
- Push notification: "Someone revealed your contact for property XYZ"
- SMS/WhatsApp: If notification channels configured

### Phase 3: Lead Channel Tracking

When seeker clicks "Call" or "WhatsApp" button after revealing:
```
POST /api/v1/leads/{leadId}/channels
{ "channel": "WHATSAPP", "direction": "OUTBOUND" }
```
This powers analytics on which channels are most used.

---

## 🔍 Key Repository Queries

```java
// Check if lead already exists (prevent duplicate reveal)
boolean existsByPropertyIdAndSeekerId(Long propertyId, Long seekerId);

// Get all leads by seeker (user-facing list)
List<Lead> findBySeekerId(Long seekerId);

// Get all leads for a property (owner insights)
List<Lead> findByPropertyId(Long propertyId);

// Admin paginated listing with filters
Page<Lead> findByStatusAndDateRange(LeadStatus status, LocalDateTime from, LocalDateTime to, Pageable pageable);

// Dashboard analytics
List<Object[]> countConvertedLeadsByDate(LocalDateTime from, LocalDateTime to);
```

---

## 🧪 Testing Scenarios

| Scenario | Expected Outcome |
|----------|-----------------|
| Seeker with 100 credits reveals contact for first time | Lead created, 100 credits deducted |
| Seeker with 50 credits tries to reveal (cost=100) | `402 INSUFFICIENT_CREDITS` |
| Same seeker reveals same property twice | Should return existing lead (not create duplicate) |
| Admin updates lead status from `OPEN` to `CONVERTED` | Status updated, audit log created |
| Admin updates to same status | No-op (early return, no audit log) |
| Fetch lead details | Returns seeker + owner contact info + property summary |
| Export leads as CSV | Downloads CSV with up to 1000 leads |

---

## 📁 All Relevant Files

| File | Path | Purpose |
|------|------|---------|
| [Lead.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/entity/Lead.java) | `modules/lead/entity/` | Core entity |
| [LeadChannel.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/entity/LeadChannel.java) | `modules/lead/entity/` | Channel tracking entity |
| [LeadStatus.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/entity/enums/LeadStatus.java) | `modules/lead/entity/enums/` | Status enum |
| [LeadChannelType.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/entity/enums/LeadChannelType.java) | `modules/lead/entity/enums/` | Channel type enum |
| [LeadRepository.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/repository/LeadRepository.java) | `modules/lead/repository/` | All DB queries |
| [LeadChannelRepository.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/lead/repository/LeadChannelRepository.java) | `modules/lead/repository/` | Channel queries |
| [AdminLeadController.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/controller/AdminLeadController.java) | `modules/admin/controller/` | Admin REST endpoints |
| [AdminLeadService.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/service/AdminLeadService.java) | `modules/admin/service/` | Admin business logic |
| [AdminLeadDetailDto.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/dto/AdminLeadDetailDto.java) | `modules/admin/dto/` | Lead detail response |
| [AdminLeadListItemDto.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/dto/AdminLeadListItemDto.java) | `modules/admin/dto/` | Lead list item response |
| [AdminLeadStatusRequest.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/dto/AdminLeadStatusRequest.java) | `modules/admin/dto/` | Status update request |
| [WalletService.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/user/service/WalletService.java) | `modules/user/service/` | Credit deduction logic |
| [PropertyInsightsService.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/property/service/PropertyInsightsService.java) | `modules/property/service/` | Property-level lead analytics |
| [AdminExportService.java](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/java/com/rentellor/modules/admin/service/AdminExportService.java) | `modules/admin/service/` | CSV export for leads |
| [003-create-leads.yaml](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/resources/db/changelog/changes/003-create-leads.yaml) | `resources/db/changelog/` | Initial leads table migration |
| [003-create-leads.yaml](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/resources/db/changelog/changes/003-create-leads.yaml) | `resources/db/changelog/` | Initial leads table migration |
| [012-create-lead-tables.yaml](file:///c:/Users/Admin/Downloads/rentallor-main/rentellor-backend/src/main/resources/db/changelog/changes/012-create-lead-tables.yaml) | `resources/db/changelog/` | Added FKs, channels table |

---

---

# 👁️ Owner & Broker Lead Views — Two-Way Lead System

> Owners and Brokers see leads in **two completely different sections** inside the app, each with different data sources, triggers, and credit flows.

---

## Overview: Two Types of Lead Sections

| Feature | Manage Leads | Matching Leads |
|---------|-------------|----------------|
| **Triggered by** | Seeker clicks on owner's property | Platform matching engine |
| **Who pays?** | Seeker pays credits to reveal | Owner/Broker pays 100 coins to see contact |
| **Contact visibility** | Owner sees seeker data automatically | Owner must spend 100 coins to unlock phone number |
| **Lead source** | Reactive — seeker initiated | Proactive — platform generated |
| **Data shown** | Seeker name, profile, intent | Anonymized seeker profile + match score |
| **Contact revealed** | Full seeker contact visible to owner | Only revealed after 100 coin payment |

---

## 🗂️ Section 1: Manage Leads (Seeker-Initiated)

### What This Is

When a **seeker/user browses a property** owned by an owner or broker and **clicks "Reveal Contact"**, the seeker pays credits and a **Lead record** is created. This lead is visible to the property owner under their **"Manage Leads"** section — giving them visibility into who is interested in their property.

### When a Lead Appears in Manage Leads

```
Seeker browsing app
       │
       ▼
Seeker views Owner's property listing
       │
       ▼
Seeker clicks "Reveal Contact" button
       │
       ▼
Seeker wallet deducted (100 credits)
       │
       ├──► Seeker sees → owner phone + whatsapp contact
       │
       └──► Lead created in DB
              { seeker, owner, property, status: OPEN }
                     │
                     ▼
            Owner's "Manage Leads" section
            now shows this seeker's info
```

### What the Owner/Broker Sees in Manage Leads

Each lead card shows:

```
┌─────────────────────────────────────────────────────┐
│  📋 Lead #42                           OPEN          │
│  ─────────────────────────────────────────────────  │
│  🏠 Property: "3BHK in Bandra West" (ID: 15)        │
│                                                     │
│  👤 Seeker: Raj Kumar                               │
│     📞 Phone: +91 98765 43210                       │
│     📧 Email: raj@example.com                       │
│     💬 WhatsApp: +91 98765 43210                    │
│                                                     │
│  🕐 Contact Revealed: 10 Jun 2025, 2:32 PM          │
│  💰 Credits Used by Seeker: 100                     │
│  ─────────────────────────────────────────────────  │
│  [ Mark Contacted ]  [ Mark Converted ]  [ Close ] │
└─────────────────────────────────────────────────────┘
```

**Key Points:**
- Owner/broker sees the **seeker's full contact info for FREE** — the seeker already paid
- Owner can **update the lead status** (Contacted → Converted → Closed)
- Leads are grouped by **property** so the owner can filter by listing
- Sorted by **most recent first**

### API Endpoint for Manage Leads

```
GET /api/v1/user/manage-leads
```
**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `propertyId` | Long | Filter by a specific property |
| `status` | LeadStatus | Filter by `OPEN`, `CONTACTED`, `CONVERTED`, `CLOSED` |
| `page` | int | Page number |
| `size` | int | Page size (default: 10) |

**Response:** Returns list of leads where `owner_user_id = currentUserId`
```json
{
  "data": [
    {
      "leadId": 42,
      "propertyId": 15,
      "propertyTitle": "3BHK in Bandra West",
      "seeker": {
        "name": "Raj Kumar",
        "phone": "+919876543210",
        "email": "raj@example.com",
        "whatsapp": "+919876543210"
      },
      "status": "OPEN",
      "contactRevealedAt": "2025-06-10T14:32:00",
      "creditsUsedBySeeker": 100
    }
  ]
}
```

#### Update Lead Status (Owner Action)
```
PUT /api/v1/user/manage-leads/{leadId}/status
```
```json
{ "status": "CONTACTED" }
```

### Database Query Needed
```java
// Find all leads where the current user is the property owner
Page<Lead> findByOwnerIdOrderByCreatedAtDesc(Long ownerId, Pageable pageable);

// Filter by property + status
Page<Lead> findByOwnerIdAndPropertyIdAndStatus(Long ownerId, Long propertyId, LeadStatus status, Pageable pageable);
```

---

## 🎯 Section 2: Matching Leads (Platform-Generated, 100-Coin Reveal)

### What This Is

The platform's **matching engine** automatically identifies seekers whose **preferences, location, and budget** match an owner/broker's listing criteria — and surfaces those seekers as **Matching Leads**. The seeker has NOT yet contacted the owner, but their intent signals strongly indicate interest.

The owner/broker can **browse these anonymized lead profiles for free**, but must spend **100 coins** to unlock the seeker's phone number and contact them directly.

### How a Matching Lead is Generated

```
Platform Matching Engine (runs nightly or in real-time)
       │
       ▼
Reads all active SeekerProfiles
{ intent: RENT, budget: 20k-35k, BHK: 2, city: Mumbai, locality: Bandra }
       │
       ▼
Finds all owners/brokers whose lead_config matches:
{ city: Mumbai, locality: Bandra, BHK: 2, budget overlap: YES }
       │
       ▼
Calculates match_score (0-100)
       │
  match_score ≥ 60?
       │
      YES
       │
       ▼
Creates SmartLead record
{ seeker_id, owner_id, match_score: 87, status: PENDING }
       │
       ▼
Owner sees new card in "Matching Leads" tab
[🔒 Contact Hidden — Spend 100 Coins to Unlock]
```

### What the Owner/Broker Sees in Matching Leads

Leads appear with **anonymized seeker profile** — no name or phone number until payment:

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Matching Lead #1042          Match Score: 87%   🔴NEW  │
│  ──────────────────────────────────────────────────────── │
│  Intent:       Looking to RENT                            │
│  Budget:       ₹20,000 – ₹35,000/month                   │
│  BHK Needed:   2 BHK                                      │
│  Category:     Apartment                                  │
│  Localities:   Bandra West, Khar                         │
│  Furnishing:   Furnished preferred                        │
│  Distance:     2.3 km from your listing area             │
│  Last Active:  2 hours ago                               │
│  Profile Score: 92/100 (High Intent)                     │
│                                                          │
│  ┌─ Engagement Signals ─────────────────────────────┐   │
│  │  🔍 Searches last 7 days: 8                       │   │
│  │  👁️  Properties viewed: 14                        │   │
│  │  ❤️  Properties saved: 3                          │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  🔒 Contact: [HIDDEN]                                    │
│  ─────────────────────────────────────────────────────  │
│  [ 🔓 Unlock Contact — 100 Coins ]   [ ✗ Not Interested ]│
│                                                          │
│  ⏳ Expires in: 5 days 12 hours                          │
└────────────────────────────────────────────────────────────┘
```

### 100 Coin Reveal Flow

When the owner clicks **"Unlock Contact — 100 Coins"**:

```
Owner clicks "Unlock Contact"
         │
         ▼
System checks: owner wallet balance ≥ 100 coins?
         │
    ┌────┴────┐
    │  Pass   │  Fail → Show "Insufficient Coins" toast
    └────┬────┘
         │
         ▼
Deduct 100 coins from owner/broker wallet
Record CreditTransaction { type: SMART_LEAD_UNLOCK, amount: -100 }
         │
         ▼
SmartLead.status = ACCEPTED
SmartLead.credits_charged = 100
SmartLead.unlocked_at = NOW()
         │
         ▼
Return full seeker contact:
{
  "name": "Raj Kumar",
  "phone": "+919876543210",
  "whatsapp": "+919876543210",
  "email": "raj@example.com"
}
         │
         ▼
Lead card updates to show full contact info
Owner can now call/WhatsApp the seeker directly
```

### What Owner Sees After Unlocking

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Matching Lead #1042          Match Score: 87%  ✅ UNLOCKED│
│  ──────────────────────────────────────────────────────── │
│  Intent:       Looking to RENT                            │
│  Budget:       ₹20,000 – ₹35,000/month                   │
│  BHK Needed:   2 BHK                                      │
│                                                          │
│  👤 Contact Revealed:                                     │
│     Name:     Raj Kumar                                   │
│     📞 Phone:  +91 98765 43210  [ 📋 Copy ] [ 📞 Call ]  │
│     💬 WhatsApp: +91 98765 43210  [ Open WhatsApp ]      │
│     📧 Email:  raj@example.com                            │
│  ─────────────────────────────────────────────────────── │
│  [ ✅ Mark as Contacted ]   [ 💰 Deal Closed ]            │
└────────────────────────────────────────────────────────────┘
```

### If Owner Clicks "Not Interested"

```
SmartLead.status = REJECTED
No credits deducted (free rejection)
Lead is hidden from owner's view
```

### API Endpoints for Matching Leads

#### Get Matching Leads (Anonymized)
```
GET /api/v1/user/matching-leads?status=PENDING&page=0&size=10
```

**Response (before unlocking):**
```json
{
  "data": [
    {
      "smartLeadId": 1042,
      "matchScore": 87,
      "status": "PENDING",
      "expiresAt": "2025-06-20T14:32:00",
      "creditsRequired": 100,
      "seekerProfile": {
        "intent": "RENT",
        "budgetRange": "₹20,000 – ₹35,000/month",
        "preferredBhk": [2],
        "preferredCategories": ["APARTMENT"],
        "preferredLocalities": ["Bandra West", "Khar"],
        "furnishingPreference": "FURNISHED",
        "distanceKm": 2.3,
        "lastActiveAt": "2025-06-15T12:00:00",
        "profileScore": 92,
        "interactionSignals": {
          "searchesLast7Days": 8,
          "propertiesViewed": 14,
          "propertiesSaved": 3
        },
        "contactInfo": null
      }
    }
  ]
}
```

#### Unlock a Matching Lead (100 Coins)
```
POST /api/v1/user/matching-leads/{smartLeadId}/unlock
```
**No request body needed** — deducts 100 coins automatically.

**Response (after unlocking):**
```json
{
  "success": true,
  "data": {
    "smartLeadId": 1042,
    "status": "ACCEPTED",
    "coinsDeducted": 100,
    "contactInfo": {
      "name": "Raj Kumar",
      "phone": "+919876543210",
      "whatsapp": "+919876543210",
      "email": "raj@example.com"
    }
  }
}
```

#### Reject a Matching Lead (Free)
```
POST /api/v1/user/matching-leads/{smartLeadId}/reject
```
**Response:** `{ "success": true }` — No coins deducted.

#### Get Single Matching Lead (after unlock)
```
GET /api/v1/user/matching-leads/{smartLeadId}
```
If already unlocked (`status = ACCEPTED`), returns full contact info without charging again.

---

## 🔁 Complete Owner/Broker Lead Experience Flow

```
Owner / Broker Opens App
         │
         ├──── TAB 1: "Manage Leads" ──────────────────────────────────┐
         │                                                              │
         │     Shows all seekers who revealed contact on your property  │
         │     → Full contact visible immediately (seeker paid already) │
         │     → Can filter by: property, status, date                 │
         │     → Can update status: CONTACTED → CONVERTED → CLOSED     │
         │                                                              │
         └──── TAB 2: "Matching Leads" ─────────────────────────────── ┘
                                                                        │
               Shows platform-matched seekers who haven't contacted yet │
               → See anonymized profile + match score (FREE)            │
               → Click "Unlock" → spend 100 coins → get phone number   │
               → Click "Not Interested" → reject for free              │
               → Leads expire after 7 days if not acted on             │
```

---

## 💳 Credit/Coin Flow Summary

| Action | Who Pays | Amount | Transaction Type |
|--------|----------|--------|-----------------|
| Seeker reveals owner contact | **Seeker** | 100 coins | `LEAD_REVEAL` |
| Owner unlocks matching lead | **Owner/Broker** | 100 coins | `SMART_LEAD_UNLOCK` |
| Owner rejects matching lead | Nobody | 0 | — |
| Owner views manage leads | Nobody | 0 | — |

---

## 🗃️ New Entities & Fields Needed

### Add to `LeadRepository.java`
```java
// Manage Leads — find by owner (sorted newest first)
Page<Lead> findByOwnerIdOrderByCreatedAtDesc(Long ownerId, Pageable pageable);

// Manage Leads — filter by property
Page<Lead> findByOwnerIdAndPropertyId(Long ownerId, Long propertyId, Pageable pageable);

// Manage Leads — filter by status
Page<Lead> findByOwnerIdAndStatus(Long ownerId, LeadStatus status, Pageable pageable);
```

### Add to `SmartLead` entity
```java
@Column(name = "unlocked_at")
private LocalDateTime unlockedAt;   // When the 100-coin unlock happened

@Column(name = "rejected_at")
private LocalDateTime rejectedAt;   // When owner rejected it
```

### New `TransactionType` Enum Value
```java
public enum TransactionType {
    SIGNUP_BONUS,
    LEAD_REVEAL,
    ADMIN_GRANT,
    PLAN_PURCHASE,
    SMART_LEAD_UNLOCK,  // ← NEW: Owner pays 100 coins for matching lead
    PROPERTY_BOOST,
    APPROVAL_HOLD
}
```

---

## 📱 Frontend Screens Summary

### Owner/Broker App — Leads Section

```
Leads
  ├── Manage Leads Tab
  │     ├── Filter by property dropdown
  │     ├── Filter by status pills (All | Open | Contacted | Converted)
  │     └── Lead cards (showing full seeker contact)
  │
  └── Matching Leads Tab
        ├── Filter by match score (All | 80%+ | 90%+)
        ├── Lead cards (anonymized until unlocked)
        │     ├── Match score badge
        │     ├── Seeker intent summary
        │     ├── Location distance
        │     ├── Engagement signals
        │     ├── [Unlock — 100 Coins] button
        │     └── [Not Interested] button
        └── Coin balance widget (so owner knows remaining balance)
```

---

## ⚠️ Additional Gaps for This Feature

| # | Gap | Priority |
|---|-----|----------|
| 14 | **No `GET /user/manage-leads` endpoint** — owners can't fetch their incoming leads | 🔴 Critical |
| 15 | **No owner-side lead status update** — only admin can update status today | 🔴 High |
| 16 | **No `SMART_LEAD_UNLOCK` transaction type** in `TransactionType` enum | 🔴 High |
| 17 | **No `POST /user/matching-leads/{id}/unlock` endpoint** | 🔴 High |
| 18 | **No `POST /user/matching-leads/{id}/reject` endpoint** | 🟠 Medium |
| 19 | **No `unlocked_at` / `rejected_at` fields on SmartLead** | 🟠 Medium |
| 20 | **No notification to owner when new Manage Lead appears** | 🟠 Medium |
| 21 | **No notification to owner when new Matching Lead is available** | 🟠 Medium |

---



> **Vision:** Transform leads from a simple "contact reveal" event into a rich **seeker intelligence profile** that can be actively matched and shared with property owners or brokers who have listings matching the seeker's preferences — creating a **proactive two-way marketplace**.

---

## 💡 The Core Idea

### Current Model (Reactive)
```
Seeker finds property → Seeker pays → Seeker gets owner contact
```

### New Model (Proactive + Intelligent)
```
Seeker searches/browses → System captures intent data
                                │
                                ▼
                    Build a "Seeker Profile"
                    (location, budget, preferences, interests)
                                │
                                ▼
              Match with Owners/Brokers who have listings
              that match the seeker's exact criteria
                                │
                                ▼
              Share enriched lead with matched owner/broker
              (they pay credits to receive the lead)
```

This turns the platform into a **dual-sided marketplace**:
- Seekers get relevant properties surfaced to them
- Owners/Brokers get pre-qualified buyer/tenant leads

---

## 🗄️ New Database Tables

### Table: `seeker_profiles`

Stores the aggregated preference profile for each seeker, updated continuously as they interact with the platform.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `user_id` | BIGINT | FK → users, UNIQUE | One profile per seeker |
| `intent` | VARCHAR(20) | — | `BUY`, `RENT`, `BOTH` |
| `min_budget` | INT | — | Minimum budget (in ₹) |
| `max_budget` | INT | — | Maximum budget (in ₹) |
| `preferred_categories` | TEXT | JSON array | `["APARTMENT","VILLA"]` |
| `preferred_bhk` | TEXT | JSON array | `[1, 2, 3]` — BHK preferences |
| `preferred_area_min_sqft` | INT | — | Minimum area in sqft |
| `preferred_area_max_sqft` | INT | — | Maximum area in sqft |
| `preferred_amenities` | TEXT | JSON array | `["PARKING","LIFT","GYM"]` |
| `preferred_furnishing` | VARCHAR(20) | — | `FURNISHED`, `SEMI`, `UNFURNISHED` |
| `lat` | DECIMAL(10,7) | — | Last known latitude |
| `lon` | DECIMAL(10,7) | — | Last known longitude |
| `geo_accuracy_meters` | INT | — | GPS accuracy of location |
| `preferred_radius_km` | INT | — | Search radius around their location |
| `preferred_cities` | TEXT | JSON array | `["Mumbai","Pune"]` |
| `preferred_localities` | TEXT | JSON array | `["Bandra","Andheri"]` |
| `search_keywords` | TEXT | JSON array | Recent search terms |
| `last_search_at` | TIMESTAMP | — | Last time profile was active |
| `profile_score` | INT | — | AI/rule-based intent score (0–100) |
| `is_active` | BOOLEAN | NOT NULL | `true` = valid matchable profile |
| `created_at` | TIMESTAMP | NOT NULL | Profile creation |
| `updated_at` | TIMESTAMP | NOT NULL | Last update |

---

### Table: `seeker_search_history`

Raw log of every search performed by a seeker — used to derive preferences over time.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `user_id` | BIGINT | FK → users | The seeker |
| `query_text` | VARCHAR(500) | — | Free-text search input |
| `category` | VARCHAR(30) | — | `APARTMENT`, `PLOT`, etc. |
| `city` | VARCHAR(100) | — | City searched |
| `locality` | VARCHAR(200) | — | Locality searched |
| `lat` | DECIMAL(10,7) | — | Search center latitude |
| `lon` | DECIMAL(10,7) | — | Search center longitude |
| `radius_km` | INT | — | Radius used in this search |
| `min_budget` | INT | — | Min budget filter |
| `max_budget` | INT | — | Max budget filter |
| `bhk` | INT | — | BHK filter |
| `result_count` | INT | — | Number of results returned |
| `searched_at` | TIMESTAMP | NOT NULL | When this search happened |

> **Usage:** Aggregated nightly to update `seeker_profiles`. The last 30 searches define the seeker's active interest signals.

---

### Table: `seeker_property_interactions`

Tracks engagement events beyond search — views, saves, time spent.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `user_id` | BIGINT | FK → users | The seeker |
| `property_id` | BIGINT | FK → properties | The property interacted with |
| `event_type` | VARCHAR(30) | NOT NULL | `VIEW`, `SAVE`, `SHARE`, `CALL_INTENT`, `WHATSAPP_INTENT` |
| `time_spent_seconds` | INT | — | For `VIEW` events |
| `source` | VARCHAR(30) | — | `SEARCH`, `RECOMMENDATION`, `DIRECT` |
| `lat` | DECIMAL(10,7) | — | User's location at interaction time |
| `lon` | DECIMAL(10,7) | — | User's location at interaction time |
| `device_type` | VARCHAR(20) | — | `ANDROID`, `IOS`, `WEB` |
| `created_at` | TIMESTAMP | NOT NULL | Event time |

---

### Table: `smart_leads`

The new proactive lead type — generated by the matching engine, not by a user reveal.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `seeker_user_id` | BIGINT | FK → users, NOT NULL | The seeker whose profile matched |
| `match_score` | INT | NOT NULL | Match quality score (0–100) |
| `match_reason` | TEXT | JSON | Why this lead was generated |
| `budget_match` | BOOLEAN | — | Did budget match? |
| `location_match` | BOOLEAN | — | Did location match? |
| `category_match` | BOOLEAN | — | Did category match? |
| `bhk_match` | BOOLEAN | — | Did BHK match? |
| `distance_km` | DECIMAL(5,2) | — | Distance between seeker and property |
| `profile_snapshot` | TEXT | JSON | Snapshot of seeker profile at match time |
| `status` | VARCHAR(20) | NOT NULL | `PENDING`, `SENT`, `ACCEPTED`, `REJECTED`, `EXPIRED` |
| `sent_to_user_id` | BIGINT | FK → users | Owner/broker who received this lead |
| `credits_charged` | INT | — | Credits deducted from receiver |
| `sent_at` | TIMESTAMP | — | When lead was dispatched |
| `expires_at` | TIMESTAMP | — | Lead expiry time (e.g. 7 days) |
| `created_at` | TIMESTAMP | NOT NULL | When matching engine generated it |

---

### Table: `smart_lead_owner_configs`

Owners/Brokers define their "lead subscription" criteria — what type of seekers they want to receive leads for.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `user_id` | BIGINT | FK → users, UNIQUE | Owner/broker |
| `is_active` | BOOLEAN | NOT NULL | Whether they want to receive leads |
| `intent_filter` | VARCHAR(20) | — | `BUY`, `RENT`, `BOTH` |
| `min_budget` | INT | — | Minimum seeker budget |
| `max_budget` | INT | — | Maximum seeker budget |
| `category_filter` | TEXT | JSON array | Property categories they have |
| `bhk_filter` | TEXT | JSON array | BHK types they handle |
| `city_filter` | TEXT | JSON array | Cities they operate in |
| `locality_filter` | TEXT | JSON array | Specific localities |
| `lat` | DECIMAL(10,7) | — | Owner's property coverage center |
| `lon` | DECIMAL(10,7) | — | Owner's property coverage center |
| `radius_km` | INT | — | How far they serve from their center |
| `max_leads_per_day` | INT | — | Daily lead cap (budget control) |
| `credits_per_lead` | INT | — | How many credits per smart lead |
| `created_at` | TIMESTAMP | NOT NULL | |
| `updated_at` | TIMESTAMP | NOT NULL | |

---

## 🏗️ Full Architecture — Smart Lead Flow

```
                          SEEKER SIDE
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
    Searches             Views property          Sets location
         │                     │                     │
         ▼                     ▼                     ▼
  seeker_search_history  seeker_property_       seeker_profiles
                         interactions           (lat, lon updated)

                               │
                    ┌──────────▼──────────┐
                    │   Profile Aggregator  │ (nightly cron / real-time)
                    │  Builds/updates       │
                    │  seeker_profiles      │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Matching Engine     │
                    │                      │
                    │ For each active       │
                    │ seeker profile:       │
                    │  - Find all owners/   │
                    │    brokers whose      │
                    │    smart_lead_owner_  │
                    │    configs match the  │
                    │    seeker criteria    │
                    │  - Compute match score│
                    │  - Create smart_lead  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Lead Dispatcher     │
                    │                      │
                    │ - Check owner credits │
                    │ - Deduct credits_per_ │
                    │   lead from owner     │
                    │ - Send push/email     │
                    │   notification        │
                    │ - Mark as SENT        │
                    └──────────┬──────────┘
                               │
                         OWNER / BROKER SIDE
                               │
                    Owner sees: "New lead matching your criteria!"
                    → Can view seeker's anonymized profile
                    → Can accept → get full seeker contact
                    → Can reject → credits refunded
```

---

## 📊 Match Score Calculation

The match score (0–100) determines lead quality. Higher score = better match.

| Criteria | Weight | How Calculated |
|---------|--------|---------------|
| Budget overlap | 30% | Seeker's budget range vs owner's listing price |
| Location proximity | 25% | Distance between seeker lat/lon and owner's area |
| Property category | 20% | Exact match on `APARTMENT`, `VILLA`, etc. |
| BHK preference | 15% | Seeker's preferred BHK vs owner's available BHK |
| Amenities overlap | 10% | How many preferred amenities the property has |

**Formula:**
```
match_score = (budget_score × 0.30)
            + (location_score × 0.25)
            + (category_score × 0.20)
            + (bhk_score × 0.15)
            + (amenity_score × 0.10)
```

> Only leads with `match_score ≥ 60` are dispatched to owners.

---

## 🔌 New API Endpoints

### Seeker-Facing APIs

#### Save/Update Seeker Profile
```
PUT /api/v1/user/lead-profile
```
```json
{
  "intent": "RENT",
  "minBudget": 15000,
  "maxBudget": 35000,
  "preferredCategories": ["APARTMENT", "STUDIO"],
  "preferredBhk": [1, 2],
  "preferredFurnishing": "SEMI",
  "preferredCities": ["Mumbai"],
  "preferredLocalities": ["Bandra", "Juhu"],
  "preferredRadiusKm": 5,
  "preferredAmenities": ["PARKING", "LIFT"],
  "lat": 19.0596,
  "lon": 72.8295
}
```

#### Get My Seeker Profile
```
GET /api/v1/user/lead-profile
```
Returns current profile + `profileScore` (0–100 indicating how well-defined the profile is).

#### Update Location Only (lightweight)
```
PATCH /api/v1/user/lead-profile/location
```
```json
{ "lat": 19.0596, "lon": 72.8295, "accuracyMeters": 15 }
```
Called periodically by mobile app to keep location fresh.

#### Log Property Interaction
```
POST /api/v1/properties/{id}/interaction
```
```json
{ "eventType": "VIEW", "timeSpentSeconds": 45, "source": "SEARCH" }
```

---

### Owner/Broker-Facing APIs

#### Set Lead Subscription Config
```
PUT /api/v1/user/lead-config
```
```json
{
  "isActive": true,
  "intentFilter": "RENT",
  "minBudget": 10000,
  "maxBudget": 50000,
  "categoryFilter": ["APARTMENT"],
  "bhkFilter": [1, 2],
  "cityFilter": ["Mumbai"],
  "localityFilter": ["Bandra", "Andheri"],
  "lat": 19.0596,
  "lon": 72.8295,
  "radiusKm": 10,
  "maxLeadsPerDay": 5,
  "creditsPerLead": 50
}
```

#### Get Incoming Smart Leads
```
GET /api/v1/user/smart-leads?status=PENDING&page=0&size=10
```
Returns anonymized seeker profiles (no contact info until accepted).

#### Accept / Reject a Smart Lead
```
POST /api/v1/user/smart-leads/{smartLeadId}/accept
POST /api/v1/user/smart-leads/{smartLeadId}/reject
```
- **Accept:** Deducts `creditsPerLead` from owner wallet, returns full seeker contact.
- **Reject:** Credits refunded (if pre-charged), lead marked `REJECTED`.

---

### Admin APIs

#### View All Smart Leads
```
GET /api/v1/admin/smart-leads?status=SENT&from=...&to=...
```

#### View Seeker Profile (for support/moderation)
```
GET /api/v1/admin/users/{userId}/lead-profile
```

#### Trigger Manual Match Run
```
POST /api/v1/admin/smart-leads/run-matching
```
Manually triggers the matching engine for testing/admin use.

---

## 🔒 Privacy & Consent Design

> **Important:** Seeker data must be handled with explicit consent. The following design ensures GDPR/DPDP (India) compliance.

| Concern | Design Decision |
|---------|----------------|
| **Location sharing** | Opt-in only; seeker explicitly enables location tracking |
| **Profile sharing with owners** | Seeker sees "Allow your profile to be shared with matching owners?" toggle |
| **Contact reveal** | Owner only gets seeker's phone/email AFTER accepting the lead AND seeker consented to sharing |
| **Data retention** | Search history older than 90 days is auto-purged |
| **Anonymization** | Owners see anonymized profile (no name, phone) until lead is accepted |
| **Profile deletion** | Seeker can delete their profile via `DELETE /api/v1/user/lead-profile` |

### Consent Flags (add to `seeker_profiles` table)

| Column | Type | Description |
|--------|------|-------------|
| `consent_location_tracking` | BOOLEAN | Agreed to location tracking |
| `consent_profile_sharing` | BOOLEAN | Agreed to share profile with owners |
| `consent_contact_sharing` | BOOLEAN | Agreed to share contact details |
| `consent_given_at` | TIMESTAMP | When consent was last given |

---

## 📋 Implementation Phases

### Phase 4: Data Collection Layer

**Goal:** Start capturing seeker intent silently.

- [ ] Create `seeker_search_history` table + Liquibase migration
- [ ] Create `seeker_property_interactions` table + migration
- [ ] Add search logging to property search endpoint (fire-and-forget, async)
- [ ] Add interaction logging endpoint `POST /api/v1/properties/{id}/interaction`
- [ ] No UI changes needed — purely backend data collection

### Phase 5: Seeker Profile System

**Goal:** Let seekers explicitly set their preferences.

- [ ] Create `seeker_profiles` table + migration
- [ ] Build `SeekerProfileService` with CRUD operations
- [ ] `PUT /api/v1/user/lead-profile` — save/update preferences
- [ ] `GET /api/v1/user/lead-profile` — get own profile
- [ ] `PATCH /api/v1/user/lead-profile/location` — update lat/lon
- [ ] Add consent flags and consent flow to onboarding
- [ ] Profile completeness score (0–100)

### Phase 6: Owner/Broker Lead Config

**Goal:** Let owners subscribe to receive smart leads.

- [ ] Create `smart_lead_owner_configs` table + migration
- [ ] Build `LeadConfigService`
- [ ] `PUT /api/v1/user/lead-config` — save subscription preferences
- [ ] Show credit cost per lead in owner dashboard
- [ ] Admin view of all owner configs

### Phase 7: Matching Engine

**Goal:** Automatically match seekers to owners.

- [ ] Create `smart_leads` table + migration
- [ ] Build `SmartLeadMatchingService`
- [ ] Implement match score calculator
- [ ] Schedule nightly matching job (`@Scheduled` or Quartz)
- [ ] Accept/Reject endpoints with credit deduction
- [ ] Notification dispatch on new lead received

### Phase 8: Analytics & Reporting

- [ ] Admin dashboard: Smart lead conversion rates
- [ ] Owner dashboard: Lead quality scores over time
- [ ] Seeker dashboard: How many owners have been matched

---

## 🗂️ Updated Module Structure (After Implementation)

```
modules/lead/
├── controller/
│   ├── LeadController.java              # User-facing reveal contact
│   ├── SeekerProfileController.java     # Seeker profile management
│   ├── LeadConfigController.java        # Owner lead subscription config
│   └── SmartLeadController.java         # Smart lead accept/reject
├── entity/
│   ├── Lead.java                        # Contact-reveal lead (existing)
│   ├── LeadChannel.java                 # Channel tracking (existing)
│   ├── SeekerProfile.java               # NEW: preferences + location
│   ├── SeekerSearchHistory.java         # NEW: search logs
│   ├── SeekerPropertyInteraction.java   # NEW: engagement events
│   ├── SmartLead.java                   # NEW: matched/proactive lead
│   ├── SmartLeadOwnerConfig.java        # NEW: owner subscription config
│   └── enums/
│       ├── LeadStatus.java              # OPEN | CONTACTED | CONVERTED | CLOSED
│       ├── SmartLeadStatus.java         # NEW: PENDING | SENT | ACCEPTED | REJECTED | EXPIRED
│       ├── SeekingIntent.java           # NEW: BUY | RENT | BOTH
│       ├── InteractionEventType.java    # NEW: VIEW | SAVE | SHARE | CALL_INTENT
│       ├── LeadChannelType.java         # WHATSAPP | CALL | EMAIL
│       └── LeadChannelDirection.java    # INBOUND | OUTBOUND
├── repository/
│   ├── LeadRepository.java
│   ├── LeadChannelRepository.java
│   ├── SeekerProfileRepository.java     # NEW
│   ├── SeekerSearchHistoryRepository.java # NEW
│   ├── SeekerPropertyInteractionRepository.java # NEW
│   ├── SmartLeadRepository.java         # NEW
│   └── SmartLeadOwnerConfigRepository.java # NEW
└── service/
    ├── LeadService.java                 # Contact reveal logic
    ├── SeekerProfileService.java        # Profile CRUD + score
    ├── SeekerInteractionService.java    # Log interactions + searches
    ├── LeadConfigService.java           # Owner config CRUD
    ├── SmartLeadMatchingService.java    # Matching engine core
    └── SmartLeadDispatchService.java    # Credit deduction + notifications
```

---

## 🔢 Data Snapshot — What an Enriched Seeker Profile Looks Like

When an owner receives a smart lead, they see an anonymized snapshot:

```json
{
  "smartLeadId": 1042,
  "matchScore": 87,
  "matchReason": {
    "budgetMatch": true,
    "locationMatch": true,
    "categoryMatch": true,
    "bhkMatch": true,
    "distanceKm": 2.3
  },
  "seekerProfile": {
    "intent": "RENT",
    "budgetRange": "₹20,000 – ₹35,000/month",
    "preferredBhk": [2],
    "preferredCategories": ["APARTMENT"],
    "preferredLocalities": ["Bandra West", "Khar"],
    "furnishingPreference": "FURNISHED",
    "preferredAmenities": ["PARKING", "LIFT"],
    "distanceFromArea": "2.3 km from your listing area",
    "lastActiveAt": "2 hours ago",
    "profileScore": 92,
    "interactionSignals": {
      "propertiesViewed": 14,
      "searchesLast7Days": 8,
      "intentLevel": "HIGH"
    }
  },
  "creditsRequired": 50,
  "expiresIn": "5 days 12 hours"
}
```

> Contact details (`name`, `phone`, `email`) are revealed only after **accepting** and paying the credits.

---

## ⚠️ Updated Gaps Table

| # | Gap | Impact | Priority |
|---|-----|--------|----------|
| 1 | **No user-facing lead creation endpoint** | Seekers cannot reveal contacts via API | 🔴 Critical |
| 2 | **No seeker-facing lead list** | Poor UX for seekers | 🔴 High |
| 3 | **No owner-facing lead notification** | Missed engagement opportunity | 🟠 Medium |
| 4 | **Status updates are admin-only** | Manual admin overhead | 🟡 Low |
| 5 | **No duplicate reveal guard on API** | Confusing 500 errors | 🟠 Medium |
| 6 | **`LeadChannel` is never populated** | Channel tracking incomplete | 🟡 Low |
| 7 | **Lead reveal cost is hardcoded** | Not semantically correct | 🟡 Low |
| 8 | **No seeker profile system** | Cannot build smart matching | 🔴 **New — High** |
| 9 | **No search history capture** | Cannot derive intent signals | 🔴 **New — High** |
| 10 | **No property interaction tracking** | No engagement analytics | 🟠 **New — Medium** |
| 11 | **No smart lead matching engine** | Platform is purely reactive | 🟠 **New — Medium** |
| 12 | **No owner lead subscription config** | Owners cannot opt-in to leads | 🟠 **New — Medium** |
| 13 | **No consent management** | Privacy/compliance risk | 🔴 **New — High** |
