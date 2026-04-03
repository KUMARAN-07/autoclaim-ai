# AutoClaim AI

A full-stack AI-powered vehicle insurance claim processing application.

## Features

- User authentication and role-based access (Policyholder, Assessor)
- Document management
- Claim submission with image uploads
- AI-powered claim analysis using Google Gemini
- Real-time claim status tracking

## Tech Stack

- **Frontend:** React + TypeScript + Vite + Tailwind CSS
- **Backend:** Node.js + Express + TypeScript
- **Database:** SQLite
- **AI:** Google Gemini API

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Set your environment variables in `.env`:
   - `JWT_SECRET`: A secure random string for JWT tokens
   - `GEMINI_API_KEY`: Your Google Gemini API key

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Production Build

```bash
npm run build
npm start
```

## Deployment on Render

1. Push your code to a GitHub repository.

2. Sign up for a Render account at [render.com](https://render.com).

3. Create a new **Web Service** and connect your GitHub repository.

4. Configure the service:
   - **Build Command:** `npm run build`
   - **Start Command:** `npm start`
   - **Environment:** Node.js

5. Set environment variables in Render's dashboard:
   - `JWT_SECRET`: A secure random string
   - `GEMINI_API_KEY`: Your Google Gemini API key
   - `NODE_ENV`: `production` (automatically set by Render)

6. Deploy! Your app will be available at the provided Render URL.

**Note:** For persistent data storage with SQLite, consider upgrading to a paid Render plan with persistent disks, or migrate to a cloud database like PostgreSQL for production use.
