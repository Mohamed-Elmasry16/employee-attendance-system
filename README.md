# Employee Attendance System

Modern React + TypeScript attendance web application with Supabase-backed employee logging.

![Frontend](https://img.shields.io/badge/Frontend-React%20+%20Vite-61DAFB?style=flat-square) ![Language](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square) ![Backend](https://img.shields.io/badge/Backend-Supabase-3ECF8E?style=flat-square)

---

## Overview

A lightweight, responsive web application for logging and managing employee attendance. Built with **React**, **TypeScript**, and **Vite**, using **Supabase** as the backend database and persistence layer.

## Architecture

```mermaid
flowchart TD
    E[Employee / Admin] --> UI[React + Vite + TypeScript]
    UI --> SB[(Supabase Database)]
```

## Key Capabilities

- **Fast employee attendance logging** through a clean React + Vite interface.
- **Supabase-backed persistence** for attendance records and queries.
- **Type-safe codebase** written in TypeScript.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, TypeScript |
| **Backend / DB** | Supabase |
## Repository structure

```text
App.tsx                  Application
components/              Attendance forms and logs
lib/supabaseClient.ts    Supabase client initialization
package.json             Scripts and dependencies
vite.config.ts           Vite configuration
```

## Quickstart

```bash
git clone https://github.com/Mohamed-Elmasry16/employee-attendance-system.git
cd employee-attendance-system
npm install
npm run dev
```

The current Supabase client initializes from values in `lib/supabaseClient.ts` and the CDN script in `index.html`. Configure the project URL and public anon key for your own Supabase instance. Enforce access control with Row Level Security. Never put service-role keys or private API keys in browser code.

[Live application](https://employee-attendance-system-nine.vercel.app)
