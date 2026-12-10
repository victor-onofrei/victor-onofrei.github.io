---
name: webapp-testing
description: Tests simple web applications with Playwright, including desktop and mobile viewport checks, screenshots, and basic console/error verification. Use when validating static sites, GitHub Pages pages, UI changes, or frontend behavior in a browser.
---

# Webapp Testing

## Purpose

Use this skill to verify simple websites quickly and consistently, especially static or mostly static sites (for example GitHub Pages).

## Default Approach

Prefer native Python Playwright scripts and keep checks practical:

1. Open the page (local or deployed URL)
2. Wait for load completion
3. Run desktop checks
4. Run mobile checks
5. Capture screenshots
6. Fail on obvious runtime issues

## Decide The Target

Choose one target first:

- Local preview URL (for in-progress work), or
- Deployed URL (for release verification)

For static HTML files, you can also use `file://` URLs when appropriate.

## Minimal Test Workflow

1. **Navigate and settle**
   - `page.goto(url)`
   - `page.wait_for_load_state("networkidle")`
2. **Desktop pass**
   - Use a desktop viewport (for example 1440x900)
   - Check key content is visible
   - Take a screenshot
3. **Mobile pass**
   - Use a mobile viewport (for example 390x844)
   - Recheck core navigation/content
   - Take a screenshot
4. **Basic runtime health**
   - Capture console messages
   - Fail on uncaught errors and failed network requests (except known/intentional ones)

## Playwright Script Template

Use this as a starting point and adapt selectors for the page under test:

```python
from playwright.sync_api import sync_playwright

URL = "http://localhost:5173"  # or deployed URL

def run_viewport_check(page, width, height, name):
    page.set_viewport_size({"width": width, "height": height})
    page.goto(URL, wait_until="domcontentloaded")
    page.wait_for_load_state("networkidle")

    # Replace these with project-specific selectors/content checks
    assert page.locator("body").is_visible()

    page.screenshot(path=f"{name}.png", full_page=True)

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()

    errors = []
    page.on("pageerror", lambda e: errors.append(f"pageerror: {e}"))
    page.on("console", lambda msg: errors.append(f"console[{msg.type}]: {msg.text}") if msg.type == "error" else None)

    run_viewport_check(page, 1440, 900, "desktop")
    run_viewport_check(page, 390, 844, "mobile")

    browser.close()

    if errors:
        raise AssertionError("\n".join(errors))
```

## Selector Strategy

When selectors are unclear, do reconnaissance first:

1. Load the page and wait for `networkidle`
2. Inspect visible elements (`get_by_role`, text selectors, stable IDs/classes)
3. Prefer robust selectors:
   - `get_by_role(...)` with accessible names
   - `get_by_text(...)` for stable copy
   - `locator("[data-testid='...']")` when available

Avoid brittle selectors tied to deep layout structure.

## Practical Checks For Simple Sites

Focus on what breaks most often:

- Main heading and intro content render
- Navigation links are visible and clickable
- Hero image/media loads
- No overlapping/clipped text on mobile
- Footer/contact links exist
- No obvious console errors

## If The Site Is Dynamic

If JavaScript renders content after load, always wait for `networkidle` before assertions or DOM inspection. Add explicit `wait_for_selector(...)` for slow widgets.

## Output Expectations

When reporting results:

- State tested URL(s)
- State tested viewports (desktop and mobile)
- List pass/fail checks
- Include screenshot paths
- Include any console/network/runtime errors

## Notes

- Keep scripts short and purpose-built for the current change.
- Reuse one script per page/feature area when possible.
- Prefer headless Chromium unless debugging a flaky behavior.
