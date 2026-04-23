# Continuity (backups, herstel, ownership)

## Backups
De primaire state staat in de database (`bewoner`). Backups moeten minimaal bevatten:
- `household_data`
- `page_content`
- `admin_users`

## Restore (high-level)
1. Herstel webroot (htdocs) met dezelfde directorystructuur
2. Herstel database (restore) of importeer `/bewoner.sql`
3. Herstel `/config/*` secrets
4. Doorloop smoke tests (zie Change-Safely)

## RTO/RPO indicatie
- **RPO** = tijd sinds laatste succesvolle DB-backup
- **RTO** = tijd om webroot + DB + config te herstellen en smoke tests te doen

## Ownership
Leg intern vast wie owner is van:
- hosting
- database
- admin accounts
- backups
