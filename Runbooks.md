# Runbooks

Runbooks zijn korte procedures voor **beheerhandelingen** en **incidenten**.

> Als je een runbook hebt gevolgd en het probleem blijft: maak een Issue en vermeld welke stappen je hebt uitgevoerd.

---

## A) Basis handelingen

### RB-OPS-01 — Nieuw account aanmaken (`/admin/users.php`)
**Rol:** admin

1. Log in via `/login.php`
2. Open `/admin/users.php`
3. Add New User
4. Vul username + wachtwoord (+ optioneel naam/email)
5. Kies rol (viewer/editor/admin)
6. Opslaan
7. Test login

**Tip:** begin met `viewer`, verhoog alleen als nodig.

---

### RB-OPS-02 — Account deactiveren/reactiveren (`/admin/users.php`)
**Rol:** admin

1. Open `/admin/users.php`
2. Zoek gebruiker
3. Toggle active status
4. Test: login wel/niet mogelijk

---

### RB-OPS-03 — Rol wijzigen (`/admin/users.php`)
**Rol:** admin

1. Open `/admin/users.php`
2. Change Role
3. Kies rol
4. Opslaan
5. Verifieer: exportknop wel/niet zichtbaar in `/admin/data.php`

---

### RB-OPS-04 — CSV export maken (`/admin/data.php`)
**Rol:** editor of admin

1. Open `/admin/data.php`
2. Klik Export naar CSV
3. Open in Excel (delimiter `;`, UTF-8 BOM)

---

### RB-OPS-05 — Content aanpassen + cache (`/admin/content.php`)
**Rol:** admin

1. Open `/admin/content.php`
2. Pas content aan
3. Opslaan
4. Refresh `/rekentoolbewoner.html`

**Let op:** cache (`/cache`) kan oude content tonen → hard refresh / cache legen.

---

### RB-OPS-06 — Entry verwijderen (permanent) (`/admin/data.php`)
**Rol:** admin

1. Maak eerst export (RB-OPS-04)
2. Zoek entry
3. Delete → bevestigen
4. Verifieer dat entry weg is

---

## B) Incidenten

### RB-INC-01 — Resultaat zichtbaar, maar geen opslag
**Symptoom:** UI toont resultaat, geen record in `/admin/data.php`

1. Controleer dat “Verstuur” gebruikt is (frontend verstuurt POST asynchroon)
2. Controleer bereikbaarheid `/submit.php`
3. Controleer `/config/database.php`
4. Controleer tabel `household_data` (import `/bewoner.sql`)

---

### RB-INC-02 — Access denied in admin
1. Check: sessie verlopen → opnieuw inloggen
2. Check rol in `/admin/users.php`
3. Check permissies (`viewer/editor/admin`)

---

### RB-INC-03 — Content wijzigt niet
1. Check `section_key`
2. Check actief/inactief
3. Cache: hard refresh
4. Indien nodig: cache legen in `/cache`

---

### RB-INC-04 — CSV “raar” in Excel
1. Importeer met delimiter `;`
2. Zorg voor UTF-8 (BOM zit al in export)
3. Sla op als `.xlsx`

---

### RB-INC-05 — Login locked/disabled
- Locked: wacht lockout af (15 min) of admin reset
- Disabled: admin zet `active=1`

---

### RB-INC-06 — Database groeit snel (spam op `/submit.php`)
1. Bevestig groei in `/admin/data.php`
2. Zet tijdelijke rate limiting op webserver (IP throttling)
3. Overweeg honeypot/captcha
4. Exporteer en ruim op (beleid)
