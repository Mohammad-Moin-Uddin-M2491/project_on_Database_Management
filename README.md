# Moin's Online Marketplace Management

A database management project for a multi-vendor e-commerce marketplace. It provides a browser interface for managing products, vendors, categories, customers, and orders. Its objective is to show how a relational database keeps catalog and order records connected, updates inventory when orders are created or deleted, and answers reporting questions from the same data.

## Implemented features

| Page | What you can do |
| --- | --- |
| `/products` | Create, edit, and delete products with a vendor, price, stock level, and multiple categories. Search names and descriptions, filter by vendor, category, or price range, and sort by price or creation date. |
| `/categories`, `/vendors`, `/customers` | List, create, edit, and delete category, vendor, and customer records. |
| `/orders` | Create multi-item orders for existing customers, choose an initial status, and view order totals and line counts. Delete an order to return its recorded quantities to inventory. The JSON API also exposes individual orders and status updates. |
| `/analytics` | View category counts, daily order totals, vendor catalog size, products with no order lines, and product sales by quantity. A ratings panel is present and has a known query error. |

## Architecture and database design

Node.js and Express 5 serve the EJS pages and JSON endpoints. The pages use browser JavaScript and `fetch` to call the same application's `/api` routes. Those route handlers issue SQL through a pooled, promise-based `mysql2` connection to MySQL. Tailwind CSS is loaded from a CDN, with additional styles in [public/styles.css](public/styles.css). dotenv loads local configuration, Morgan logs HTTP requests, and nodemon supports automatic restarts during development.

The diagram shows the eight InnoDB tables defined in [db/schema.sql](db/schema.sql).

```mermaid
erDiagram
    vendors ||--o{ products : supplies
    products ||--o{ product_categories : has
    categories ||--o{ product_categories : classifies
    customers ||--o{ orders : places
    orders ||--o{ order_items : contains
    products ||--o{ order_items : appears_in
    customers ||--o{ reviews : writes
    products ||--o{ reviews : receives
```

- **Catalog.** `product_categories` uses a composite primary key to prevent duplicate product-category assignments. The product list joins vendors and categories, combines category names with `GROUP_CONCAT`, and uses an `EXISTS` subquery for category filtering.
- **Orders.** The [order handler](src/routes/orders.js) creates the order and checks stock for each line within a transaction. It copies the current unit price to the order line and decrements stock. If a line fails before commit, the transaction rolls back the order, its lines, and the stock changes. The delete endpoint restores recorded quantities and removes the order in a separate transaction.
- **Totals and ratings.** Order totals are calculated as `SUM(quantity * price)` from stored order-line prices, so editing a product's current price does not change existing totals. The order list counts line items. The schema constrains review ratings to 1–5.

## Run locally

Use Node.js 22 with npm and a running MySQL server. Use a local database account with a non-empty password and permission to create the `ecommerce_marketplace` database and its tables, and to read and write its data. The browser needs internet access to load the Tailwind CDN script for full styling. The setup and workflow were checked on MariaDB 10.4.32, with the ratings issue described below.

1. From the repository root, install the dependencies pinned in the lockfile.

   ```sh
   npm ci
   ```

2. Create a `.env` file in the repository root. Replace the example user and password with your local database credentials. Adjust the host or port if your database uses different settings. Keep this file out of version control.

   ```dotenv
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_USER=your_mysql_user
   DB_PASSWORD=your_mysql_password
   DB_NAME=ecommerce_marketplace
   PORT=3000
   SEED_ON_START=false
   ```

3. Load the demo data once into a fresh database. The command creates the schema and inserts the sample records. The seed contains plain inserts, so running it again can leave duplicate records or fail on unique constraints.

   ```sh
   npm run seed
   ```

4. Start the application and open [the marketplace dashboard](http://localhost:3000/). Use `npm run dev` to restart automatically when source files change.

   ```sh
   npm start
   ```

5. Open [the database health endpoint](http://localhost:3000/api/health) and confirm that it returns `{"ok":true}`. For a quick functional check, filter products by **Electronics**, then create an order for an in-stock product. Compare its stock before and after creating and deleting the new order.

Startup creates the database if needed and applies the schema by default (`MIGRATE_ON_START=true`). The SQL scripts use the fixed database name `ecommerce_marketplace`. Keep `DB_NAME` set to that name for this setup. Startup seeding also defaults to enabled, so the example sets `SEED_ON_START=false` for subsequent launches. To explore an empty catalog instead, skip the seed command and leave startup schema creation enabled.

## Analytics and demo data

Each report has a JSON endpoint under `/api/analytics`. The examples use a freshly seeded database.

| Endpoint | Query and example result |
| --- | --- |
| `/top-categories` | Counts product assignments using a left join and `GROUP BY`. Electronics and Home each have two products, Books has one, and Fashion has zero. |
| `/sales-by-day` | Groups orders by creation date and sums their line totals. The three seeded orders total $913.88 across the reported dates. |
| `/vendors-with-many-products?n=1` | Uses a correlated count to find vendors with **more than** `n` products. Acme Corp and Globex each have two. With the dashboard's default threshold of two, the result is empty. |
| `/products-not-ordered` | Uses `NOT EXISTS` to find products with no order lines. The seeded results are Bluetooth Headphones and Novel: The Odyssey. |
| `/top-products` | Ranks products by units on order lines, then by line value. Soylent Drink ranks first by quantity with 10 units. |
| `/product-ratings` | The query uses `AVG` and `COUNT` to compute rating averages and review counts. Its `ORDER BY` clause places `DESC` before `IS NULL`, which returned a SQL syntax error on MariaDB 10.4.32 and left the dashboard's ratings panel empty. |

The dashboard's sales figures represent recorded order-line value across all statuses, including pending and cancelled orders. The `npm test` script is a placeholder, and the project has no automated test suite or published benchmarks.

## Repository guide

| Path | Contents |
| --- | --- |
| [package.json](package.json), [package-lock.json](package-lock.json) | Runtime and development dependencies, lockfile, and npm scripts. |
| [src/server.js](src/server.js) | Express entry point, middleware, page and API routing, and startup logic. |
| [src/db.js](src/db.js), [src/migrations.js](src/migrations.js) | Connection pooling, database creation, and schema and seed execution. |
| [src/routes/](src/routes/) | Resource endpoints, catalog filters, order transactions, and analytics queries. |
| [db/](db/) | InnoDB schema and seed SQL for the catalog, customer, order, and review records. |
| [scripts/seed.js](scripts/seed.js) | Command-line entry point for applying the schema and demo records. |
| [views/](views/), [public/](public/) | EJS pages, shared layout, browser JavaScript, and CSS. |

The repository also tracks `node_modules/`, which `npm ci` recreates from the lockfile.

The repository includes two conceptual design assets, an [entity–relationship diagram](ecommerce_marketplace_er%20%281%29.pdf) and [dbdiagram.io schema views](Untitled.pdf). They depict a shared user entity, shipping addresses, and a single category per product. The implemented SQL uses separate vendors and customers, a many-to-many category mapping, and no shipping-address table.

## Current scope and limitations

- The interface and API are intended for local demonstration. They omit authentication, role-based access, payment processing, and shipping-address management. Order status values (`pending`, `paid`, `shipped`, `cancelled`) are stored labels.
- Reviews exist in the schema and seed data. The application exposes their aggregates through Analytics and has no review submission or editing interface or API.
- Changing an order's status to `cancelled` only updates the status. Stock restoration is handled by the order-delete endpoint. SQL cascades can remove related order lines when a product, vendor, or customer is deleted, which can change historical totals.
- Order creation checks stock within a transaction, but concurrent orders can read the same stock before either decrements it. Product and category mapping changes also span multiple statements without a transaction.

## Authorship

**Mohammad Moin Uddin Moin** is the author recorded in the repository's Git history for the initial project code, SQL and design files, and subsequent interface branding changes.
