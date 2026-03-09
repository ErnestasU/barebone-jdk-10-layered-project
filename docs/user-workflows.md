# TavoŽyma — Complete User Workflows

> Product type: Shareable verified portfolio platform
> Target users: Tradespeople, interior designers, architects, photographers, freelancers, small businesses
> Market: Lithuania (primary), expandable to Baltics/EU
> Core value: "Your work speaks for itself — now you can prove it."

---

## Table of Contents

1. [Specialist Flow](#1-specialist-flow)
2. [Client Flow](#2-client-flow)
3. [Verification Flows (Detailed)](#3-verification-flows)
4. [Trust & Badge System](#4-trust--badge-system)
5. [Edge Cases & Error States](#5-edge-cases--error-states)

---

## 1. Specialist Flow

The specialist is the primary user. They are a professional (electrician, plumber, interior designer, architect, photographer, etc.) who wants to build a verified online portfolio to win clients.

### 1.1 Registration

**Trigger:** Specialist hears about TavoŽyma via Facebook, word of mouth, or receives a colleague's profile link.

**Step 1: Landing page → Sign up**
- Specialist taps "Register" on tavozyma.lt
- Sees two options:
  - "Sign up with email"
  - "Sign up with Google"
- Enters: email address, creates password
- Receives email with verification link (64-128 char random token, 24h expiry)
- Clicks link → email confirmed → redirected to onboarding

**Step 2: Phone verification**
- Prompt: "Add your phone number for account security"
- Enters Lithuanian mobile number (+370 6XX XXXXX)
- Chooses: SMS or voice call
- Receives 6-digit OTP code
- Enters code (auto-read on mobile via SMS Consent API)
- Phone verified — shown inline confirmation
- Error handling: 5 failed attempts → session lock, offer voice call fallback

**Outcome:** Account created with verified email + verified phone number.

---

### 1.2 Identity Verification

**Trigger:** After registration, prompted with: "Verify your identity to earn the Verified badge"

**Why it matters:** TavoŽyma's core differentiator is that every profile is tied to a real, verified person — using the same infrastructure Lithuanians use for banking and government. This is what separates TavoŽyma from Paslaugos.lt, Facebook groups, and classified ads where anyone can claim to be anyone.

**Step 3: Choose verification method**
- Screen shows three options:
  - **Smart-ID** (recommended — most popular, ~70%+ of Lithuanian users)
  - **Mobile-ID** (SIM-based alternative)
  - **ID document scan** (for users without Smart-ID/Mobile-ID, or non-Lithuanian residents)

**Step 3a: Smart-ID flow**
1. User enters their personal code (asmens kodas)
2. TavoŽyma displays a 4-digit verification code on screen
3. User opens the Smart-ID app on their phone
4. Smart-ID app displays the same 4-digit code — user confirms they match
5. User enters PIN1 in the Smart-ID app
6. Authentication completes within seconds
7. TavoŽyma receives: full legal name, personal code confirmation
8. Profile shows "Identity Verified" badge

**Step 3b: Mobile-ID flow**
1. User enters phone number + personal code
2. TavoŽyma sends authentication request via Mobile-ID infrastructure
3. Phone displays a verification code prompt (via SIM toolkit — works without internet)
4. User confirms matching code, enters PIN1
5. Authentication completes
6. Same outcome as Smart-ID

**Step 3c: Document scan flow (via iDenfy or Ondato)**
1. User selects document type (passport, ID card, driver's license)
2. Uses phone camera to photograph the front (and back if applicable) of the document
3. Takes a live selfie
4. Liveness detection check (blink, turn head — prevents photo-of-photo fraud)
5. AI + human-in-the-loop compares selfie to document photo
6. Processing time: 30 seconds to 2 minutes
7. If approved: profile shows "Identity Verified" badge
8. If rejected: clear error message ("Document not readable, please retake") with retry option

**Data privacy:**
- Personal code (asmens kodas) is never displayed publicly
- Only the verified full name is shown on the profile
- ID document images are retained for max 30 days, then deleted
- Only verification status (verified/not verified) and name are stored long-term

**Outcome:** Profile now has the "Identity Verified" badge — a green checkmark visible on the profile, in search results, and when sharing the profile link.

---

### 1.3 Profile Creation

**Trigger:** After identity verification (or skipped — can return to verify later), specialist enters the profile builder.

**Step 4: Basic profile information**
- **Profile photo** — upload a professional headshot or business logo (required)
  - Minimum 500x500px, cropped to circle
  - Guidance: "Use a clear photo of your face or your business logo"
- **Profession/trade** — select from structured categories:
  - Construction & Renovation (electrician, plumber, builder, tiler, painter, HVAC, roofer, etc.)
  - Interior Design & Architecture (interior designer, architect, landscape architect)
  - Creative Services (photographer, videographer, graphic designer)
  - Events (event planner, DJ, musician, catering)
  - Other Services (cleaning, gardening, moving, etc.)
  - Can select multiple if applicable (e.g., "Electrician" + "HVAC")
- **Specializations** — free-text tags (e.g., "smart home installation", "industrial loft design", "wedding photography")
- **City / Service area** — select city + radius (e.g., "Vilnius, 30 km")
- **Years of experience** — numeric input
- **About** — free-text description of their work, approach, values (max 500 characters)
- **Languages spoken** — multi-select (Lithuanian, English, Russian, Polish, etc.)

**Step 5: Contact & links**
- **Phone number** — already verified, shown by default (can toggle visibility)
- **Email** — already verified, can toggle visibility
- **Website** — optional URL
- **Social media** — optional links (Instagram, Facebook, LinkedIn)

**Step 6: Qualifications & certifications (optional)**
- Add certifications relevant to their trade:
  - Certification name (e.g., "Electrician Category B", "LIDA certified interior designer")
  - Issuing body
  - Year obtained
  - Upload scan of certificate (stored securely, not publicly visible — only the badge "Has certified qualifications" is shown)
- **Individual activity certificate** (individuali veikla) — optional
  - Enter registration number
  - Or link to VMI registry for verification
  - Displayed as "Registered business" badge

**Outcome:** A complete, professional profile — but empty portfolio. The specialist is prompted: "Now add your first completed project."

---

### 1.4 Adding a Completed Project

**Trigger:** Specialist taps "Add project" from their profile dashboard.

This is the core action that builds the portfolio over time. Each project is a standalone portfolio entry that can later be verified by the client.

**Step 7: Project details**
- **Project title** — short description (e.g., "Full apartment renovation, Vilnius Old Town")
- **Category** — auto-suggested from profile trade, can override
- **Description** — what was done, challenges, approach (max 1000 characters)
- **Date completed** — month/year picker
- **Location** — city/district (not exact address — privacy)
- **Approximate budget range** — optional dropdown ranges:
  - Under €500
  - €500 – €1,000
  - €1,000 – €5,000
  - €5,000 – €15,000
  - €15,000 – €50,000
  - €50,000+
  - "Prefer not to say"

**Step 8: Project photos**
- Upload 1–10 photos per project
- Minimum resolution: 1000px width
- **Before/after toggle** — mark photos as "Before" or "After" for paired display
- **Cover photo** — first photo is the cover (shown in search results and profile grid). Can be reordered.
- **Photo descriptions** — optional caption per photo
- Guidance: "Show your best work. Before/after photos are especially convincing."

**Step 9: Save as draft or publish**
- Project is saved and visible on the specialist's profile
- Status: "Unverified" — shown with a neutral indicator (no checkmark)
- The specialist is prompted: "Want this project verified? Send a confirmation request to your client."

**Outcome:** Project is live on the profile, visible to anyone who views it. It appears with an "Unverified" status until the client confirms.

---

### 1.5 Sending a Verification Request to the Client

**Trigger:** After adding a project (or anytime from the project detail screen), the specialist taps "Request client verification."

This is the critical trust-building mechanic — the client confirms with one click that the work was real and done by this specialist.

**Step 10: Enter client contact**
- **Client's name** — first name + last initial (e.g., "Rūta J.") — this will be shown publicly as the verifier
- **Verification method** — choose one:
  - **SMS** — enter client's phone number (+370...)
  - **Email** — enter client's email address
  - **Share link** — generate a unique verification link to send manually (via WhatsApp, Messenger, etc.)

**Step 11: Preview & send**
- Specialist sees a preview of what the client will receive:
  > "Hi Rūta! [Specialist name] added a project to their TavoŽyma portfolio and listed you as the client. Can you confirm this work was done? It takes 5 seconds."
  > [Confirm] [This wasn't my project]
- Specialist taps "Send"
- Confirmation: "Verification request sent to Rūta J. We'll notify you when they respond."

**Step 12: Follow-up reminders (automatic)**
- If no response after 3 days → automatic reminder sent to client (same channel)
- If no response after 7 days → second and final reminder
- After 14 days → request expires. Specialist can resend manually.
- Specialist sees the status on their dashboard:
  - "Pending" (waiting for client response)
  - "Verified" (client confirmed)
  - "Expired" (no response after 14 days)
  - "Declined" (client said "This wasn't my project")

**Outcome:** Request is sent. The specialist waits for the client to confirm.

---

### 1.6 Sharing the Portfolio

**Trigger:** Profile is set up (ideally with some verified projects). Specialist wants to use it to win new clients.

**Step 13: Get shareable link**
- Profile URL format: `tavozyma.lt/tomas-kazlauskas` (or `tavozyma.lt/p/[unique-id]`)
- "Copy link" button on profile dashboard — copies URL to clipboard
- "Share" button opens native share sheet (mobile) with options:
  - WhatsApp
  - Messenger
  - SMS
  - Email
  - Copy link

**Step 14: Use instead of phone gallery photos**
- When a prospective client asks for work examples in a Facebook group, private message, or in person:
  - Instead of sending random phone photos, specialist sends: "Here's my verified portfolio: tavozyma.lt/tomas-kazlauskas"
  - The link opens a professional profile with verified projects, client confirmations, and identity badge

**Step 15: Optional — QR code**
- Generate a QR code for the profile URL
- Can be printed on business cards, vehicle signage, or invoices
- Tapping the QR icon on the profile generates a downloadable PNG

**Step 16: Optional — Embeddable widget**
- For specialists who have their own website:
  - Generate an embed code (HTML snippet) showing:
    - Name, photo, verified badge, star rating, number of verified projects
    - "View full portfolio on TavoŽyma" link
  - Copy/paste into their website

**Outcome:** The specialist's verified portfolio is shareable anywhere — replacing the need for phone gallery photos, unreliable Facebook references, or sharing past clients' contact details.

---

### 1.7 Ongoing Usage

**Step 17: Add new projects over time**
- After each completed job, specialist adds a new project (Steps 7–9)
- Sends verification request to the client (Steps 10–12)
- Portfolio grows organically

**Step 18: Respond to client reviews (future feature)**
- When a client leaves a written review (beyond simple verification), the specialist can respond publicly
- Responses are visible on the project detail page

**Step 19: Profile analytics (future feature)**
- Dashboard showing:
  - Profile views (total, last 30 days)
  - Link clicks
  - Top referral sources (direct, Facebook, WhatsApp, Google)
  - Which projects get the most views

---

## 2. Client Flow

The client is a homeowner, business, or individual who needs to hire a professional. They interact with TavoŽyma in two contexts:

**Context A:** They receive a specialist's profile link (the primary flow today — shareable portfolio).
**Context B:** They discover a specialist on the platform (future — when there's enough supply for browsing).

### 2.1 Viewing a Specialist's Profile (via shared link)

**Trigger:** Client receives a link like `tavozyma.lt/tomas-kazlauskas` — via SMS, WhatsApp, Facebook Messenger, email, or scanned QR code.

**Step 1: Open the profile**
- No login required to view a profile
- Page loads showing:
  - **Header:** Profile photo, full name, profession, city, years of experience
  - **Badges:** "Identity Verified" (green checkmark), "Registered Business" (if applicable), "X Verified Projects"
  - **Stats bar:** Total projects | Verified projects | Years of experience
  - **About section:** Specialist's description
  - **Portfolio grid:** Project cover photos in a grid/masonry layout
  - **Contact section:** Phone (tap to call), email, website, social links
  - **Qualifications:** Listed certifications with badges

**Step 2: Browse projects**
- Tap any project cover photo to open the project detail view:
  - Project title, date, location, budget range
  - Full photo gallery (swipeable) with before/after comparisons
  - Description of work done
  - **Verification status:**
    - If verified: "Verified by Rūta J. via SMS on 2026-01-15" with green checkmark
    - If unverified: "Not yet verified by client" with neutral indicator
  - Back button returns to the profile grid

**Step 3: Evaluate and decide**
- Client reviews multiple projects, checks verification badges
- Compares the specialist's profile to competitors (if they have multiple links)
- Makes a hiring decision based on:
  - Verified identity (this person is real)
  - Verified projects (these jobs actually happened)
  - Quality of portfolio photos
  - Relevant experience and specializations
  - Client confirmations

**Step 4: Contact the specialist**
- Tap phone number to call directly
- Tap email to send a message
- Or tap "Send message" button (future in-app messaging)
- The platform does NOT intermediate the hiring or payment — the specialist and client arrange everything directly

**Outcome:** Client makes a confident hiring decision based on verified information.

---

### 2.2 Confirming a Specialist's Work (Verification)

**Trigger:** Client receives a verification request from a specialist — via SMS, email, or a shared link.

This is the most critical micro-interaction in the product. It must be as frictionless as possible — the specialist's core pain point is that "clients forget to respond."

**Step 5: Receive the verification request**

*Via SMS:*
> "Hi Rūta! Tomas Kazlauskas added a project to their TavoŽyma portfolio and listed you as the client. Can you confirm this work was done? It takes 5 seconds: [link]"

*Via Email:*
> Subject: "Tomas Kazlauskas asks you to confirm a completed project"
> Body: Same message as SMS with a prominent "Confirm" button

*Via shared link:*
> The specialist sends the verification link manually through any channel

**Step 6: Open the verification page**
- Client taps the link — opens a simple, single-purpose page
- **No login or registration required** — this is critical for conversion
- Page shows:
  - Specialist's name and profile photo
  - Project title and photos (2-3 thumbnails)
  - "Did [Specialist name] complete this work for you?"
  - Two buttons:
    - **"Yes, confirm"** (primary, green, prominent)
    - **"No, this wasn't my project"** (secondary, muted)

**Step 7a: Client confirms (happy path)**
- Client taps "Yes, confirm"
- Optional (not required): Rate the experience 1-5 stars
- Optional (not required): Leave a short written review (max 300 characters)
- The star rating and review prompts appear AFTER the confirmation tap — they don't block the primary action
- Confirmation screen: "Thank you! Your confirmation helps build trust for quality professionals."
- **Phone verification for the confirmation** (anti-fraud):
  - If the request was sent via SMS, the phone number is already implicitly verified (they received the SMS)
  - If the request was sent via email or link, the client is asked to verify via SMS OTP (6-digit code to their phone) before the confirmation is recorded
  - This prevents specialists from clicking their own verification links

**Step 7b: Client declines**
- Client taps "No, this wasn't my project"
- Brief form: "Can you tell us why?" (optional):
  - "I don't know this person"
  - "The work described is inaccurate"
  - "Other"
- Decline is recorded. The specialist is notified: "Rūta J. did not confirm this project."
- The project remains on the profile as "Unverified" — it is not removed (the specialist may have entered the wrong contact)

**Step 7c: Client ignores**
- After 3 days: automatic reminder sent
- After 7 days: second reminder
- After 14 days: request expires
- Project stays on profile as "Unverified"

**Outcome:** If confirmed, the project now shows "Verified by Rūta J." with a green checkmark. The specialist's verified project count increases.

---

### 2.3 Browsing Specialists (Future — Discovery)

**Trigger:** Client visits tavozyma.lt looking for a professional (not via a shared link).

**Step 8: Search**
- Landing page shows: "Find a verified professional"
- Filters:
  - **Trade/category** — dropdown with categories
  - **City / location** — with radius
  - **Minimum verified projects** — slider
- Results show: profile card grid with photo, name, trade, city, verified badge, project count, cover photos

**Step 9: Compare**
- Open multiple profiles in sequence
- Each profile shows the same layout as Step 1 (above)
- Decision is based on verified portfolio quality

**Step 10: Contact**
- Same as Step 4 — direct contact via phone/email

**Outcome:** Client discovers and contacts a specialist through the platform (not just via shared links).

---

## 3. Verification Flows (Detailed)

### 3.1 Identity Verification — Technical Integration

**Recommended approach:** Use Dokobit or eID Easy as a single integration point. This covers:
- Smart-ID (primary — ~70%+ of Lithuanian users)
- Mobile-ID (SIM-based fallback)
- Lithuanian ID card (desktop users with card readers)

**Fallback for non-Lithuanian residents:** iDenfy or Ondato for document scan + selfie + liveness detection.

**API flow (Smart-ID via Dokobit):**
1. Platform initiates authentication session with Dokobit API
2. Dokobit returns a session ID + verification code
3. Platform displays verification code to user
4. User confirms in Smart-ID app + enters PIN
5. Dokobit receives confirmation, returns verified identity data to platform
6. Platform stores: verified name, verification status, timestamp
7. Platform does NOT store: personal code, biometric data

### 3.2 Work Verification — Anti-Fraud Measures

**Preventing fake verifications:**
1. **Phone number uniqueness** — each phone number can only verify one project per specialist (prevents the specialist from using their own number repeatedly)
2. **SMS delivery confirmation** — verification link is sent to a real phone number; the specialist cannot intercept it
3. **Rate limiting** — a single phone number cannot confirm more than 3 projects across the platform per month (prevents a friend from mass-confirming)
4. **Cross-reference** — if the same phone number confirms projects for many different specialists, flag for review
5. **Decline tracking** — if a specialist receives multiple declines, flag for manual review
6. **IP/device fingerprinting** — if the confirmation comes from the same device/IP as the specialist's account, flag for review

### 3.3 SMS Verification — Technical Details

**Gateway:** Twilio Verify API (or Plivo as fallback)
- Lithuanian number format: +370 6XX XXXXX
- Unicode support required for Lithuanian characters (š, č, ž, ų, ė, į)
- UCS-2 encoding: 70 characters per SMS segment (plan message length accordingly)
- Delivery to all 3 operators: Telia (~39%), Tele2 (~29%), Bitė (~21%)

**OTP flow:**
1. Send 6-digit code via SMS
2. Code expires after 10 minutes
3. Max 5 attempts before session lock
4. Resend available after 45-second cooldown
5. Voice call fallback after 2 failed SMS attempts

---

## 4. Trust & Badge System

### 4.1 Profile Badges

| Badge | How to earn | Display |
|---|---|---|
| **Identity Verified** | Complete Smart-ID / Mobile-ID / document verification | Green checkmark + "Identity Verified" label |
| **Phone Verified** | Verify phone number via SMS OTP | Small phone icon (less prominent than identity badge) |
| **Registered Business** | Provide individual activity certificate number or business registration | Briefcase icon + "Registered Business" label |
| **Certified Professional** | Upload trade certification (electrician license, architecture diploma, etc.) | Certificate icon + certification name |

### 4.2 Project Verification Status

| Status | Visual | Meaning |
|---|---|---|
| **Verified** | Green checkmark + "Verified by [Client Name]" | Client confirmed the work via SMS/email/link |
| **Unverified** | Neutral gray indicator | No client confirmation yet (or request expired) |
| **Pending** | Orange clock icon (visible only to specialist) | Verification request sent, waiting for response |
| **Declined** | Red X (visible only to specialist) | Client said "this wasn't my project" |

### 4.3 Progressive Trust Levels (Future)

As the platform matures, introduce progressive trust tiers:

| Level | Requirements | Benefit |
|---|---|---|
| **New** | Profile created, identity verified | Basic badge |
| **Trusted** | 5+ verified projects, 0 declines | "Trusted Professional" badge, higher search ranking |
| **Top Professional** | 20+ verified projects, 4.5+ avg rating, 1+ year on platform | Gold badge, featured in search, "Top Professional" label |

---

## 5. Edge Cases & Error States

### 5.1 Specialist Edge Cases

| Scenario | Handling |
|---|---|
| Specialist enters wrong client contact | Client declines → specialist can resend to correct contact |
| Client no longer has the same phone number | Specialist can resend via email or share link instead |
| Specialist works as a team (company with employees) | Business profile option: one verified identity (owner) + team members listed |
| Specialist changes profession over time | Can update categories/specializations anytime; past projects remain |
| Specialist wants to remove a project | Can delete from profile; if verified, the verification record is archived (not re-usable) |
| Very old projects (5+ years ago) | Allowed — date is shown, client may be harder to reach but portfolio is still valuable |

### 5.2 Client Edge Cases

| Scenario | Handling |
|---|---|
| Client receives verification request but doesn't know TavoŽyma | The verification page is self-explanatory — no account needed, single-purpose |
| Client accidentally confirms wrong project | "Undo" option available for 24 hours after confirmation |
| Client wants to update their review later | Can access the same verification link to edit their star rating / review within 30 days |
| Client wants their name removed | Can request removal — verification changes to "Verified by anonymous client" |
| Client receives spam verification requests | Report button on verification page; rate limiting prevents abuse |

### 5.3 System Edge Cases

| Scenario | Handling |
|---|---|
| Smart-ID service is temporarily unavailable | Show "Smart-ID is temporarily unavailable. Try Mobile-ID or document scan." |
| SMS delivery fails | Retry once after 30 seconds; if still fails, offer email or link alternatives |
| Verification link expires after 14 days | Specialist can generate a new request from the project page |
| Profile link is shared on social media and goes viral | Profile handles high traffic gracefully; no rate limiting on profile views |

---

## Summary: The Core Loop

```
Specialist registers → verifies identity → creates profile → adds project →
sends verification request → client confirms in one click → profile grows →
specialist shares link → wins new clients → adds more projects → repeat
```

The entire product revolves around making this loop as frictionless as possible, with identity verification as the foundation of trust and one-click client confirmation as the growth engine.
