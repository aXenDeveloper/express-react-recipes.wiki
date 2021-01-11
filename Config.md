- [Backend](#backend)
- [Frontend](#frontend)
  - [Title website](#title-website)
  - [Backend API URL](#backend-api-url)

## Backend
Go to backend -> ``.env_template`` and rename file to ``.env``.

In the ``.env`` file, complete the data that will configure the backend:
- **DB_CONNECT** - Connection string **MongoDB**  
  For example: ``mongodb+srv://admin123:<password>@cluster0.gwvpr.mongodb.net/<dbname>?retryWrites=true&w=majority``
- **CSRF_TOKEN** - Secret CSRF key. The key must be **unique** to your site!
- **PORT** - _(Optional)_ Server operation port.  
  Default: 8000

## Frontend
### Title website
1. Go to frontend -> ``config.tsx``,
2. Edit **title_page**,
3. Go to frontend -> public -> ``index.html``,
4. Edit **title** in head HTML  
  For example: ``<title>Recipes aXenDev</title>``

### Backend API URL
1. Go to frontend -> ``config.tsx``,
2. Edit **backend_url**  
  Default: ``http://localhost:8000``
