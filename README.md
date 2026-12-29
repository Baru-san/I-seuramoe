# I-Seuramoe

A Laravel geospatial survey dashboard for importing GeoJSON survey data and exploring
sample locations on an interactive map. It links three survey layers — social/field
metadata, land/soil observations, and fruit/commodity observations — so that clicking a
sample on the map shows its related records.

The map defaults to Aceh, Indonesia, and uses Leaflet with OpenStreetMap and Google tile
layers.

## Features

- Registration and login with Laravel Breeze; admin access is controlled by `users.role = 1`.
- Admin GeoJSON/JSON upload for three layer types: **Sosial**, **Tanah**, and **Buah**.
- Upload validation and duplicate checks for the social and land layers before records are saved.
- Interactive Leaflet map with base-layer switching, sample search, and popups linked to a
  detail page.
- Detail page showing sample location fields (village/district/regency) alongside linked
  soil and fruit attributes.
- Admin area with DataTables list/edit views and user management.
- Role-protected upload and management routes.

## Tech stack

- PHP 8.1+ and Laravel 10
- Blade, Tailwind CSS, Alpine.js, Vite
- MySQL (configured through Laravel's database settings)
- Leaflet 1.9 + `leaflet-search`
- `yajra/laravel-datatables-oracle` for admin tables
- Laravel Breeze authentication

## Getting started

Requirements: PHP 8.1+, Composer, Node.js/npm, and MySQL.

```bash
git clone https://github.com/Baru-san/I-seuramoe.git
cd I-seuramoe
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database, update `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` in `.env`,
then run:

```bash
php artisan migrate
npm run build
php artisan serve
```

Open <http://localhost:8000>.

### Make an admin account

New registrations get `role = 0`. Register a normal account at `/register`, then promote it
from Tinker:

```bash
php artisan tinker --execute="\App\Models\User::where('email', 'you@example.com')->update(['role' => 1]);"
```

After logging in as an admin, use **Upload** (`/upload`) to import data and **Map** (`/map`)
to browse it.

### Importing data

The upload form accepts `.json` or `.geojson` files and a layer type:

- **Sosial** and **Tanah** expect a GeoJSON `FeatureCollection` with `features`.
- **Buah** expects the JSON array/collection in the shape used by the survey exports.

The repository does not ship a survey dataset or seeder. The map and detail pages need data
imported (or inserted into the `sosials`, `tanahs`, and `buahs` tables) before they can show
samples.

## Project layout

```text
app/Http/Controllers/   Map, Upload, Admin, and auth controllers
app/Models/             Sosials, Tanahs, Buahs, User
resources/views/        landing, map, admin, and auth Blade views
database/migrations/    users and the three survey tables
public/images/          landing background asset
routes/web.php          public map, upload, and admin routes
```

## Routes worth knowing

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | guest | Landing page |
| `/map` | authenticated | Survey map |
| `/map-detail/{slug}` | authenticated | Sample detail and linked soil/fruit records |
| `/upload` | admin | Import GeoJSON/JSON |
| `/admin/ubah-data` | admin | Data management list |
| `/manage-data` | admin | Admin dashboard |

## Notes

- Leaflet and map tiles load from external CDNs, so the map needs internet access.
- Admin uploads and edit forms are the main data-maintenance tools; there is no bundled
  sample dataset to initialize the app.
