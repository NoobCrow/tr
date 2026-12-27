# tr

**Live demo:** [https://tr-zeta.vercel.app/](https://tr-zeta.vercel.app/)

An online clothing store with a React frontend and an Express API.

## Features

- Sign up, log in and log out, using JWT access and refresh tokens
- Men's, women's and kids' categories, product pages and search
- Shopping cart and user profile
- Admin pages to add, list and remove products, with image upload

## Tech stack

- **Frontend:** React 18 (Create React App), React Router, Axios
- **Backend:** Node.js, Express, Mongoose, Multer
- **Database:** MongoDB

## Run locally

Create `backend/.env`:

```
MONGODB_URI=
JWT_SECRET=
JWT_REFRESH_SECRET=
BLOB_READ_WRITE_TOKEN=
PORT=4001
```

`BLOB_READ_WRITE_TOKEN` is for image uploads to Vercel Blob.

```bash
cd backend
npm install
npm start            # http://localhost:4001
```

```bash
cd frontend
npm install
npm start            # http://localhost:3000
```

The frontend calls a deployed backend URL. To use your local backend, replace that URL in `frontend/src`.

---

[My portfolio](https://portfolio-lac-omega-lepimsczrp.vercel.app/) | [GitHub](https://github.com/NoobCrow) | [LinkedIn](https://linkedin.com/in/labibfarhan)
