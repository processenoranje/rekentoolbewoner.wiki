# Security & Risks

Deze pagina is bedoeld als **beslisbaar risiceregister**: risico → impact → maatregel → prioriteit.

## Risicoregister (top)

| Risico | Impact | Maatregel | Prioriteit |
|---|---|---|---|
| CSRF ontbreekt op admin POST-acties | Ongewenste deletes of user/role wijzigingen | CSRF tokens in `/admin/data.php` en `/admin/users.php` + server-side check | Hoog |
| Geen rate limiting op `/submit.php` | Misbruik/spam → DB groei en vervuiling | Webserver throttling + (optioneel) honeypot/captcha | Hoog |
| Logging vooral via `error_log()` | Beperkte audit trail | Audit logging per actie (export/delete/content/user) | Middel |
| Foutmeldingen soms te informatief | Info leak | Generieke errors naar client, details alleen in logs | Middel |

## Bestaande maatregelen
- RBAC: rollen `admin/editor/viewer` (permissies in `/app/Auth.php`)
- SQL injection mitigatie via prepared statements
- XSS mitigatie via sanitatie/validatie in `/app/ContentManager.php`

## Security issues melden
Gebruik GitHub Issues **zonder secrets**. Als iets security-gevoelig is, volg intern afgesproken meldroute.
