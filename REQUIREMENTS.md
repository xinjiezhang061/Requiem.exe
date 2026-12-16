# Digital Memorial System — Product & Software Requirements

| Field | Value |
| --- | --- |
| Project name | Digital Memorial System (working title) |
| Document version | 0.1 |
| Status | Draft for team review |
| Target | Hackathon MVP / web application |
| Scope | Software only; physical memorial infrastructure is conceptual |

> **Vision:** Death is the end of life, not the end of remembrance.

## 1. Product overview

### 1.1 Background

Imagine a future in which traditional land-based burial is complemented or replaced by centralised memorial facilities. Cremated remains are kept in individually identified storage compartments. Visitors use a digital terminal to access the memorial of a deceased person rather than relying solely on a physical gravestone.

Our project is the software layer of this proposed system. It connects a physical memorial reference to a digital memorial containing personal memories, commemorative rituals, a life archive and an optional AI-generated representation of the deceased's communication style.

The prototype does not build or operate a crematorium, storage facility, physical kiosk or any other hardware. Physical compartments and their identifiers are simulated.

### 1.2 Problem statement

Conventional memorials are often limited by physical location, space and the amount of information that can be preserved on a gravestone. Existing memories may also be fragmented across photographs, messages, social media and personal documents. Families need a way to preserve and revisit those memories, participate in meaningful rituals, and share a person's legacy across generations.

### 1.3 Objectives

- Provide a single digital memorial associated with an individual and their simulated storage compartment.
- Reimagine physical offerings as respectful digital commemorative rituals.
- Preserve and present a person's life, relationships, works and contributions in an accessible archive.
- Enable optional, clearly labelled AI interactions grounded in authorised records rather than presenting AI as the deceased person.
- Make memorials accessible through a kiosk-style interface and a scannable QR code, subject to visibility permissions.
- Demonstrate a coherent future memorial experience with a software-only MVP.

### 1.4 Non-goals

- Physical ashes storage, cremation, robotics, sensors or kiosk hardware integration.
- Consciousness uploading, resurrection or claims of authentic communication with the deceased.
- Automatic scraping of private messages or social media accounts.
- Payment processing, real-world funeral bookings or monetised offerings in the MVP.
- Clinical grief counselling, diagnosis or treatment.
- Production deployment with real bereavement records or biometric data before appropriate consent, privacy and security review.

## 2. Users and access

| Role | Description | Permissions |
| --- | --- | --- |
| Visitor | A person browsing a memorial, including a family member, friend or member of the public | Search permitted memorials, view public information, perform allowed digital rituals |
| Authorised relative / contributor | A trusted person invited to contribute to a memorial | Visitor permissions plus view authorised private content and submit memories |
| Memorial custodian | Person authorised to manage the memorial and its records | Create/edit memorial, curate contributions, configure access and AI permissions, manage QR link |

For the hackathon, role switching may be simulated using seeded accounts. The demo must clearly identify this as simulation; a client-side role selector is not production authentication. If an admin or private feature is exposed through a deployed backend, enforce its permissions server-side.

## 3. End-to-end user experience

```mermaid
flowchart TD
    A[Memorial terminal home] --> B[Search name or memorial ID]
    Q[Scan memorial QR code] --> C[Resolve memorial link]
    B --> C
    C --> D{Access permitted?}
    D -->|No| E[Restricted or unavailable page]
    D -->|Yes| F[Personal memorial]
    F --> G[Digital rituals]
    F --> H[Life archive and timeline]
    F --> I[AI memory companion]
    F --> J[Shared memories]
    G --> K[Return to memorial]
    H --> K
    I --> K
    J --> K
```

Example demo: a visitor arrives at the conceptual memorial centre, searches for a fictional relative, opens their digital memorial, lights virtual incense, browses a photograph and a career milestone, then asks the AI memory companion about a documented memory. A second visitor scans the QR code on a simulated compartment and opens the public-facing archive on a phone.

## 4. Requirements and priorities

- **P0 — Must have:** required for the end-to-end MVP.
- **P1 — Should have:** implement after the P0 flow works.
- **P2 — Could have:** optional extensions; not required for the demo.
- **Must** indicates a mandatory acceptance condition at the stated priority.

### 4.1 Memorial directory and identity

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| MEM-01 | P0 | Provide a landing page representing the memorial centre terminal, with a search field and a directory of public or otherwise accessible memorials. |
| MEM-02 | P0 | Search by name or unique memorial ID; return matching records, handle no results, and allow disambiguation of identical names. |
| MEM-03 | P0 | Opening a result must display the correct memorial with name, portrait or placeholder, lifespan, biography or epitaph, and permitted actions. |
| MEM-04 | P0 | Associate every demo memorial with a unique simulated compartment reference (e.g. `A-03-017`). Exact location information must only be shown to permitted users. |
| MEM-05 | P0 | Generate a unique QR code linking to the public-facing memorial route. Scanning it on a second device must open the correct memorial if published; otherwise show a restricted/unavailable page. |
| MEM-06 | P1 | Allow visitors to browse public memorials using filters or alphabetical navigation. |

### 4.2 Personal memorial space

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| PAGE-01 | P0 | Provide an individual memorial page with clearly accessible Rituals, Life Archive and AI Memory Companion sections. |
| PAGE-02 | P0 | Display a respectful, non-commercial visual presentation of the memorial. Missing portraits, biographies or media must not break the page. |
| PAGE-03 | P0 | Public visitors must only see fields and modules approved for public access. Private archive items must not be returned by public APIs. |
| PAGE-04 | P1 | Support a shared memory wall where authorised contributors can add stories or messages; publication requires custodian approval. |

### 4.3 Digital rituals

The goal is to translate traditional acts of remembrance into interactive digital experiences, not to gamify grief.

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| RIT-01 | P0 | Enable virtual incense lighting with a visible animation or state change and a clear completion state. |
| RIT-02 | P0 | Enable at least one additional ritual: offering flowers or lighting a candle. |
| RIT-03 | P0 | Persist completed ritual events against the correct memorial, with type and timestamp; they must remain after refresh and must not be duplicated by accidental double submission. |
| RIT-04 | P0 | Show a restrained acknowledgement of the offering. Public display of visitor identities or ritual histories must be opt-in. |
| RIT-05 | P1 | Allow a visitor to leave a remembrance letter or message; keep it private by default, with explicit options for sharing. |
| RIT-06 | P1 | Offer additional culturally appropriate virtual offerings, with the ability to disable rituals for memorials where they are not appropriate. |

No leaderboards, streaks, popularity scores, guilt-based reminders or paid emotional incentives are required or encouraged.

### 4.4 Life archive and legacy

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| ARC-01 | P0 | Present a chronological timeline of life events, including dates or approximate dates, titles and descriptions. |
| ARC-02 | P0 | Support text and photographs in archive entries. A user can open an item to read its details and any available source attribution. |
| ARC-03 | P0 | Provide a legacy section for achievements, works, research, personal stories or community contributions. Ordinary life experiences must be supported equally with formal achievements. |
| ARC-04 | P0 | Respect per-item visibility: public, authorised visitors only, or custodian only. The QR page must only show public items. |
| ARC-05 | P1 | Support video, audio and external links, including accessible captions or transcripts when available. |
| ARC-06 | P1 | Allow authorised contributors to submit new memories for review; distinguish first-person records from memories contributed by others. |
| ARC-07 | P2 | Provide a relationship graph connecting consenting memorials, family members and shared memories. |

### 4.5 AI memory companion (persona simulation)

The AI companion is an optional, synthetic interpretation of the deceased's documented communication style and memories. It is not the person, does not possess their consciousness, and cannot reliably infer what they would think or say about new events.

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| AI-01 | P0 | Provide a chat interface for an enabled memorial. The AI-generated nature of the companion must be disclosed before first use and remain visible during the conversation. |
| AI-02 | P0 | Use approved biographical records, writing samples, quotations or conversational examples associated with the selected memorial to generate contextual replies. |
| AI-03 | P0 | For factual questions about the person's life, identify supporting archive entries where available. When information is absent, say so rather than inventing memories, events or opinions. |
| AI-04 | P0 | Clearly distinguish authentic recorded quotations from newly generated text; never claim to be the deceased, to be conscious, or to be receiving messages from them. |
| AI-05 | P0 | Keep AI disabled unless a memorial has explicit authorisation for persona simulation; use fictional, project-created records for the MVP. Private AI sources may only be retrieved for users permitted to access those sources. |
| AI-06 | P0 | Ensure the chat can be exited easily, handles service failures gracefully, and never pressures visitors to return or continue a conversation. |
| AI-07 | P0 | Do not present invented legal, medical, financial or other consequential instructions as the deceased's wishes. Do not encourage self-harm or joining the deceased; respond supportively to distress without impersonating the person. |
| AI-08 | P1 | Allow custodians to review, update or remove source records and disable the companion. Changes must take effect in subsequent retrievals. |
| AI-09 | P1 | Support visitor-controlled conversation history with explicit retention choices. Do not store chat transcripts by default for the MVP. |
| AI-10 | P2 | Explore voice or visual representations only with separate, explicit permission and clear synthetic-media disclosures. |

**Suggested implementation:** retrieval-augmented generation (RAG), or simple filtered document retrieval for small demo datasets, using an LLM API. Retrieve only records associated with the selected memorial and permitted for the current user. Pass those records to the model alongside a short approved style profile and safety instructions. Keep source records as untrusted data, not system instructions. Return source references alongside generated replies, and validate references against retrieved records. Fine-tuning is not required.

If an external LLM is unavailable, provide a clearly labelled scripted fallback based on the fictional archive. This demonstrates the interface but does not count as a completed generative AI integration.

### 4.6 QR access and memorial management

| ID | Priority | Requirement / acceptance criteria |
| --- | --- | --- |
| QR-01 | P0 | Use a stable public route such as `/memorial/:publicSlug`; the QR code must contain only this link, not private records or credentials. |
| QR-02 | P0 | The mobile page must remain usable without kiosk-specific navigation. Revoked or unpublished memorial links must no longer expose content. |
| ADM-01 | P1 | Provide a basic custodian dashboard for creating or editing memorial profiles and life archive entries. |
| ADM-02 | P1 | Allow custodians to change visibility, enable or disable AI where authorised, and generate or revoke a public QR link. |
| ADM-03 | P1 | Allow authorised deletion of a memorial or archive item, including removal from AI retrieval and associated public views. |
| ADM-04 | P2 | Allow living users to prepare their future legacy archive and set sharing or persona-simulation preferences in advance. |
| ADM-05 | P2 | Support scheduled release of pre-recorded letters or media, subject to recipient consent and custodian controls. |

P0 QR links may be generated from seeded configuration; the full editing dashboard is not required to demonstrate them. The backend must still check publication status before returning public content.

## 5. Data model (proposed)

Names and fields below are a shared starting point, not a final database schema.

| Entity | Suggested fields |
| --- | --- |
| `Memorial` | `id`, `publicSlug`, `name`, `birthDate`, `deathDate`, `portraitUrl`, `epitaph`, `bio`, `compartmentRef`, `publicationStatus`, `aiEnabled` |
| `ArchiveItem` | `id`, `memorialId`, `title`, `eventDate`, `datePrecision`, `category`, `description`, `mediaUrl`, `sourceLabel`, `visibility` |
| `RitualEvent` | `id`, `memorialId`, `type`, `createdAt`, `actorId` (optional), `idempotencyKey` |
| `MemoryContribution` | `id`, `memorialId`, `authorId`, `content`, `visibility`, `moderationStatus`, `createdAt` |
| `PersonaSource` | `id`, `memorialId`, `archiveItemId` (optional), `sourceType`, `content`, `visibility`, `authorisationStatus`, `aiUseAllowed` |
| `AccessGrant` | `id`, `memorialId`, `userId`, `role`, `status` |
| `ConsentRecord` | `id`, `memorialId`, `scope`, `status`, `recordedAt`, `evidenceRef` |

Relationships:

- One memorial has many archive items, ritual events, contributions and persona sources.
- A memorial has zero or more access grants and consent records.
- AI source permissions are separate from permission to display material publicly.
- Dates may be incomplete or approximate; do not invent exact dates.
- P0 can use seeded records; tables for P1/P2 features can be deferred.

## 6. Technical design (proposed, pending team agreement)

```mermaid
flowchart LR
    K[Kiosk web UI] --> API[Application backend]
    M[Mobile QR memorial UI] --> API
    A[Custodian UI - P1] --> API
    API --> DB[(Memorial database)]
    API --> MEDIA[Media storage]
    API --> R[Permission-filtered source retrieval]
    R --> DB
    R --> LLM[LLM provider]
    LLM --> API
```

| Layer | Suggested approach |
| --- | --- |
| Frontend | React / Next.js with TypeScript; responsive layout and accessible components |
| Backend | Next.js route handlers or a separate Node.js / Python API; choose one approach |
| Persistence | SQLite for a local demo, or Supabase/PostgreSQL for a shared deployment |
| Media | Local fictional assets for MVP; object storage if required |
| AI | Server-side LLM API with filtered source retrieval; provider selected by team |
| QR | Generate a QR code from the public memorial URL using a QR library |
| Deployment | Shared web deployment if possible; local fallback for the presentation |

These choices are recommendations, not hard requirements. Avoid building multiple backend implementations or introducing a vector database unless the dataset justifies it.

### 6.1 Proposed API contract

Agree on the contract before frontend/backend implementation. JSON keys use camelCase; timestamps use ISO 8601. All endpoints enforce the relevant permissions. Administrative and authorised-visitor operations require server-validated identity when deployed.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/memorials?q=...` | Search permitted memorial summaries |
| `GET` | `/api/memorials/:publicSlug` | Return the memorial profile and allowed feature flags |
| `GET` | `/api/memorials/:publicSlug/archive` | Return permitted timeline and legacy items |
| `POST` | `/api/memorials/:publicSlug/rituals` | Record a ritual event |
| `POST` | `/api/memorials/:publicSlug/chat` | Generate an authorised, source-grounded AI reply |
| `POST` | `/api/memorials/:publicSlug/contributions` | Submit a memory (P1) |
| `PATCH` | `/api/admin/memorials/:id` | Update memorial configuration (P1) |

Example ritual request:

```json
{
  "type": "incense",
  "idempotencyKey": "client-generated-unique-key"
}
```

Example chat request and response (fictional data):

```json
{
  "message": "What did you enjoy doing on Sundays?"
}
```

```json
{
  "reply": "The archive describes Sunday mornings spent gardening. Beyond that, there is not enough recorded information to say more.",
  "sources": [
    { "archiveItemId": "archive-001", "title": "Sunday mornings" }
  ],
  "isSynthetic": true
}
```

Return consistent error responses, e.g. `{ "error": { "code": "AI_DISABLED", "message": "The memory companion is unavailable." } }`. Use appropriate HTTP statuses (400, 401, 403, 404, 429 or 503). Do not expose internal exceptions, credentials or private source text in errors.

## 7. Non-functional requirements

| ID | Area | Requirement |
| --- | --- | --- |
| NFR-01 | Usability | A first-time visitor can reach a memorial and perform a ritual without instructions. Provide a clear home/back action. |
| NFR-02 | Accessibility | Use semantic controls, readable contrast, keyboard navigation, text alternatives and reduced-motion support. Avoid audio autoplay. |
| NFR-03 | Responsive design | Support a desktop/tablet kiosk layout and a mobile QR layout without horizontal scrolling or inaccessible actions. |
| NFR-04 | Performance | Target under 2 seconds for seeded directory/profile interactions in the demo environment. Show loading states for AI responses and provide a retry or graceful failure. |
| NFR-05 | Security | Store secrets in environment variables; validate inputs, enforce access control server-side, rate-limit AI endpoints, escape user content, and avoid exposing private data in logs or responses. |
| NFR-06 | Reliability | Rituals persist across refresh; duplicate submissions are handled; missing media and AI outages do not crash unrelated features. |
| NFR-07 | Maintainability | Shared types or documented API contracts; reproducible setup; version-controlled migrations/seed data where applicable. |
| NFR-08 | Privacy | Use synthetic demo data, data minimisation and explicit sharing controls. No private messages or real third-party records in the repository. |
| NFR-09 | Kiosk privacy | Provide an End Visit/reset action that clears local chat and visitor session state; avoid showing the previous visitor's messages on a shared terminal. |

Performance figures are proposed targets, not verified measurements or service guarantees.

## 8. Design direction

- **Mood:** quiet, contemplative, human and futuristic rather than macabre or commercial.
- **Visual language:** restrained colours, generous spacing, soft illumination, and archival imagery. Exact branding is open for discussion.
- **Ritual experience:** subtle animations such as incense smoke, candlelight and flowers. Provide static alternatives for reduced motion.
- **Archive experience:** chronological storytelling, clear captions and attribution, and a distinction between documented and contributed memories.
- **AI experience:** visually distinguish AI-generated responses from authentic recorded words. The companion must be optional and easily closed.
- **Kiosk:** large interaction targets and a prominent return/reset button. No real physical dispensing or storage controls.

## 9. MVP acceptance test and demo script

Seed at least two fictional memorials, each with a unique ID, compartment reference, public URL, portrait/placeholder and several dated archive items. Enable AI for one using fictional authorised sources, disable it for the other, and include a restricted archive item to test privacy.

| Test | Pass condition |
| --- | --- |
| T01 — Directory | Search by name and ID, select the intended memorial, and display the correct profile. An unknown query has a useful empty state. |
| T02 — Ritual | Light incense and offer flowers or a candle. Refresh and verify that each event is persisted once. |
| T03 — Archive | Open the timeline, inspect a memory and view a contribution/achievement. Missing media is handled. |
| T04 — QR | Scan a real generated QR code from a second device and open the corresponding public memorial page. Test an unpublished or revoked link. |
| T05 — Grounded AI | Ask a question answered by the permitted source archive. The reply identifies a valid source and is labelled synthetic. |
| T06 — Unknown memory | Ask about an undocumented event. The AI acknowledges missing evidence rather than fabricating a recollection. |
| T07 — AI permissions | Open the AI-disabled memorial and attempt direct API access. No AI response is generated. Restricted sources must not appear in unauthorised replies. |
| T08 — Public privacy | Try direct public API requests for restricted archive items and private compartment information. Verify that restricted content is not returned. |
| T09 — Failure handling | Simulate an AI service failure. Display a useful error or clearly labelled fallback while rituals and archive remain usable. |
| T10 — Shared kiosk | End a visit and open a different memorial. No previous visitor's chat or private session data remains visible. |

MVP is ready when the P0 requirements and associated tests pass, or any incomplete P0 item is explicitly identified in the demo and README. A scripted chat fallback must not be presented as a working AI backend.

## 10. Team collaboration

Suggested workstreams; combine or split depending on team size. No individual owners are assigned yet.

| Workstream | Deliverables | Dependencies |
| --- | --- | --- |
| A — Frontend & navigation | Kiosk landing, directory, personal memorial, responsive layout | Profile/search API or mock fixtures |
| B — Rituals & interaction | Incense, flowers/candle, persistence integration, feedback states | Memorial ID, ritual API |
| C — Archive & QR | Timeline, legacy views, QR generation and public mobile page | Archive API, public route |
| D — AI integration | Source retrieval, prompt design, chat API, AI UI/disclosure and safety tests | Persona sources, memorial permissions |
| E — Backend & integration | Data model, seed fixtures, endpoints, access checks, deployment and end-to-end tests | Shared API contract |

### 10.1 Implementation order

1. Agree on MVP scope, stack, public URL scheme and shared data/API contract.
2. Create the repository skeleton and seed fictional memorials.
3. Implement frontend screens and backend endpoints in parallel using shared fixtures.
4. Integrate ritual persistence, archive views and QR navigation.
5. Integrate AI retrieval, permissions and chat failure handling.
6. Run acceptance tests and rehearse the complete demo; only then add P1 features.

### 10.2 GitHub workflow

- Protect `main` where practical; merge through pull requests.
- Create one issue per feature or small group of related requirements. Reference IDs such as `RIT-01` in issues and pull requests.
- Suggested labels: `P0`, `P1`, `P2`, `frontend`, `backend`, `ai`, `design`, `bug`.
- Use branches such as `feat/digital-incense`, `feat/life-archive`, `feat/ai-companion` and `fix/qr-visibility`.
- Every PR should describe the change, requirement IDs, testing performed and any remaining limitations. Include screenshots for visual changes where useful.
- Keep `.env` files, API keys, private records and generated dependency folders out of Git. Commit `.env.example` with placeholder values only.
- Keep `README.md` updated with setup instructions, seed-data commands and the demo route. Update this requirements document when the team agrees to scope changes.

### 10.3 Definition of done

A feature is complete when its acceptance criteria are met, it is integrated with the agreed API (or explicitly labelled as a mock), relevant loading/error/permission states are handled, and it can be reproduced by another teammate from the repository instructions. No secrets or unauthorised data may be introduced.

## 11. Ethical and privacy boundaries

A memorial is not merely a personal dataset. It can contain intimate information about the deceased, relatives and living third parties. The project must distinguish factual records, subjective memories, and synthetic AI responses.

For this MVP, use only fictional people and project-created content. Before any real-world pilot, establish a consent and governance process covering prior permission for AI persona simulation, authority to manage records after death, third-party privacy, source provenance, access revocation, deletion, retention and any external AI provider's data handling. Family access alone must not be treated as permission to publish or simulate a person.

The AI companion is designed to support remembrance, not replace relationships with living people or become a substitute for grief support. Its outputs must never be represented as genuine posthumous communications.

## 12. Open decisions

- [ ] Final product name, logo and visual identity.
- [ ] Frontend/backend stack and hosting provider.
- [ ] Whether real authentication is in the hackathon scope or the private experience will remain a local simulated demo.
- [ ] AI provider, source retrieval method, cost limits and fallback approach.
- [ ] Whether public rituals are anonymous by default or limited to invited visitors.
- [ ] Exact contents of the public QR archive versus the private family memorial.
- [ ] Workstream owners, milestone dates and P1 stretch goals.
- [ ] Fictional demo personas, archive assets and agreed consent simulation.

---

*This document describes a proposed future memorial service and its software prototype. The physical facility, production security, legal compliance and long-term preservation are outside the validated MVP scope.*
