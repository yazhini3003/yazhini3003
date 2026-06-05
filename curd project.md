# Avivo AI — User Management Assignment

Submission for Avivo AI Technology Private Limited — First Round Assignment.

## Repository Structure

```
avivo-project/
  frontend/     React app (Chakra UI + Axios)
  backend/      Node.js + Express + MySQL API
```

## Quick Start

### 1. Backend

```bash
cd backend
cp .env.example .env       # edit with your DB credentials
mysql -u root -p < schema.sql
npm install
npm start
```

### 2. Frontend

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## Notes

- The frontend fetches directly from `https://dummyjson.com/users` by default.
- To point it at the local backend instead, change `API_URL` in `src/App.js` to `http://localhost:5000/users`.
- Add/Delete operations are local state only — they do not modify the API or DB.
