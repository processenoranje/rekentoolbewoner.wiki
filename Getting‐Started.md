# Getting Started

## Samenvatting (1-pager)

De Rekentool Bewoner is een webapplicatie waarbij **berekeningen client-side** gebeuren in `/js/bewonertool.js` en inzendingen **asynchroon** worden opgeslagen via `POST /submit.php`.
Beheer gebeurt via `/admin/*` en dynamische tekstblokken worden geladen via `/api/content.php` (HTML uit database).

### Belangrijkste afhankelijkheden
- PHP 8.x aanbevolen + PDO (MySQL/MariaDB) + DOMDocument.
- Database schema importeren vanuit `/bewoner.sql`.
- Map `/cache` moet schrijfbaar zijn (content caching).

### Niet-onderhandelbare modelconstraint
- **2026 gelijktijdigheid = 70%** voor zonnepaneel-eigenaren. Dit is modeltechnisch vastgesteld (acceptabele schatting) en **mag niet wijzigen** binnen deze tool.

---

## Waar vind ik wat?

### Bewoners-frontend
- `/rekentoolbewoner.html` — formulier + resultaatweergave
- `/js/bewonertool.js` — rekenmotor (pipeline via `updateAll()`)
- `/js/includehtml.js` — header/footer includes

### Opslagketen
- `/submit.php` → `/app/FormHandler.php` → `/app/Database.php` → tabel `household_data`

### Admin
- `/login.php` — admin login
- `/admin/content.php` — contentbeheer (HTML secties)
- `/admin/data.php` — data bekijken/exporteren/verwijderen
- `/admin/users.php` — accounts/rollen beheren

---

## Rollen (RBAC)

| Rol | Mag | Gebruik |
|---|---|---|
| `admin` | alles | systeembeheer, content+users+delete |
| `editor` | view + export | collega’s die export nodig hebben |
| `viewer` | view-only | meekijken / read-only |

> Zie [Admin-Guide](./Admin-Guide.md) voor acties per pagina.

---

## Waar meld ik issues?

Gebruik GitHub Issues. Start met de templates (Bug/Feature/Question) en voeg altijd het betrokken pad toe.
