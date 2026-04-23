# Deploy & Config

## Vereisten
- PHP 8.x aanbevolen
- Extensies: PDO, PDO_MYSQL, DOM
- MariaDB/MySQL
- `/cache` schrijfbaar

---

## Config bestanden (htdocs)

### `/config/database.php`
Moet een array returnen met:
- host
- port
- database
- username
- password
- charset

Voorbeeld:
```php
return [
  'host' => '...',
  'port' => 3306,
  'database' => 'bewoner',
  'username' => '...',
  'password' => '...',
  'charset' => 'utf8mb4',
];
```

### `/config/mail.php`
Bevat minimaal afzendergegevens (bv. `from_name`, `from_email`).
Let op: mailen staat in `/app/FormHandler.php` momenteel uit.

### `/config/config.php`
Wordt geladen door `/submit.php` maar is in huidige implementatie niet gebruikt.

---

## Database installatie
1. Maak database aan (standaardnaam: `bewoner`)
2. Importeer `/bewoner.sql`
3. Verifieer tabellen: `admin_users`, `household_data`, `page_content`

---

## Rechten
- `/cache` moet schrijfbaar zijn door webserver user
- `/config` mag niet publiek toegankelijk zijn (webserver regels / scheiding)

---

## Logging
De applicatie gebruikt `error_log()`. Waar logs terecht komen hangt af van de serverconfiguratie.

> Tip: bij issues altijd vermelden welke logregel(s) je ziet (zonder secrets).
