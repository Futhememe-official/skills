---
name: withgu-debug
description: >-
  Use when integrating @withgus/debug (Debug Drawer) into a frontend project.
  Provides setup instructions, API reference, and complete usage patterns for
  intercepting HTTP requests via MSW during development.
  Activate when the user mentions "debug drawer", "@withgus/debug", "MSW debug",
  "mock endpoints", or asks to add a debug/mock panel to a frontend app.
---

# @withgus/debug — Debug Drawer

A floating drawer that lets you intercept and switch between mock scenarios for any HTTP endpoint during development — powered by [MSW (Mock Service Worker)](https://mswjs.io/).

---

## How it works

1. **`DebugDrawer`** — a floating button (FAB) rendered at the app root. Opens a drawer where you can toggle mocks and switch scenarios per endpoint.
2. **`useRegisterMockEndpoints`** — a hook called inside each page/screen. Registers the page's endpoints and their scenario handlers in the drawer's store.
3. The drawer is controlled by a **Zustand store** (`useDebugDrawerStore`) that manages state: which endpoints are registered, which scenario is selected, and applies/resets MSW handlers.

---

## Installation

```bash
pnpm add @withgus/debug-drawer msw zustand vaul
```

Then initialize MSW's service worker in your public folder:

```bash
npx msw init public/ --save
```

---

## Setup — 4 steps

### Step 1 — Create the MSW browser worker

```ts
// src/mocks/browser.ts
import { setupWorker } from "msw/browser";

// Start with no handlers — DebugDrawer injects them dynamically
export const worker = setupWorker();
```

### Step 2 — Add DebugDrawer to the app root

Load the worker lazily so it doesn't affect the production bundle:

```tsx
// src/App.tsx (or your root component)
import { useState, useEffect } from "react";
import { DebugDrawer } from "@withgus/debug";
import type { SetupWorker } from "msw/browser";

async function getWorker(): Promise<SetupWorker | null> {
  if (!import.meta.env.DEV) return null;
  const { worker } = await import("./mocks/browser");
  return worker;
}

export default function App() {
  const [worker, setWorker] = useState<SetupWorker | null>(null);

  useEffect(() => {
    getWorker().then(setWorker);
  }, []);

  return (
    <>
      <YourRouterOrLayout />

      {/* Only renders in DEV when worker is ready */}
      {worker && <DebugDrawer worker={worker} enabled={import.meta.env.DEV} />}
    </>
  );
}
```

### Step 3 — Define endpoints and handlers for a page

Create a `pageConfig.ts` file for each page that has endpoints you want to mock:

```ts
// src/screens/UserListScreen/mocks/userListPageConfig.ts
import { http, HttpResponse } from "msw";
import type { PageMockConfig } from "@withgus/debug";

const USERS_URL = "https://api.example.com/users";

export const userListHandlers = {
  success: () =>
    http.get(USERS_URL, () =>
      HttpResponse.json([
        { id: "1", name: "Alice", role: "admin" },
        { id: "2", name: "Bob", role: "viewer" },
      ])
    ),

  error: () =>
    http.get(USERS_URL, () =>
      HttpResponse.json({ message: "Internal Server Error" }, { status: 500 })
    ),

  loading: () =>
    http.get(USERS_URL, async () => {
      await new Promise((r) => setTimeout(r, 999_999));
      return HttpResponse.json({});
    }),

  not_found: () =>
    http.get(USERS_URL, () =>
      HttpResponse.json({ message: "No users found" }, { status: 404 })
    ),

  empty: () =>
    http.get(USERS_URL, () => HttpResponse.json([])),
};

export const userListPageConfig: PageMockConfig = {
  pageId: "/users", // unique identifier — typically the route path

  endpoints: [
    {
      id: "users-get",
      method: "GET",
      path: USERS_URL,
      selectedScenario: "success", // default scenario
      options: [
        {
          id: "success",
          label: "✅ Success",
          description: "Returns a list of 2 mocked users.",
          statusCode: 200,
          scenario: "success",
        },
        {
          id: "error",
          label: "💥 500 — Server Error",
          description: "Simulates an internal server error.",
          statusCode: 500,
          scenario: "error",
        },
        {
          id: "loading",
          label: "⏳ Infinite loading",
          description: "Suspends the request indefinitely (tests skeleton UI).",
          statusCode: null,
          scenario: "loading",
        },
        {
          id: "not_found",
          label: "🌌 404 — Not Found",
          description: "No users found.",
          statusCode: 404,
          scenario: "not_found",
        },
        {
          id: "empty",
          label: "📭 Empty list",
          description: "Returns an empty array with 200 OK.",
          statusCode: 200,
          scenario: "empty",
        },
      ],
    },
  ],

  handlers: {
    "users-get": userListHandlers,
  },
};
```

### Step 4 — Register endpoints in the screen

Call `useRegisterMockEndpoints` inside the screen component (or its `view.model.ts`):

```tsx
// src/screens/UserListScreen/view.tsx
import { useRegisterMockEndpoints } from "@withgus/debug";
import { userListPageConfig } from "./mocks/userListPageConfig";

export function UserListScreen() {
  useRegisterMockEndpoints(userListPageConfig);

  // ... rest of your component
}
```

With the `onApplyChanges` callback (optional):

```tsx
useRegisterMockEndpoints({
  ...userListPageConfig,
  onApplyChanges: (endpoints) => {
    // Called when the user clicks "Apply & reload" in the drawer
    console.log("Active endpoints after apply:", endpoints);
    // e.g., trigger a data refetch
    refetch();
  },
});
```

---

## API Reference

### `<DebugDrawer />`

| Prop      | Type            | Default | Description                                                             |
| --------- | --------------- | ------- | ----------------------------------------------------------------------- |
| `worker`  | `SetupWorker`   | —       | MSW browser worker instance (result of `setupWorker()`)                 |
| `enabled` | `boolean`       | `true`  | Pass `import.meta.env.DEV` to restrict to development only              |

### `useRegisterMockEndpoints(config: PageMockConfig)`

Registers a page's mock config in the drawer's store. Automatically unregisters when the component unmounts.

**`PageMockConfig`**

| Field            | Type                                      | Description                                                         |
| ---------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| `pageId`         | `string`                                  | Unique page identifier — typically the route path (e.g. `/users`)   |
| `endpoints`      | `EndpointConfig[]`                        | List of endpoints for this page                                     |
| `handlers`       | `Record<string, ScenarioHandlerMap>`      | Map of `endpointId → { scenarioId: () => HttpHandler }`             |
| `onApplyChanges` | `(endpoints?: EndpointConfig[]) => void`  | Optional callback called when the user clicks "Apply & reload"      |

**`EndpointConfig`**

| Field               | Type            | Description                                        |
| ------------------- | --------------- | -------------------------------------------------- |
| `id`                | `string`        | Unique endpoint identifier                         |
| `method`            | `HttpMethod`    | `"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` |
| `path`              | `string`        | Full URL of the endpoint                           |
| `selectedScenario`  | `MockScenario`  | Default active scenario                            |
| `options`           | `MockOption[]`  | Available scenarios shown in the drawer            |
| `mockEnabled`       | `boolean?`      | Whether this endpoint is mocked (default: `true`)  |

**`MockOption`**

| Field         | Type             | Description                                   |
| ------------- | ---------------- | --------------------------------------------- |
| `id`          | `string`         | Matches the scenario key in `handlers`        |
| `label`       | `string`         | Display name in the drawer (use emojis freely)|
| `description` | `string`         | Short description shown in the drawer         |
| `statusCode`  | `number \| null` | HTTP status code (null for loading/network)   |
| `scenario`    | `MockScenario`   | Scenario identifier string                    |

### Built-in `MockScenario` values

| Scenario        | Meaning                                 |
| --------------- | --------------------------------------- |
| `"success"`     | Happy path — 2xx response               |
| `"error"`       | Server error — 5xx                      |
| `"loading"`     | Request never resolves (infinite load)  |
| `"not_found"`   | 404                                     |
| `"forbidden"`   | 403                                     |
| `"network_error"` | No response (connection failure)      |

> You can also use **any custom string** as a scenario key.

### `useDebugDrawerStore`

Direct access to the Zustand store. Useful for advanced integrations:

```ts
import { useDebugDrawerStore } from "@withgus/debug";

// Check if mocks are enabled
const mockEnabled = useDebugDrawerStore((s) => s.mockEnabled);

// Apply a global preset programmatically
const applyGlobalPreset = useDebugDrawerStore((s) => s.applyGlobalPreset);
applyGlobalPreset("error"); // sets all endpoints to "error" scenario
```

---

## File structure pattern

Place mock configs close to the screen that uses them:

```
src/
└── screens/
    └── UserListScreen/
        ├── view.tsx
        ├── view.model.ts
        ├── model.ts
        └── mocks/
            └── userListPageConfig.ts   ← endpoints + handlers
```

For shared/global mocks:

```
src/
└── mocks/
    ├── browser.ts          ← setupWorker() instance
    └── handlers.ts         ← optional fallback handlers
```

---

## Multiple endpoints on the same page

```ts
export const dashboardPageConfig: PageMockConfig = {
  pageId: "/dashboard",

  endpoints: [
    {
      id: "dashboard-stats",
      method: "GET",
      path: "https://api.example.com/stats",
      selectedScenario: "success",
      options: [ /* ... */ ],
    },
    {
      id: "dashboard-chart",
      method: "GET",
      path: "https://api.example.com/chart-data",
      selectedScenario: "success",
      options: [ /* ... */ ],
    },
  ],

  handlers: {
    "dashboard-stats": statsHandlers,
    "dashboard-chart": chartHandlers,
  },
};
```

---

## Global presets

The drawer has three built-in global preset buttons that apply a scenario to **all endpoints** at once:

- **all success** — sets every endpoint to `"success"`
- **all loading** — sets every endpoint to `"loading"`
- **all error** — sets every endpoint to `"error"`

If an endpoint doesn't have a matching scenario, it falls back to its first option.

---

## FAB status indicator

The floating button changes color based on the current state of all endpoints:

| Status | Color  | Meaning                                         |
| ------ | ------ | ----------------------------------------------- |
| `off`  | Grey   | Mocks are disabled                              |
| `ok`   | Green  | All endpoints are on success scenarios          |
| `warn` | Yellow | At least one endpoint is on `loading`           |
| `error`| Red    | At least one endpoint is on error/not_found/forbidden/network_error |

---

## Checklist for adding debug drawer to a new page

- [ ] Create `src/mocks/browser.ts` with `setupWorker()` if it doesn't exist yet
- [ ] Run `npx msw init public/ --save` to generate the service worker file
- [ ] Add `<DebugDrawer worker={worker} enabled={import.meta.env.DEV} />` to the app root (lazy-load the worker)
- [ ] Create `mocks/[page]PageConfig.ts` with `endpoints`, `handlers`, and `PageMockConfig`
- [ ] Define a handler function per scenario (use `http` + `HttpResponse` from `msw`)
- [ ] Call `useRegisterMockEndpoints(pageConfig)` inside the screen component or `view.model.ts`
- [ ] Add `onApplyChanges` callback if the page needs to react to scenario changes (e.g., trigger refetch)
- [ ] Verify the FAB appears in dev mode and scenarios switch correctly
