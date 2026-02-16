The backend is structured using a layered architecture:

- cmd/server → application entry point
- handlers → HTTP route handlers
- middleware → authentication & request validation
- models → database models
- database → connection setup
- utils → shared utilities (JWT, hashing)