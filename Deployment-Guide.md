# Frontend Deployment Guide

## Local Development Setup
1. Clone the frontend repository.
2. Install dependencies: `npm install`.
3. Create a `.env` file for environment variables (e.g., API base URL).

## Running the Application
- **Development Mode**: `npm start` to run the React app locally.
- The app will be served on `http://localhost:3000`.

## Deployment
1. Build the production version: `npm run build`.
2. Deploy the static files (e.g., use Netlify, Vercel, or host on an Azure/AWS server).
3. Ensure environment variables for the API URL are configured in production.
