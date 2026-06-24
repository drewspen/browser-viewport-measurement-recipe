# Browser Viewport Measurement — GTM Recipe

> Capture the user's actual browser viewport dimensions as an event-level parameter on every GA4 hit, using only GTM's built-in JavaScript Variable type and a Constant. No Custom HTML tags. No new CSP hashes.

---

## The Problem

GA4's built-in `device_category` dimension is derived from the User-Agent string. It tells you whether a device is classified as desktop, tablet, or mobile — but it says nothing about how much screen space the browser is actually using. A desktop user with a browser snapped to half-screen is classified as "desktop" even though their experience is closer to a narrow tablet.

Beyond that, viewport size is an **event-level metric**, not a session property. Users resize browser windows, rotate phones, and attach or detach keyboards throughout a session. Capturing dimensions once at session start misses every mid-session change. This recipe sends the current viewport on every GA4 event, so you always know the layout context at the exact moment each interaction occurred.

---

## Why No Custom JavaScript — and Why That Matters for CSP

Reading `window.innerWidth` sounds like it requires an inline `<script>` block. It does not. GTM's built-in **JavaScript Variable** type evaluates any JavaScript expression inside GTM's own sandboxed runtime — no new `<script>` tags are injected into the DOM, and no new Content Security Policy SHA-256 hashes are required.

The practical consequence: you can add, modify, or remove JavaScript Variable variables as often as you like, and your CSP configuration never needs to change. For organisations where CSP hash updates require a security review cycle, this is a significant operational advantage.

---

## Download

| File | Link |
|---|---|
| GTM Container JSON | [Download from Google Drive](https://drive.google.com/file/d/1XATwqQ5j9ptNDKmZ-3EumL0oAvqRnz7j/view?usp=drivesdk) |

Import using **Admin → Import Container → Merge** in GTM to preserve existing tags and triggers.

---

## What's in the Container

### Folders

| Folder | Contents |
|---|---|
| `Analytics` | GA4 configuration tag, shared settings variables, environment/stream routing, client ID and session/timestamp infrastructure |
| `Browser Viewport` | Six JavaScript Variable variables (three width sources, three height sources) plus the `Browser Viewport` Constant |

### Tags

| Tag | Type | Purpose |
|---|---|---|
| `Google Analytics Configuration` | Google Tag (`googtag`) | Standard GA4 config tag, fires once per load. References the Shared Event Settings variable, so `e_browser_viewport` is automatically included on every hit the container sends. |

### Variables Added

#### Width Sources

| Variable | Type | Expression |
|---|---|---|
| `window.innerWidth` | JavaScript Variable | `window.innerWidth` |
| `document.documentElement.clientWidth` | JavaScript Variable | `document.documentElement.clientWidth` |
| `document.body.clientWidth` | JavaScript Variable | `document.body.clientWidth` |

#### Height Sources

| Variable | Type | Expression |
|---|---|---|
| `window.innerHeight` | JavaScript Variable | `window.innerHeight` |
| `document.documentElement.clientHeight` | JavaScript Variable | `document.documentElement.clientHeight` |
| `document.body.clientHeight` | JavaScript Variable | `document.body.clientHeight` |

#### Output

| Variable | Type | Value |
|---|---|---|
| `Browser Viewport` | Constant | `{{window.innerWidth}}x{{window.innerHeight}}` |

This produces strings like `1440x900`, `390x844`, or `1024x768`. The Constant re-evaluates its references at the time each event fires, so a mid-session resize is reflected immediately in the next event.

---

## The Three Measurement Sources — Why All Three Are Exposed

There is no single universally correct way to read browser viewport width. Three DOM properties exist, each returning subtly different values depending on browser engine, scrollbar presence, zoom level, and CSS viewport meta tags.

### `window.innerWidth` / `window.innerHeight`
The CSS viewport size — the space available to the page's layout. Includes scrollbar width on most desktop browsers. Matches what CSS `@media` queries see, making it the most useful for breakpoint analysis. **This is the value used in the `Browser Viewport` Constant.**

### `document.documentElement.clientWidth` / `clientHeight`
The `<html>` element's content box width. Scrollbars are excluded, so this is typically a few pixels narrower than `window.innerWidth` on desktop when a vertical scrollbar is visible. On mobile, where overlay scrollbars don't displace content, the two values converge. Often the most accurate proxy for visible content area.

### `document.body.clientWidth` / `clientHeight`
The `<body>` element's content box. Can differ from `documentElement.clientWidth` if the body has explicit CSS width, margins, or padding. Less reliable for breakpoint analysis but useful as a diagnostic comparison.

All six variables are available in GTM Preview for comparison. Promote any of them to a GA4 parameter if you have a specific reason to prefer a different source.

---

## Shared Event Settings — How the Viewport Reaches Every Hit

The `Browser Viewport` Constant is wired into the **Google Tag Shared Event Settings** variable, which is referenced by the Google Analytics Configuration tag. Every GA4 event sent by this container — page views, scroll events, clicks, form submissions, custom events, and conversions — automatically includes `e_browser_viewport`.

### Full Shared Event Settings Parameter Table

| GA4 Parameter | GTM Variable | Description |
|---|---|---|
| `container_id` | `{{GTM Container ID}}` | GTM container public ID. Useful for BigQuery filtering when multiple containers share a property. |
| `environment_name` | `{{GTM Environment Name}}` | GTM Environment label when GTM Environments are in use. |
| `stream_id` | `{{Measurement Stream RegEx Lookup}}` | GA4 Measurement ID after environment routing. Confirms which stream received the hit. |
| `e_session_id` | `{{Browser Session ID RegEx Table}}` | GA4 session ID from the `_ga_XXXXX` cookie. |
| `e_client_id` | `{{Browser Client ID Append Underscore}}` | GA4 client ID with trailing underscore to force BigQuery string typing. |
| `e_1st_session_ts` | `{{Timestamp Session Start}}` | Unix timestamp of current session start. |
| `e_cur_session_ts` | `{{Timestamp Current}}` | Unix timestamp at event fire time. |
| `e_1st_user_ts` | `{{Timestamp First User}}` | Unix timestamp of user's first ever session. |
| `page_title` | `{{Page Title}}` | `document.title` at event time. |
| `e_browser_viewport` | `{{Browser Viewport}}` | **Viewport at event time, e.g. `1440x900`. Captured fresh on every event.** |

---

## Environment-Aware Stream Routing

The container ships with a two-tier routing chain to keep development traffic off the production GA4 property.

**Tier 1 — URL hostname pattern match** (`Measurement Stream RegEx Lookup`): checks `{{Page URL}}` against non-production hostname prefixes (`dev`, `uat`, `qa`, `orig`, `stg`, `stage`, `staging`, `int`, `local`, `admin`, `aem`) and the GTM Preview appspot.com domain. Matches route to `{{Measurement Stream ID Development}}`.

**Tier 2 — GTM Environment Name match** (`Environment Stream ID`): checks `{{Environment Name}}` against live patterns (`^liv.*`) and pre-production patterns (`^(pre|de|st|ua|qa|te).*`). Default falls through to `{{Measurement Stream ID Production}}`.

Both `Measurement Stream ID Production` and `Measurement Stream ID Development` are simple Constant variables — replace their values with your actual GA4 Measurement IDs.

---

## Custom Templates Included

| Template | Purpose |
|---|---|
| `If Else If — Advanced Lookup Table` (Sublimetrix) | Used by coalesce and routing variables for conditional value selection without custom JavaScript. |
| `Timestamp` (Sublimetrix) | Reads Unix timestamps from GA4 session and client cookies. Powers `e_1st_session_ts`, `e_cur_session_ts`, and `e_1st_user_ts`. |
| `Get Root Domain` | Extracts the registrable root domain from the page URL for cookie scoping. |

---

## How to Import

1. Download `browser-viewport-measurement-recipe.json` from the [Google Drive link](https://drive.google.com/file/d/1XATwqQ5j9ptNDKmZ-3EumL0oAvqRnz7j/view?usp=drivesdk).
2. In GTM, go to **Admin → Import Container**.
3. Select the downloaded JSON file.
4. Choose **Merge** (not Overwrite) to preserve existing tags, triggers, and variables.
5. Update the `Measurement Stream ID Production` and `Measurement Stream ID Development` Constant variables to your actual GA4 Measurement IDs.
6. Review `Measurement Stream RegEx Lookup` and add or remove hostname patterns to match your non-production environments.
7. In GA4, register `e_browser_viewport` as a custom **event-scoped dimension** under **Admin → Custom definitions → Custom dimensions**.
8. Open GTM Preview mode and verify that `e_browser_viewport` appears on every event in the Tag Assistant panel before publishing.

> **Note:** GA4 custom dimension registration takes up to 24 hours to propagate into the GA4 interface, but data collection begins immediately once the container is published.

---

## What You Can Do With It

- Compare conversion rates across viewport size buckets independently of device category
- Detect mid-session viewport changes: a session where early events show `1440x900` and later events show `720x900` indicates a window resize, not a device switch
- Validate responsive design breakpoints against real traffic — see the actual distribution of viewport widths hitting each CSS breakpoint boundary
- Correlate viewport size with scroll depth, time on page, or click-through rate
- Use `e_browser_viewport` as a secondary dimension in GA4 Funnel Explorations to determine whether drop-off is concentrated at narrow viewports
- Filter BigQuery exports by `e_browser_viewport` for custom viewport-aware cohort analysis

---

## Attribution

The three-source measurement approach is based on a solution by [Matthew Edgar](https://www.matthewedgar.net/google-analytics-viewport-or-browser-size). This implementation adapts it to GTM's JavaScript Variable type and integrates it into the Shared Event Settings pattern for automatic propagation to all GA4 events.

---

## Related Recipes

- [Universal Click Tracking Recipe](../universal-click-tracking-recipe/) — DOM traversal coalesce variables for deep component click identification, also without custom JavaScript or new CSP hashes.

---

## Contributing

Pull requests and issues are welcome. If you extend the viewport variable set — for example, adding `screen.width` / `screen.height` for device screen size comparison — please open a PR with an updated variable inventory in the README.

## License

MIT
