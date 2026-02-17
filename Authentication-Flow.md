1. User registers or logs in.
2. Server validates credentials.
3. Server signs a JWT using JWT_SECRET.
4. Client stores token.
5. Token is sent in the Authorization header:
   Authorization: Bearer <token>
6. Middleware validates the token before protected routes.