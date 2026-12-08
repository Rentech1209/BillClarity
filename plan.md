# BillClarity AI implementation plan

## Product approach
BillClarity AI is implemented as a responsive React/TypeScript SaaS workspace inside the managed Webdev starter. The experience presents a polished marketing landing page, then transitions into an authenticated-feeling workspace with local session state so the primary flows are usable in Preview without requiring external credentials. The app is prepared for the initialized server and database resources and keeps the UI boundaries clean for a future Supabase/OpenAI/Stripe adapter.

## Core experience
- Landing page with value proposition, trust signals, “Understand Every Dollar.” slogan, and “MADE BY RENTECH” credit.
- Auth modal with sign-in and registration tabs that enter the workspace.
- Dashboard with reviewed-bill metrics, flags, recent bills, quick actions, and plan status.
- Scanner flow that accepts PDF/image file inputs, shows an analysis progress state, and produces a structured sample result.
- Analysis view with charge explanation, anomaly detection, price-change comparison, and a dispute-letter CTA.
- History view with searchable bill list and status labels.
- Dispute letter generator with issue selection, editable letter output, and copy action.
- Plans view with Free, Plus, and Premium comparison cards.
- Settings view with profile, security, notification, and plan settings.

## Technical structure
- `client/src/pages/Home.tsx`: product shell, landing page, workspace navigation, local interaction state, and feature views.
- `client/src/App.tsx`: route registration and shared providers.
- `client/src/index.css`: global tokens, typography, surface treatment, responsive utility styling, and reusable visual primitives.
- `public/manus-routes.json`: source route manifest for the managed preview/publish flow.
- `app.config.ts`: project logo metadata.
- Existing Express/tRPC/Drizzle scaffolding remains intact for future persistence and API integration.

## Design

### Design movement
**Editorial fintech calm** — a premium, white-space-forward interface that mixes ledger-like precision with warm, human explanations.

### Core principles
- Make billing data feel legible, not intimidating.
- Use blue as a focused trust signal, not an all-over decoration.
- Keep every complex operation one decision away.
- Pair quantified signals with plain-language explanations.

### Color philosophy
The canvas is warm white with ink-blue typography and a cool cobalt primary. Pale blue surfaces reserve emphasis for trusted actions, while amber and coral are used sparingly for exceptions and unexpected charges. The palette should feel secure, clear, and observant rather than clinical.

### Layout paradigm
A split composition: a compact left rail gives the authenticated app a stable sense of place while the main canvas breathes with asymmetric content groups, large section titles, and anchored action panels. The landing page uses a left-aligned editorial hero with a product preview panel rather than a centered marketing stack.

### Signature elements
- Blue “clarity score” chips with a small sparkle mark.
- Rounded bill cards with a visible amount column and issue marker.
- Thin dotted connector lines and miniature data bars that reinforce the bill-audit metaphor.

### Interaction philosophy
Interactions should feel reversible and informative. Buttons use direct verbs, uploads expose what will happen next, and analysis results lead immediately to the most useful next step. Toasts confirm lightweight actions such as copying a letter or changing a plan.

### Animation
Use short 180–240ms ease-out transitions for cards, tabs, and navigation. The scanner uses a restrained progress shimmer and status swap. Avoid decorative motion that competes with financial information.

### Typography system
Use a clean geometric sans stack with a slightly expressive display weight for large editorial headings. Headings are compact and confident; supporting copy uses generous line height and muted ink. Numeric amounts use tabular numerals where possible.

### Brand essence
The calm, intelligent layer between a confusing bill and a confident next step. Personality: precise, reassuring, empowering.

### Brand voice
Headlines are direct and human: “Understand every dollar.” CTAs sound useful rather than salesy: “Scan a bill” and “See what changed.”

### Wordmark & logo
A compact “BC” monogram sits inside a rounded blue square with a small split-line detail, paired with the BillClarity AI wordmark. The mark is used in the workspace rail and landing header.

### Signature brand color
Clarity Blue `#2563EB`, supported by ink `#0F172A` and cloud `#F7F9FC`.
