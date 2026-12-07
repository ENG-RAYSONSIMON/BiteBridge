# BiteBridge

**A food-ordering API that connects customers, restaurants and delivery riders, from placing an order to delivery.** Built with Node.js, Express, TypeScript, Prisma and PostgreSQL.

<!-- DEMO GIF: record a terminal or Postman run of the full order flow (register, order, accept, prepare, ready, assign, deliver), save it as docs/demo.gif, then replace this line with:
![BiteBridge order flow](docs/demo.gif)
-->

**Docker from day one:** one command starts PostgreSQL, applies the migrations, runs the API and opens Prisma Studio, and a separate Compose file runs the production build.

## How an order moves

```text
CUSTOMER places order        -> PENDING
RESTAURANT accepts           -> ACCEPTED
RESTAURANT starts cooking    -> PREPARING
RESTAURANT marks ready       -> READY_FOR_PICKUP
RIDER picks it up            -> OUT_FOR_DELIVERY
RIDER confirms delivery      -> DELIVERED
```

Each step can only be done by the right role, and only on the right order.

## Key features

- **Four roles:** `CUSTOMER`, `RESTAURANT`, `RIDER` and `ADMIN`, enforced by JWT authentication and role middleware.
- **Restaurants and menus:** a restaurant owner creates a restaurant and manages menu items. Customers only see items marked available.
- **Orders with business rules:** at least one item, all items from the same restaurant, and the total is calculated on the server from menu prices, not trusted from the client.
- **Ownership checks:** restaurants can only act on their own orders, and riders can only take ready orders that have no rider yet and deliver the ones assigned to them.
- **Database migrations** managed with Prisma, with a Docker setup that runs migrations before the API starts.

## Tech stack

| Layer | Tools |
| --- | --- |
| API | Node.js, Express 5, TypeScript |
| Database | PostgreSQL 16, Prisma 7 ORM and migrations |
| Auth | JWT, bcrypt, role-based access control |
| Docker | Multi-stage Dockerfile (development, build and slim production images on Node 22 Alpine) and Docker Compose files for development and production |

## Run it with Docker

You need Docker Desktop. Everything runs in containers, so you don't install Node or PostgreSQL.

| Container | What it runs |
| --- | --- |
| `db` | PostgreSQL 16 |
| `migrate` | Applies the Prisma migrations before the API starts |
| `app` | The Express API with hot reload |
| `studio` | Prisma Studio, to browse the data |

For production, `docker-compose.prod.yml` runs the production image and keeps PostgreSQL private, with only the API port published.

```bash
git clone https://github.com/ENG-RAYSONSIMON/BiteBridge.git
cd BiteBridge/backend
cp .env.example .env      # set the Postgres user, password and database, plus JWT_SECRET; keep PORT=3000
docker compose -f docker-compose.dev.yml up --build
```

This starts PostgreSQL, applies the migrations, then starts the API.

| URL | What |
| --- | --- |
| http://localhost:3000 | The API |
| http://localhost:5555 | Prisma Studio, to browse the data |

Check that it is running:

```bash
curl http://localhost:3000/
```

Then follow the step-by-step request examples in [`backend/README.md`](backend/README.md). They walk through the whole flow: register users, create a restaurant and a menu item, place an order, and deliver it.

## API at a glance

| Area | Endpoints |
| --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` |
| Restaurants | `GET /api/restaurants`, `POST /api/restaurants`, `GET /api/restaurants/me` |
| Menu | `GET /api/menu/restaurant/:restaurantId`, `POST /api/menu`, `GET /api/menu/my`, `DELETE /api/menu/:id` |
| Orders (customer) | `POST /api/orders`, `GET /api/orders/my` |
| Orders (restaurant) | `PATCH /api/orders/:id/accept`, `/prepare`, `/ready` |
| Orders (rider) | `GET /api/orders/available`, `PATCH /api/orders/:id/assign`, `/deliver` |

## Roadmap

- [ ] Automated tests for the order flow and role rules
- [ ] Admin approval for restaurant and rider accounts instead of self-selected roles
- [ ] Cancel orders (the `CANCELLED` status exists, but no endpoint uses it yet)
- [ ] Store money as integers or decimals, not floats
- [ ] Web or mobile client for customers, restaurants and riders
- [ ] Live order tracking
- [ ] Payments, for example mobile money
- [ ] Ratings and reviews
- [ ] CI pipeline and a live deployment
