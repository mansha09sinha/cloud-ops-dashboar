# Deployment Guide (Render)

This project can be easily deployed on [Render.com](https://render.com) for free.

## 1. Prepare for Deployment
- Ensure your project is pushed to GitHub.
- Structure:
  - Root/
    - backend/
    - frontend/

## 2. Deploy Backend (Web Service)
1. Log in to Render and click **New +** -> **Web Service**.
2. Connect your GitHub repository.
3. Settings:
   - **Name**: `cloud-support-backend`
   - **Root Directory**: `backend`
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
4. **Environment Variables**:
   - `MONGO_URI`: Your MongoDB connection string (You can use MongoDB Atlas for a free cloud DB).
   - `NODE_ENV`: `production`
5. Click **Create Web Service**.
6. Copy the URL (e.g., `https://cloud-support-backend.onrender.com`).

## 3. Deploy Frontend (Static Site)
1. Click **New +** -> **Static Site**.
2. Connect the same repository.
3. Settings:
   - **Name**: `cloud-support-frontend`
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
4. **Environment Variables**:
   - You need to tell the frontend where the backend is.
   - Since we hardcoded `localhost:5000` in the code, you should ideally change it to use an environment variable like `import.meta.env.VITE_API_URL`.
   - *Quick Fix for this demo*: In `frontend/src/pages/*.jsx`, replace `http://localhost:5000` with your new Backend URL.
5. Click **Create Static Site**.

## 4. Verification
- Open your Frontend URL.
- Try submitting an SOP. If it works, your full-stack app is live!
