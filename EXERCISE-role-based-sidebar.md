# Exercise: A Role-Based Sidebar on top of `react-boilerplate`

**Goal:** rebuild the one feature from the Jibreel Clinic app where the sidebar shows different links to different people, on a fresh copy of `react-boilerplate`.

- An **admin** sees Dashboard, Reception, Patients, Staff.
- A **nurse** sees only Triage and Patients.
- Typing a page you aren't allowed to see into the address bar (e.g. a nurse opening `/staff`) shows **"Access denied"**.

We **skip login/authentication completely.** Instead of a real logged-in user we use a fake user and a dropdown that lets you "pretend to be" any role. That keeps the exercise about one thing: **how the role decides what the sidebar shows.**

> **The whole idea in one sentence:**
> The sidebar is not hard-coded. It is **one list of links, filtered by the user's role.**

---

## Table of contents

- [Part 1 — Clone `react-boilerplate` (and understand what each command does)](#part-1--clone-react-boilerplate-and-understand-what-each-command-does)
- [Part 2 — How the clinic app does it (read before you code)](#part-2--how-the-clinic-app-does-it-read-before-you-code)
- [Part 3 — Build it, step by step](#part-3--build-it-step-by-step)
- [Part 4 — Test it in the browser](#part-4--test-it-in-the-browser)
- [Part 5 — Challenges](#part-5--challenges)
- [Recap](#recap)

---

## Part 1 — Clone `react-boilerplate` (and understand what each command does)

### 1.1 What does `git clone` actually do?

`git clone <url> <folder>` does three things:

1. **Downloads** every file of the project from GitHub.
2. **Downloads the history**, meaning every commit anyone ever made, into a hidden `.git` folder.
3. **Remembers where it came from.** It saves the URL under the name **`origin`**, so later `git pull` / `git push` know where to go.

Remember point 3. It matters in step 1.6.

### 1.2 SSH or HTTPS?

There are two ways to write the same repo address:

| Type  | URL                                                       | Needs                                  |
| ----- | --------------------------------------------------------- | -------------------------------------- |
| SSH   | `git@github.com:react-boilerplate/react-boilerplate.git`  | An SSH key added to your GitHub account |
| HTTPS | `https://github.com/react-boilerplate/react-boilerplate.git` | Nothing, for public repos              |

We use **SSH**. First check that your key works:

```bash
ssh -T git@github.com
```

Expected answer:

```text
Hi <your-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

If you see `Permission denied (publickey)`, either add an SSH key to GitHub or use the HTTPS URL instead. Everything else in this exercise stays the same.

### 1.3 Clone it (shallow)

```bash
git clone --depth 1 git@github.com:react-boilerplate/react-boilerplate.git clinic-sidebar
cd clinic-sidebar
```

What the parts mean:

- `--depth 1` makes a **shallow clone**: download only the **latest** version of the files, not all the years of history. A full clone of this repo is much bigger; on a slow connection it can take many minutes. We don't need the boilerplate's history, so we skip it.
- `clinic-sidebar` is the **folder name** to create. Without it, git would call the folder `react-boilerplate`.

### 1.4 Look at what you got

```bash
git remote -v
```

```text
origin  git@github.com:react-boilerplate/react-boilerplate.git (fetch)
origin  git@github.com:react-boilerplate/react-boilerplate.git (push)
```

That is point 3 from step 1.1: your copy still "belongs" to the boilerplate's GitHub repo. You can't push there (it isn't yours), so the setup script will offer to cut that link (step 1.6).

The folders you will care about:

```text
clinic-sidebar/
├── app/          <- YOUR code lives here (React components, pages, ...)
├── internals/    <- build tools, webpack config, generators, scripts
├── server/       <- the small dev server that runs `npm start`
├── .nvmrc        <- which Node version this project expects
└── package.json  <- dependencies + scripts (npm run ...)
```

### 1.5 Use the right Node version

This boilerplate is from **2019** (React 16.8, webpack 4). Open `.nvmrc`:

```text
lts/dubnium
```

`lts/dubnium` is the nickname of **Node 10**. Newer Node versions (17+) are known to break webpack 4 with errors like `error:0308010C:digital envelope routines::unsupported`. Use **nvm** (Node Version Manager) to switch versions **just for this folder**:

```bash
nvm install   # reads .nvmrc and installs Node 10 if you don't have it
nvm use       # switches this terminal to Node 10
node -v       # should print v10.x.x
```

> You only switch *this terminal*. Your other projects (like `clinic/`, which needs a modern Node) are not affected. Run `nvm use` again every time you open a new terminal in this folder.

### 1.6 `npm run setup`: what it does

```bash
npm run setup
```

This runs `internals/scripts/setup.js`. In order, it:

1. **Checks that this is a clone of react-boilerplate** by reading `git remote -v` and looking for `react-boilerplate/react-boilerplate.git`.
2. **Asks:** `Do you want to start with a new repository? [Y/n]`
   Answer **`Y`**. It then **deletes the `.git` folder**, which removes the boilerplate's history and the link to its GitHub.
3. **Checks your Node and npm versions** against `"engines"` in `package.json`.
4. **Runs `npm install`**, which downloads all the libraries into `node_modules/`. This is slow; wait for it.
5. **Starts a fresh git repo:** `git init`, `git add .`, `git commit -m "Initial commit"`.

After this, the project is **yours**: `git log` shows one commit, and `git remote -v` shows nothing.

> If `npm install` fails while building image tools (`gifsicle`, `mozjpeg`, `optipng`, `pngquant`), those packages are trying to compile native binaries. On Ubuntu, installing the build tools usually fixes it:
> `sudo apt install build-essential autoconf automake libtool nasm libpng-dev`
> and then run `npm install` again.

### 1.7 See the demo app

```bash
npm start
```

Open **http://localhost:3000**. You'll see the boilerplate's demo (a GitHub repo search). Stop the server with `Ctrl + C`.

### 1.8 Remove the demo: `npm run clean`

```bash
npm run clean
```

This **deletes the demo** (`app/components/*`, the demo containers, ...), puts back a minimal empty app from `internals/templates/`, and **commits** the result as `"Remove default example"`.

> `npm run clean` makes a git commit, so git must know who you are. If it fails with "Please tell me who you are", run once:
> `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`

**Important:** run `clean` **before** you add your own files. It deletes everything inside `app/components/` and `app/utils/`.

### 1.9 (Optional) Put it on your own GitHub

Create an **empty** repo on GitHub (no README), then:

```bash
git branch -M main
git remote add origin git@github.com:<your-username>/clinic-sidebar.git
git push -u origin main
```

Now `origin` points at **your** repo instead of the boilerplate's. That completes the "clone a template, then make it yours" flow.

---

## Part 2 — How the clinic app does it (read before you code)

Open these clinic files side by side while reading:

- [clinic/src/config/roles.js](clinic/src/config/roles.js): the list of links and who may see them
- [clinic/src/components/Layout.jsx](clinic/src/components/Layout.jsx): the sidebar
- [clinic/src/App.jsx](clinic/src/App.jsx): routes and the "who may open this page" guard
- [clinic/src/auth/ProtectedRoute.jsx](clinic/src/auth/ProtectedRoute.jsx): the guard itself

### 2.1 The four pieces

| # | Piece | Question it answers | Clinic file |
|---|-------|---------------------|-------------|
| 1 | **Roles config** (`NAV_ITEMS`) | "Which role may see which link?" | `src/config/roles.js` |
| 2 | **Current user** (`useAuth()`) | "Who is using the app right now?" | `src/auth/*` (we fake this part) |
| 3 | **Sidebar** (`navFor(user.role)`) | "Draw only the allowed links." | `src/components/Layout.jsx` |
| 4 | **Route guard** (`ProtectedRoute roles`) | "Block the page even if they type the URL." | `src/auth/ProtectedRoute.jsx` |

### 2.2 Piece 1: the list of links

In the clinic, every link knows **who may see it**:

```js
// clinic/src/config/roles.js
export const NAV_ITEMS = [
  { to: "/dashboard", label: "Dashboard", icon: "grid", roles: [ROLES.ADMIN] },
  { to: "/reception", label: "Reception", icon: "desk", roles: [ROLES.RECEPTION, ROLES.ADMIN] },
  { to: "/triage", label: "Triage", icon: "heart", roles: [ROLES.NURSE] },
  // ...
  { to: "/patients", label: "Patients", icon: "users", roles: ALL },
  { to: "/staff", label: "Staff", icon: "badge", roles: [ROLES.ADMIN] },
];

export const navFor = (role) => NAV_ITEMS.filter((item) => item.roles.includes(role));
export const homeFor = (role) => navFor(role)[0]?.to ?? "/patients";
```

### 2.3 Walk through `navFor("nurse")` by hand

`filter` goes through the list one item at a time and **keeps** the item only if the test returns `true`. The test here is `item.roles.includes("nurse")`:

| Link | `item.roles` | Includes `"nurse"`? | Kept? |
|------|--------------|---------------------|-------|
| Dashboard | `["admin"]` | no | ❌ |
| Reception | `["reception", "admin"]` | no | ❌ |
| Triage | `["nurse"]` | **yes** | ✅ |
| Consultations | `["doctor"]` | no | ❌ |
| Laboratory | `["lab"]` | no | ❌ |
| Pharmacy | `["pharmacy"]` | no | ❌ |
| Patients | all six roles | **yes** | ✅ |
| Staff | `["admin"]` | no | ❌ |

Result: `[Triage, Patients]`. And `homeFor("nurse")` is the **first** of those: `"/triage"`.

### 2.4 Piece 3: the sidebar just draws the filtered list

```jsx
// clinic/src/components/Layout.jsx  (shortened)
const { user } = useAuth();
// ...
<nav className="nav" aria-label="Main">
  {navFor(user.role).map((item) => (
    <NavLink key={item.to} to={item.to} className="nav-link">
      <Icon name={item.icon} />
      {item.label}
    </NavLink>
  ))}
</nav>
```

There is **no `if (role === "admin")` anywhere in the sidebar.** All the decisions live in `NAV_ITEMS`. To give nurses a new link, you edit **one array**, not the sidebar.

### 2.5 Piece 4: why hiding the link is not enough

Hiding the **Staff** link from a nurse doesn't stop them from typing `http://localhost:5173/staff`. So the clinic guards the **route** too:

```jsx
// clinic/src/App.jsx  (shortened)
<Route element={<ProtectedRoute roles={[ROLES.ADMIN]} />}>
  <Route path="staff" element={<Staff />} />
</Route>
```

```jsx
// clinic/src/auth/ProtectedRoute.jsx  (the role part only)
if (roles && !roles.includes(user.role)) {
  return <EmptyState title="Access denied" ... />;
}
return <Outlet />;   // allowed -> show the page
```

> **Real security lives on the server.** Anything in the browser can be changed by a clever user. The clinic's API checks the role again on every request, e.g. `authorize(ROLES.ADMIN)` in [server/src/app.js](server/src/app.js). The front-end hiding is for a **clean experience**; the server check is what actually **protects the data**.

### 2.6 Same logic, older tools

The clinic uses **React 19 + React Router 7**. The boilerplate uses **React 16.8 + React Router 5**. The logic is identical; only the syntax changes:

| Clinic (React 19, Router 7) | This exercise (React 16.8, Router 5) |
|---|---|
| `src/config/roles.js` | `app/config/roles.js` (same idea) |
| `AuthProvider` + `useAuth()`, real login | `UserProvider` + `useUser()`, **fake user + role dropdown** |
| `<AuthContext value={...}>` | `<UserContext.Provider value={...}>` (React 16 syntax) |
| `Layout.jsx` with `<Outlet />` | `App/index.js` + a `Sidebar` component |
| `<ProtectedRoute roles>` wrapping nested `<Route element>` | `<RoleRoute roles path component>` inside `<Switch>` |
| `<Navigate to={homeFor(role)} />` | `<Redirect exact from="/" to={homeFor(role)} />` |
| Plain CSS (`index.css`) | `styled-components` (what the boilerplate uses) |
| `navFor(role)[0]?.to ?? "/patients"` | `links.length > 0 ? links[0].to : '/patients'`. The boilerplate's Babel (7.4) **does not understand `?.` or `??`** |

---

## Part 3 — Build it, step by step

> Make sure you finished Part 1, **including `npm run clean`**.
> Imports like `import ... from 'config/roles'` work without `../../` because the boilerplate tells webpack (and Jest) to also look inside the `app/` folder.

### Step 0: the files we will create

```text
app/
├── config/
│   ├── roles.js                 <- Step 1  (the brain)
│   └── tests/roles.test.js      <- Step 2
├── containers/
│   ├── UserProvider/
│   │   ├── demoUsers.js         <- Step 3
│   │   ├── UserContext.js       <- Step 3
│   │   ├── index.js             <- Step 3
│   │   └── useUser.js           <- Step 3
│   ├── Pages/index.js           <- Step 8
│   └── App/index.js             <- Step 9  (REPLACE the existing file)
├── components/
│   ├── RoleSwitcher/index.js    <- Step 5
│   ├── Sidebar/index.js         <- Step 6
│   ├── AccessDenied/index.js    <- Step 7
│   └── RoleRoute/index.js       <- Step 7
├── utils/initials.js            <- Step 5
└── app.js                       <- Step 4  (EDIT: 2 small changes)
```

---

### Step 1: The roles config (the brain)

Create **`app/config/roles.js`**:

```js
/**
 * roles.js
 *
 * The ONE place that decides "which role can see which link".
 * The sidebar reads it, and so does the home-page redirect.
 */

// 1. Every role that exists in the clinic.
//    We use constants so a typo (ROLES.NRUSE) crashes loudly
//    instead of silently hiding a link.
export const ROLES = {
  ADMIN: 'admin',
  RECEPTION: 'reception',
  NURSE: 'nurse',
  DOCTOR: 'doctor',
  LAB: 'lab',
  PHARMACY: 'pharmacy',
};

// 2. Human-friendly names, shown under the user's name in the sidebar.
export const ROLE_LABELS = {
  [ROLES.ADMIN]: 'Administrator',
  [ROLES.RECEPTION]: 'Reception',
  [ROLES.NURSE]: 'Nurse',
  [ROLES.DOCTOR]: 'Doctor',
  [ROLES.LAB]: 'Laboratory',
  [ROLES.PHARMACY]: 'Pharmacy',
};

// A shortcut for links that EVERY role may see.
const ALL = Object.values(ROLES);

// 3. Every sidebar link, and the roles allowed to see it.
//    ORDER MATTERS: the first link a role can see is that role's home page.
export const NAV_ITEMS = [
  { to: '/dashboard', label: 'Dashboard', roles: [ROLES.ADMIN] },
  {
    to: '/reception',
    label: 'Reception',
    roles: [ROLES.RECEPTION, ROLES.ADMIN],
  },
  { to: '/triage', label: 'Triage', roles: [ROLES.NURSE] },
  { to: '/consultations', label: 'Consultations', roles: [ROLES.DOCTOR] },
  { to: '/laboratory', label: 'Laboratory', roles: [ROLES.LAB] },
  { to: '/pharmacy', label: 'Pharmacy', roles: [ROLES.PHARMACY] },
  { to: '/patients', label: 'Patients', roles: ALL },
  { to: '/staff', label: 'Staff', roles: [ROLES.ADMIN] },
];

// 4. "Which links may this role see?"
//    Keep only the items whose `roles` list contains the role.
export function navFor(role) {
  return NAV_ITEMS.filter(item => item.roles.includes(role));
}

// 5. "Where should this role land after opening the app?"
//    The first link it can see, or /patients if it can see nothing.
export function homeFor(role) {
  const links = navFor(role);
  return links.length > 0 ? links[0].to : '/patients';
}
```

**Understand it:**

- `ROLES` are constants. Writing `ROLES.NURSE` instead of `'nurse'` means a typo like `ROLES.NRUSE` gives `undefined` and is easy to spot, while a typo inside a string like `'nrse'` would just **silently hide** the link.
- `[ROLES.ADMIN]: 'Administrator'` uses square brackets to say "use the **value** of `ROLES.ADMIN` (`'admin'`) as the key".
- `Object.values(ROLES)` gives `['admin', 'reception', 'nurse', 'doctor', 'lab', 'pharmacy']`, so `ALL` = every role.
- `navFor` is the `filter` from the table in Part 2.3.
- `homeFor` takes the **first** visible link. That's why the order of `NAV_ITEMS` matters: Dashboard is above Reception, so an admin lands on Dashboard.

---

### Step 2: Prove the brain works (before any UI)

The best part of keeping the logic in a plain function: you can test it **without a browser**.

Create **`app/config/tests/roles.test.js`**:

```js
import { ROLES, navFor, homeFor } from '../roles';

// Helper: turn a list of nav items into just their labels,
// so the expectations below are easy to read.
const labels = items => items.map(item => item.label);

describe('navFor', () => {
  it('shows an admin Dashboard, Reception, Patients and Staff', () => {
    expect(labels(navFor(ROLES.ADMIN))).toEqual([
      'Dashboard',
      'Reception',
      'Patients',
      'Staff',
    ]);
  });

  it('shows a nurse only Triage and Patients', () => {
    expect(labels(navFor(ROLES.NURSE))).toEqual(['Triage', 'Patients']);
  });

  it('shows reception Reception and Patients', () => {
    expect(labels(navFor(ROLES.RECEPTION))).toEqual(['Reception', 'Patients']);
  });

  it('shows nothing to a role it does not know', () => {
    expect(navFor('janitor')).toEqual([]);
  });
});

describe('homeFor', () => {
  it('sends each role to its first visible link', () => {
    expect(homeFor(ROLES.ADMIN)).toBe('/dashboard');
    expect(homeFor(ROLES.NURSE)).toBe('/triage');
    expect(homeFor(ROLES.DOCTOR)).toBe('/consultations');
  });

  it('falls back to /patients for an unknown role', () => {
    expect(homeFor('janitor')).toBe('/patients');
  });
});
```

Run only this test file:

```bash
npx jest app/config
```

Expected:

```text
PASS  app/config/tests/roles.test.js
  navFor
    ✓ shows an admin Dashboard, Reception, Patients and Staff
    ✓ shows a nurse only Triage and Patients
    ✓ shows reception Reception and Patients
    ✓ shows nothing to a role it does not know
  homeFor
    ✓ sends each role to its first visible link
    ✓ falls back to /patients for an unknown role
```

> Use `npx jest app/config`, not `npm test`. `npm test` also runs the linter and demands **98% test coverage** for the whole app, which the new UI files don't have (they have no tests).

**Try it:** move the Reception item **above** Dashboard in `NAV_ITEMS` and run the test again. The `homeFor` test fails, because the admin's home is now `/reception`. Put it back.

---

### Step 3: The current user (fake, no login)

The sidebar needs to know **"who is using the app right now?"** Many components need that answer (Sidebar, RoleRoute, App), so we store it in a **React Context**.

> **Context in one picture:** a `Provider` at the top of the app holds a value. Any component below it, at any depth, can read that value with `useContext(...)`, with no props passed down by hand.
>
> ```
> <UserProvider>         <- holds { user, setRole }
>   <App>
>     <Sidebar />        <- useUser() -> { user }
>     <RoleRoute />      <- useUser() -> { user }
> ```

Create **`app/containers/UserProvider/demoUsers.js`**:

```js
import { ROLES } from 'config/roles';

// FAKE users, one per role (same names as the clinic's seed data).
// In the clinic app the real user comes from the server after login.
// We skip login in this exercise, so we just pick one from this list.
const DEMO_USERS = {
  [ROLES.ADMIN]: { name: 'Amina Admin', role: ROLES.ADMIN },
  [ROLES.RECEPTION]: { name: 'Rami Reception', role: ROLES.RECEPTION },
  [ROLES.NURSE]: { name: 'Nadia Nurse', role: ROLES.NURSE },
  [ROLES.DOCTOR]: { name: 'Yusuf Karim', role: ROLES.DOCTOR },
  [ROLES.LAB]: { name: 'Layla Lab', role: ROLES.LAB },
  [ROLES.PHARMACY]: { name: 'Omar Pharmacy', role: ROLES.PHARMACY },
};

export default DEMO_USERS;
```

Create **`app/containers/UserProvider/UserContext.js`**:

```js
import React from 'react';

// An empty "box" that will hold the current user.
// <UserProvider> fills it; any component can read it with useUser().
const UserContext = React.createContext(null);

export default UserContext;
```

Create **`app/containers/UserProvider/index.js`**:

```js
/**
 * UserProvider
 *
 * Holds "who is using the app right now" and shares it with every component.
 * In the clinic app this job is done by AuthProvider (with real login).
 */

import React, { useMemo, useState } from 'react';
import PropTypes from 'prop-types';

import { ROLES } from 'config/roles';
import DEMO_USERS from './demoUsers';
import UserContext from './UserContext';

export default function UserProvider({ children }) {
  // The only state we keep is the current role. Start as admin.
  const [role, setRole] = useState(ROLES.ADMIN);

  // Look up the fake user for that role: { name, role }.
  const user = DEMO_USERS[role];

  // useMemo: only build a new object when `user` changes, so components
  // that read the context don't re-render for no reason.
  const value = useMemo(() => ({ user, setRole }), [user]);

  // React 16 syntax: <Context.Provider value={...}>
  // (The clinic uses React 19, where you can write <Context value={...}>.)
  return <UserContext.Provider value={value}>{children}</UserContext.Provider>;
}

UserProvider.propTypes = {
  children: PropTypes.node.isRequired,
};
```

Create **`app/containers/UserProvider/useUser.js`**:

```js
import { useContext } from 'react';
import UserContext from './UserContext';

// Read the current user from anywhere: const { user, setRole } = useUser();
export default function useUser() {
  const context = useContext(UserContext);

  // If we forgot to wrap the app in <UserProvider>, fail with a clear message.
  if (!context) {
    throw new Error('useUser must be used inside <UserProvider>');
  }

  return context;
}
```

**Understand it:**

- The state is just **one string**: the role. The user object is **looked up** from it (`DEMO_USERS['nurse']` → `{ name: 'Nadia Nurse', role: 'nurse' }`).
- When `setRole('nurse')` runs, React re-renders `UserProvider`, which gives a new `value`, and **every component that called `useUser()` re-renders** with the nurse. That is how the sidebar changes instantly.
- In the clinic, the same `{ user }` comes from the server (`GET /auth/me`). Everything **after** this step works the same whether the user is fake or real.

---

### Step 4: Wrap the app in `UserProvider`

Open **`app/app.js`** (it already exists) and make **two changes**.

**4a.** Add this import next to the other imports (e.g. under `import App from 'containers/App';`):

```js
import UserProvider from 'containers/UserProvider';
```

**4b.** Find the `render` function and wrap `<App />`:

```js
const render = messages => {
  ReactDOM.render(
    <Provider store={store}>
      <LanguageProvider messages={messages}>
        <ConnectedRouter history={history}>
          <UserProvider>
            <App />
          </UserProvider>
        </ConnectedRouter>
      </LanguageProvider>
    </Provider>,
    MOUNT_NODE,
  );
};
```

**Why here?** `UserProvider` must be **above** `App`, because `App`, `Sidebar` and `RoleRoute` all call `useUser()`. If you forget this step you'll see the error we wrote ourselves: `useUser must be used inside <UserProvider>`.

---

### Step 5: Two small helpers: initials and the role dropdown

Create **`app/utils/initials.js`**:

```js
// "Nadia Nurse" -> "NN"   (shown in the round avatar)
export default function initials(name = '') {
  return name
    .split(/\s+/)
    .slice(0, 2)
    .map(part => (part[0] || '').toUpperCase())
    .join('');
}
```

Create **`app/components/RoleSwitcher/index.js`**:

```js
/**
 * RoleSwitcher
 *
 * A dropdown that lets us "become" another role, so we can test the sidebar
 * without building login. It only exists for this exercise.
 */

import React from 'react';
import styled from 'styled-components';

import { ROLES, ROLE_LABELS, homeFor } from 'config/roles';
import useUser from 'containers/UserProvider/useUser';
import history from 'utils/history';

const Wrapper = styled.label`
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 12px;
  color: #5d6679;
`;

const Select = styled.select`
  padding: 6px 8px;
  border: 1px solid #d0d5dd;
  border-radius: 6px;
  font: inherit;
  color: #101828;
`;

export default function RoleSwitcher() {
  const { user, setRole } = useUser();

  function handleChange(event) {
    const newRole = event.target.value;
    setRole(newRole);
    // Go to the new role's home page, like the clinic does after login.
    history.push(homeFor(newRole));
  }

  return (
    <Wrapper htmlFor="role-switcher">
      Pretend to be:
      <Select id="role-switcher" value={user.role} onChange={handleChange}>
        {Object.values(ROLES).map(role => (
          <option key={role} value={role}>
            {ROLE_LABELS[role]}
          </option>
        ))}
      </Select>
    </Wrapper>
  );
}
```

**Understand it:**

- This dropdown **replaces the login page** for our exercise. Picking "Nurse" is like logging in as a nurse.
- `history` is the same history object the boilerplate gives to `ConnectedRouter` (`app/utils/history.js`). `history.push('/triage')` changes the URL from code.
  (React Router 5.0 has no `useHistory()` hook yet; it arrived in 5.1.)
- After switching, we jump to the new role's **home page**. Otherwise an admin on `/dashboard` who switches to nurse would just see "Access denied".

---

### Step 6: The sidebar ⭐ (the main part)

Create **`app/components/Sidebar/index.js`**:

```js
/**
 * Sidebar
 *
 * Shows ONLY the links the current user's role may see.
 * Same logic as clinic/src/components/Layout.jsx.
 */

import React from 'react';
import { NavLink } from 'react-router-dom';
import styled from 'styled-components';

import { navFor, ROLE_LABELS } from 'config/roles';
import useUser from 'containers/UserProvider/useUser';
import RoleSwitcher from 'components/RoleSwitcher';
import initials from 'utils/initials';

const Aside = styled.aside`
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding: 20px 14px;
  background: #ffffff;
  border-right: 1px solid #e4e7ec;
`;

const Brand = styled.div`
  padding: 0 8px;
  font-weight: 700;
  font-size: 17px;
  color: #101828;
`;

const Nav = styled.nav`
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
`;

// styled(NavLink): a NavLink with our styles.
// NavLink adds the class "active" when its `to` matches the current URL.
const NavItem = styled(NavLink)`
  padding: 9px 12px;
  border-radius: 6px;
  color: #5d6679;
  font-weight: 500;
  text-decoration: none;

  &:hover {
    background: #f9fafb;
    color: #101828;
  }

  &.active {
    background: #e6f4f0;
    color: #0e7c66;
  }
`;

const UserCard = styled.div`
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 8px 0;
  border-top: 1px solid #e4e7ec;
`;

const Avatar = styled.span`
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #e6f4f0;
  color: #0e7c66;
  font-weight: 600;
  font-size: 13px;
`;

const UserName = styled.div`
  font-weight: 600;
  font-size: 14px;
`;

const RoleName = styled.div`
  font-size: 13px;
  color: #5d6679;
`;

export default function Sidebar() {
  // 1. Who is using the app?
  const { user } = useUser();

  // 2. Which links may they see?  (this is the whole trick)
  const links = navFor(user.role);

  // 3. Draw only those links.
  return (
    <Aside>
      <Brand>Jibreel Clinic</Brand>

      <Nav aria-label="Main">
        {links.map(item => (
          <NavItem key={item.to} to={item.to}>
            {item.label}
          </NavItem>
        ))}
      </Nav>

      <UserCard>
        <Avatar>{initials(user.name)}</Avatar>
        <div>
          <UserName>{user.name}</UserName>
          <RoleName>{ROLE_LABELS[user.role]}</RoleName>
        </div>
      </UserCard>

      <RoleSwitcher />
    </Aside>
  );
}
```

**Understand it:** the important part is only **three lines**:

```js
const { user } = useUser();          // who?
const links = navFor(user.role);     // which links?
{links.map(item => <NavItem ... />)} // draw them
```

Everything else is styling. Compare with `clinic/src/components/Layout.jsx`: same three lines.

- `key={item.to}`: React needs a unique `key` for each item in a list, so it knows which link is which when the list changes (e.g. when switching roles). The URL is unique, so it's a good key.
- `NavLink` (not `Link`): it adds the CSS class **`active`** when its URL matches the current page, and `&.active { ... }` uses that to highlight the current link.

---

### Step 7: The route guard

First the message we show to people who aren't allowed in. Create **`app/components/AccessDenied/index.js`**:

```js
import React from 'react';
import styled from 'styled-components';

const Box = styled.div`
  padding: 32px;
  border: 1px solid #e4e7ec;
  border-radius: 10px;
  background: #ffffff;
  text-align: center;
`;

export default function AccessDenied() {
  return (
    <Box>
      <h2>Access denied</h2>
      <p>Your role doesn&apos;t have access to this page.</p>
    </Box>
  );
}
```

Then the guard. Create **`app/components/RoleRoute/index.js`**:

```js
/**
 * RoleRoute
 *
 * A <Route> that only shows its page to some roles.
 *   <RoleRoute path="/staff" roles={[ROLES.ADMIN]} component={StaffPage} />
 *
 * Hiding a link in the sidebar is not enough: anyone can still TYPE
 * /staff in the address bar. This guard catches that.
 * (Same job as <ProtectedRoute roles={...}> in the clinic app.)
 */

import React from 'react';
import PropTypes from 'prop-types';
import { Route } from 'react-router-dom';

import useUser from 'containers/UserProvider/useUser';
import AccessDenied from 'components/AccessDenied';

export default function RoleRoute({ roles, component: Page, ...rest }) {
  const { user } = useUser();
  const allowed = roles.includes(user.role);

  return (
    <Route
      {...rest}
      render={props => (allowed ? <Page {...props} /> : <AccessDenied />)}
    />
  );
}

RoleRoute.propTypes = {
  roles: PropTypes.arrayOf(PropTypes.string).isRequired,
  component: PropTypes.elementType.isRequired,
};
```

**Understand it:**

- `{ roles, component: Page, ...rest }`:
  - `component: Page` **renames** the `component` prop to `Page`. A React component name must start with a **capital letter** for `<Page />` to work.
  - `...rest` collects **all other props** (`path`, `exact`, and props `Switch` passes in) and hands them to the real `<Route>`.
- `render={props => ...}`: instead of always showing the page, the Route asks this function **what** to show: the page if allowed, otherwise `<AccessDenied />`.
- It is the same check as the sidebar, `roles.includes(user.role)`, just used for a **page** instead of a **link**.

---

### Step 8: Placeholder pages

We don't need real pages, only proof that the right page shows for the right role. Create **`app/containers/Pages/index.js`**:

```js
/**
 * Pages
 *
 * Simple placeholder pages. The clinic has a real page for each one;
 * we only care that the right page shows for the right role.
 */

import React from 'react';
import PropTypes from 'prop-types';

function Page({ title, whoCanSee }) {
  return (
    <article>
      <h1>{title}</h1>
      <p>Who can see this page: {whoCanSee}</p>
    </article>
  );
}

Page.propTypes = {
  title: PropTypes.string.isRequired,
  whoCanSee: PropTypes.string.isRequired,
};

export const DashboardPage = () => (
  <Page title="Dashboard" whoCanSee="Administrator" />
);
export const ReceptionPage = () => (
  <Page title="Reception" whoCanSee="Reception, Administrator" />
);
export const TriagePage = () => <Page title="Triage" whoCanSee="Nurse" />;
export const ConsultationsPage = () => (
  <Page title="Consultations" whoCanSee="Doctor" />
);
export const LaboratoryPage = () => (
  <Page title="Laboratory" whoCanSee="Laboratory" />
);
export const PharmacyPage = () => <Page title="Pharmacy" whoCanSee="Pharmacy" />;
export const PatientsPage = () => <Page title="Patients" whoCanSee="Everyone" />;
export const StaffPage = () => <Page title="Staff" whoCanSee="Administrator" />;
```

---

### Step 9: Put it all together in `App`

**Replace everything** in **`app/containers/App/index.js`** with:

```js
/**
 *
 * App.js
 *
 * The skeleton around every page: sidebar on the left, page on the right.
 *
 */

import React from 'react';
import { Switch, Route, Redirect } from 'react-router-dom';
import styled from 'styled-components';

import NotFoundPage from 'containers/NotFoundPage/Loadable';
import Sidebar from 'components/Sidebar';
import RoleRoute from 'components/RoleRoute';
import useUser from 'containers/UserProvider/useUser';
import { ROLES, homeFor } from 'config/roles';
import {
  DashboardPage,
  ReceptionPage,
  TriagePage,
  ConsultationsPage,
  LaboratoryPage,
  PharmacyPage,
  PatientsPage,
  StaffPage,
} from 'containers/Pages';

import GlobalStyle from '../../global-styles';

const Shell = styled.div`
  display: grid;
  grid-template-columns: 248px 1fr;
  min-height: 100vh;
  background: #f5f7f8;
`;

const Main = styled.main`
  padding: 32px 40px;
`;

export default function App() {
  const { user } = useUser();

  return (
    <Shell>
      <Sidebar />

      <Main>
        <Switch>
          {/* "/" sends each role to its own home page */}
          <Redirect exact from="/" to={homeFor(user.role)} />

          {/* Only some roles may open these pages */}
          <RoleRoute
            path="/dashboard"
            roles={[ROLES.ADMIN]}
            component={DashboardPage}
          />
          <RoleRoute path="/staff" roles={[ROLES.ADMIN]} component={StaffPage} />
          <RoleRoute
            path="/reception"
            roles={[ROLES.RECEPTION, ROLES.ADMIN]}
            component={ReceptionPage}
          />
          <RoleRoute
            path="/triage"
            roles={[ROLES.NURSE]}
            component={TriagePage}
          />
          <RoleRoute
            path="/consultations"
            roles={[ROLES.DOCTOR]}
            component={ConsultationsPage}
          />
          <RoleRoute
            path="/laboratory"
            roles={[ROLES.LAB]}
            component={LaboratoryPage}
          />
          <RoleRoute
            path="/pharmacy"
            roles={[ROLES.PHARMACY]}
            component={PharmacyPage}
          />

          {/* Every role can open Patients, so a normal Route is enough */}
          <Route path="/patients" component={PatientsPage} />

          <Route component={NotFoundPage} />
        </Switch>
      </Main>

      <GlobalStyle />
    </Shell>
  );
}
```

**Understand it:**

- **Layout:** a 2-column grid, sidebar (248px) on the left and the page on the right.
- **`<Switch>`** checks its children **from top to bottom** and renders the **first** one whose `path` matches the URL. That's why the catch-all `<Route component={NotFoundPage} />` (no path, matches everything) must be **last**.
- **`<Redirect exact from="/" to={homeFor(user.role)} />`**: opening `http://localhost:3000/` sends an admin to `/dashboard` and a nurse to `/triage`.
- Notice the **roles appear twice**: once in `NAV_ITEMS` (for the sidebar) and once here (for the guard). The clinic app works the same way. If you change one and forget the other, they disagree. Challenge 2 fixes that.

---

### Step 10: Run it

```bash
npm start
```

Open **http://localhost:3000**. Then go to Part 4.

---

## Part 4 — Test it in the browser

Use the **"Pretend to be"** dropdown at the bottom of the sidebar and check each row:

| Pretend to be | Sidebar should show | You land on |
|---|---|---|
| Administrator | Dashboard, Reception, Patients, Staff | `/dashboard` |
| Reception | Reception, Patients | `/reception` |
| Nurse | Triage, Patients | `/triage` |
| Doctor | Consultations, Patients | `/consultations` |
| Laboratory | Laboratory, Patients | `/laboratory` |
| Pharmacy | Pharmacy, Patients | `/pharmacy` |

Then test the **guard**. There is one catch: typing a URL in the address bar **reloads the whole page**, and our fake user lives only in React state, so a reload resets you back to **admin** (who *is* allowed on `/staff`). So we make the app *start* as a nurse:

1. In `app/containers/UserProvider/index.js`, temporarily change `useState(ROLES.ADMIN)` to `useState(ROLES.NURSE)` and save.
2. Type `http://localhost:3000/staff` in the address bar and press Enter.
3. ✅ The sidebar shows only Triage and Patients, and the page shows **"Access denied"**. The URL got past the sidebar, but not past the guard.
4. Change it back to `useState(ROLES.ADMIN)`.

(In the clinic app this problem doesn't exist: the real user is reloaded from the server on every page load.)

Commit your work:

```bash
git add .
git commit -m "Add role-based sidebar"
```

> The boilerplate runs **ESLint + Prettier automatically on commit** (the `pre-commit` hook). If the commit is refused, read the error: it names the file and line. Most formatting issues are fixed automatically; try committing again.

---

## Part 5 — Challenges

Try these yourself first. Solutions are hidden below each one.

### Challenge 1: Add a new role

Add an **accountant** role with a **Billing** page (`/billing`) that only accountants and admins can see.

<details>
<summary>Solution</summary>

1. `app/config/roles.js`: add the role, its label, and the link:

   ```js
   export const ROLES = {
     // ...
     ACCOUNTANT: 'accountant',
   };

   export const ROLE_LABELS = {
     // ...
     [ROLES.ACCOUNTANT]: 'Accountant',
   };

   export const NAV_ITEMS = [
     // ... put it before Patients so it becomes the accountant's home
     { to: '/billing', label: 'Billing', roles: [ROLES.ACCOUNTANT, ROLES.ADMIN] },
     { to: '/patients', label: 'Patients', roles: ALL },
     // ...
   ];
   ```

2. `app/containers/UserProvider/demoUsers.js`:

   ```js
   [ROLES.ACCOUNTANT]: { name: 'Hana Accounts', role: ROLES.ACCOUNTANT },
   ```

3. `app/containers/Pages/index.js`:

   ```js
   export const BillingPage = () => (
     <Page title="Billing" whoCanSee="Accountant, Administrator" />
   );
   ```

4. `app/containers/App/index.js`: import `BillingPage` and add:

   ```js
   <RoleRoute
     path="/billing"
     roles={[ROLES.ACCOUNTANT, ROLES.ADMIN]}
     component={BillingPage}
   />
   ```

Notice you **did not touch `Sidebar`** at all. The new link appears because it's in `NAV_ITEMS`. The RoleSwitcher dropdown also shows "Accountant" automatically, because it loops over `ROLES`.

</details>

### Challenge 2: One source of truth

The roles are written twice (in `NAV_ITEMS` and in `App`). Make `App` build its `RoleRoute`s **from `NAV_ITEMS`**, so roles are written only once.

<details>
<summary>Solution</summary>

In `app/containers/App/index.js`:

```js
import { NAV_ITEMS, homeFor } from 'config/roles';

// Which page component belongs to which URL.
const PAGES = {
  '/dashboard': DashboardPage,
  '/reception': ReceptionPage,
  '/triage': TriagePage,
  '/consultations': ConsultationsPage,
  '/laboratory': LaboratoryPage,
  '/pharmacy': PharmacyPage,
  '/patients': PatientsPage,
  '/staff': StaffPage,
};

// ...inside <Switch>, replace all the RoleRoutes and the /patients Route with:
<Redirect exact from="/" to={homeFor(user.role)} />
{NAV_ITEMS.map(item => (
  <RoleRoute
    key={item.to}
    path={item.to}
    roles={item.roles}
    component={PAGES[item.to]}
  />
))}
<Route component={NotFoundPage} />
```

Now the roles for a page are written in exactly **one** place. (`ROLES` is no longer used in this file, so remove it from the import.)

</details>

### Challenge 3: Hide the dropdown in production

The RoleSwitcher is a testing tool. Real users must never see it.

<details>
<summary>Solution</summary>

In `app/components/Sidebar/index.js`:

```js
{process.env.NODE_ENV !== 'production' && <RoleSwitcher />}
```

`npm start` runs in `development`, so you still see it. `npm run build` makes a `production` build without it. (In a real app you'd delete it and use real login, like the clinic.)

</details>

---

## Recap

The whole feature is **one list + one filter**, used in two places:

```text
                NAV_ITEMS  (each link knows its allowed roles)
                    │
        ┌───────────┴────────────┐
        ▼                        ▼
  navFor(user.role)       roles.includes(user.role)
  → Sidebar shows only    → RoleRoute shows the page
    allowed links            or "Access denied"
```

1. **Config** (`roles.js`) decides who sees what. No `if (role === ...)` in components.
2. **Context** (`useUser()`) tells every component who the user is.
3. **Sidebar** = `navFor(user.role).map(...)`.
4. **Guard** = same check on the route, because hiding a link doesn't block the URL.
5. **Server** checks again, because the browser can't be trusted.
