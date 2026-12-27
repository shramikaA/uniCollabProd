# uniCollabProd
# UniCollab

A collaborative web application built with Node.js, Express, EJS and MongoDB.

**Live demo:** https://unicollabprod-1.onrender.com
_(Free Render instance — the first load after a while can take ~30–50 seconds while it wakes up.)_

## Features

- User registration and login with Passport (local strategy)
- Sessions stored in MongoDB, with flash messages for feedback
- Image uploads handled with Multer and stored on Cloudinary
- Server-side form validation with Joi
- Server-rendered pages with EJS templates and layouts (ejs-mate)

## Tech stack

- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Views:** EJS, ejs-mate
- **Auth:** Passport, passport-local, passport-local-mongoose
- **Uploads:** Multer, Cloudinary
- **Validation:** Joi

## Run it locally

```bash
git clone https://github.com/shramikaA/uniCollabProd.git
cd uniCollabProd
npm install
```

Create a `.env` file in the project root:

```env
DB_URL=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_KEY=your_api_key
CLOUDINARY_SECRET=your_api_secret
```

Then start the app:

```bash
npm start
```

Open http://localhost:3000 in your browser.

## Deployment

Deployed on [Render](https://render.com) as a Node web service
(build: `npm install`, start: `npm start`), with the environment
variables above plus `NODE_ENV=production` set in Render's Environment tab,
and MongoDB Atlas network access opened for Render.

## Screenshots

<!-- Add 2–3 screenshots here: home page, login, and one main feature page.
     Drag the images into the README editor on GitHub and they upload automatically. -->

