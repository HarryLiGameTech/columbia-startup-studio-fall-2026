# Spec: `sign_up` tracking in the AstraPath web app

**For:** whoever deploys `https://astrapath-milstein.fly.dev/`.
**Deadline:** live before the Meta ad starts on **Dec 5, 2026**.
**How to use:** open Claude Code in the web app's repo and say:

> Implement `webapp_signup_tracking_spec.md` exactly. Run every check in "Acceptance checks", deploy, run the live check, and reply with the "Done report".

The rest of this doc is written for that Claude session.

---

## 1. Goal

Send the GA4 event `sign_up` once for every **new anonymous identity** in the web app. No email, no account form, no login. The first time a browser opens the app, the app creates a persistent anonymous ID, and that moment counts as a sign-up.

This is the same event name the AstraPath landing page already sends, in the same GA4 property. GA4 already counts `sign_up` as a key event, so no GA admin work is part of this job.

| | Value |
|---|---|
| GA4 account / property | `Pola` / `AstraPath` |
| Measurement ID | `G-T6NKRMZNNS` |
| Event name | `sign_up` (exactly this; do not rename) |
| Event params | `method: "anonymous_id"`, `signup_page: "webapp"` |
| Identity storage | `localStorage` key `astrapath_anon_id`, value = UUID v4 |

How the events fit together across both sites (for context only; the landing page is already done):

| Site | Event | `method` | `signup_page` |
|---|---|---|---|
| Landing page, astrapath-indoornav.netlify.app | `sign_up` | `waitlist` | `home`, `students`, `visitors`, `step-free`, `venues` |
| Landing page thank-you page | `open_app` | none | page the person signed up on |
| **Web app, astrapath-milstein.fly.dev (this job)** | `sign_up` | `anonymous_id` | `webapp` |

## 2. Confirm you're in the right repo

The live app at `https://astrapath-milstein.fly.dev/` is a Vite + React single-page app with these fingerprints:

- `index.html` has `<title>AstraPath</title>` and loads one module script from `/assets/index-*.js`.
- The UI has a chat form with class `st-chat-input` and the placeholder `Ask about Milstein`.
- It uses three.js for the 3D view.
- The live build has **no** analytics at all: no `gtag`, no `googletagmanager`, no `G-` IDs.

If the repo doesn't match, stop and report that.

## 3. Rules

**Do:**
- Put the Google tag in the `<head>` of the HTML entry file that Vite builds (usually `index.html` at the project root, next to `vite.config.*`).
- Create the identity and send `sign_up` from **one** module, called **once** from the app's entry file (e.g. `src/main.tsx`), **outside** any React component.
- Match the repo's language (TypeScript or JavaScript), formatting, and folder layout.

**Do not:**
- Do not send `sign_up` on any other action, and do not send it again for an identity that already exists.
- Do not send the anonymous ID, emails, names, or any other personal data to GA.
- Do not send `page_view` by hand. GA4's enhanced measurement already records page views, including SPA history changes.
- Do not add a second `gtag('config', …)` call, a GA wrapper library (react-ga4, etc.), Google Tag Manager, or a Meta Pixel.
- Do not change the UI.

## 4. Implementation

### 4.1 Google tag in `index.html`

Paste this as the first child of `<head>`. Keep it in `<head>`, before the app's module script, so it runs before the router and can read the `_gl` cross-domain parameter from the URL.

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-T6NKRMZNNS"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-T6NKRMZNNS');
</script>
```

**If the app sets a Content-Security-Policy** (look in the server code, a `_headers` file, `fly.toml`, an nginx config, or a `<meta http-equiv="Content-Security-Policy">`), add:
- `script-src`: `https://www.googletagmanager.com`, plus whatever allows the inline snippet above (a hash or nonce, matching how the CSP already works)
- `connect-src`: `https://*.google-analytics.com https://*.analytics.google.com https://www.googletagmanager.com`
- `img-src`: `https://*.google-analytics.com https://www.googletagmanager.com`

If there's no CSP, change nothing.

### 4.2 Identity module

**First, look for an existing identity.** Search the repo for `localStorage`, `sessionStorage`, `document.cookie`, `uuid`, `randomUUID`, `userId`, `sessionId`, `clientId`.
- **If the app already creates an ID that survives a page reload** (`localStorage` or a cookie), don't make a second one. Send `sign_up` (same params) at the one place where that ID is **first created**. Make sure that place runs once per new ID, outside React render, and still follows every rule in 4.2 and every acceptance check below.
- **If it doesn't** (or it only uses `sessionStorage`), add the module below, e.g. `src/analytics/identity.ts`.

```ts
const STORAGE_KEY = "astrapath_anon_id";

declare global {
  interface Window {
    gtag?: (...args: unknown[]) => void;
  }
}

function makeUuid(): string {
  if (typeof crypto !== "undefined" && typeof crypto.randomUUID === "function") {
    return crypto.randomUUID();
  }
  const b = crypto.getRandomValues(new Uint8Array(16));
  b[6] = (b[6] & 0x0f) | 0x40; // version 4
  b[8] = (b[8] & 0x3f) | 0x80; // variant
  const h = Array.from(b, (x) => x.toString(16).padStart(2, "0")).join("");
  return `${h.slice(0, 8)}-${h.slice(8, 12)}-${h.slice(12, 16)}-${h.slice(16, 20)}-${h.slice(20)}`;
}

/**
 * Returns this browser's anonymous AstraPath ID.
 * The first time (no stored ID), it creates one, stores it, and sends GA4 `sign_up` once.
 * If storage is unavailable, it returns null and sends nothing, because without storage
 * every visit would look new and inflate sign-ups.
 */
export function ensureAnonIdentity(): string | null {
  let existing: string | null;
  try {
    existing = window.localStorage.getItem(STORAGE_KEY);
  } catch {
    return null;
  }
  if (existing) return existing;

  const id = makeUuid();
  try {
    window.localStorage.setItem(STORAGE_KEY, id);
    if (window.localStorage.getItem(STORAGE_KEY) !== id) return null;
  } catch {
    return null;
  }

  window.gtag?.("event", "sign_up", { method: "anonymous_id", signup_page: "webapp" });
  return id;
}
```

### 4.3 Call it once at startup

In the entry file (e.g. `src/main.tsx`), call it before rendering. This sits outside React, so `StrictMode`'s double render can't send it twice. A second call finds the stored ID and sends nothing.

```ts
import { ensureAnonIdentity } from "./analytics/identity";

ensureAnonIdentity();
// …existing createRoot(...).render(...) stays as is
```

## 5. Acceptance checks

Every check must pass before you deploy. **Never let test traffic reach GA:** in browser checks, intercept and **abort** every request matching `/(google-analytics\.com|analytics\.google\.com)\/g\/collect/`, and read the events from the intercepted requests.

### 5.1 Unit tests (if the repo has a test runner)

If the repo already has Vitest or Jest, add tests for `ensureAnonIdentity` with a mocked `window.gtag` and a fresh `localStorage` for each test. If it has no test runner, skip 5.1; don't add one just for this.

1. **Empty storage:** the return value is a UUID v4, `localStorage.astrapath_anon_id` equals it, and `gtag` was called **exactly once** with `("event", "sign_up", { method: "anonymous_id", signup_page: "webapp" })`.
2. **Called twice:** `gtag` was called once in total, and both calls return the same ID.
3. **ID already stored:** returns the stored ID, and `gtag` is never called.
4. **`localStorage.getItem` throws:** returns `null`, and `gtag` is never called.
5. **`setItem` silently doesn't persist** (`getItem` keeps returning `null`): returns `null`, and `gtag` is never called.

### 5.2 Build check

Run the repo's normal build. The built HTML must contain `googletagmanager.com/gtag/js?id=G-T6NKRMZNNS` **exactly once** and `gtag('config', 'G-T6NKRMZNNS')` **exactly once**.

### 5.3 Browser check (local, then live)

Run this with Playwright (`npx playwright` or the Playwright MCP) against the local preview build (e.g. `vite preview`) first. After deploying, run it again against `https://astrapath-milstein.fly.dev/`.

```js
// usage: node check-signup.mjs <url>
import { chromium } from "playwright";

const url = process.argv[2];
const COLLECT = /(google-analytics\.com|analytics\.google\.com)\/g\/collect/;

async function visit(context) {
  const events = [];
  await context.route(COLLECT, (route) => {
    const req = route.request();
    const lines = [new URL(req.url()).search.slice(1), ...(req.postData() || "").split("\n")];
    for (const line of lines.filter(Boolean)) {
      const p = new URLSearchParams(line);
      if (p.get("en")) events.push({ en: p.get("en"), method: p.get("ep.method"), signup_page: p.get("ep.signup_page") });
    }
    return route.abort();
  });
  const page = await context.newPage();
  await page.goto(url);
  await page.waitForTimeout(8000); // GA4 sends events in batches
  await page.close();
  await context.unroute(COLLECT);
  return events;
}

const browser = await chromium.launch();
const ctxA = await browser.newContext();
const first = await visit(ctxA);   // new browser: expect 1 sign_up
const reload = await visit(ctxA);  // same browser again: expect 0 sign_up
const ctxB = await browser.newContext();
const other = await visit(ctxB);   // another new browser: expect 1 sign_up
await browser.close();

const count = (evs) => evs.filter((e) => e.en === "sign_up").length;
const ok =
  count(first) === 1 &&
  first.some((e) => e.en === "sign_up" && e.method === "anonymous_id" && e.signup_page === "webapp") &&
  first.some((e) => e.en === "page_view") &&
  count(reload) === 0 &&
  count(other) === 1;
console.log(JSON.stringify({ first, reload, other }, null, 2));
console.log(ok ? "PASS" : "FAIL");
process.exit(ok ? 0 : 1);
```

It passes when the script prints `PASS`:
- A new browser sends one `page_view` and exactly one `sign_up` with `method=anonymous_id` and `signup_page=webapp`.
- Reloading the same browser sends no `sign_up`.
- A second new browser sends exactly one `sign_up`.
- The app looks and behaves as before: the 3D view loads and the chat input works.

## 6. Deploy

Commit with a short conventional message, e.g. `feat(analytics): send GA4 sign_up for new anonymous identities`. Use the branch the deployed app is built from, following the repo's usual flow. Deploy the way this app is normally deployed (e.g. `fly deploy`). Then:

1. `curl -s https://astrapath-milstein.fly.dev/ | grep -c "G-T6NKRMZNNS"` must print a number of 1 or more. The ID appears once in the script URL and once in `config`.
2. Run the browser check in 5.3 against the live URL. It must print `PASS`.

If deploying needs credentials this machine doesn't have, stop after the local checks pass and say so in the report.

## 7. Done report

Reply with:

- **Repo / branch / commit:** `<repo> / <branch> / <hash>`
- **Files changed:** the list
- **Existing identity found?** No, new module added / Yes, `<where>`, `sign_up` hooked there
- **CSP changed?** No CSP / Yes, `<what>`
- **Unit tests:** passed `<n>` / no test runner, skipped
- **Build check:** passed / failed
- **Browser check (local):** PASS / FAIL, with the printed JSON
- **Deployed at:** `<time, with time zone>` / not deployed, because `<reason>`
- **Browser check (live):** PASS / FAIL / not run

## 8. Known behaviour (expected, not bugs)

- **Every first-time app visitor counts as one sign-up**, which is the agreed definition. Returning visitors in the same browser don't count again.
- **One person can count more than once:** a new browser or device, a private window, or cleared site data creates a new identity and a new `sign_up`.
- **People who used the app before this ships** have no stored ID, so their next visit counts as a sign-up once.
- **Visitors who block GA** still get an identity, but their `sign_up` never reaches GA. The landing page has the same gap.

## 9. Not part of this job (Pola does these in GA)

- **Cross-domain measurement:** Admin → Data streams → AstraPath stream → Configure tag settings → Configure your domains, then add `astrapath-indoornav.netlify.app` and `astrapath-milstein.fly.dev`. This keeps a visitor's ad campaign when they move from the landing page to the app. The app needs no code for it beyond 4.1.
- **Custom dimensions:** register `signup_page` and `method` as event-scoped custom dimensions, so reports can split waitlist sign-ups from web-app sign-ups.
- **Experiment card:** decide how HW8 counts sign-ups now that both sites send `sign_up`.
