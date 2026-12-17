# Back — guide for coding assistants

Node.js / Express API with MongoDB (Mongoose), started from a React + Express starter kit. The README covers Docker setup; this file only says where things are and how to check a change.

## Where is what

| Path | Role |
|---|---|
| `src/server.js` | entry point: loads env, mounts the recipes router, listens on `NODE_PORT` |
| `src/init.js` | connects Mongoose to MongoDB from `PASSWORD`, `USERNAME`, `MONGODB_PORT` |
| `src/routeur/recipesRouter.js` | HTTP routes for recipes |
| `src/controllers/` | request handlers (`AbstractController.js` is the base class) |
| `src/models/` | Mongoose models: `recipes.js`, `customers.js` |
| `docker/node/` | Dockerfile and entrypoint (`npm install`, then `node src/server.js`) |
| `docker-compose.yaml.dist` | template for the local `docker-compose.yaml` |
| `package.json` | scripts and dependencies (Express 4, Mongoose 5, dotenv) |

## Checking a change

- No automated tests and no linter are configured in the repository.
- Start locally: `npm start` (runs `node src/server.js`). It needs the environment variables read in `src/init.js` and `src/server.js`, and a reachable MongoDB.
- Docker: copy `docker-compose.yaml.dist` to `docker-compose.yaml`, then `docker-compose up` (see README).
- `npm run dev` runs `concurrently` with a `client` script that points to a `client/` folder not present in this repository. Do not rely on it.
- If you cannot start the server with a database, say so rather than claiming the change works.

## Project rules

- `node_modules/` is listed in `.gitignore` but is tracked in git. Do not edit files under it; change `package.json` and let dependencies be installed.
- Environment settings come from `.env` via dotenv. Do not add real values to committed files.
- Keep changes in the existing layout: routes in `src/routeur/`, logic in `src/controllers/`, schemas in `src/models/`.
- Code and comments are in English, as in the README.
