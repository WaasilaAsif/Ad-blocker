# Minimal Ad & Tracker Blocker (Manifest V3)

A lightweight Chrome extension that blocks known ad and tracking domains at the network level, using Chrome's Manifest V3 `declarativeNetRequest` API — no request interception, no host permissions, no JavaScript reading your traffic.

## What It Does

This extension blocks outgoing requests to a curated set of ad/tracking domains before they ever leave the browser. Rather than intercepting and inspecting every network request in JavaScript (the old `webRequest`-based approach, largely retired under Manifest V3), it hands a small set of declarative rules to Chrome itself. Chrome's own native engine handles the matching and blocking — the extension never sees the content of any request.

**Current scope (v1):**
- Blocks `doubleclick.net` and `google-analytics.com`
- Static `declarativeNetRequest` rules, evaluated natively by the browser
- Network-level blocking only — no element hiding / cosmetic filtering yet
- No UI yet; runs silently in the background

## How It Works

Two files do all the work:

**`manifest.json`** declares Manifest V3, the `declarativeNetRequest` permission, and points to the ruleset file via the `declarative_net_request` key.

**`rules.json`** is the static ruleset itself — an array of rule objects, each with an `id`, `priority`, an `action`, and a `condition`:

```json
[
  {
    "id": 1,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "||doubleclick.net^",
      "resourceTypes": ["script", "image", "xmlhttprequest"]
    }
  },
  {
    "id": 2,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "||google-analytics.com^",
      "resourceTypes": ["script"]
    }
  }
]
```

Chrome's request-matching engine — not this extension's code — evaluates every rule against every outgoing request and blocks matches before they leave the browser. There's no background script intercepting traffic; the rules are declared once and enforced by the browser on its own.

## Installation (Development)

1. Clone or download this repository.
2. Go to `chrome://extensions`.
3. Enable **Developer mode** (top right toggle).
4. Click **Load unpacked** and select this folder.
5. Visit a page that loads a blocked domain — check the Network tab for `net::ERR_BLOCKED_BY_CLIENT` on a matching request.

## Status

- [x] Manifest V3 scaffold
- [x] Static DNR ruleset with confirmed-working block rules
- [ ] Chrome Web Store submission
- [ ] EasyList integration
- [ ] Popup UI

## Roadmap

**Near-term**
- **Full EasyList integration** — a build-time Node.js script parses EasyList, splitting network rules (→ DNR JSON, chunked across rulesets) from cosmetic/element-hiding rules (→ applied via a content script). Chrome guarantees 30,000+ static rules across up to 50 enabled rulesets, so there's substantial headroom for this.
- **User-defined site blocking** — let users add their own domains at runtime via `chrome.declarativeNetRequest.updateDynamicRules()`, given a higher `priority` than the bundled static rules so user rules always win on conflict.
- **Periodic rule refresh** — a hybrid update model: the bulk list stays static, rebuilt and shipped through normal extension updates, while a small set of newly-changed entries gets pushed live through the dynamic rules API (capped at 5,000 combined dynamic + session rules) between releases.

**Later / exploratory**
- **Popup or options dashboard** — toggle blocking, view counts, manage user-added rules, time permitting.
- **Similarity-based detection of new tracker domains** — exact-match filter lists (including this one) only catch domains that are already known and listed. A longer-term direction worth exploring is scoring new, unlisted domains against known ad/tracker domains by structural or naming similarity, to catch lookalikes before they're manually added anywhere. Closer to research on structural/perceptual ad detection than to a near-term feature — a v3+ exploration, not a roadmap commitment.
- General code cleanup and polish pass.

## License

MIT