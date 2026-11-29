# E-commerce Store with Visual Product Search

A full-stack storefront where shoppers can browse a product catalog, search by name, manage a cart, and pay through Stripe Checkout. Shoppers who have a reference photo can upload it to find the closest visual match in the catalog.

## Features

- **Accounts and authentication** — register and sign in with JWT-based authentication.
- **Product catalog** — browse paginated listings, search by text, and view product details. The REST API also supports creating, updating, and deleting products.
- **Shopping cart and checkout** — add or remove items, change quantities, and open a hosted Stripe Checkout session.
- **Visual search** — upload an image to find the closest indexed product photo.

## Architecture

| Component | Technology | Responsibility |
| --- | --- | --- |
| [Frontend](frontend/) | React, React Router, Tailwind CSS, Axios | Storefront, cart, checkout, and image upload |
| [Backend](backend/) | Java 17, Spring Boot, Spring Security, Spring Data JPA | REST API, JWT authentication, catalog, cart, and Stripe Checkout sessions |
| Database | PostgreSQL | User accounts, products, and cart items |
| [Image search](ml_backend/) | Python 3.11, Flask, PyTorch, ResNet18, FAISS | Image embeddings and nearest-neighbor lookup |

For visual search, React sends the uploaded image to Flask. A pretrained ResNet18 extracts an embedding, then FAISS finds the nearest indexed image by L2 distance. Flask returns its filename, which React sends to Spring Boot to look up the corresponding catalog product.

## Run locally

Install Java 17, Node.js with npm, and Docker Compose. Use PowerShell for the commands below. Run each section from the repository root in a separate terminal where needed.

### 1. Start PostgreSQL and the Spring Boot API

Create a `.env.docker` file in the repository root and replace the example values. Use a JWT secret of at least 32 bytes and a Stripe test-mode secret key.

```dotenv
DB_USERNAME=store
DB_PASSWORD=replace-with-local-password
SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/ecommerce_db
SPRING_DATASOURCE_USERNAME=store
SPRING_DATASOURCE_PASSWORD=replace-with-local-password
SPRING_JPA_HIBERNATE_DDL_AUTO=update
JWT_SECRET=replace-with-a-secret-at-least-32-bytes-long
JWT_EXPIRATION=3600000
STRIPE_SECRET_KEY=sk_test_replace_me
```

Keep the PostgreSQL and Spring datasource credentials in sync. Keep this file out of version control.

```powershell
Set-Location backend
.\mvnw.cmd -DskipTests package
Set-Location ..
docker compose --env-file .env.docker up --build -d db backend
```

The backend Dockerfile uses the JAR built by Maven. The API listens on `http://localhost:8082`. If it starts before PostgreSQL is ready, run `docker compose --env-file .env.docker up -d backend` again once the database is up.

### 2. Start the React frontend

Create `frontend/.env.development.local` with these values.

```dotenv
REACT_APP_API_URL=http://localhost:8082
REACT_APP_SPRING_API_URL=http://localhost:8082
REACT_APP_PYTHON_API_URL=http://localhost:5000
```

```powershell
Set-Location frontend
npm ci
npm start
```

Open `http://localhost:3000`, then register and sign in. React reads these variables at startup for development and at build time for Docker or production builds.

For local Stripe return pages, set the checkout request's `successUrl` and `cancelUrl` in [CheckOut.jsx](frontend/src/pages/CheckOut.jsx) to `http://localhost:3000/success` and `http://localhost:3000/cancel`. The current values point to the hosted frontend.

### 3. Start the visual search service

Install Python 3.11 and run the following from the repository root in a new terminal.

```powershell
Set-Location ml_backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirement.txt
.\.venv\Scripts\python.exe bulid_index.py
.\.venv\Scripts\python.exe app.py
```

The index builder reads photos in `ml_backend/static/` and writes the index and filename mapping to `ml_backend/embeddings/`. The first run downloads the pretrained model weights. Flask listens on `http://localhost:5000`. Rebuild the index and restart Flask after changing the indexed photos.

### 4. Add and try a catalog product

With a fresh database, sign in and use the JWT as a bearer token to send a `POST /api/v1/products` request to Spring Boot. For example, use this JSON body.

```json
{
  "name": "White Nike Shoe",
  "description": "Sample product for visual search",
  "price": 79.99,
  "imageUrl": "/assets/nike_shoe_white.webp",
  "category": "Shoes",
  "quantity": 10
}
```

The `imageUrl` must contain the indexed image filename for the visual match to resolve to a product. Open the storefront to try text search, or upload `ml_backend/static/nike_shoe_white.webp` on the Image Search page.

## API overview

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/auth/register` and `POST /api/v1/auth/login` | Register and sign in |
| `GET /api/v1/products` and `GET /api/v1/products/{id}` | List and view products |
| `GET /api/v1/products?page=0&size=10&search=shoe` | Search the catalog by text |
| `/api/v1/cart` | Manage the signed-in user's cart |
| `POST /api/v1/stripe/create-checkout-session` | Create a Stripe Checkout session |
| `POST /api/v1/search-image` (Flask) | Upload a photo as multipart form data under the `image` field |
| `POST /api/v1/products/search-by-image` (Spring Boot) | Resolve the matched image filename to a product |

Spring Boot endpoints other than registration and login require an `Authorization: Bearer <token>` header.

## Deployment

The [GitHub Actions workflows](.github/workflows/) define separate deployment jobs for the React frontend on Amazon S3 and the Spring Boot backend on Amazon EC2. [Docker Compose](docker-compose.yml) defines the frontend, backend, and PostgreSQL services. Run the image search service separately.
