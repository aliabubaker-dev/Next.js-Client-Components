# Pet Social

A full-stack social app demo with a Next.js frontend and a separate TypeScript/Express API. Users can browse and create posts, add comments, search content, filter by category, and sort by recent activity, likes, or comments.

## Stack

- Next.js 14, React, and TypeScript
- Express and TypeScript API
- Express REST API on port 4000

## Run locally

Start the API in one terminal:

```bash
cd api
npm install
npm run dev
```

Start the frontend from the repository root in another terminal:

```bash
npm install
npm run dev
```

Open the local URL printed by Next.js (typically `http://localhost:3000`). The frontend expects the API at `http://localhost:4000`.