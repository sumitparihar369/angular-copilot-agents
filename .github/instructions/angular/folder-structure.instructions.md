# Angular Enterprise Folder Structure Standards

## Architecture Principle

Follow a Feature-Based Architecture.

Rules:

* Organize code by business feature.
* Keep features isolated.
* Avoid cross-feature dependencies.
* Shared code must remain reusable.
* Business logic belongs in services.
* UI logic belongs in components.

---

# Root Structure

src/
├── app/
├── assets/
├── environments/

---

# Application Structure

app/
├── core/
├── shared/
├── features/
├── layouts/
├── state/
├── models/
├── constants/

---

# Core Layer

Purpose:

Application-wide singleton services and infrastructure.

core/
├── guards/
├── interceptors/
├── services/
├── config/
├── auth/

Allowed:

* Authentication
* Authorization
* Global services
* App configuration
* HTTP interceptors

Rules:

* Must not contain feature-specific logic.
* Should be loaded once.

---

# Shared Layer

Purpose:

Reusable UI and utilities.

shared/
├── components/
├── directives/
├── pipes/
├── models/
├── utils/

Rules:

* No business logic.
* No feature-specific code.
* Components must be reusable.

Examples:

Good:

* Button Component
* Modal Component
* Table Component

Bad:

* CustomerDashboardComponent
* LoanApprovalComponent

---

# Features Layer

Purpose:

Business functionality.

features/
├── customer/
├── dashboard/
├── reports/
├── loans/

Rules:

* Every feature should be self-contained.
* Features should not directly depend on each other.
* Feature routes should be lazy loaded.

---

# Feature Structure

Example:

features/
└── customer/
├── pages/
├── components/
├── services/
├── models/
├── state/
├── routes/
└── constants/

---

# Pages

Purpose:

Route-level containers.

pages/
├── customer-list/
├── customer-details/
├── customer-edit/

Rules:

* Can call services.
* Can coordinate data loading.
* Keep business logic minimal.

---

# Components

Purpose:

Reusable feature-specific UI.

components/
├── customer-card/
├── customer-table/
├── customer-filter/

Rules:

* Presentation focused.
* Prefer Input Signals.
* Prefer Output Signals.
* Avoid API calls directly.

---

# Services

Purpose:

Business logic and API communication.

services/
├── customer.service.ts
├── customer-api.service.ts

Rules:

* HttpClient only inside services.
* Components must not call HttpClient directly.
* Handle API transformations here.

---

# Models

Purpose:

Type definitions.

models/
├── customer.model.ts
├── customer-request.model.ts
├── customer-response.model.ts

Rules:

* Strong typing required.
* No any.

---

# State

Purpose:

Feature state management.

state/
├── customer.store.ts
├── customer.signal-store.ts

Preferred:

* Signals
* Signal Store

Avoid:

* Unnecessary Subjects

---

# Routes

Purpose:

Feature routing.

routes/
├── customer.routes.ts

Rules:

* Lazy loaded.
* Keep route configuration simple.

---

# Layouts

Purpose:

Application shell layouts.

layouts/
├── authenticated-layout/
├── public-layout/

Examples:

* Header
* Sidebar
* Footer
* Main Layout

---

# Global State

state/
├── app.store.ts
├── auth.store.ts

Rules:

* Only truly global state belongs here.
* Do not place feature state here.

---

# Constants

constants/
├── api.constants.ts
├── route.constants.ts

Rules:

* Avoid magic strings.
* Centralize reusable constants.

---

# Dependency Rules

Allowed:

Feature
↓
Shared
↓
Core

Not Allowed:

Feature A
↓
Feature B

Feature
↓
Feature
↓
Feature

---

# Angular Standards

Mandatory:

* Standalone Components
* OnPush Change Detection
* Signals Preferred
* Reactive Forms
* Strict TypeScript

---

# Naming Convention

Component

customer-profile.component.ts

Service

customer.service.ts

API Service

customer-api.service.ts

Model

customer.model.ts

Interface

Customer

Enum

customer-status.enum.ts

Constant

customer.constants.ts

Store

customer.store.ts

Signal Store

customer.signal-store.ts

Route

customer.routes.ts

---

# Validation Checklist

Before creating new code verify:

* Correct feature folder selected.
* No duplicate functionality exists.
* Component belongs to the correct layer.
* Service belongs to the correct layer.
* Shared code is truly reusable.
* Feature remains isolated.
* Lazy loading is supported.
