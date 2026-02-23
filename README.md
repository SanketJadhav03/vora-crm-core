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
2. Install dependencies:
   npm install
3. Set up environment variables:
   Create a .env file in the root directory:
   DATABASE_URL="your-postgresql-url"
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your-key"
   CLERK_SECRET_KEY="your-secret"

4. Initialize Database:
   npx prisma db push

5. Run the development server:
   npm run dev
   
📈 Roadmap

[ ] AI-Powered Email Drafting

[ ] LinkedIn Profile Scraping Integration

[ ] Multi-tenant Team Workspaces

[ ] Advanced Analytics Dashboard

Author: 
   Developer - Sanket Jadhav

Building scalable solutions with the Next.js ecosystem.
