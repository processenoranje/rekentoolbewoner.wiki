# Change Safely (wijzigen zonder breken)

## Kritieke contracten

| Contract | Waarom kritisch | Waar |
|---|---|---|
| DOM element-id’s zijn API | Hernoemen breekt berekeningen/UI | `/rekentoolbewoner.html`, `/js/bewonertool.js` |
| Volgorde `updateAll()` is API | Afhankelijkheden vereisen vaste volgorde | `/js/bewonertool.js` |
| 0.7-factor 2026 is modelconstraint | Niet wijzigbaar binnen tool | `/js/bewonertool.js` |
| Content via ContentManager | Sanitatie + cache = securitygrens | `/app/ContentManager.php`, `/admin/content.php` |

## Smoke tests na wijziging
1. Frontend rekenen: presets wisselen + zonnepanelen toggle
2. Custom input: verbruik/opwek/tarieven aanpassen → live update
3. Opslag: “Verstuur” → record in `/admin/data.php`
4. Admin login: `/login.php` → `/admin/data.php` en `/admin/users.php`
5. Content load: dynamische content via `/api/content.php`
6. Export: CSV openen in Excel (delimiter `;`)

## Wanneer eerst een issue?
- als je een contract wilt wijzigen
- als je een refactor wilt doen
- als je een security maatregel toevoegt
