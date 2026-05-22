# BITstu AI Frontend Overview

We'll be following the project architecture from the Bulletproof React.

## Project Structure

```
bitstu-frontend/
├── public/                      # Static assets like icons, logos, public fonts
├── src/
│   ├── app/                     # NEXT.JS ROUTER (Defines URLs only)
│   │   ├── layout.tsx           # Global root layout (HTML, body, global providers)
│   │   ├── page.tsx             # Public landing page / Waitlist [Sprint 4]
│   │   ├── login/
│   │   │   └── page.tsx         # URL: /login (Renders <LoginForm />)
│   │   ├── admin/
│   │   │   └── dashboard/
│   │   │       └── page.tsx     # URL: /admin/dashboard (Renders Admin view components)
│   │   └── client/
│   │       └── dashboard/
│   │           └── page.tsx     # URL: /client/dashboard (Renders Client view components)
│   │
│   ├── components/              # SHARED DUMB PRIMITIVES (App-wide)
│   │   ├── ui/                  # Shadcn primitives (Button, Input, Table, Dialog, etc.)
│   │   └── Layout/              # App-wide structural layout (Sidebar, TopNavbar)
│   │
│   ├── config/                  # Application configuration (Env validation, route constants)
│   ├── lib/                     # Third-party config initializations (Axios/Fetch client, React Query client)
│   ├── routes/                  # Route middleware configurations or navigation maps
│   ├── types/                   # Global fallback types (e.g., Common API formats, Timestamps)
│   │
│   └── features/                # BULLETPROOF LAND (The Core Business Domains)
│       │
│       ├── auth/                # [Sprint 1] Authentication & Role-Based Access Control
│       │   ├── api/             # login.ts, logout.ts, getCurrentUser.ts
│       │   ├── components/      # LoginForm.tsx, ProtectedRoute.tsx
│       │   ├── hooks/           # useAuth.ts (session context hook)
│       │   ├── types/           # index.ts (User, Session, Role types)
│       │   └── index.ts         # Public Gatekeeper (exports: useAuth, LoginForm, ProtectedRoute)
│       │
│       ├── feature-flags/       # [Sprint 1/4] Remote Switches & Gating UI
│       │   ├── api/             # getFlags.ts, toggleFlag.ts
│       │   ├── components/      # FlagManagementUI.tsx, FlagToggleSwitch.tsx
│       │   ├── hooks/           # useFeatureFlag.ts
│       │   ├── types/           # index.ts (FeatureFlag, FlagType types)
│       │   └── index.ts         # Public Gatekeeper (exports: FlagManagementUI, useFeatureFlag)
│       │
│       ├── knowledge-base/      # [Sprint 1/3] Data Ingestion & Scope Management
│       │   ├── api/             # uploadFile.ts, getKbEntries.ts, deleteKbEntry.ts
│       │   ├── components/      # KbIngestionForm.tsx, KbEntryTable.tsx, ScopeTagDropdown.tsx
│       │   ├── types/           # index.ts (KbEntry, ScopeTag types)
│       │   └── index.ts         # Public Gatekeeper (exports: KbIngestionForm, KbEntryTable)
│       │
│       ├── playbooks/           # [Sprint 1/2/3] Playbook lists & Visual DAG builder
│       │   ├── api/             # getPlaybooks.ts, createPlaybook.ts, executePlaybook.ts
│       │   ├── components/      # PlaybookList.tsx, PlaybookCard.tsx
│       │   │   └── dag-builder/ # Sub-module exclusive to the canvas workflow
│       │   │       ├── DagCanvas.tsx, TaskNode.tsx, ActionPanel.tsx, dagUtils.ts
│       │   ├── hooks/           # useDagState.ts (handles React Flow canvas states)
│       │   ├── types/           # index.ts (Playbook, TaskDagSchema, TaskNode, Skill types)
│       │   └── index.ts         # Public Gatekeeper (exports: PlaybookList, DagCanvas)
│       │
│       ├── agents/              # [Sprint 1/2/3] Multi-agent monitoring pool
│       │   ├── api/             # getAgentPoolStatus.ts, updateAgentEffort.ts
│       │   ├── components/      # AgentPoolMonitor.tsx, AgentStatusCard.tsx, EffortConfigPanel.tsx
│       │   └── index.ts         # Public Gatekeeper (exports: AgentPoolMonitor)
│       │
│       ├── artifacts/           # [Sprint 1/2] Logs and downlaodable items produced by runs
│       │   ├── api/             # getArtifactLogs.ts, downloadArtifact.ts
│       │   ├── components/      # ArtifactLogTable.tsx, ArtifactDownloadButton.tsx
│       │   └── index.ts         # Public Gatekeeper (exports: ArtifactLogTable, ArtifactDownloadButton)
│       │
│       ├── billing/             # [Sprint 3/4] SaaS Plans, Pricing Tier models
│       │   ├── components/      # PricingTiers.tsx, SubscriptionGate.tsx
│       │   └── index.ts         # Public Gatekeeper (exports: SubscriptionGate)
│       │
│       └── analytics/           # [Sprint 4] Usage dashboard metrics
│           ├── components/      # UsageAnalyticsDashboard.tsx, UsageCharts.tsx
│           └── index.ts         # Public Gatekeeper (exports: UsageAnalyticsDashboard)
```

---

## Project Architecture Explained

The "Bulletproof Land" paradigm comes from the famous [Bulletproof React architecture guide](https://github.com/alan2207/bulletproof-react/tree/master). It solves a classic problem: in a standard frontend project, as soon as the app grows, folders like /components, /hooks, and /utils become massive, unmanageable junk drawers.

Instead of organizing code by technical type (putting all hooks together, all buttons together), Bulletproof organizes code by business domain / feature (putting everything related to Auth, Playbooks, or Feature Flags together).

Think of each directory inside src/features/ as an independent, mini-application that contains its own UI, business logic, state, and API requests.

### 🧭 How a Feature Folder Operates

Inside a single feature folder (like src/features/auth/), everything is colocated based on what it does for that feature, not what type of file it is:

- api/: Houses your data-fetching logic (e.g., Axios/Fetch calls, React Query or SWR hooks) explicitly for this domain.

- components/: UI components that only exist to serve this feature (e.g., LoginForm.tsx).

- hooks/: Custom React hooks scoped directly to this business logic (e.g., useAuthSession.ts).

- types/: TypeScript types or interfaces restricted to this scope.

#### The Rule of Isolation (Strict Boundaries)

Features are allowed to import global shared primitives (like a generic button component from src/components/ui/), but features should rarely import from other features. If features/playbooks needs to know about the current user, it doesn't reach inside features/auth/components; it gets that context passed down or reads it from a global server cache/state.

### 🛠️ How They Incorporate Into Next.js (App Router)

In an older Single Page App (SPA) built with Vite, routing files lived directly inside the feature folders. Next.js changes this because it enforces a file-system-based router inside the src/app/ folder.

To bridge Bulletproof architecture with Next.js, we follow a simple principle: The app/ directory is just a thin routing layer. The features/ directory is the actual machine.

Here is exactly how they wire up step-by-step:

#### 1. The Route File Is Naked

Your Next.js page.tsx or layout.tsx files inside src/app/ should contain almost no business logic, custom styling, or data fetching. Their only job is to capture the URL parameters and render the main orchestrating component imported from your feature folder.

```ts
// src/app/login/page.tsx  <-- Next.js reads this to make the /login URL
import { LoginForm } from "@/features/auth/components/LoginForm";

export default function LoginPage() {
  // Keep it clean. The page just acts as the visual entry point.
  return (
    <div className="flex min-h-screen items-center justify-center">
      <LoginForm />
    </div>
  );
}
```

#### 2. The Feature Components Do the Heavy Lifting

The LoginForm component inside src/features/auth/components/LoginForm.tsx handles its own layout, invokes its specific API hooks, and holds domain state.

```ts
// src/features/auth/components/LoginForm.tsx
"use client";

import { useLoginMutation } from "../api/login"; // Internal feature API
import { Button } from "@/components/ui/button"; // Shared global UI primitive

export function LoginForm() {
  const login = useLoginMutation();

  const handleSubmit = async (e: React.FormEvent) => {
    // Handling form submission logic here...
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      {/* Input elements and form presentation logic */}
      <Button type="submit" isLoading={login.isPending}>
        Sign In
      </Button>
    </form>
  );
}
```

#### 3. Server Components vs Client Components

Because we've removed root barrel files (index.ts re-exports), Next.js's compiler can easily trace code splits.

If a layout or route under src/app/ is a Server Component, it can securely import server-safe utilities or fetch data directly using a file from a feature's api/ folder.

If a component inside features/your-feature/components/ uses hooks (useState, useActionState), you simply mark the top of that specific file with "use client".

This unidirectional flow (src/app/ routes ➔ src/features/ domains ➔ src/components/ globals) prevents circular dependency issues completely, keeping your code incredibly clean and easy to delete or swap out down the road.
