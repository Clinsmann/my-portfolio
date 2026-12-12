# Andela Engineering Assessment Q&A

The questions are paraphrased from the four December 4, 2026 screen recordings. The code is a set of proposed practice solutions based on the visible prompts, starter code, tests, and wireframe. The assessment focus below is inferred from those materials.

## Assessment tracks

| Track | Challenge 1 | Challenge 2 | Challenge 3 |
| --- | --- | --- | --- |
| React Engineering (JavaScript or TypeScript) | [Investigate the Bug](#investigate-the-bug) (35 min) | [Checking for Compromised Accounts](#checking-for-compromised-accounts) (50 min) | [Change Password Alert](#change-password-alert) (45 min) |
| Fullstack Node.js Engineer | [Investigate the Bug](#investigate-the-bug) (35 min) | [Rebuild Dashboard Permissions](#rebuild-dashboard-permissions) (45 min) | [Change Password Alert](#change-password-alert) (25 min) |

## Investigate the Bug

**Q: Why do some customers get an HTTP 500 when creating users with social-media enrichment enabled? Investigate the failing cases and write an email to Casey and a support-ticket comment for Tamara.**

A: The prompt shows two accounts saving successfully and three returning `false` when they should save. `beforeCreate` calls the profile lookup, passes the profiles to the PostgreSQL-backed save, and exposes only `result.success`. The database error and failing records are unavailable in the recordings, so the cause remains unconfirmed.

### What this tests

Can you isolate a failure with limited evidence and hand off what you learned? The prompt explicitly evaluates investigation and communication and allows full credit even if the issue remains open.

### Proposed investigation code

Replace the code in the challenge’s solution pane with this instrumented version. It uses the same `SocialMediaProfiles` dependency provided by the exercise.

```js
function reportProfileFailure(stage, error) {
  const code = error?.code;
  const sqlState = stage === "save" && typeof code === "string" &&
    /^[0-9A-Z]{5}$/.test(code) ? code : undefined;

  console.warn("Social profile enrichment failed", { stage, sqlState });
}

class CreateUserProfile {
  static beforeCreate(email) {
    let stage = "fetch";

    try {
      const profiles = SocialMediaProfiles.fetchSocialProfiles(email);

      stage = "save";
      const result = SocialMediaProfiles.saveProfiles(profiles);
      if (!result.success) {
        reportProfileFailure(stage, result.error ?? result);
      }

      return result.success;
    } catch (error) {
      reportProfileFailure(stage, error);
      throw error;
    }
  }
}
```

### Solution walkthrough

1. **Reproduce the failure.** Run the five supplied fixtures individually. The expected baseline is two successful saves and three unexpected `false` results. Running them separately keeps an early assertion failure from hiding the later cases.
2. **Identify the failing step.** The wrapper starts in the `fetch` stage and switches to `save` after the lookup returns. A save-stage warning paired with `false` shows the lookup returned and the save failed. The wrapper records the stage and, when available, a SQLSTATE-style code. It preserves the original return value and rethrows errors.
3. **Hand off what the evidence supports.** Give Casey the reproduction and the next thing to inspect, such as the rejected field or database constraint. Ask Tamara for a failed request ID and timestamp so engineering can find the matching event. The database-level cause remains open.

### Email to Casey

**Subject: Re: User creation error**

Hi Casey,

Ticket #9584 reports a 500 during Create for customers with social-media enrichment enabled. The sample cases reproduce a failure in the enrichment hook. The hook fetches profiles, calls `saveProfiles`, and returns only the success flag, so the current evidence doesn’t tell us which field or database rule is responsible.

I’d run each failing fixture separately with the stage logging above, compare it with the two passing fixtures, and use the save-time error code and constraint metadata to identify the rejected field. That will tell us whether the fix belongs in the provider-data mapping, validation, or persistence layer.

### Comment for Tamara on ticket #9584

We have a reproducible example of the Create error and are investigating the social-profile step. Could you share the time and time zone of a recent failed attempt and the request ID, if available? That will help engineering find the matching error and confirm what the customer can do next.

## Checking for Compromised Accounts

**Q: After sign-in, how should AppCo check for breaches and return only the ones that warrant a password alert?**

A: Replace the hardcoded breach response with a Hack Check lookup for the authenticated user's email. Keep records only when `IsSensitive` is false, `DataClasses` contains `Passwords`, and `AddedDate` is strictly later than the user's `lastLogin`. Return the matching records in the login response so the supplied Web Preview can display them.

### What this tests

Can you add an API lookup to an existing login flow and turn the response into the exact shape the app expects? The prompt also checks that you apply all three filters and handle the documented no-breach response.

### Proposed solution

Replace `src/login.js` in the JavaScript starter. The `users` fixture and the existing login preview supply the same inputs and consume the same output as before.

```js
import { users as sampleUsers } from "./sample";

const BREACH_ENDPOINT =
  "https://hackcheck.woventeams.com/api/v4/breachedaccount";

function authenticate(email, password) {
  const account = sampleUsers.find((user) => user.email === email);
  return account && account.password === password ? account : null;
}

export default async function login(email, password) {
  const account = authenticate(email, password);
  if (!account) {
    return {
      success: false,
      message: "The username or password you entered is invalid.",
    };
  }

  try {
    const url = `${BREACH_ENDPOINT}/${encodeURIComponent(account.email)}`;
    const response = await fetch(url);

    if (response.status === 404) {
      return { success: true };
    }
    if (!response.ok) {
      console.warn("Breach lookup failed", { status: response.status });
      return { success: true };
    }

    const breaches = await response.json();
    if (!Array.isArray(breaches)) {
      throw new Error("Invalid breach response");
    }

    const lastLogin = Date.parse(account.lastLogin);
    const breachedAccounts = breaches
      .filter((breach) =>
        breach?.IsSensitive === false &&
        Array.isArray(breach.DataClasses) &&
        breach.DataClasses.includes("Passwords") &&
        Date.parse(breach.AddedDate) > lastLogin
      )
      .map(({ Name, Domain, BreachDate, AddedDate }) => ({
        name: Name,
        domain: Domain,
        breachDate: BreachDate,
        addedDate: AddedDate,
      }));

    if (breachedAccounts.length > 0) {
      return {
        success: true,
        meta: { suggestPasswordChange: true, breachedAccounts },
      };
    }
  } catch {
    console.warn("Breach lookup could not be completed");
  }

  return { success: true };
}
```

### Solution walkthrough

1. **Authenticate first.** Invalid credentials return the existing error before any API request. A successful login triggers a lookup with the authenticated account’s URL-encoded email.
2. **Apply all three filters.** Keep a record only if it is non-sensitive, includes passwords, and was added after the user’s last login. For example, a breach that occurred on June 8 and was added on June 11 qualifies for a June 10 last login if it passes the other filters. A record added at the exact login time is excluded.
3. **Return the expected shape.** When records qualify, map them to the four requested fields and set `meta.suggestPasswordChange`. A 404 or an empty filtered list returns `{ success: true }`. For unexpected lookup failures, this solution keeps the sign-in successful and logs the lookup failure. That fallback is a design choice.

### TypeScript differences

Use `src/login.ts` with the existing `User` and `LoginResponse` types and a typed breach record. The lookup, filtering, and fallback behavior are identical.

```diff
--- src/login.js
+++ src/login.ts
@@ -1,2 +1,12 @@
 import { users as sampleUsers } from "./sample";
+import type { LoginResponse, User } from "./types";
+
+type HackCheckBreach = {
+  Name: string;
+  Domain: string;
+  BreachDate: string;
+  AddedDate: string;
+  DataClasses: string[];
+  IsSensitive: boolean;
+};
 
@@ -5,3 +15,3 @@
 
-function authenticate(email, password) {
+function authenticate(email: string, password: string): User | null {
   const account = sampleUsers.find((user) => user.email === email);
@@ -10,3 +20,6 @@
 
-export default async function login(email, password) {
+export default async function login(
+  email: string,
+  password: string,
+): Promise<LoginResponse> {
   const account = authenticate(email, password);
@@ -31,6 +44,7 @@
 
-    const breaches = await response.json();
-    if (!Array.isArray(breaches)) {
+    const payload: unknown = await response.json();
+    if (!Array.isArray(payload)) {
       throw new Error("Invalid breach response");
     }
+    const breaches: Array<HackCheckBreach | null> = payload;
 
@@ -38,3 +52,3 @@
     const breachedAccounts = breaches
-      .filter((breach) =>
+      .filter((breach): breach is HackCheckBreach =>
         breach?.IsSensitive === false &&
```

## Rebuild Dashboard Permissions

**Q: How do you rebuild each assigned user's permissions from current records and check whether one user can perform a named action?**

A: Join the user-to-role assignments with the role-to-permission links and the active permission records. Return each assigned user's permission names, and use the same grants for a yes/no check of a named permission. The visible tests exclude inactive permissions and ignore missing links and records.

### What this tests

Can you derive current access from linked records and keep a dashboard snapshot consistent with an individual permission check? The visible tests include inactive permissions and missing references.

### Proposed solution

Replace the two starter functions in the JavaScript solution pane with the code below. Keep both names and parameter orders.

```js
function buildActivePermissionsByRole(rolePermissions, permissions) {
  const activeNamesById = new Map();
  for (const { id, name, active } of permissions) {
    if (active === true) {
      activeNamesById.set(id, name);
    }
  }

  const activeNamesByRole = new Map();
  for (const { roleId, permissionId } of rolePermissions) {
    if (!activeNamesById.has(permissionId)) {
      continue;
    }

    let names = activeNamesByRole.get(roleId);
    if (!names) {
      names = new Set();
      activeNamesByRole.set(roleId, names);
    }
    names.add(activeNamesById.get(permissionId));
  }

  return activeNamesByRole;
}

function rebuildEffectivePermissions(assignments, rolePermissions, permissions) {
  const activeNamesByRole = buildActivePermissionsByRole(
    rolePermissions,
    permissions,
  );

  const activeNamesByUser = new Map();
  for (const { userId, roleId } of assignments) {
    let names = activeNamesByUser.get(userId);
    if (!names) {
      names = new Set();
      activeNamesByUser.set(userId, names);
    }

    for (const name of activeNamesByRole.get(roleId) ?? []) {
      names.add(name);
    }
  }

  return Object.fromEntries(
    Array.from(activeNamesByUser, ([userId, names]) => [
      userId,
      [...names].sort(),
    ]),
  );
}

function userHasPermission(
  userId,
  permissionName,
  assignments,
  rolePermissions,
  permissions,
) {
  const activeNamesByRole = buildActivePermissionsByRole(
    rolePermissions,
    permissions,
  );

  return assignments.some(
    (assignment) =>
      assignment.userId === userId &&
      activeNamesByRole.get(assignment.roleId)?.has(permissionName) === true,
  );
}
```

### Solution walkthrough

1. **Resolve active grants.** The first map indexes active permission IDs by name. The second gives each role a set of those names. A link to the inactive refund permission or a missing record contributes no grant.
2. **Merge roles for each user.** In the sample tests below, `u-1` has admin and support, so they get `export_reports` and `view_accounts`. The shared `view_accounts` grant appears once. `u-3` has an assignment with no valid grants and gets an empty array. Sorting makes the result deterministic.
3. **Reuse the same grants for yes/no checks.** The function uses the same grant-building logic and checks only the requested user’s assignments. It returns `true` for `u-1` and `export_reports`, and `false` for `u-2` and that permission.

### Sample tests

Use these in the challenge’s sample-test pane. They cover overlapping roles, inactive and missing permissions, and an unknown user.

```js
const assert = require("node:assert/strict");

const assignments = [
  { userId: "u-1", roleId: "admin" },
  { userId: "u-1", roleId: "support" },
  { userId: "u-2", roleId: "support" },
  { userId: "u-3", roleId: "unconfigured" },
];

const rolePermissions = [
  { roleId: "admin", permissionId: "export" },
  { roleId: "admin", permissionId: "view" },
  { roleId: "support", permissionId: "view" },
  { roleId: "support", permissionId: "refund" },
  { roleId: "support", permissionId: "missing" },
];

const permissions = [
  { id: "export", name: "export_reports", active: true },
  { id: "view", name: "view_accounts", active: true },
  { id: "refund", name: "issue_refunds", active: false },
];

describe("Effective dashboard permissions", () => {
  it("merges active grants and retains assigned users with no grants", () => {
    assert.deepEqual(
      rebuildEffectivePermissions(assignments, rolePermissions, permissions),
      {
        "u-1": ["export_reports", "view_accounts"],
        "u-2": ["view_accounts"],
        "u-3": [],
      },
    );
  });

  it("checks one user and permission at a time", () => {
    const hasPermission = (userId, name) =>
      userHasPermission(userId, name, assignments, rolePermissions, permissions);

    assert.equal(hasPermission("u-1", "export_reports"), true);
    assert.equal(hasPermission("u-2", "export_reports"), false);
    assert.equal(hasPermission("u-2", "issue_refunds"), false);
    assert.equal(hasPermission("unknown", "view_accounts"), false);
  });
});
```

## Change Password Alert

**Q: What should the AppCo dashboard show when a signed-in user's password may need changing, and what should Dismiss do?**

A: Add an **Alerts** card. Show a white “No alerts” card by default. When `suggestPasswordChange` is true, show a yellow card with the breach names and added dates, a password-change recommendation, and two buttons. **Dismiss** restores the white card for this session. **Change password** is a visual placeholder.

### What this tests

Can you render conditional React UI from existing auth metadata and update session state when the user dismisses an alert? The task also asks you to integrate the card into an existing dashboard.

### Proposed solution

Replace `src/components/Dashboard.jsx` with this implementation.

```jsx
import React from "react";
import TasksCard from "./cards/TasksCard";

export default function Dashboard({ meta, onDismissAlert }) {
  const hasAlert = meta?.suggestPasswordChange === true;
  const breaches = meta?.breachedAccounts ?? [];

  return (
    <div>
      <h2 className="mt-3">Dashboard</h2>
      <div className="row mt-5">
        <div className="col-12">
          <section
            className="card mb-3"
            style={{ backgroundColor: hasAlert ? "yellow" : "white" }}
          >
            <h3 className="card-header h5">Alerts</h3>
            <div className="card-body">
              {hasAlert ? (
                <>
                  <p>Your email was involved in a breach on the following sites:</p>
                  <ul>
                    {breaches.map(({ domain, name, addedDate }) => (
                      <li key={`${domain}:${name}:${addedDate}`}>
                        {addedDate} – {name}
                      </li>
                    ))}
                  </ul>
                  <p>
                    Although your information on our site is safe, we recommend
                    changing your AppCo password if you reused it on any of
                    these sites.
                  </p>
                  <button type="button" className="btn btn-outline-dark mr-2">
                    Change password
                  </button>
                  <button
                    type="button"
                    className="btn btn-outline-dark"
                    onClick={onDismissAlert}
                  >
                    Dismiss
                  </button>
                </>
              ) : (
                <p className="mb-0">No alerts</p>
              )}
            </div>
          </section>
          <TasksCard />
        </div>
      </div>
    </div>
  );
}
```

In the existing `src/components/App.jsx`, add this handler inside `App`, after the auth state is declared.

```jsx
function dismissPasswordAlert() {
  setAuth((currentAuth) => {
    const meta = { ...currentAuth.meta };
    delete meta.suggestPasswordChange;
    return { ...currentAuth, meta };
  });
}
```

In the signed-in branch of `currentPage`, replace `<Dashboard />` with this.

```jsx
<Dashboard meta={auth.meta} onDismissAlert={dismissPasswordAlert} />
```

### Solution walkthrough

1. **Render from auth metadata.** `App` passes `auth.meta` to `Dashboard`. The safe fixture shows a white **No alerts** card. The breach fixture sets `suggestPasswordChange` and shows a yellow card with three entries, including the added date and name for Bolt.
2. **Dismiss for the current session.** **Dismiss** calls the handler in `App`. It copies the session metadata, clears `suggestPasswordChange`, and preserves the other auth fields. The dashboard reads the updated state and goes back to the white card.
3. **Verify the session boundary.** Sign out and back in with the breach fixture. The login form supplies fresh metadata, so the yellow alert returns. Check the safe fixture too so both states are covered.

### TypeScript differences

Save the component as `Dashboard.tsx` and use the starter’s `Meta` type. Use the same handler and rendering change in `App.tsx`.

```diff
--- src/components/Dashboard.jsx
+++ src/components/Dashboard.tsx
@@ -1,5 +1,11 @@
 import React from "react";
+import type { Meta } from "../types";
 import TasksCard from "./cards/TasksCard";
 
-export default function Dashboard({ meta, onDismissAlert }) {
+type DashboardProps = {
+  meta: Meta | undefined;
+  onDismissAlert: () => void;
+};
+
+export default function Dashboard({ meta, onDismissAlert }: DashboardProps) {
   const hasAlert = meta?.suggestPasswordChange === true;
```
