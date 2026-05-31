# Editor Chrome Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the base chrome components that frame every editor screen — a top navbar and a floating left sidebar shell.

**Architecture:** Two new components under `components/editor/`. The navbar is a fixed-height bar with a sidebar toggle. The sidebar is a floating overlay that slides in from the left, containing shadcn Tabs for "My Projects" / "Shared" tabs and a "New Project" button. A dialog pattern component documents the styling convention for future dialogs.

**Tech Stack:** React, Next.js, Tailwind CSS, shadcn/ui (Base UI primitives), lucide-react icons

---

## File Structure

| Action | File | Purpose |
|--------|------|---------|
| Create | `components/editor/editor-navbar.tsx` | Fixed top navbar with sidebar toggle |
| Create | `components/editor/project-sidebar.tsx` | Floating sidebar overlay with tabs |
| Modify | `app/page.tsx` | Wire up navbar + sidebar in the page |

---

### Task 1: Create the Editor Navbar

**Files:**
- Create: `components/editor/editor-navbar.tsx`

- [ ] **Step 1: Create the editor-navbar component**

```tsx
"use client"

import { PanelLeftOpen, PanelLeftClose } from "lucide-react"
import { Button } from "@/components/ui/button"

interface EditorNavbarProps {
  isSidebarOpen: boolean
  onToggleSidebar: () => void
}

export function EditorNavbar({ isSidebarOpen, onToggleSidebar }: EditorNavbarProps) {
  return (
    <header className="fixed top-0 left-0 right-0 z-40 flex h-12 items-center border-b border-border bg-surface px-3">
      <Button
        variant="ghost"
        size="icon-sm"
        onClick={onToggleSidebar}
        aria-label={isSidebarOpen ? "Close sidebar" : "Open sidebar"}
      >
        {isSidebarOpen ? (
          <PanelLeftClose className="h-4 w-4" />
        ) : (
          <PanelLeftOpen className="h-4 w-4" />
        )}
      </Button>
      <div className="flex-1" />
    </header>
  )
}
```

- [ ] **Step 2: Verify it compiles**

Run: `npx tsc --noEmit`
Expected: No errors

- [ ] **Step 3: Commit**

```bash
git add components/editor/editor-navbar.tsx
git commit -m "feat: add editor navbar with sidebar toggle"
```

---

### Task 2: Create the Project Sidebar

**Files:**
- Create: `components/editor/project-sidebar.tsx`

- [ ] **Step 1: Create the project-sidebar component**

```tsx
"use client"

import { X, Plus } from "lucide-react"
import { Button } from "@/components/ui/button"
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"

interface ProjectSidebarProps {
  isOpen: boolean
  onClose: () => void
}

export function ProjectSidebar({ isOpen, onClose }: ProjectSidebarProps) {
  return (
    <div
      className={`fixed top-12 left-0 z-30 h-[calc(100vh-3rem)] w-72 border-r border-border bg-surface transition-transform duration-200 ${
        isOpen ? "translate-x-0" : "-translate-x-full"
      }`}
    >
      <div className="flex items-center justify-between border-b border-border px-4 py-3">
        <h2 className="text-sm font-medium text-fg">Projects</h2>
        <Button variant="ghost" size="icon-sm" onClick={onClose} aria-label="Close sidebar">
          <X className="h-4 w-4" />
        </Button>
      </div>

      <Tabs defaultValue="my-projects" className="flex h-full flex-col">
        <div className="border-b border-border px-4 pt-3">
          <TabsList variant="line" className="w-full justify-start">
            <TabsTrigger value="my-projects">My Projects</TabsTrigger>
            <TabsTrigger value="shared">Shared</TabsTrigger>
          </TabsList>
        </div>

        <TabsContent value="my-projects" className="flex-1 px-4 py-6">
          <p className="text-center text-sm text-muted-foreground">
            No projects yet
          </p>
        </TabsContent>

        <TabsContent value="shared" className="flex-1 px-4 py-6">
          <p className="text-center text-sm text-muted-foreground">
            No shared projects
          </p>
        </TabsContent>

        <div className="border-t border-border p-4">
          <Button variant="outline" className="w-full" size="default">
            <Plus className="h-4 w-4" />
            New Project
          </Button>
        </div>
      </Tabs>
    </div>
  )
}
```

- [ ] **Step 2: Verify it compiles**

Run: `npx tsc --noEmit`
Expected: No errors

- [ ] **Step 3: Commit**

```bash
git add components/editor/project-sidebar.tsx
git commit -m "feat: add project sidebar with tabs and new project button"
```

---

### Task 3: Wire Up in Page

**Files:**
- Modify: `app/page.tsx`

- [ ] **Step 1: Read current page.tsx**

```bash
cat app/page.tsx
```

- [ ] **Step 2: Update page.tsx to use navbar and sidebar**

```tsx
"use client"

import { useState } from "react"
import { EditorNavbar } from "@/components/editor/editor-navbar"
import { ProjectSidebar } from "@/components/editor/project-sidebar"

export default function EditorPage() {
  const [sidebarOpen, setSidebarOpen] = useState(false)

  return (
    <div className="flex h-screen flex-col bg-base">
      <EditorNavbar
        isSidebarOpen={sidebarOpen}
        onToggleSidebar={() => setSidebarOpen(!sidebarOpen)}
      />
      <ProjectSidebar
        isOpen={sidebarOpen}
        onClose={() => setSidebarOpen(false)}
      />
      <main className="flex-1 pt-12" />
    </div>
  )
}
```

- [ ] **Step 3: Verify it compiles and renders**

Run: `npx tsc --noEmit`
Expected: No errors

- [ ] **Step 4: Commit**

```bash
git add app/page.tsx
git commit -m "feat: wire up editor navbar and sidebar in page"
```

---

### Task 4: Verify Dialog Pattern (No Code Changes)

The existing `components/ui/dialog.tsx` already implements the dialog pattern with:
- `DialogHeader` — title + description
- `DialogFooter` — action buttons
- `DialogContent` — centered overlay with `rounded-xl`, backdrop blur
- Dark background using `bg-popover` token

No new code is needed. The spec says "Do not build actual dialogs yet" — the pattern is ready for future use.

- [ ] **Step 1: Verify dialog exports exist**

Run: `grep "export" components/ui/dialog.tsx | head -10`
Expected: Shows `Dialog`, `DialogHeader`, `DialogFooter`, `DialogTitle`, `DialogDescription`, `DialogContent`

- [ ] **Step 2: Final lint check**

Run: `npx next lint`
Expected: No errors

---

### Task 5: Update Progress Tracker

**Files:**
- Modify: `context/progress-tracker.md`

- [ ] **Step 1: Move 02-editor-chrome from "In Progress" to "Completed"**

Replace the In Progress and Next Up sections:

```markdown
## Completed

- Design System & UI Primitives (01-design-system.md) — shadcn/ui initialized, 7 components installed, dark theme tokens in globals.css, cn() utility created, lucide-react installed
- Editor Chrome (02-editor-chrome.md) — navbar with sidebar toggle, floating project sidebar with tabs, dialog pattern ready

## In Progress

- None yet.

## Next Up

- Add the next planned feature unit here.
```

- [ ] **Step 2: Commit**

```bash
git add context/progress-tracker.md
git commit -m "docs: mark 02-editor-chrome as completed"
```
