# Appendix

## Bestandenoverzicht (htdocs)

### Frontend
- `/rekentoolbewoner.html`
- `/js/bewonertool.js`
- `/js/includehtml.js`

### Backend
- `/app/bootstrap.php`
- `/app/Auth.php`
- `/app/Database.php`
- `/app/FormHandler.php`
- `/app/ContentManager.php`

### Admin
- `/login.php`
- `/logout.php`
- `/admin/content.php`
- `/admin/data.php`
- `/admin/users.php`

### API
- `/api/content.php`

## CSV format (export)
- delimiter: `;`
- encoding: UTF-8 met BOM
- filename: `household_data_YYYY-MM-DD_HH-mm-ss.csv`

## Queries (handig)
```sql
-- laatste 10 inzendingen
SELECT * FROM household_data ORDER BY submitted_at DESC LIMIT 10;

-- locked accounts
SELECT * FROM admin_users WHERE locked_until > NOW();
```
