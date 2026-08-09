# ExpressJS Joke API

A simple REST API built with Node.js and Express for practicing CRUD operations, middleware, request validation, route parameters, query parameters, and protected endpoints.

> **Course Inspiration:** This learning project was inspired by Angela Yu's *The Complete Full-Stack Web Development Bootcamp*. You can follow the related lesson on [Udemy](https://www.udemy.com/course/the-complete-web-development-bootcamp/learn/lecture/39461822#overview).

## Learning Goals

This project demonstrates how to:

- Retrieve a random joke or a joke by ID
- Filter jokes by category
- Create new jokes
- Fully or partially update existing jokes
- Validate request parameters and bodies with middleware
- Protect delete operations with a demo master key
- Handle unknown routes and unexpected errors

## Requirements

- Node.js 20.12 or later
- npm

## Installation

```bash
git clone https://github.com/mustafaacan/ExpressJS-Joke-API.git
cd ExpressJS-Joke-API
npm install
cp .env.example .env
npm run dev
```

The API runs at `http://localhost:3000` by default.

For a regular start without automatic reloading, use:

```bash
npm start
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | Port used by the Express server | `3000` |
| `MASTER_KEY` | Demo key sent through the `x-master-key` header for DELETE requests | `4VGP2DN-6EWM4SJ-N6FGRHV-Z3PR3TT` |

The master key is intentionally public because this is a learning project. In a production application, secrets should be strong, stored securely, and never committed to a repository.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` or `/random` | Returns a random active joke |
| `GET` | `/jokes/:id` | Returns a joke by ID |
| `GET` | `/filter?type=Science` | Filters active jokes by type |
| `POST` | `/jokes` | Creates a new joke |
| `PUT` | `/jokes/:id` | Replaces the editable fields of a joke |
| `PATCH` | `/jokes/:id` | Partially updates a joke |
| `DELETE` | `/jokes/:id` | Temporarily deletes a joke |
| `DELETE` | `/all` | Temporarily deletes all jokes |

### Create a Joke

Both `text` and `type` are required.

```bash
curl -X POST http://localhost:3000/jokes \
  -H "Content-Type: application/json" \
  -d '{"text":"Why did the developer go broke? Because they used up all their cache.","type":"Programming"}'
```

Example response:

```json
{
  "id": 57,
  "jokeText": "Why did the developer go broke? Because they used up all their cache.",
  "jokeType": "Programming"
}
```

### Filter Jokes

```bash
curl "http://localhost:3000/filter?type=Science"
```

The type comparison is case-insensitive.

### Delete a Joke

Delete operations require the public demo key in the `x-master-key` header.

```bash
curl -X DELETE http://localhost:3000/jokes/1 \
  -H "x-master-key: 4VGP2DN-6EWM4SJ-N6FGRHV-Z3PR3TT"
```

Deleted records are only marked as unavailable in memory; the original dataset is not permanently modified.

## Postman Collection

Import [`postman/JokeAPI.postman_collection.json`](postman/JokeAPI.postman_collection.json) into Postman to try the prepared requests.

## Project Structure

```text
.
├── src/
│   └── index.js
├── docs/
│   └── Notes.txt
├── postman/
│   └── JokeAPI.postman_collection.json
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Data Persistence

The project uses an in-memory array instead of a database. New jokes, updates, and deletion states are reset whenever the server restarts.

## License

This project is licensed under the MIT License.
