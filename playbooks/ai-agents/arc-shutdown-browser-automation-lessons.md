---
title: "Why Arc Browser Is Shutting Down (Deprecated): Sunset Dates & Migration Guide"
description: "Why The Browser Company deprecated Arc for Dia ahead of the Dec 22, 2026 shutdown—plus how to migrate Chromium sessions, profiles, and browser automation."
canonical_url: "https://botslave.com/blog/arc-shutdown-browser-automation-lessons"
---

# Why Arc Browser Is Shutting Down (Deprecated): Sunset Dates & Migration Guide

> **Category:** Browser automation · **Area:** `ai-agents` · **Published:** 2026-10-26T07:29:12.367Z  
> **Full Technical Research:** [Why Arc Browser Is Shutting Down (Deprecated): Sunset Dates & Migration Guide](https://botslave.com/blog/arc-shutdown-browser-automation-lessons)

## Summary

Why The Browser Company deprecated Arc for Dia ahead of the Dec 22, 2026 shutdown—plus how to migrate Chromium sessions, profiles, and browser automation.

## Operational Checklist & Key Takeaways

- **October 22, 2026:** the announcement. No new Arc accounts can be created. Existing users keep browsing, and a final update adds a data-export option.
- **November 23, 2026:** Arc Search on iOS and Android loses its AI features and sign-in/tab sync. The mobile apps keep working as basic local browsers.
- **December 22, 2026:** Arc on Mac and Windows stops working entirely. Accounts are deactivated, and account data is deleted within 30 days.
- **The vendor stops shipping features** for the browser, the automation library, or the extension you depend on.
- **Release cadence slows** or security patches arrive late.
- **Docs stop being updated** — new APIs documented for the successor, not the product you use.

## Architecture & Playbook Outline

- 1. What actually happened, and why the dates matter
- 2. Target the engine, not the product
- 3. Sessions are the real migration, not the browser
- 4. The fingerprint changes when the browser changes
- 5. Maintenance mode is the real sunset announcement
- 6. A shutdown-proof automation checklist
- 7. What to do this week if you are an Arc user
- FAQ
- References

## Reference Snippets & Decision Tables

```js
// Pin the engine, not the brand.
const browser = await chromium.launch({
  channel: 'chrome',            // or executablePath to a vendored build
  headless: true,
  args: ['--no-sandbox', '--disable-dev-shm-usage'],
});
const context = await browser.newContext({
  userAgent: 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36',
});
```

```bash
# Pin it in the lockfile era: the browser version is a dependency.
npx playwright install chromium --with-deps
npx playwright --version   # record this in the run log, every run
```

```js
// Export: after a successful login, persist the whole context state.
await context.storageState({ path: 'sessions/client-a.json' });

// Import: on any Chromium build, restore it and verify before doing work.
const context = await browser.newContext({
  storageState: 'sessions/client-a.json',
});
const page = await context.newPage();
await page.goto('https://example-app.com/dashboard');
await page.waitForSelector('[data-testid="user-menu"]', { timeout: 15000 });
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Why Arc Browser Is Shutting Down (Deprecated): Sunset Dates & Migration Guide](https://botslave.com/blog/arc-shutdown-browser-automation-lessons).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
