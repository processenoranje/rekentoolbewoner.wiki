# Architecture & Design Choices

## Systeemkaart (htdocs)

- Frontend: `/rekentoolbewoner.html`
  - Rekenmotor: `/js/bewonertool.js`
  - Includes: `/js/includehtml.js`
  - Opslag (async): `POST /submit.php`
- Backend:
  - Bootstrap: `/app/bootstrap.php`
  - Opslag: `/submit.php` → `/app/FormHandler.php` → `/app/Database.php`
  - Content: `/api/content.php` → `/app/ContentManager.php` → `page_content` (+ `/cache`)
  - Admin: `/admin/content.php`, `/admin/data.php`, `/admin/users.php`

---

## Bewuste (non-conventionele) keuzes

### 1) DOM = state
De tool gebruikt DOM-velden als bron van waarheid (geen centrale state-store). Element-id’s zijn daarmee een **API-contract**.

### 2) Pipeline rekenen (updateAll)
`updateAll()` voert in vaste volgorde uit:
1. `gelijk*` (splitsing)
2. `inkoop*`, `tlk*`, `tlv*` (kosten/vergoedingen)
3. `totaal*`
4. `versch`

Elke stap is defensief (fouten per stap blokkeren niet de rest).

### 3) Berekenen ≠ opslaan
De frontend toont resultaat direct en verstuurt opslag asynchroon naar `/submit.php`. Dit houdt de tool bruikbaar als opslag tijdelijk faalt.

### 4) HTML-content uit database (mini-CMS)
Teksten/tabellen zijn HTML in `page_content`. Opslag loopt via `/app/ContentManager.php` met sanitatie/validatie en filesystem cache.

---

## Niet-onderhandelbare constraints

- **2026 gelijktijdigheid = 70%** (modeltechnisch vastgesteld; hardcoded by design).
- `updateAll()` volgorde is contract.
- Content moet via `ContentManager` (sanitatie + cache grens).

---

## Wanneer maak je een issue?

- Als je gedrag ziet dat afwijkt van bovenstaande contracts.
- Als je een refactor wilt voorstellen (eerst issue, dan PR).
