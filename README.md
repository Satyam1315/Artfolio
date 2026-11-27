# ArtFolio

A portfolio platform for artists and creatives to showcase their work, manage projects, and share their portfolios with potential clients.

## Overview

ArtFolio brings an artist's work and profile together in one place. Artists can create an account, build a public profile, upload projects, and manage their portfolio through a personal dashboard. Visitors can explore projects and discover artists.

## Features

- **Authentication** — Register and log in with JWT-based authentication stored in HTTP-only cookies.
- **Artist Dashboard** — Manage profile information, projects, and account settings.
- **Public Profiles** — Share a dedicated portfolio page with clients and visitors.
- **Project Management** — Create projects and upload multiple images.
- **Image Hosting** — Store and deliver project images through Cloudinary.
- **Explore and Search** — Browse projects, search for work, and filter by category.
- **Responsive Interface** — Layouts designed for mobile, tablet, and desktop screens.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React, React Router DOM, Tailwind CSS, Axios, js-cookie, Lucide React, Vite |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt.js, cookie-parser |
| File Uploads and Storage | Multer, Cloudinary |
| Cross-Origin Requests | CORS |

## Project Structure

```text
ArtFolio/
├── src/
│   ├── components/       # Reusable UI components
│   ├── context/          # React context and authentication state
│   ├── pages/            # Application pages
│   ├── utils/            # Shared utilities and API configuration
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── server/
│   ├── config/           # Service configuration
│   ├── middleware/       # Express middleware
│   ├── models/           # Mongoose models
│   ├── routes/            # API routes
│   └── server.js
├── QUICKSTART.md
├── DEVELOPMENT_GUIDE.md
├── PRODUCTION_SETUP.md
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed or configured:

- Node.js (v14 or later)
- MongoDB running locally or a MongoDB Atlas connection
- A Cloudinary account for image storage

### 1. Clone the Repository

```bash
git clone https://github.com/Satyam1315/ArtFolio.git
cd ArtFolio
```

### 2. Install Frontend Dependencies

From the project root:

```bash
npm install
```

### 3. Configure the Backend

Move into the server directory and install its dependencies:

```bash
cd server
npm install
```

Create a `.env` file inside `server/`. You can start from the example file if one is available:

```bash
cp .env.example .env
```

Add your environment variables:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/artist-portfolio
JWT_SECRET=replace_with_a_secure_secret
CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Use your own MongoDB and Cloudinary credentials. Keep the `.env` file private and do not commit secrets to the repository.

### 4. Start the Backend

From the `server/` directory:

```bash
npm run dev
```

The backend is configured to run at `http://localhost:5000`.

### 5. Start the Frontend

Open a second terminal, return to the project root, and run:

```bash
npm run dev
```

The Vite development server is available at `http://localhost:5173`.

## Configuration

### MongoDB

ArtFolio uses MongoDB to store application data such as user and project records.

For a local database, start MongoDB and use a connection string such as:

```env
MONGODB_URI=mongodb://localhost:27017/artist-portfolio
```

Alternatively, create a cluster with [MongoDB Atlas](https://www.mongodb.com/atlas) and set `MONGODB_URI` to its connection string.

### Cloudinary

Cloudinary stores and serves uploaded project images. MongoDB stores the application's related records and image references, while Cloudinary handles the image files themselves.

1. Create an account at [Cloudinary](https://cloudinary.com/).
2. Find your Cloud Name, API Key, and API Secret in the dashboard.
3. Add these values to the backend `.env` file.

## Using ArtFolio

1. Open the application and register an account.
2. Log in and visit the dashboard.
3. Update your artist profile.
4. Create a project, add its details, and upload images.
5. Share your public profile so others can view your work.
6. Visit the Explore page to browse projects from other artists.

Public profiles use the route `/profile/:userId`.

## Documentation

- [Quick Start](QUICKSTART.md) — Local setup instructions.
- [Development Guide](DEVELOPMENT_GUIDE.md) — Development workflow and project guidance.
- [Production Setup](PRODUCTION_SETUP.md) — Deployment guidance for Render and Netlify.

## Security

The backend includes password hashing with bcrypt, JWT-based authentication, HTTP-only cookies, protected API routes, CORS configuration, and input validation.

Do not expose your JWT secret, database credentials, or Cloudinary API secret in frontend code or committed files.

## Roadmap

Potential improvements for future versions include:

- Project editing and richer project management
- Likes and comments
- Following artists
- Email notifications
- More advanced search and filters
- Customizable portfolio themes
- Artist analytics
- Portfolio export to PDF

## License

This project is released under the MIT License.
