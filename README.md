# AllStoneTech.com — Platform Architecture Case Study
### Built by All Stone Tech | Atlanta, GA

## Overview
AllStoneTech.com is not a brochure site. It is a consulting platform, 
lead generation funnel, and product ecosystem — designed and built entirely 
in-house by All Stone Tech as both a client-facing asset and a live 
demonstration of our technical capabilities.

Everything on the site serves a purpose. Nothing is decorative.

---

## Design Philosophy

### Funnel First
The site is architected as a conversion funnel before anything else. 
Every page, tool, and interaction is designed to move a visitor from 
awareness to qualified engagement. Brand and portfolio value are 
byproducts of that primary function.

### Tools as Lead Generation
The toolkit section exists to attract and qualify inbound leads through 
utility. A visitor who uses a free tool has already demonstrated a need. 
The tools are client-side where possible — fast, private, and serverless 
by design.

### Trust Architecture
The site includes a formal trust and legal layer — privacy policy, terms 
of use, and disclaimer — built as standalone pages, not afterthoughts. 
Trust signals are embedded throughout the funnel, not bolted on at the 
bottom of a footer.

---

## Platform Components

### Core Site
- **Stack:** Modern React-based framework with edge deployment and 
  CMS-driven content layer
- **Performance:** Static generation where possible; dynamic routes 
  where necessary
- **Analytics:** Multi-layer instrumentation — behavioral analytics, 
  error monitoring, and custom event tracking for QR scans, tool usage, 
  and conversion events
- **SEO:** Structured metadata, sitemap, and crawler governance via 
  robots.txt — with selective indexing exclusions for non-public paths

### DigiCard — Layer 00 Connective Tissue
DigiCard is a branded digital business card system built as both an 
AST product and a marketing asset. It is always Layer 00 — connective 
tissue that connects people to destinations, never a destination itself.

**Architecture:**
- Three-tier routing: directory → hub → card
- Each card is a focused, conversion-optimized landing experience
- QR code entry points tracked independently from web traffic
- Wallet pass generation planned for a future phase
- Existing legacy URLs redirect cleanly to the new routing structure

**Why it matters:** Every AST team member and client who carries a 
DigiCard is a walking demonstration of the product. The card is the pitch.

### Toolkit
Client-side utilities designed to attract technical and non-technical 
visitors and demonstrate capability without requiring a sales call. 
Each tool is a low-friction entry point into the AST ecosystem.

Current and planned tools are scoped to solve real problems for the 
target client profile — founders, operators, and technical leaders 
evaluating a senior technical partner.

---

## Client Engagement Methodology

AST runs every client engagement through a structured lifecycle — 
not because we're rigid, but because ambiguity is expensive and 
clarity compounds.

### The Artifact Family

**Blue Brief** — Internal intelligence document. Captures everything 
AST knows about a client, their business, their systems, and their 
goals. Never client-facing. Updated continuously throughout the engagement.

**Blue Book** — The client-facing document family. Produced in two 
editions:
- *Discovery Edition* — findings, observations, and framing after 
  initial discovery. Sets the foundation for what gets built and why.
- *Proposal Edition* — scoped engagement plan, deliverables, timeline, 
  and investment. What we're going to do, how, and what it costs.

**SpecFoundry Brief** — Technical specification document with formal 
client sign-off. Architecture decisions, constraints, and scope are 
locked in writing before development begins. No ambiguity at build time.

**Green Book** — Handoff documentation. Everything the client or their 
next team needs to own, operate, and extend what was built.

**Change Order** — Formal scope change documentation. Any deviation 
from the approved SpecFoundry Brief is captured, priced, and signed 
before work begins.

### Why It Matters
Most consultancy engagements fail at the handoff or the scope boundary — 
not the build. AST's artifact family exists to prevent both. The client 
always knows where they are, what was decided, and why. The build team 
always has a spec to work from. Nothing lives in someone's head or 
a Slack thread.

---

## Analytics & Instrumentation
The platform runs a layered analytics stack designed to answer specific 
business questions — not just collect data:

- **Acquisition:** Where are visitors coming from? Which channels convert?
- **Behavior:** Where do visitors drop off? What do they engage with?
- **Product:** Which tools are used? How often? By whom?
- **QR/Physical:** Which cards and codes are driving traffic?
- **Errors:** What's breaking in production, and for whom?

UTM instrumentation is consistent across all outbound links, QR codes, 
and campaign assets — so every traffic source is attributable.

---

## Key Architectural Decisions

**Edge deployment over traditional hosting** — faster globally, 
lower operational overhead, scales to zero when idle.

**CMS-driven content** — non-technical content updates don't require 
a developer. The site can be maintained without touching code.

**Client-side tools** — user data never leaves the browser for 
utility operations. Faster, more private, and eliminates a server 
dependency for non-data workflows.

**Selective crawler exclusions** — QR-facing paths are excluded from 
search indexing. They're designed for humans with phones, not crawlers.

**Legal pages as standalone routes** — not modal popups or footer 
footnotes. Proper legal compliance requires proper legal pages.

---

## Status
Live and actively developed. The platform evolves alongside the business — 
new tools, new routing patterns, and new product integrations are added 
on a rolling basis.

---

📍 Atlanta Metro, GA &nbsp;|&nbsp; [AllStoneTech.com](https://www.allstonetech.com) 
&nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/company/allstonetech/)
