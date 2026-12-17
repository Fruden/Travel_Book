# Travel_Book

A MERN travel-book application: a REST API built with Express and MongoDB, plus a React client.

## Features

- List, create, update and delete travel records (`/api/travel`).
- MongoDB persistence with Mongoose.
- React client (React 17, React Router, Axios).

## Tech Stack

- Server: Node.js, Express, Mongoose, CORS, dotenv
- Client: React 17, React Router DOM, Axios, Create React App
- Database: MongoDB

## Project Structure

```
Travel_Book/
├── server.js            # Express entry point, port 5000
├── config/db.js         # MongoDB connection
├── models/              # Mongoose models
├── routes/              # /api/travel routes
├── controllers/         # request handlers
└── client/              # React client
```

## Getting Started

Server:

```bash
npm install
# add a .env with MONGO_URI and optionally PORT
npm start
```

Client:

```bash
cd client
npm install
npm start
```

## Notes

- `MONGO_URI` is read from the environment. The repository currently contains a `.env` file and `node_modules`; remove them from version control and use a local `.env` (add it to `.gitignore`) before sharing or deploying. Any credentials previously committed should be rotated.
- The package manifest credits `Bexruz Xolmuminov` as author.

## License

ISC (server package manifest).
