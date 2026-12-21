# Dine In Live

Dine In Live is a web application for discovering local mess and tiffin services. Students can browse messes, view menus, place orders, and see their order history. Mess owners can register and manage a mess listing, while admins can manage users and mess listings.

## Live application

- **Frontend:** [https://dine-in-live.vercel.app/](https://dine-in-live.vercel.app/)
- **Backend API:** [https://dine-in-live.onrender.com](https://dine-in-live.onrender.com)

The backend root URL is a health-check endpoint. The repository also contains a logo asset at `DineInLive/public/Dine_Logo.webp`.

## Screenshots

### Login and Signup

![Login and Signup](DineInLive/public/screenshots/login.png)

### Home Page

![Home Page](DineInLive/public/screenshots/home.png)

### Search Functionality

![Search Functionality](DineInLive/public/screenshots/search-functionality.png)

### Mess Owner Dashboard

![Mess Owner Dashboard](DineInLive/public/screenshots/owner-dashboard.png)

### Admin Dashboard

![Admin Dashboard](DineInLive/public/screenshots/admin-dashboard.png)

## Features

### Student

The application uses the `user` role for student accounts.

- Register and sign in.
- Search mess listings by name or location.
- View a mess's details, menu, and map link.
- Add menu items to a cart and place an order.
- View personal order history.
- View profile details and sign out.
- Save and remove favorite messes. Favorites are currently stored in the browser's `localStorage`; they are not synchronized to the user's account or across devices.

### Mess Owner

- Register a mess while signed in. Successful registration assigns the account the `mess_owner` role.
- View mess details in the dashboard. The backend also provides an owner-protected endpoint for updating listing details.
- Upload a mess banner image.
- Add and remove menu items from the owner dashboard. The backend also provides an endpoint for updating a menu item.

**Owner-facing order management is not implemented.** Owners currently cannot review incoming orders or change their order statuses through an owner dashboard. This is a planned feature; student order placement and order history are implemented.

### Admin

- View and manage users and mess listings.
- Delete users or messes.
- Promote user accounts to admin through the admin panel.

Admin API actions require an authenticated admin account. The public first-admin seed endpoint has been removed; existing admin accounts are not affected.

## Technology

- **Frontend:** React, Vite, React Router, Axios, Tailwind CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (JWT) in an HTTP-only cookie; bcryptjs password hashing
- **Image uploads:** Multer and ImageKit
- **Other backend middleware:** dotenv, cookie-parser, CORS

## Architecture

The frontend is a single-page React application. It sends HTTP requests to the Express API using Axios. Authenticated requests include the browser's HTTP-only JWT cookie. Express routes direct requests through authentication/role middleware where needed, then controllers read or update MongoDB through Mongoose. Mess banner uploads are sent through the backend to ImageKit. Favorites are stored separately in the browser's `localStorage`.

```mermaid
flowchart LR
    Browser["Browser"]
    React["React + Vite frontend"]
    Axios["Axios HTTP requests"]
    Express["Express API<br/>routes, middleware, controllers"]
    Mongo["MongoDB<br/>via Mongoose"]
    ImageKit["ImageKit<br/>mess banner images"]
    LocalStorage["Browser localStorage<br/>favorites"]

    Browser --> React
    React --> Axios
    Axios -->|"JSON API requests<br/>JWT cookie when authenticated"| Express
    Express --> Mongo
    Express -->|"banner upload"| ImageKit
    React --> LocalStorage
```

### Repository structure

```text
.
├── Backend/
│   └── src/
│       ├── config/        # MongoDB, JWT, and ImageKit configuration
│       ├── controllers/   # Request handling for auth, users, messes, orders, and admins
│       ├── middleware/    # Authentication, role checks, and image upload handling
│       ├── models/        # User, Mess, and Order Mongoose schemas
│       ├── routes/        # Express API route definitions
│       ├── services/      # Image upload service
│       └── app.js         # Express application and server entry point
├── DineInLive/
│   ├── public/            # Static images and other public assets
│   └── src/
│       ├── components/    # Shared header and footer
│       ├── pages/         # Student, owner, and admin screens
│       ├── App.jsx        # Frontend routes and route guards
│       └── main.jsx       # React entry point
└── README.md
```

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB database
- ImageKit credentials to use mess banner uploads

### Configure environment variables

Create `Backend/.env` and set the variables needed by the backend:

```env
MONGO_URI=<your_mongodb_connection_uri>
JWT_SECRET=<your_long_random_jwt_secret>
IMAGEKIT_PRIVATE_KEY=<your_imagekit_private_key>
IMAGEKIT_PUBLIC_KEY=<your_imagekit_public_key>
IMAGEKIT_URL_ENDPOINT=<your_imagekit_url_endpoint>
PORT=<optional_port_number>
NODE_ENV=<development_or_production>
```

`MONGO_URI` and `JWT_SECRET` are required. The server defaults to port `5000` if `PORT` is not set. ImageKit variables are used for banner uploads. `NODE_ENV` controls production cookie settings.

Create `DineInLive/.env` for the frontend:

```env
VITE_API_URL=<your_backend_base_url>
```

Set `VITE_API_URL` to the backend origin used by your environment. The frontend appends its `/api/...` paths to this value. Vite variables are included in browser-side code, so do not put secrets in frontend environment variables. Environment files are ignored by Git; do not commit credentials.

### Install and run the backend

From the repository root, in a terminal:

```bash
cd Backend
npm install
npm run dev
```

The backend's `npm start` script runs `node src/app.js` for a non-watch start.

### Install and run the frontend

Open a second terminal at the repository root:

```bash
cd DineInLive
npm install
npm run dev
```

Vite prints the local frontend address when it starts. The backend must be running and `VITE_API_URL` must point to it for API-backed features to work.

### Available frontend checks

Run these from `DineInLive/`:

```bash
npm run lint
npm run build
```

The backend package currently has no automated test suite configured; its `npm test` script is a placeholder.

## API overview

All API paths are prefixed with `/api`.

| Area | Example endpoints | Purpose |
|---|---|---|
| Authentication | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, `GET /api/auth/check-auth` | Account registration, login/logout, and current session checks |
| Users | `GET /api/users/me` | Get the authenticated user's profile |
| Messes | `GET /api/messes`, `GET /api/messes/:id` | Search/list messes and view a mess |
| Owner mess and menu | `POST /api/messes`, `GET /api/messes/my`, `PUT /api/messes/:id`, `POST /api/messes/:messId/menu` | Register a mess and manage its details and menu; write operations require authentication, and owner-management actions additionally check role/ownership |
| Orders | `POST /api/orders`, `GET /api/orders/my`, `GET /api/orders/:id` | Place an order and view the authenticated user's orders |
| Admin | `GET /api/admin/users`, `PATCH /api/admin/users/:id/role`, `GET /api/admin/messes` | Admin-only user and mess management |

Protected API routes use the HTTP-only JWT cookie and enforce permissions on the backend. Frontend route guards control page navigation, but the backend remains responsible for authorization.

## AI-assisted development experience

CodeZero was used as a coding assistant to understand, improve, and verify this project. The developer reviewed the findings and approved implementation work before changes were made.

Specific CodeZero activities included:

1. **Architecture analysis:** Mapped the frontend and backend folders, API calls, routes, models, and the relationships between users, messes, and orders.
2. **Authentication and admin security review:** Traced JWT signing and verification and inspected the admin bootstrap route. The review identified the hardcoded JWT secret fallback and unauthenticated first-admin promotion route.
3. **Security implementation:** Added shared JWT configuration that fails when `JWT_SECRET` is missing, used it for signing and verification, and removed the public seed-admin route and its unused controller.
4. **Verification:** Ran Node syntax checks on the changed backend files and a focused check that confirms missing `JWT_SECRET` is rejected. Both checks passed. A read-only follow-up review checked the implementation and confirmed the expected references were removed.

## Planned work

- Add an owner-facing order-management workflow so mess owners can review incoming orders and update order statuses.
- Add automated backend tests.
