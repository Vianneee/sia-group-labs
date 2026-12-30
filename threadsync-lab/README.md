# ThreadSync: Hybrid Cloud Apparel Retail System

SIA 101 laboratory activity (System Integration and Architecture 1).

ThreadSync connects a cloud online store with an on-premises point of sale (POS). A sync engine keeps products, stock and sales consistent between the two, and the POS keeps selling when the internet is down.

- **Live store:** https://online-store-sepia-zeta.vercel.app
- **Cloud API:** https://cloud-api-7n93.onrender.com/api/products (the first request may take about 50 seconds)
- **Documentation:** [THREADSYNC-LAB.pdf](../SIA-GROUP-LABORATORY/THREADSYNC-LAB.pdf)

## Architecture

```
Online Store (Vercel) --> Cloud API (Render) --> Neon PostgreSQL
                              |       |
                              |       +--> Cloudinary (images)
                     sync down|  ^ sync up
                       (60 s) v  | (30 s)
Local POS (React) ------> Local API (Express) --> PostgreSQL 15 (Docker)
```

## Folders

| Folder | Contents |
|---|---|
| `online-store` | React (Vite) store with admin panel |
| `local-pos` | React (Vite) point of sale |
| `cloud-api` | Express API for the cloud database and image uploads |
| `local-api` | Express API for the POS and the sync engine |
| `threadsync-infrastructure` | Docker Compose file and local database script |

## Features added for the student tasks

- Product categories, search and category filter
- Manage Categories window
- Stock adjustment that refuses negative stock
- Product deletion, blocked for products that have orders
- New header design, card hover effect and ID badges
- Sync audit log, viewable from the POS

## Running locally

Requirements: Node.js, Docker Desktop, and accounts with Neon and Cloudinary.

1. Start the local database and load its tables (PowerShell, inside `threadsync-infrastructure`):
   ```powershell
   docker-compose up -d
   docker cp init-local.sql local-pos-db:/tmp/init-local.sql
   docker exec local-pos-db psql -U admin -d threadsync_local -f /tmp/init-local.sql
   docker exec local-pos-db psql -U admin -d threadsync_local -c "CREATE TABLE sync_log (id SERIAL PRIMARY KEY, event_type VARCHAR(50), details TEXT, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);"
   ```
2. Create a `.env` file in each app folder (never commit these):

   | Folder | Variables |
   |---|---|
   | `cloud-api` | `DATABASE_URL`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
   | `local-api` | `DATABASE_URL`, `CLOUD_URL` |
   | `online-store` | `VITE_API_URL` (cloud API address) |
   | `local-pos` | `VITE_API_URL=http://localhost:3005` |

3. Run `npm install` in each app folder.
4. Start the APIs with `node index.js` and the React apps with `npm run dev`.

## Notes

- After running the cloud seed script, reset the ID counters, or adding a product fails with a duplicate key error:
  ```sql
  SELECT setval('products_id_seq', (SELECT MAX(id) FROM products));
  SELECT setval('categories_id_seq', (SELECT MAX(id) FROM categories));
  ```
- The local API also syncs categories, so new categories do not break the product sync.

- [ThreadSync Hybrid Cloud Lab](threadsync-lab/)
