---
name: mvvm-architecture
description: >-
  Use when creating or structuring web projects following the MVVM pattern.
  Applies the adapted MVVM architecture with templates, screens, services, enums, hooks, stores and tests.
  Activate whenever the user asks to create a web project, a new screen, component or feature following the team's standard.
---

# Web Architecture WithGu — Adapted MVVM

## What is MVVM

MVVM (Model-View-ViewModel) is an architectural pattern that separates responsibilities into three layers:

| Layer         | Responsibility                                                              |
| ------------- | --------------------------------------------------------------------------- |
| **Model**     | Definition of data types and interfaces                                     |
| **View**      | Visual component (JSX/TSX), with no business logic                          |
| **ViewModel** | Hook containing all component logic (state, effects, handlers, API calls)   |

### Team adaptation

> **Important:** in this architecture `model.ts` contains **typings** (interfaces, types) and `view.model.ts` is a **React hook** with all the screen logic — it is the ViewModel.

---

## Default stack

When the user **does not specify** a technology, **always** use:

| Purpose                      | Library                          |
| ---------------------------- | -------------------------------- |
| Framework                    | React + Vite                     |
| Routing                      | tanstack/router                  |
| Global state                 | Zustand                          |
| HTTP calls                   | ky                               |
| Cache/request control        | @tanstack/react-query            |
| Schema validation            | Zod                              |
| Forms                        | react-hook-form                  |
| Styles                       | tailwindcss                      |
| Dates                        | date-fns                         |
| Testing                      | Vitest + jest + @testing-library |
| Git hooks                    | Husky                            |
| UI components                | shadcn/ui                        |
| Package manager              | pnpm                             |
| API mock                     | @withgus/debug                   |

> **Mandatory rule:** always use `shadcn/ui` components with base-ui instead of native HTML, Material UI, Ant Design or any other UI library

---

## Folder structure

```
src/
├── components/          # Generic reusable components across the entire application
│   └── Button/
│       ├── index.tsx
│       └── Button.test.tsx
│
├── enums/               # All application enums
│   └── status.enum.ts
│
├── hooks/               # Reusable global hooks
│   └── useDebounce.ts
│
├── services/            # API calls (one per file/domain)
│   └── user.service.ts
│
├── store/               # Global stores (Zustand, Redux, etc.)
│   └── auth.store.ts
│
├── templates/           # Reusable "raw" screens (without business context)
│   └── UserForm/
│       ├── view.tsx              # Pure visual component
│       ├── view.model.ts         # Hook with view logic (ViewModel)
│       ├── model.ts              # Typings and interfaces
│       ├── view.test.tsx         # Visual component tests
│       ├── view.model.test.ts    # Hook tests
│       └── components/          # Components specific to this template
│           └── FieldRow/
│               ├── index.tsx
│               └── FieldRow.test.tsx
│
└── screens/             # Screens connected to the real application flow
    └── EditUserScreen/
        ├── view.tsx              # Imports the template and injects real props
        ├── view.model.ts         # Hook that uses the template + business logic
        ├── model.ts              # Typings specific to this screen
        ├── view.test.tsx
        └── view.model.test.ts
```

---

## Responsibility of each file

### `model.ts` — Typings

Contains **only** interfaces, types and DTOs. No logic.

```ts
// templates/UserForm/model.ts
export interface UserFormFields {
  name: string;
  email: string;
  role: UserRole;
}

export interface UserFormViewProps {
  fields: UserFormFields;
  onSubmit: (data: UserFormFields) => void;
  isLoading: boolean;
}
```

---

### `view.model.ts` — Hook (ViewModel)

Contains **all the logic** of the screen: state, effects, handlers and service calls. Returns only what the view needs.

```ts
// templates/UserForm/view.model.ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import type { UserFormFields } from "./model";

const schema = z.object({
  name: z.string().min(1, "Name is required"),
  email: z.string().email("Invalid email"),
});

export function useUserFormViewModel(onSubmit: (data: UserFormFields) => void) {
  const form = useForm<UserFormFields>({ resolver: zodResolver(schema) });

  const handleSubmit = form.handleSubmit((data) => {
    onSubmit(data);
  });

  return { form, handleSubmit };
}
```

---

### `view.tsx` — Visual component

Receives **only props** from the ViewModel. No logic, no API calls, no local state (except purely visual state like `isOpen` of a dropdown).

```tsx
// templates/UserForm/view.tsx
import type { UserFormViewProps } from "./model";

export function UserFormView({
  fields,
  onSubmit,
  isLoading,
}: UserFormViewProps) {
  return (
    <form onSubmit={onSubmit} aria-label="User form">
      {/* Form fields */}
      <button type="submit" disabled={isLoading} aria-busy={isLoading}>
        {isLoading ? "Saving..." : "Save"}
      </button>
    </form>
  );
}
```

---

### Template vs Screen

#### Template — "Raw" screen

- Created first, without dependency on real business context.
- Can be used in multiple flows.
- `view.model.ts` exposes generic callbacks (`onSubmit`, `onCancel`).
- Focuses on UI and interaction logic (validation, field state).

#### Screen — Business screen

- Imports the template and connects to the real context (API, store, routing).
- `view.model.ts` calls the service, uses the store, navigates via `react-router-dom`.
- `view.tsx` in the screen can be a thin layer that only instantiates the template with real props.

```tsx
// screens/EditUserScreen/view.tsx
import { UserFormView } from "../../templates/UserForm/view";
import { useEditUserScreenViewModel } from "./view.model";

export function EditUserScreen() {
  const { fields, handleSubmit, isLoading } = useEditUserScreenViewModel();

  return (
    <UserFormView
      fields={fields}
      onSubmit={handleSubmit}
      isLoading={isLoading}
    />
  );
}
```

---

## Services — API calls

Each service file groups calls for one entity/domain. Use **axios** + **@tanstack/react-query**.

```ts
// services/user.service.ts
import { api } from "../lib/api"; // configured axios instance
import type { User, CreateUserDTO } from "../templates/UserForm/model";

export async function getUser(id: string): Promise<User> {
  const { data } = await api.get(`/users/${id}`);
  return data;
}

export async function createUser(payload: CreateUserDTO): Promise<User> {
  const { data } = await api.post("/users", payload);
  return data;
}
```

Use `useQuery` / `useMutation` from `@tanstack/react-query` inside the screen's `view.model.ts`:

```ts
// screens/EditUserScreen/view.model.ts
import { useQuery, useMutation } from "@tanstack/react-query";
import { getUser, updateUser } from "../../services/user.service";

export function useEditUserScreenViewModel() {
  const { data: user, isLoading } = useQuery({
    queryKey: ["user", id],
    queryFn: () => getUser(id),
  });

  const { mutate, isPending } = useMutation({ mutationFn: updateUser });

  return { user, isLoading, handleSubmit: mutate, isSaving: isPending };
}
```

---

## Enums

All enums are centralized in `src/enums/`. Use `const enum` only if the build supports it; prefer standard `enum` or `as const` objects.

```ts
// enums/user-role.enum.ts
export enum UserRole {
  Admin = "admin",
  Viewer = "viewer",
  Editor = "editor",
}
```

---

## Global hooks

Hooks reusable across multiple contexts go in `src/hooks/`. Hooks specific to a screen go in its `view.model.ts`.

```ts
// hooks/useDebounce.ts
import { useState, useEffect } from "react";

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debounced;
}
```

---

## Global store

Use **Zustand** for global state. Each store goes in a separate file in `src/store/`.

```ts
// store/auth.store.ts
import { create } from "zustand";

interface AuthState {
  token: string | null;
  setToken: (token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  token: null,
  setToken: (token) => set({ token }),
  logout: () => set({ token: null }),
}));
```

---

## Components

Always use shadcn/ui as the base for all visual components. Avoid native HTML, Material UI, Ant Design or any other UI library. If needed, use the `shadcn` skill but do not use the MCP server.

| Location                             | When to use                                            |
| ------------------------------------ | ------------------------------------------------------ |
| `src/components/`                    | Generic component, reused across multiple screens      |
| `src/templates/ScreenName/components/` | Component exclusive to a specific template           |

Minimal component structure:

```
components/
└── Card/
    ├── index.tsx
    ├── Card.styles.ts   # styled-components
    └── Card.test.tsx
```

---

## Accessibility (mandatory)

Every project **must** be accessible for screen readers and keyboard navigation. Reference: [WCAG 2.1 — W3C](https://www.w3.org/WAI/standards-guidelines/wcag/#intro)

- All interactive elements must be reachable by keyboard (`Tab`, `Enter`, `Space`, `Esc`).
- Decorative images: `alt=""` or `aria-hidden`.
- Functional icons without visible text: always `aria-label`.
- Forms: always `<label>` associated to each field (via `htmlFor` or `aria-label`).
- Modals: focus must be trapped when opened and restored when closed.
- Loading states: `aria-busy`, `aria-live` for dynamic feedback.
- Colors: do not use color as the only differentiator of information.
- Minimum contrast: AA (4.5:1 for normal text, 3:1 for large text).

---

## Tests (minimum coverage: 80%)

Use **Vitest + jest + @testing-library/react**. Each file has its respective test file.

### Rules

- `view.test.tsx` tests rendering, accessibility and visual interactions.
- `view.model.test.ts` tests the hook logic (state, handlers, effects).
- Services can be tested with `msw` (Mock Service Worker) to simulate the API.
- Never mock what doesn't need to be mocked.

### Example — view test

```tsx
// templates/UserForm/view.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { UserFormView } from "./view";

describe("UserFormView", () => {
  it("should render the accessible form", () => {
    render(
      <UserFormView
        fields={{ name: "", email: "" }}
        onSubmit={vi.fn()}
        isLoading={false}
      />,
    );

    expect(
      screen.getByRole("form", { name: /user form/i }),
    ).toBeInTheDocument();
    expect(screen.getByLabelText(/name/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
  });

  it("should call onSubmit when the form is submitted", async () => {
    const handleSubmit = vi.fn();
    render(
      <UserFormView
        fields={{ name: "", email: "" }}
        onSubmit={handleSubmit}
        isLoading={false}
      />,
    );

    await userEvent.click(screen.getByRole("button", { name: /save/i }));

    expect(handleSubmit).toHaveBeenCalled();
  });

  it("should disable the button during loading", () => {
    render(
      <UserFormView
        fields={{ name: "", email: "" }}
        onSubmit={vi.fn()}
        isLoading={true}
      />,
    );

    expect(screen.getByRole("button", { name: /saving/i })).toBeDisabled();
  });
});
```

### Example — hook test (ViewModel)

```ts
// templates/UserForm/view.model.test.ts
import { renderHook, act } from "@testing-library/react";
import { useUserFormViewModel } from "./view.model";

describe("useUserFormViewModel", () => {
  it("should call onSubmit with the correct data", async () => {
    const onSubmit = vi.fn();
    const { result } = renderHook(() => useUserFormViewModel(onSubmit));

    await act(async () => {
      result.current.form.setValue("name", "John");
      result.current.form.setValue("email", "john@email.com");
      await result.current.handleSubmit();
    });

    expect(onSubmit).toHaveBeenCalledWith({
      name: "John",
      email: "john@email.com",
    });
  });
});
```

---

## Checklist when creating a new feature

- [ ] Create `model.ts` with the necessary typings
- [ ] Create `view.model.ts` with the logic hook
- [ ] Create `view.tsx` with the pure visual component
- [ ] Create tests for `view.tsx` and `view.model.ts`
- [ ] If reusable → create in `templates/`; if specific flow → create in `screens/`
- [ ] API calls in `services/`
- [ ] New enums in `enums/`
- [ ] New global hooks in `hooks/`
- [ ] New global states in `store/`
- [ ] Generic components in `components/`; screen-exclusive ones in `templates/ScreenName/components/`
- [ ] Check accessibility: keyboard, aria-labels, contrast, focus in modals
- [ ] Test coverage ≥ 80%
