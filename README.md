# Vora CRM 🚀
> **The Intelligent Relationship Engine for Modern Sales Teams.**

Vora is a high-performance, AI-native CRM built to demonstrate scalable architecture using the **Next.js 15 App Router** and **Strict-mode TypeScript**. It bridges the gap between raw lead data and intelligent outreach.

---

## 🛠️ Tech Stack
- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript (Strict Type Safety)
- **Database:** PostgreSQL via Prisma ORM
- **Authentication:** Clerk / Auth.js
- **Styling:** Tailwind CSS + Shadcn/UI
- **AI Integration:** Vercel AI SDK (LLM Orchestration)

---

## 🏗️ Architectural Highlights
- **Full Type-Safety:** End-to-end type safety from the database schema to the client UI.
- **Server Actions:** Secure data mutations without the overhead of traditional REST API boilerplate.
- **Zod Validation:** Robust schema validation for all user inputs and API responses.
- **Optimistic UI:** Instant user feedback using React `useOptimistic` for a seamless UX.
- **Streaming & Suspense:** Granular loading states to optimize Largest Contentful Paint (LCP).

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- PostgreSQL database (Local or Supabase)

### Installation
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/vora-crm-core.git](https://github.com/your-username/vora-crm-core.git)
   cd vora-crm-core
