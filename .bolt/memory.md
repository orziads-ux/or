# Project memory

## Product intent & audience

- ORZI 1998 — Egyptian e-commerce site selling bracelets (quiet-luxury positioning). Arabic-speaking Egyptian customers; checkout includes COD and InstaPay payment options with governorate/area shipping selection.
- `order-bracelets.html` (~3000-line standalone RTL Arabic page) is the live checkout that posts orders to a Google Apps Script endpoint. `bracelets.html` is a 46-line shell that mounts the React app; the React `OrderForm.tsx` is not rendered anywhere and was left untouched.

## Brand personality & voice

- Quiet luxury: refined, calm, premium Arabic messaging. UI copy and error messages are in Arabic.

## Visual design & UX direction

- Palette: deep navy (#243247), warm beige (#e7ddcc), subtle gold accents. RTL layout.
- Error feedback pattern: red error border + subtle glow on invalid fields, `aria-invalid="true"`, smooth scroll-to-first-error with focus, and a deep-navy banner with gold accent above the submit button listing missing/invalid fields (plus an Egyptian phone format hint when relevant).
- Prefer inline clear-on-input error clearing; avoid native HTML5 validation popups (they get hidden by modals/overflow) — use `novalidate` + JS validation.

## Decisions, constraints & rationale

- Checkout form `#orderForm` uses `novalidate`; all validation runs explicitly on submit to fix silent HTML5 popups.
- Egyptian phone normalization: strip spaces/dashes/non-digits, convert Arabic-Indic digits, map `0020`/`+20`/`20`/`+2010…` prefixes to `01xxxxxxxxx`, validate against `/^01[0125]\d{8}$/`; normalized value is written back into the field before submit. Note: `+2010…` form needs a 13-digit length check to retain the leading zero (a prior flaw was fixed).
- Submit button stays clickable on validation errors; disabled only during an active request with loading label ("جاري الإرسال…"), restored in `finally`.
- Meta Purchase and TikTok PlaceAnOrder/Purchase events fire only after a confirmed successful Apps Script response. Apps Script submission and pixel IDs are protected from regressions.
- Form fields: name, phone, altPhone (optional), email, marketing opt-in, governorate select, area select (gated on governorate), street textarea, payment method. Per-field error divs (e.g. `#nameError`) already existed.

## Open questions & assumptions

- Assumed `OrderForm.tsx` is dead code since nothing renders it — unverified long-term; may warrant cleanup or eventual migration to React checkout.
- Whether altPhone (optional) should receive the same normalization if filled.
- Error banner placement (above button) vs. duplicated below-button variant was left as "and/or"; current implementation places it above the submit button only.