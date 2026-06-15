# Signing Admin Portal

> Enterprise web application for managing end-to-end digital form signing workflows — built with React 19, TypeScript, and Tailwind CSS v4.

![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

## Overview

The **Signing Admin Portal** is a production-grade, role-based admin dashboard built for organisations that manage digital form signing at scale. It connects to a REST API backend and gives administrators full visibility and control over forms, submissions, signing jobs, devices, users, and audit logs — all from one polished interface.

> 🔒 Source code is private. This repository documents the project for portfolio purposes.

---

## Screenshots

> _Screenshots / GIFs coming soon_

---

## Features

### 📊 Dashboard
Live summary of all system activity — total forms, submissions, and signing job statuses, visualised with area charts, bar charts, and pie charts.

### 📝 Form Builder
Visual drag-and-drop designer supporting six field types: `text`, `number`, `date`, `multiline`, `select`, and `signature`. Forms are versioned — each version is independently tracked and can be archived or restored.

### 📋 Submissions
Browse, filter, and inspect all form submissions. Each submission can be viewed in full detail or downloaded as a generated PDF.

### ✍️ Signing Jobs
Create and manage document signing jobs through a full status lifecycle:
`Pending → In Progress → Completed / Failed`

### 📱 Devices
Register and manage field devices. Activate or deactivate remotely. Track device type, assigned branch, app version, and last-seen timestamp.

### 👥 User Management
Create admin users, assign roles, reset passwords, and toggle active status — no direct backend access needed.

### 🔍 Audit Trail
Every action inside the portal is recorded — actor, role, action type, affected entity, and timestamp. Fully paginated and filterable.

### ⚙️ System Settings
Configure company profile, support email, ERP callback URL, certificate mode, signing policy, and device heartbeat.

---

## Role-Based Access Control

Four roles with permissions enforced at the route and UI component level:

| Permission | Admin | Reviewer | Auditor |
|---|:---:|:---:|:---:|
| Dashboard | ✅ | ✅ | ✅ |
| Forms — view | ✅ | ✅ | ✅ |
| Forms — manage | ✅ | ❌ | ❌ |
| Submissions | ✅ | ✅ | ✅ |
| Signing Jobs | ✅ | ✅ | ✅ |
| Devices — view | ✅ | ✅ | ✅ |
| Devices — manage | ✅ | ❌ | ❌ |
| User Management | ✅ | ❌ | ❌ |
| Audit Trail | ✅ | ❌ | ✅ |
| System Settings | ✅ | ❌ | ❌ |

---

## Tech Stack

| | |
|---|---|
| **Framework** | React 19 |
| **Language** | TypeScript 6 |
| **Build tool** | Vite 8 |
| **Routing** | React Router 7 |
| **Styling** | Tailwind CSS v4 |
| **Data tables** | TanStack Table v8 |
| **Charts** | Recharts |
| **Icons** | Lucide React |

---

## Architecture Highlights

- **JWT authentication** with session persistence via localStorage
- **Role-based route guards** — unauthorised routes redirect automatically
- **Typed API client** — all backend calls in one place with full TypeScript types
- **Dark mode** — persisted preference, system default aware
- **Fully responsive** — collapsible sidebar for mobile

---

## Interested in something similar?

I build custom admin portals, dashboards, and SaaS frontends. If you have a project in mind, feel free to reach out.

📩 **[Contact me on Upwork](https://www.upwork.com/your-profile)** ← replace with your link
