# User Management CRUD Application

A React-based CRUD (Create, Read, Update, Delete) web application for managing user data. Built with Vite, Material-UI, and a schema-driven form design for extensibility.

## Features

- **User Form Fields**: First Name, Last Name, Phone Number, Email Address
- **Input Validation**: Required fields and format validation (email, phone)
- **CRUD Operations**: Create, Read, Update, Delete users via REST API
- **Extensible Design**: Add new fields with minimal code changes (schema-driven)

## Setup Instructions

### Prerequisites

- Node.js 18+ and npm

### Install Dependencies

```bash
npm install
```

### Run with Mock API (JSON Server)

1. **Option A – Run everything together** (recommended):

   ```bash
   npm run dev:all
   ```

   This starts both the JSON-server mock API (port 3001) and the Vite dev server (port 5173).

2. **Option B – Run separately**:

   ```bash
   # Terminal 1: Start mock API
   npm run server

   # Terminal 2: Start React app
   npm run dev
   ```

3. Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview   # Preview the production build locally
```

## Adding New Fields to the Form

The form is driven by `src/config/userFormSchema.js`. To add a new field (e.g., "Date of Birth" or "Address"):

1. Open `src/config/userFormSchema.js`
2. Add a new object to the `USER_FORM_SCHEMA` array:

```javascript
{
  name: 'dateOfBirth',        // camelCase, used as API key
  label: 'Date of Birth',     // Display label
  type: 'text',               // 'text' | 'email' | 'tel'
  required: false,            // true = required field
  validation: {
    pattern: /^\d{4}-\d{2}-\d{2}$/,  // optional regex
    message: 'Use YYYY-MM-DD format',
  },
},
```

3. **That’s it.** The form, validation, table, and API payloads all use this schema. No changes needed in `UserForm`, `UserList`, or `validation.js`.

### Supported Field Types

- `text` – Text input
- `email` – Email input
- `tel` – Phone input

## Mock API Setup (JSON Server)

The project includes JSON-server for local development.

- **Data file**: `db.json`
- **Port**: 3001
- **Endpoints**:
  - `GET /users` – List all users
  - `GET /users/:id` – Get one user
  - `POST /users` – Create user
  - `PUT /users/:id` – Update user
  - `DELETE /users/:id` – Delete user

Vite is configured to proxy `/api` to `http://localhost:3001`, so the app calls `/api/users` in development.

### Using a Different API

Set the `VITE_API_URL` environment variable to your API base URL. The app will call `${VITE_API_URL}/users` for CRUD operations.

Example: `VITE_API_URL=https://api.example.com`

## Deployment

The app can be deployed to **Vercel**, **Netlify**, or **GitHub Pages** as a static frontend.

### Important for Production

The deployed frontend needs a real backend API. Options:

1. Deploy the API separately (e.g., on Render, Railway, or your own server) and set `VITE_API_URL` in the build environment.
2. For demo purposes, deploy only the UI; users will see an error until an API is configured.

### Vercel

1. Push the repo to GitHub.
2. Import the project in [Vercel](https://vercel.com).
3. Configure `VITE_API_URL` in Project Settings → Environment Variables if needed.
4. Deploy.

### Netlify

1. Push the repo to GitHub.
2. Add a new site in [Netlify](https://netlify.com) and connect the repo.
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Add `VITE_API_URL` in Site Settings if needed.

## Project Structure

```
src/
├── config/
│   └── userFormSchema.js   # Schema-driven form configuration
├── api/
│   └── usersApi.js         # API service layer
├── components/
│   ├── UserForm.jsx        # Schema-driven form component
│   ├── UserList.jsx        # User list with CRUD actions
│   └── UserModal.jsx       # Create/Edit modal
├── utils/
│   └── validation.js       # Schema-based validation
├── App.jsx
└── main.jsx
```

## Assumptions & Design Decisions

- **Schema-driven forms**: `USER_FORM_SCHEMA` drives form rendering, validation, and table columns. Adding fields requires only schema changes.
- **REST API**: Assumes a REST API with JSON. JSON-server mirrors this for local development.
- **Material-UI**: Used for UI components and layout. Can be swapped for another library if desired.
- **Client-side validation**: Validation runs before API calls; server-side validation should still be used in production.

## License

MIT
