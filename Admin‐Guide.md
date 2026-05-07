# Admin Guide

Deze pagina is taakgericht: **wat moet je doen en waar klik je?**

> Tip: als iets niet werkt zoals hieronder beschreven, maak een Issue met het pad (bv. `/admin/data.php`).

---

## 1) Inloggen (`/login.php`)

1. Open `/login.php`
2. Log in met je beheerdersaccount
3. Na login ga je door naar de admin navigatie.

**Veelvoorkomende fout**: account locked (na 5 mislukte pogingen) of disabled.
Zie: [Runbooks](./Runbooks.md).

---

## 2) Content aanpassen (`/admin/content.php`)

### Doel
Dynamische HTML-content beheren (teksten, labels, tabellen) die op de frontend wordt geladen via `/api/content.php`.

### Wie mag dit?
In de praktijk: **admin**.

### Stappen
1. Open `/admin/content.php`
2. Kies/vul `section_key`
3. Plak/typ de HTML (niet bekend met HTML? Wijzig dan alleen de tekst tussen >< of links tussen '' of "")
4. Opslaan → preview controleren
5. Ververs `/rekentoolbewoner.html`

### Let op
- Content wordt gecachet in `/cache`.
- Opslaan invalideert cache per key, maar bij “oude tekst” → hard refresh of cache legen.
- Scripts/iframe/form-achtige tags worden geweigerd door sanitatie.

---

## 3) Data bekijken & exporteren (`/admin/data.php`)

### Doel
Inzendingen beheren (`household_data`): zoeken, sorteren, pagineren, exporteren, (admin) verwijderen.

### Wie mag dit?
- View: `viewer`, `editor`, `admin`
- Export: `editor`, `admin`
- Delete: `admin`

### Zoeken & sorteren (UI)
- Zoek op **postcode** of **huisnummer**
- Klik op kolomheaders om te sorteren (↑↓)
- Paginering: 25 per pagina

### CSV export (Excel)
- Delimiter: `;` (puntkomma)
- Encoding: UTF-8 met BOM

### Let op
- Delete is permanent (maak eerst export).

---

## 4) Gebruikers beheren (`/admin/users.php`)

### Doel
Accounts aanmaken, rollen wijzigen, accounts (de)activeren, wachtwoord resetten.

### Wie mag dit?
Alleen **admin**.

### Rollen
- `viewer`: alleen kijken
- `editor`: kijken + export
- `admin`: alles

### Let op
- Je kunt jezelf niet verwijderen.

---

## Permissies: waar gaan ze fout?

- “Access denied” op `/admin/users.php` → rol mist `manage_users`
- Export knop ontbreekt → rol is `viewer`
- Data pagina niet bereikbaar → sessie verlopen of rol mist `view_data`

Zie ook: [Runbooks](./Runbooks.md).
