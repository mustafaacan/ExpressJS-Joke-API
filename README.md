# ExpressJS Joke API

A learning-focused REST API built with Node.js and Express, accompanied by a ready-to-use Postman collection. Start the Express server, import the collection, and run the prepared requests to explore the API.

> **Course Inspiration:** This learning project was inspired by Angela Yu's *The Complete Full-Stack Web Development Bootcamp*. You can follow the related lesson on [Udemy](https://www.udemy.com/course/the-complete-web-development-bootcamp/learn/lecture/39461822#overview).

> **Project Scope:** This project does not use a database. It works with an in-memory dummy dataset defined in the application, allowing the API and Postman workflow to be explored without any database setup. All runtime changes are reset when the server restarts.

## Learning Goals

This project demonstrates how to:

- Retrieve a random joke or a joke by ID
- Filter jokes by category
- Create new jokes
- Fully or partially update existing jokes
- Validate request parameters and bodies with middleware
- Protect delete operations with a demo master key
- Handle unknown routes and unexpected errors
- Build and organize reusable API requests in Postman

## Requirements

- Node.js 20.12 or later
- npm
- [Postman](https://www.postman.com/downloads/)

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

## Run the API with Postman

Postman is the primary client for exploring this project. The included collection demonstrates the API workflow with prepared GET, POST, PUT, PATCH, and DELETE requests.

1. Keep the Express server running at `http://localhost:3000`.
2. Open Postman and select **Import**.
3. Import [`postman/JokeAPI.postman_collection.json`](postman/JokeAPI.postman_collection.json).
4. Open the imported **JokeAPI** collection.
5. Send the prepared requests and inspect their headers, parameters, bodies, status codes, and JSON responses.

The collection includes examples for:

- Retrieving random and individual jokes
- Filtering jokes with query parameters
- Creating jokes with JSON request bodies
- Comparing full updates (`PUT`) with partial updates (`PATCH`)
- Sending the `x-master-key` header for protected DELETE operations
- Observing successful responses and common API errors

> Start or restart the Express server before using the collection. Because the API stores data in memory, restarting the server restores the original dataset.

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

Delete operations require the public demo key in the `x-master-key` header. Deleted records are marked as unavailable in memory; the original dataset is not permanently modified.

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

The project uses an in-memory dummy dataset instead of a database. New jokes, updates, and deletion states exist only while the server is running and are reset whenever it restarts.

## Alternative: cURL

The Postman collection is the recommended way to explore this project. If you prefer a command-line client, the same API can also be called with cURL.

### Create a Joke

```bash
curl -X POST http://localhost:3000/jokes \
  -H "Content-Type: application/json" \
  -d '{"text":"Why did the developer go broke? Because they used up all their cache.","type":"Programming"}'
```

### Filter Jokes

```bash
curl "http://localhost:3000/filter?type=Science"
```

### Delete a Joke

```bash
curl -X DELETE http://localhost:3000/jokes/1 \
  -H "x-master-key: 4VGP2DN-6EWM4SJ-N6FGRHV-Z3PR3TT"
```

## License

This project is licensed under the MIT License.
