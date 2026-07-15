# FreelyFit

An AI wellness companion. The thesis: most health apps use shame as an engagement
mechanic (streaks you break, calories you overran, a number that judges you).
FreelyFit refuses to. Weight tracking is optional by design, because users with
weight anxiety are the target user, not an edge case.

Built by LayLa Davis (ldda238@uky.edu), a student at the University of Kentucky.

## Hackathon context

RevenueCat Shipaton 2026. Submission window: **Aug 1 – Sep 30, 2026**.
Targeting the **Next Gen Award** (student-only category).

Why Next Gen matters — it defines the constraints:

- Judged on a **demo video + open-source code**. No App Store release required.
- **No paid Apple developer account needed.** This is what makes the project
  possible at all (see "Windows constraint" below).
- Eligibility is a student/academic email on Devpost. Register with the `.edu`.
- The code **must be public**, so no secrets in the repo, ever.
- Open question, unresolved: whether Next Gen still requires the RevenueCat SDK
  and a live in-app purchase. General rules require it; the Next Gen page is
  silent. Ask in Discord (discord.gg/shipaton26) before architecting around it.

Prior work is fine — RevenueCat staff confirmed only the *first release* must
fall inside the window. Building before Aug 1 is explicitly allowed.

## Windows constraint (important)

LayLa develops on **Windows 11 + an iPhone. There is no Mac.** iOS builds
normally require Xcode, which is macOS-only. This is why:

- The stack is **Expo**, so the app runs on a real iPhone via **Expo Go** with no
  Mac involved. Verified working: Metro compiled an 8.2MB iOS bundle locally.
- If a future step demands Xcode, the project is blocked. Cloud builds (EAS) are
  the escape hatch, not a local Mac.
- Testing = Expo Go on her physical iPhone. **There is no iOS Simulator on
  Windows.** Never suggest one.
- Campus Wi-Fi may block device-to-device; `npx expo start --tunnel` is the
  fallback.

## Stack

- **Expo SDK 57**, React Native 0.86, expo-router, TypeScript
- **Supabase** — already live at `ueqfquomtrdklseueyga.supabase.co`
- **RevenueCat** React Native SDK for the mandatory IAP (not yet added)

## History: the Lovable port

The app was first built in **Lovable**, which outputs React *web* (Vite +
TanStack Router + shadcn/Radix + Tailwind). That cannot ship to the App Store, so
it was rebuilt in Expo. The Lovable original is kept at
`C:\Users\ld543\Downloads\FreelyFit` as **reference only** — read it for screens,
copy, and layout; never copy its component code (`<div>` is not `<View>`).

What carried over vs. not:

- **Backend: 100%.** Schema, RLS, auth, the deployed Supabase project. Supabase
  doesn't care what calls it. `supabase/migrations/*` are correct as-is.
- **Coach prompt: 100%.** `src/lib/coach.functions.ts` in the Lovable repo holds
  `SAFETY_GUARDRAILS` and `STYLE_RULES`. These are plain strings and they are the
  most valuable thing in the project. Preserve them verbatim.
- **UI: 0%.** All of `components/ui/*`, `components/screens/*`, and `routes/*`
  must be rewritten as React Native.

### The AI gateway problem (unsolved)

The Lovable coach calls `https://ai.gateway.lovable.dev/v1/chat/completions` with
a `LOVABLE_API_KEY`. **That key does not exist outside Lovable.** The AI companion
— the heart of the product — does not work until this is replaced.

It was also a TanStack `createServerFn`, i.e. server-side. Expo has no server, and
the repo must be public, so the key cannot live in the app.

Fix: move it to a **Supabase Edge Function**. Key goes in Supabase secrets. The
phone calls the function; the function calls the model. Model choice is still
open — check current pricing rather than assuming.

## Schema (final state after all 5 migrations)

Migration 3 renames things; the later names are authoritative:

- `profiles` — goals[], barriers[], lifestyle, schedule, `weight_preference`
- `ai_coaches` — ai_name, personality_style, communication_style
- `ai_memory` — memory_type, content
- `habits` — name, category, completed, date
- `conversations` — role, message
- `goals` — goal_type, target, progress, description
- `meals`, `user_settings`

RLS is on every table with `auth.uid() = user_id` policies. Keep it that way.

## Scope discipline

The demo is one loop, and everything else is a distraction:

**onboarding → companion → user fails → it adapts without judging.**

The money shot for the video is failing on purpose and getting back:
*"I noticed evenings after class are difficult for you. Let's adjust your plan.
What if we try a 10-minute walk after lunch instead?"*

Deliberately cut: barcode scanning, meal photos, Apple Health / Fitbit / Oura
integrations, sleep tracking. Two months, solo, first-time shipper.

## Monetization tension

The pitch says people fail because they can't afford subscriptions; the hackathon
mandates a paid IAP. Don't paper over it — ship a genuinely fair model
(pay-what-you-can, or free core + supporter tier). **Never paywall the AI
companion itself**; that contradicts the entire thesis and is the first thing a
judge would attack.

## Working style

LayLa is new to mobile development. Concretely:

- She is not fluent in the terminal. "Open Expo" means `npx expo start` in a VS
  Code terminal (`` Ctrl+` ``) — spell out steps, don't assume.
- Explain *why*, not just what. Prefer plain language over jargon.
- Be honest about breakage and dead ends early. She'd rather hear "this won't
  work" now than in September.
