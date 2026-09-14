# `src/app.tsx`

**Purpose:** Creates and configures the Hono application, registers middleware and API routes, starts the simulation, and serves the `/public` dir

## Declarations

- `AppEnv`: Empty Hono environment type reserved for application-level context variables.
- `app`: Hono application instance used to register middleware and HTTP endpoints.
- `totalReceived`: Running count of request-body bytes received by the server.
- `totalSent`: Running count of response-body bytes sent by the server.
- `mainSimulation`: Simulation instance that owns pets, environments, activities, and the simulation ticker.
- `itemList`: Request-derived list of `ItemModel` instances when creating an environment.

## Middleware and Handlers

- CORS middleware: Allows cross-origin requests with the configured HTTP methods and headers.
- Bandwidth middleware: Measures request and response body sizes for temporary bandwidth tracking.
- `GET /bandwidth`: Returns received, sent, and total byte counts.
- `POST /api/add-pet`: Validates a pet creation request and adds a pet to an environment.
- `POST /api/add-environment`: Validates an environment creation request and adds it to the simulation.
- Static-file handler: Serves files from the `public` directory for unmatched routes.

## Export

- Default `app`: Exposes the configured Hono application to the server entry point.