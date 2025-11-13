# DeepaCart Commerce Suite

DeepaCart is Deepak Polasi Sai’s personalised take on a production-ready MERN commerce experience. It keeps the proven architecture of the original template—vector-powered recommendations, rich merchandising, robust testing—but reframes the story, copy, and configuration around the DeepaCart brand.

## ✨ Highlights
- React 18 + Material UI storefront with responsive design and polished UX
- Express API with MongoDB, JWT auth, and AI-assisted product recommendations (Pinecone / Weaviate / FAISS)
- Stripe-ready checkout simulator with validation, order flows, and confirmation states
- Comprehensive documentation, Jest test suites (frontend + backend), and CI-friendly scripts
- Docker, Kubernetes, Terraform, and Nomad artefacts for experimenting with deployment

## 🚀 Quick Start
```bash
git clone <your-repo-url>
cd MERN-Stack-Ecommerce-App
npm install
cd backend && npm install
```

Create `backend/.env`:
```
MONGO_URI=mongodb://localhost:27017/deepacart
JWT_SECRET=super-secret-key
PORT=5000
# Optional: vector + AI integrations
PINECONE_API_KEY=...
PINECONE_HOST=...
GOOGLE_AI_API_KEY=...
```

Seed the database (optional demo data):
```bash
cd backend/seed
node productSeeds.js dev
```

Run the platform:
```bash
# terminal 1
docker compose up mongodb -d   # or start your MongoDB instance
cd backend && npm start

# terminal 2
npm start
```

Frontend: `http://localhost:3000`
Backend API & Swagger: `http://localhost:5000`

## 🧠 Recommendation Stack
DeepaCart keeps the vector-powered recommendations from the template. Embeddings are generated via Google Generative AI and synced to Pinecone by default, with optional Weaviate/FAISS fallbacks. Sync scripts live in `backend/scripts` and can be invoked with:
```bash
cd backend
npm run sync-pinecone
```

## 🧪 Testing
```bash
# Frontend
npm test

# Backend
cd backend
npm test
```

## 🛠️ Scripts
Common package scripts:
- `npm run dev` – concurrently run frontend and backend
- `npm run format` – Prettier across the workspace
- `npm run server` / `npm run frontend` – start each stack individually

## 📦 Deployment Experiments
The repository ships with Dockerfiles, docker-compose recipes, Kubernetes manifests, Nomad jobs, and Terraform snippets so you can deploy DeepaCart anywhere from local containers to cloud auto-scaling.

## 🙌 Credits & License
Originally forked from an open-source MERN ecommerce template and fully rebranded by Deepak Polasi Sai as DeepaCart. Licensed under MIT — feel free to adapt it for your own experiments and projects.
