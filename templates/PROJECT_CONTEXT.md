# PROJECT_CONTEXT Template

> This document is a **template and style guide** for writing high-quality `project.ctx` files — detailed product context documents that give AI assistants, new team members, and stakeholders a complete understanding of your application. Copy the structure below, replace the placeholder values (wrapped in `{{ }}`), and remove any sections that don't apply to your project.

---

## Why a PROJECT_CONTEXT file?

A `project.ctx` file acts as a **living specification** of your application. It describes what the product does, who it's for, every page and feature, shared components, security model, and deployment options. This enables:

- **AI-assisted development:** LLMs can generate accurate code, tests, and documentation when they understand the full product.
- **Faster onboarding:** New developers can read one file and understand the entire application.
- **Consistent decisions:** Designers, PMs, and engineers share a single source of truth.

---

## Writing Tips

1. **Be exhaustive** — Every page, modal, filter, and action should be documented. The more detail, the more useful the context.
2. **Use consistent structure** — Follow the same heading hierarchy and bullet patterns throughout.
3. **Keep it updated** — Update this file as part of every PR that adds or changes a feature.
4. **Lead with purpose** — Every section should start with a **Purpose** statement explaining *why* this page/feature exists.
5. **Show relationships** — Link pages to each other (e.g., "Navigate to Devices page from Dashboard").
6. **Document modals separately** — Modals are distinct interaction units; list their fields and actions explicitly.
7. **Include constraints** — Note subscription gating, permission requirements, and feature flags.

---

## Template starts here

---

# {{ Project Name }} - {{ Short Tagline }}

## Overview

**{{ Project Name }}** is a {{ platform type (e.g., "cloud-based", "self-hosted", "hybrid") }} {{ product category (e.g., "video surveillance platform", "project management tool", "e-commerce platform") }} designed for {{ primary use case }}. It serves as {{ role in the user's workflow (e.g., "a centralized control center", "a single pane of glass", "the primary workspace") }} where {{ target user personas (e.g., "security teams, business operators, and administrators") }} can {{ list of 3-5 core verbs/actions (e.g., "monitor live feeds, review recorded footage, receive alerts, and collaborate on incidents") }}.

The platform is built for {{ target audience scope (e.g., "organizations of all sizes—from small businesses to enterprises") }}. It offers {{ 3-5 key value propositions (e.g., "real-time monitoring, intelligent alerts, advanced analytics, and comprehensive access control") }}.

---

## Core Capabilities

> List 3–6 capability groups. Each group should have 3–7 bullet points describing what the user can do.

### {{ Capability Group 1 (e.g., "Real-Time Monitoring") }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}

### {{ Capability Group 2 (e.g., "Data Management & Search") }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}

### {{ Capability Group 3 (e.g., "Intelligent Analysis") }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}

### {{ Capability Group 4 (e.g., "Access Management") }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}
- {{ Action or feature }}

---

## Pages & Features Breakdown

> Document **every page** in your application. Use sequential numbering. For pages with sub-pages (detail views), use decimal notation (e.g., 10.1).

---

### 1. {{ Page Name (e.g., "Dashboard") }}
**Purpose:** {{ One-sentence description of why this page exists and what value it provides. }}

**Main Features:**
- **{{ Feature/Block Name }}:** {{ Description of what it shows or does }}
- **{{ Feature/Block Name }}:** {{ Description of what it shows or does }}
- **{{ Feature/Block Name }}:** {{ Description of what it shows or does }}
- **{{ Feature/Block Name }}:** {{ Description of what it shows or does }}

**Interactive Elements:**
- {{ Clickable element and what it does }}
- {{ Navigation shortcut and destination }}
- {{ Status indicators and their meanings }}

---

### 2. {{ Page Name (e.g., "List/Index Page") }}
**Purpose:** {{ One-sentence description. }}

**Main Features:**
- {{ Feature description }}
- {{ Feature description }}
- {{ Feature description }}

**Filtering & Sorting:**
- {{ Filter option (e.g., "Search by name") }}
- {{ Filter option (e.g., "Filter by site") }}
- {{ Sort option (e.g., "Sort by date, name, status") }}
- {{ View toggle (e.g., "Grid and list view toggle") }}

---

### 3. {{ Page Name (e.g., "Live View / Real-Time Page") }}
**Purpose:** {{ One-sentence description. }}

**Main Features:**
- **{{ Feature Name }}:** {{ Description with technology notes (e.g., "WebRTC or HLS-based streaming") }}
- **{{ Feature Name }}:** {{ Description }}
- **{{ Feature Name }}:** {{ Description }}

**Filtering & Layout:**
- {{ Layout option (e.g., "Grid layout toggle: 2x2, 3x3, 4x4") }}
- {{ Search/filter option }}
- {{ Configuration option }}

**{{ Domain-Specific Capabilities (e.g., "Stream Capabilities") }}:**
- {{ Capability with subscription note if applicable }}
- {{ Capability }}
- {{ Capability }}

---

### 4. {{ Page Name (e.g., "Detail/Record View Page") }}
**Purpose:** {{ One-sentence description. }}

**Main Features:**
- **{{ Navigation Feature }}:** {{ e.g., "Calendar-based browsing by date" }}
- **{{ Visualization Feature }}:** {{ e.g., "Timeline view with visual markers" }}
- **{{ Content Feature }}:** {{ e.g., "Full content viewer with controls" }}
- **{{ Export Feature }}:** {{ e.g., "Download or share functionality" }}

**Filtering Options:**
- {{ Filter (e.g., "Date range selection") }}
- {{ Filter (e.g., "Entity selection with multi-select") }}
- {{ Filter (e.g., "Category/type filtering") }}

**Modals:**
- **{{ Modal Name (e.g., "Export Modal") }}:**
  - {{ Field or feature }}
  - {{ Field or feature }}
  - {{ Constraint (e.g., "Maximum 200 items per export") }}
  - {{ UX detail (e.g., "Progress tracking with download link") }}

**Actions:**
- {{ Action button and behavior }}
- {{ Action button and behavior }}
- {{ Empty state behavior }}

---

### 5. {{ Page Name (e.g., "Analytics / Reports") }}
**Purpose:** {{ One-sentence description. }}

**KPI Cards:**
- {{ Metric name and description }}
- {{ Metric name and description }}
- {{ Metric name and description }}

**Charts ({{ charting library, e.g., "ApexCharts" }}):**
- **{{ Chart Name }}:** {{ Chart type }} showing {{ what data, over what time period }}
  - {{ Toggle/filter option }}
  - {{ Toggle/filter option }}
- **{{ Chart Name }}:** {{ Description }}

**Tables:**
- {{ Table description with column list }}

**Filtering:**
- {{ Filter }}
- {{ Filter }}

---

### 6. {{ Page Name (e.g., "Notifications / Alerts List") }}
**Purpose:** {{ One-sentence description. }}

**Main Features:**
- {{ Feature (e.g., "Chronological list of triggered alerts") }}
- {{ Feature (e.g., "Read/unread status tracking") }}
- {{ Feature (e.g., "Create case/task from notification") }}

**Filtering:**
- {{ Filter }}
- {{ Filter }}
- {{ Visibility filter (e.g., "all/read/unread toggle") }}

**Modals:**
- **{{ Modal Name (e.g., "Create Task Modal") }}:**
  - {{ Field }}
  - {{ Field }}
  - {{ Linked entity }}

- **{{ Modal Name (e.g., "Share Modal") }}:**
  - {{ Feature }}
  - {{ Feature }}

**Actions:**
- {{ Bulk action (e.g., "Mark all as read") }}
- {{ Individual action }}
- {{ Pagination (e.g., "Infinite scroll with load more") }}

---

### 7. {{ Page Name (e.g., "Entity Management Page") }}
**Purpose:** {{ One-sentence description. }}

**Main Page Features:**
- {{ List/grid display }}
- {{ Status indicators }}
- {{ Search and filter }}

**Modals:**
- **{{ Add/Edit Modal Name }}:**
  - {{ Field }}
  - {{ Field }}
  - {{ Picker/selector component }}
  - {{ Validation rule }}

- **{{ Delete Modal Name }}:** Confirmation dialog for deletion

**{{ Entity }} Card/Row Information:**
- {{ Data field }}
- {{ Data field }}
- {{ Status indicator }}
- {{ Action buttons }}

---

### 7.1 {{ Entity Detail Page }}
**Purpose:** In-depth view and management of a single {{ entity }}.

**Tabs:**

**{{ Tab 1 Name (e.g., "Overview") }}:**
- **{{ Block Name }}:** {{ Description }}
- **{{ Block Name }}:** {{ Description with sub-items }}
  - {{ Sub-item }}
  - {{ Sub-item }}
- **{{ Block Name }}:** {{ Description }}

**{{ Tab 2 Name (e.g., "Permissions") }}:**
- {{ Permission control }}
- {{ Permission control }}
- {{ Summary view }}

**{{ Tab 3 Name (e.g., "Configuration") }}:**
- **{{ Settings Group }}:**
  - {{ Setting field }}
  - {{ Setting field }}
- **{{ Settings Group }}:**
  - {{ Interactive tool (e.g., "Canvas-based drawing tool") }}
  - {{ CRUD operations }}

**Modals:**
- **{{ Edit Entity Modal }}:**
  - {{ Field list }}

**Actions:**
- {{ Action and behavior }}
- {{ Action and behavior }}

---

### 8. {{ Organizational Page (e.g., "Sites / Locations / Workspaces") }}
**Purpose:** {{ One-sentence description of how entities are organized. }}

**Main Features:**
- {{ Listing with visual indicators }}
- {{ Map or spatial component }}
- {{ Grouping capability }}

**Modals:**
- **{{ Add/Edit Modal }}:**
  - {{ Name and description fields }}
  - {{ Address/location field with autocomplete }}
  - {{ Visual configuration (e.g., "badge with initials and color") }}
  - {{ Assignment picker(s) }}
  - {{ Validation rules }}

- **{{ Delete Modal }}:** Confirmation dialog

---

### 8.1 {{ Organization Detail Page }}
**Purpose:** In-depth view of a specific {{ organization unit }}.

**Tabs:**

**Overview Tab:**
- **KPI Cards:** {{ Relevant metrics }}
- **{{ Info Block }}:** {{ Details with map/visual }}
- **{{ Related Items Block }}:** {{ List of related entities }}

**{{ Tab 2 (e.g., "Floor Plans / Layout") }}:**
- {{ Visual management feature }}
- {{ Upload/positioning capability }}

**{{ Tab 3 (e.g., "Assigned Items") }}:**
- {{ Grid/list of assigned entities }}
- {{ Assignment controls }}

**{{ Tab 4 (e.g., "Live View / Activity") }}:**
- {{ Real-time view scoped to this organization }}

---

### 9. {{ Grouping Page (e.g., "Groups / Tags / Categories") }}
**Purpose:** Create logical groupings of {{ entities }}.

**Group Types:**
- **{{ Type 1 }}:** {{ Description (e.g., "Collections of sites") }}
- **{{ Type 2 }}:** {{ Description (e.g., "Collections of devices") }}

**Main Features:**
- {{ Separate lists per type }}
- {{ Type filter toggle }}
- {{ Visual identifiers (badges, colors) }}

**Modals:**
- **{{ Add/Edit Group Modal }}:**
  - {{ Name and description }}
  - {{ Type selection }}
  - {{ Visual configuration }}
  - {{ Assignment picker(s) }}

- **{{ Delete Group Modal }}:** Confirmation dialog

---

### 10. {{ Automation/Rules Page (e.g., "Alerts / Workflows / Automations") }}
**Purpose:** Configure automated {{ actions/notifications }} based on {{ triggers/events }}.

**Main Features:**
- {{ Rule listing with enable/disable toggle }}
- {{ Scope indicator (personal vs. system-wide) }}
- {{ Suggestion/request feature }}

**Modals:**
- **{{ Add/Edit Rule Modal }}:** (Multi-tab interface)
  
  **{{ Tab: General Info }}:**
  - {{ Title and description }}
  - {{ Classification/category selection }}
  
  **{{ Tab: Schedule }}:**
  - {{ Weekly schedule configuration }}
  - {{ Time range selection per day }}
  - {{ Precision level (e.g., "15-minute intervals") }}
  
  **{{ Tab: Triggers/Inputs }}:**
  - {{ Input/trigger selection }}
  - {{ Logic toggle (AND/OR) }}
  
  **{{ Tab: Conditions }}:**
  - {{ Condition definition (e.g., "region of interest drawing") }}
  - {{ Interactive tool }}
  
  **{{ Tab: Actions/Channels }}:**
  - {{ Action/output selection }}
  - {{ Channel configuration }}
  - {{ Per-channel settings }}

- **{{ Delete Rule Modal }}:** Confirmation dialog
- **{{ Suggest Rule Modal }}:** Free-text request for new types

---

### 11. {{ Notification Channels Page (e.g., "Channels / Integrations") }}
**Purpose:** Configure how {{ notifications/alerts }} are delivered.

**Available Channels:**

| Channel | Configuration Fields |
|---------|---------------------|
| **{{ Channel 1 (e.g., "Email") }}** | {{ Fields (e.g., "Email address") }} |
| **{{ Channel 2 (e.g., "Slack") }}** | {{ Fields (e.g., "Webhook URL, bot name") }} |
| **{{ Channel 3 (e.g., "Webhook") }}** | {{ Fields (e.g., "URL endpoint") }} |
| **{{ Channel 4 }}** | {{ Fields }} |

**Features:**
- Search and sort channels
- Test notification sending
- Enable/disable per channel
- Channel suggestion feature

---

### 12. {{ User Management Page (e.g., "Accounts / Users / Members") }}
**Purpose:** Manage user access to the platform.

**Main Features:**
- User listing with roles
- {{ Assignment scope (e.g., "Site/device assignment per user") }}
- Role assignment
- Search and sort

**Modals:**
- **{{ Add/Edit User Modal }}:**
  - Username and email
  - Password (for new accounts)
  - Role selection
  - {{ Scope assignment pickers (e.g., "site, group, entity pickers") }}
  - {{ SSO indicator if applicable }}

- **{{ Delete User Modal }}:** Confirmation dialog

**List Columns:**
- {{ Column (e.g., "Username") }}
- {{ Column (e.g., "Email") }}
- {{ Column (e.g., "Role badge") }}
- {{ Column (e.g., "Last login") }}
- Action buttons

---

### 13. {{ Roles / Permissions Page }}
**Purpose:** Define permission templates for users.

**Role Types:**
- **Custom Roles:** User-created permission sets
- **System Roles:** Default roles (read-only)

**Modals:**
- **{{ Add/Edit Role Modal }}:**
  - Role name and description
  - {{ Permission picker (e.g., "page/feature permission matrix") }}
  - Read-only indicator for system roles

- **{{ Delete Role Modal }}:** Confirmation dialog

**Features:**
- Search and sort roles
- Permission preview per role

---

### 14. {{ Profile / Account Settings Page }}
**Purpose:** Manage personal account settings.

**Navigation Sections:**
- Edit Profile
- Change Password
- {{ Security feature (e.g., "Multi-Factor Authentication") }}
- {{ Owner-only feature (e.g., "Access Tokens") }}
- {{ Audit feature (e.g., "Login Audit") }}

**Edit Profile Section:**
- {{ Field list (e.g., "Username (read-only), first name, last name, email, timezone") }}
- {{ Owner-only fields (e.g., "Billing address, company name, VAT number") }}

**Change Password Section:**
- Current password, new password, confirm password
- Validation messages

**{{ Security Feature (e.g., "MFA") }} Section:**
- **Setup Modal:** {{ Steps (e.g., "QR code, authenticator instructions, code validation") }}
- **Disable Modal:** Confirmation with security warning

**{{ Access Tokens Section (if applicable) }}:**
- Token listing with creation date, last used, description
- **Generate Token Modal:** Description, expiration, one-time display
- **Delete Token Modal:** Confirmation dialog

**{{ Audit Section (if applicable) }}:**
- {{ History table with columns (e.g., "IP, timestamp, device/browser, location") }}

---

### 15. {{ Subscription / Plans Page (if applicable) }}
**Purpose:** Manage subscription and billing.

**KPI Cards:**
- {{ Metric (e.g., "Active plan status") }}
- {{ Metric (e.g., "Usage percentage") }}
- {{ Metric (e.g., "Storage connection status") }}

**Sections:**
- **Overview:** Plan status, billing cycle, cancel/resume/change options
- **{{ Credentials Block }}:** {{ Platform credentials for external integrations }}
- **{{ External Service Settings }}:** {{ Connection configuration with test button }}
- **Billing & Invoices:** Payment method, invoice history
- **Usage Limits:** {{ Usage charts and warnings }}

---

### 16. {{ Settings Page }}
**Purpose:** Configure platform-wide settings.

**Features:**
- {{ Setting category (e.g., "Label management") }}
- {{ Setting category (e.g., "Display preferences") }}
- {{ Setting category (e.g., "Theme settings / dark mode") }}

---

### {{ N. Additional Pages }}

> Repeat the page template for any additional pages in your application. Common additions include:
> - **{{ Storage/Vault Page }}** — Long-term data storage with subscription gating
> - **{{ Advanced Analytics Page }}** — Specialized charts, flow analysis, heatmaps
> - **{{ I/O Management Page }}** — Hardware inputs/outputs with trigger controls
> - **{{ Visual Layout Page (e.g., "Floor Plans") }}** — Drag-and-drop spatial management
> - **{{ Shared Views Page (e.g., "Video Wall") }}** — Configurable display layouts for control rooms

---

## Shared Components & Widgets

> Document reusable UI components grouped by category. This helps developers understand what building blocks are available and maintain consistency.

### Modal System
All modals follow a consistent pattern:
- `<Modal>` wrapper with open state control
- `<ModalHeader>` with title, subtitle, and close button
- `<ModalBody>` for content
- `<ModalActions>` with left/right button alignment

### Form Components
- **{{ Component }}:** {{ Description (e.g., "Action buttons with icons and types") }}
- **{{ Component }}:** {{ Description (e.g., "Search input with change callback") }}
- **{{ Component }}:** {{ Description (e.g., "Multi-selection dropdown") }}
- **{{ Component }}:** {{ Description (e.g., "Calendar date selection") }}
- **{{ Component }}:** {{ Description (e.g., "Toggle switch for boolean values") }}
- **{{ Component }}:** {{ Description (e.g., "Time range slider for schedules") }}
- **{{ Component }}:** {{ Description (e.g., "Address autocomplete field") }}

### Display Components
- **{{ Component }}:** {{ Description (e.g., "Status indicator badges") }}
- **{{ Component }}:** {{ Description (e.g., "KPI card with metric display") }}
- **{{ Component }}:** {{ Description (e.g., "Progress bar visualization") }}
- **{{ Component }}:** {{ Description (e.g., "Content card with icon, title, subtitle") }}
- **{{ Component }}:** {{ Description (e.g., "Content container with header/body/footer") }}

### Content Components
- **{{ Component }}:** {{ Description (e.g., "Navigation breadcrumb") }}
- **{{ Component }}:** {{ Description (e.g., "Empty state placeholder with action") }}
- **{{ Component }}:** {{ Description (e.g., "Alert/info message box") }}
- **{{ Component }}:** {{ Description (e.g., "Infinite scroll loader") }}
- **{{ Component }}:** {{ Description (e.g., "Data table with sortable headers") }}

### Media Components
- **{{ Component }}:** {{ Description (e.g., "Live streaming with WebRTC/HLS") }}
- **{{ Component }}:** {{ Description (e.g., "Video player for recordings") }}
- **{{ Component }}:** {{ Description (e.g., "Canvas drawing tool for regions/lines") }}
- **{{ Component }}:** {{ Description (e.g., "Interactive map component") }}

### Pickers
- **{{ Picker }}:** {{ Description (e.g., "Entity selection component") }}
- **{{ Picker }}:** {{ Description (e.g., "Location selection component") }}
- **{{ Picker }}:** {{ Description (e.g., "Channel selection component") }}
- **{{ Picker }}:** {{ Description (e.g., "Category/classification selection") }}
- **{{ Picker }}:** {{ Description (e.g., "Tag/label selection") }}

---

## Security Features

### Authentication
- **{{ Method 1 (e.g., "Username/Password") }}:** {{ Description }}
- **{{ Method 2 (e.g., "Multi-Factor Authentication") }}:** {{ Description (e.g., "TOTP-based one-time codes") }}
- **{{ Method 3 (e.g., "Single Sign-On") }}:** {{ Description (e.g., "SAML/OAuth enterprise integration") }}
- **{{ Method 4 (e.g., "Session Management") }}:** {{ Description }}

### Encryption
- **{{ Encryption feature (e.g., "End-to-End Encryption") }}:** {{ Description }}
- **{{ Transport security (e.g., "HTTPS/TLS") }}:** {{ Description }}
- **{{ Credential storage }}:** {{ Description }}

### Access Control
- **{{ RBAC }}:** {{ Description (e.g., "Fine-grained role-based permissions") }}
- **{{ Page-Level Permissions }}:** {{ Description }}
- **{{ Entity Permissions }}:** {{ Description (e.g., "Per-device feature restrictions") }}
- **{{ Scoped Access }}:** {{ Description (e.g., "Limit users to specific locations") }}

### API Security
- **{{ Token type (e.g., "Access Tokens") }}:** {{ Description }}
- **{{ Expiration policy }}:** {{ Description }}
- **{{ Revocation mechanism }}:** {{ Description }}

---

## Subscription Tiers (if applicable)

### Plan Levels
- **{{ Tier 1 (e.g., "Free/Basic") }}:** {{ Description }}
- **{{ Tier 2 (e.g., "Pro/Silver") }}:** {{ Description }}
- **{{ Tier 3 (e.g., "Business/Gold") }}:** {{ Description }}
- **{{ Tier 4 (e.g., "Enterprise") }}:** {{ Description }}

### Feature Gating
- {{ Feature }} ({{ required tier }}+)
- {{ Feature }} ({{ required tier }}+)
- {{ Feature }} ({{ required tier }}+)
- {{ Feature }} (varies)

---

## Installation / Deployment Methods (if applicable)

> Document all supported ways to deploy or install the application or its agents/clients.

The platform supports the following deployment options:

1. **{{ Method 1 (e.g., "Docker") }}:** {{ Description (e.g., "Pre-built images for amd64, armv7, arm64") }}
2. **{{ Method 2 (e.g., "Kubernetes") }}:** {{ Description }}
3. **{{ Method 3 (e.g., "Native / Manual") }}:** {{ Description }}
4. **{{ Method 4 }}:** {{ Description }}

Each method requires:
1. {{ Step 1 (e.g., "Install agent/client software") }}
2. {{ Step 2 (e.g., "Configure connection settings") }}
3. {{ Step 3 (e.g., "Enter platform credentials") }}
4. {{ Step 4 (e.g., "Verify connection in platform UI") }}

---

## Configuration & Customization

### Environment Configuration
- Environment files for different deployments:
  - Development
  - Staging
  - Production
  - {{ Other (e.g., "Demo") }}
- Feature flags for enabling/disabling functionality
- API endpoint configuration
- {{ Service-specific settings (e.g., "Message broker settings") }}

### UI Customization
- {{ Customization option (e.g., "Custom page titles") }}
- {{ Customization option (e.g., "Entity terminology customization") }}
- {{ Customization option (e.g., "Theme / dark mode support") }}
- {{ Customization option (e.g., "Brand customization options") }}

### Deployment Options
- **{{ Option 1 (e.g., "Public Cloud") }}:** {{ Description }}
- **{{ Option 2 (e.g., "Self-Hosted / Private") }}:** {{ Description }}
- **{{ Option 3 (e.g., "Multi-Tenant") }}:** {{ Description }}

---

## Section Checklist

Use this checklist to verify your PROJECT_CONTEXT file is complete:

- [ ] **Overview** — Clear description of what the product is, who it's for, and what it does
- [ ] **Core Capabilities** — 3–6 capability groups with bullet points
- [ ] **All Pages Documented** — Every page in the app has a section with purpose, features, filters, modals, and actions
- [ ] **Detail Pages** — Sub-pages (entity detail views) documented with tabs and blocks
- [ ] **All Modals Listed** — Every modal has its fields, pickers, and validation rules documented
- [ ] **Shared Components** — Reusable UI components catalogued by category
- [ ] **Security Features** — Authentication, encryption, access control, API security
- [ ] **Subscription Tiers** — Plan levels and feature gating (if applicable)
- [ ] **Deployment Methods** — All installation/deployment options with steps
- [ ] **Configuration** — Environment config, UI customization, deployment options
