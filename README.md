# GOMYCODE REST API Checkpoint

Express.js + Mongoose implementation of four REST routes, using MongoDB Atlas.

## Setup (PowerShell)

1. Unzip the project, open the folder in VS Code.
2. Run `npm install`.
3. Run `Copy-Item config/.env.example config/.env`.
4. Open `config/.env` and replace `YOUR_NEW_PASSWORD` and `YOUR_ATLAS_HOST` with the credentials and exact host provided by MongoDB Atlas. Keep passwords private. If your previous password was shared, reset it first.
5. Run `npm start`.
6. Open Postman and test the requests below.

## API Routes

| Method | URL | Purpose |
|--------|-----|---------|
| GET | `http://localhost:3000/users` | Return all users |
| POST | `http://localhost:3000/users` | Add a new user |
| PUT | `http://localhost:3000/users/:id` | Update a user by ID |
| DELETE | `http://localhost:3000/users/:id` | Delete a user by ID |

For POST, use Body > raw > JSON:

```json
{"name":"Amina","email":"amina@example.com","age":29}
```

Copy the returned `_id` and substitute it in the PUT and DELETE URLs. A sample Postman collection is in the `postman` folder.

## Submission

Do not commit `config/.env`, credentials or `node_modules`. Capture Postman screenshots for all four methods. The project uses a partial-update-style PUT handler consistent with a typical beginner CRUD checkpoint.
