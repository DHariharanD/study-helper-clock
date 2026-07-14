# Study Helper Clock

A study session tracker that pairs a retro analog clock with structured topic/subtopic logging, so every study session captures not just *how long* but *what was actually studied* — and turns that into real analytics afterward.

It's built on SAP CAP Java with a proper multi-database setup (HANA Cloud + PostgreSQL), modern SAP Cloud Identity auth (IAS + AMS), object storage for attachments, and a real CI/CD pipeline.

> **Status:** Pre-build / design phase. This README will evolve as implementation progresses — see [Roadmap](#roadmap) for current phase.

---

## Why this exists

Studying without a structured way to track time and topics makes it hard to know where effort actually goes. Study Helper Clock logs each session — what was studied, for how long, and what the session actually looked like in hindsight (breaks, topic switches, interruptions) — and rolls that up into meaningful analysis over time.

## What it does (v1 scope)

- **Instant or scheduled sessions**, with planned vs. unplanned break tracking. Break time that exceeds the planned session length doesn't invalidate the session — it gets flagged in the report instead.
- **Hierarchical topic/subtopic logging**, so mid-session topic switches are captured as individual segments while analytics can roll up to the parent topic.
- **A retro analog clock** as the live session view — hour/minute/second hands tracking elapsed session time as a stopwatch face, with actual wall-clock time shown underneath, and an optional togglable tick sound.
- **Full session history and analytics** — per-session breakdowns (time per topic, break flags, topic switch count, longest uninterrupted stretch) and aggregate trends by day/week/topic.
- **Four-theme system** — two independent toggles (Quartz ↔ High Contrast, Light ↔ Dark) mapping onto UI5's real built-in Fiori themes, persisted per user.
- **Telegram notifications** — session-start reminders and end-of-session summaries via the Telegram Bot API, plus a motivational quote pulled from a public quotes API at session start.
- **Study resource attachments** — file upload or URL per session, stored via SAP BTP Object Store (with Cloudinary as a fallback if Object Store entitlement isn't available on the landscape).
- **IAS + AMS authentication** — SAP Cloud Identity Services instead of XSUAA, with a one-time post-login "complete your profile" step to capture Telegram chat ID and notification preferences.

**Explicitly out of scope for v1:** Joule/conversational AI, Spotify integration, WhatsApp/SMS notifications, multi-user/team features, a native mobile app, gamification, and email notifications. See the PRD for the full non-goals list and reasoning.

## The three applications

This isn't one monolithic UI — each piece uses the floorplan that actually fits its interaction pattern, which is itself part of the point (using Fiori Elements where it's the right tool, and stepping outside it where it isn't):

| App | Floorplan | Why |
|---|---|---|
| **Schedule Session** | Form Entry Object Page (single-entity create form) | Straightforward structured data entry — title, topic picker, resource, date/time/duration, break preset. A textbook Fiori Elements case. |
| **Start New Session** (live clock) | Freestyle SAPUI5 application | The retro analog clock, real-time stopwatch rendering, and tick-sound toggle are too custom and interactively stateful for a Fiori Elements template — this is hand-built UI5. |
| **Past Sessions** | List Report + Object Page (drill-in) | Full session history with filtering/sorting at the list level, drilling into a per-session Object Page for the topic timeline and break breakdown. Another natural Fiori Elements fit. |

## Architecture & key decisions

A few decisions are locked in from the design phase and worth surfacing here rather than leaving buried in code:

- **HANA Cloud (prod) + PostgreSQL (local/dev)** on the same CDS model, switched via CAP's profile-based configuration and `cds-pg` for local dev.
- **IAS + AMS over XSUAA** — SAP's current direction for new BTP apps, with policy-based CDS-integrated authorization. CAP's mocked-auth strategy is used for local dev instead of a full IAS round-trip.
- **SAP BTP Object Store as primary file storage**, via `cds-feature-attachments`'s pluggable backend, keeping binary blobs out of the OLTP database. Cloudinary is a contingency only, for landscapes without Object Store entitlement (e.g. trial accounts).
- **Telegram as the sole notification channel for v1** — free Bot API, no phone verification required (unlike Twilio-based WhatsApp/SMS), and the bot itself is the easiest way to collect the user's chat ID in the first place.
- **Self-referencing `Topic` hierarchy** with `TopicSegment` logging at the leaf level, so analytics can roll segments up to parent topics without duplicating data.

Full rationale for each of these lives in the PRD and will move into `/docs/adr` as ADRs during the build.

## Tech stack

- **Backend:** SAP CAP Java, OData V4, custom event handlers, `cds-feature-attachments`
- **Database:** SAP HANA Cloud (production) · PostgreSQL via `cds-pg` (local/dev)
- **Auth:** SAP Cloud Identity Services — IAS (authentication) + AMS (authorization); CAP mocked-auth for local dev
- **Frontend:** SAP Fiori Elements (Scheduling + History) + Freestyle SAPUI5 (live clock)
- **Storage:** SAP BTP Object Store (primary) · Cloudinary (fallback)
- **CI/CD:** GitHub Actions (primary) · SAP BTP native CI/CD (secondary/demo)
- **Deployment:** SAP BTP Cloud Foundry, MTA-based, staging + production spaces
- **Integrations:** SAP BTP Destination/Connectivity → Telegram Bot API, public quotes API

## Data model (high level)

```
StudySession    — id, title, status, plannedStart, plannedDuration, actualStart, actualEnd,
                   totalBreakTime, unplannedBreakTime, breakExceededFlag
Topic           — id, name, parentTopic (self-referencing, nullable)
TopicSegment    — id, session (FK), topic (FK, leaf level), startTime, endTime, note
SessionResource — id, session (FK), type (file/url), attachment (Object Store) or resourceUrl
BreakPreset     — fixed reference list (5/10/15/20 min)
UserProfile     — IAS user ID (FK to identity), telegramChatId, notification preferences
```

Finalized further during the design phase — see `/db` once schema work starts.

## Roadmap

Rough phase breakdown (full detail in the PRD):

1. Data model & CDS schema (HANA + PostgreSQL profiles)
2. Auth setup (IAS + AMS, mocked-auth for dev, profile-completion flow)
3. Backend service handlers — session lifecycle, break logic, unit tests
4. Scheduling UI (Form Entry Object Page)
5. Live clock UI (Freestyle SAPUI5 — retro analog clock)
6. Session history UI (List Report + Object Page)
7. Analytics/reporting
8. Theme system (four theme IDs, persisted)
9. File storage (Object Store + Cloudinary fallback)
10. Notifications & quotes (Telegram)
11. CI/CD pipeline
12. Testing & polish
13. Documentation (README, ADRs, architecture diagram)

Phases 1–7 form the complete, usable core app; phases 8–13 round it into something polished enough to actually rely on day to day.

**Open questions still being decided:** exact unplanned-break soft-cap value (fixed vs. configurable), whether the tick sound defaults on or off, and whether AMS policy checks are worth modeling now for a single-user v1 or deferred until there's a second role to protect against.

## Repository structure

*(to be filled in as the project scaffolds — will follow standard CAP project layout: `db/`, `srv/`, `app/`, `docs/adr/`)*

---

*This README tracks the plan, not just the code — it'll be kept in sync as features move in or out of scope deliberately, not by scope creep mid-build.*
