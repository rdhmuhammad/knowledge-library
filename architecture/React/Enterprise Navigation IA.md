---
title: Enterprise Navigation and Information Architecture
tags: architecture, frontend, react, navigation, information-architecture, ux
when: designing navigation, menus, sidebars, or information architecture for web/mobile enterprise applications
---

# Enterprise Navigation and Information Architecture

Principles and structures for organizing navigation, menu hierarchies, and multi-tenant access in enterprise web and mobile applications.

## 1. Core Principles

1. **User-Oriented:** Organize around user tasks, business mental models, and workflows—not database tables, controller routes, or internal team structures.
2. **Predictable Grouping:** Place destinations together under clear, domain-familiar terms.
3. **Appropriately Shallow:** Prefer at most 2–3 levels of navigation depth:
   - Level 1: Primary domain area (e.g., Sales, Inventory, Settings).
   - Level 2: Functional group or sub-domain section (e.g., Orders, Shipments).
   - Level 3: Specific destination or tab view (when necessary).
   Avoid deeper nesting; utilize tabs, contextual panels, or search instead.
4. **Context-Aware:** Preserve user context (current organization/site, selected workspace, active filters).
5. **Security Separation:** Navigation visibility is **never** an authorization boundary. Hiding a menu item from the UI does not secure the route; backend APIs must independently enforce permissions.

## 2. Navigation Patterns by Device & Screen Size

| Screen / Device | Primary Navigation | Secondary / Contextual | Guidelines |
|---|---|---|---|
| **Desktop** | Persistent collapsible Sidebar or Top Bar | Breadcrumbs, Page Tabs | Support collapse/expand, active highlight, keyboard focus, distinct workspace/tenant switchers |
| **Tablet** | Collapsible Sidebar (Drawer on compact) | Horizontal scrollable tabs | Ensure minimum 44px touch targets; prevent accidental activation |
| **Mobile** | Bottom Navigation Bar (max 4–5 frequent items) | Hamburger Drawer for secondary items | Focus on task completion; back-navigation must preserve previous filter state |

## 3. Access Control vs Navigation Visibility

Keep these four concepts strictly separated:
1. **Navigation Visibility:** Whether a menu item is rendered in the sidebar or navbar.
2. **Page/Route Access:** Whether the client route guard allows rendering the page (`Page.acl`).
3. **API Operation Authorization:** Whether the backend JWT filter and permission interceptor allow the endpoint execution.
4. **Data Scope:** Which records/tenants the user is allowed to query (tenant isolation via `company_id`).

## 4. Navigation Menu Descriptor Standard (`module.js`)

In React packages, each domain defines its navigation metadata declaratively:
```js
// packages/sales/src/module.js
export default {
  id: 'sales',
  title: 'Sales & Distribution',
  section: 'Operations',
  order: 20,
  permission: 'sales',
  icon: 'tabler:shopping-cart',
  items: [
    {
      id: 'sales.orders',
      title: 'Orders',
      path: '/sales/orders',
      permission: 'sales_order',
      icon: 'tabler:clipboard-list'
    },
    {
      id: 'sales.customers',
      title: 'Customers',
      path: '/sales/customers',
      permission: 'sales_customer',
      icon: 'tabler:users'
    }
  ]
}
```
