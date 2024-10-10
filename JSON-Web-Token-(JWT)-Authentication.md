### JSON Web Token (JWT) Authentication Overview

**JSON Web Token (JWT)** is an open standard (RFC 7519) used for securely transmitting information between parties as a JSON object. JWTs are most commonly used for **authentication** and **authorization** in modern web applications, especially in APIs and Single Page Applications (SPAs).

A JWT is composed of three parts:
1. **Header**: Contains the type of token and the signing algorithm.
2. **Payload**: Contains the claims (information) about the user or other data.
3. **Signature**: Ensures the token hasn't been tampered with and verifies the authenticity of the token.

### JWT Structure

JWTs are represented as a **string** of three parts, separated by dots (`.`):

```
header.payload.signature
```

Example of a JWT:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

---

### How JWT Authentication Works

JWT authentication is commonly used in **stateless** systems, meaning the server does not need to store session data. Instead, all necessary information (such as user identity) is encoded within the JWT and passed with every request.

#### Steps in JWT Authentication:

1. **User logs in** by providing credentials (e.g., username and password).
2. **Server validates credentials** and, if successful, generates a JWT containing claims (e.g., user ID, roles).
3. The **JWT is sent back to the user** (usually as a response from the server).
4. **User stores the JWT** (typically in local storage or a cookie).
5. On subsequent requests, the **JWT is included in the HTTP headers** (usually in the `Authorization` header as a Bearer token).
6. The **server validates the JWT** and, if valid, processes the request.
7. If the JWT is expired or tampered with, the request is rejected.

---

### Sequence Diagram: JWT Authentication Process

```mermaid
sequenceDiagram
    participant User
    participant Client (App)
    participant Server

    User->>Client: Provides username and password
    Client->>Server: Sends credentials to server
    Server->>Server: Validate credentials
    Server-->>Client: Returns JWT (signed token)
    Client-->>User: Stores JWT (local storage or cookie)
    User->>Client: Makes a request with JWT
    Client->>Server: Sends JWT in Authorization header (Bearer token)
    Server->>Server: Validate JWT (signature, expiration)
    Server-->>Client: Grant access or return data
    Client-->>User: Response received
```

---

### JWT Components in Detail

1. **Header**:
   - Contains metadata about the token.
   - Example:
     ```json
     {
       "alg": "HS256", // Algorithm used to sign the token (e.g., HMAC SHA256)
       "typ": "JWT"    // Token type
     }
     ```

2. **Payload**:
   - Contains the **claims** (data) of the token, which could be public, private, or registered claims.
   - Example:
     ```json
     {
       "sub": "1234567890",  // Subject (user ID)
       "name": "John Doe",   // Custom claim
       "iat": 1516239022     // Issued at (timestamp)
     }
     ```

3. **Signature**:
   - Created by combining the header, payload, and a secret key using the algorithm specified in the header.
   - Ensures the token is secure and hasn't been altered.

   ```plaintext
   HMACSHA256(
     base64UrlEncode(header) + "." +
     base64UrlEncode(payload),
     secret)
   ```

---

### JWT Example Flow

1. **Login**:
   - The user submits their credentials.
   - The server verifies the credentials and generates a JWT.
   
2. **Subsequent Requests**:
   - The JWT is included in the `Authorization: Bearer <token>` header.
   - The server checks the JWT signature and payload to determine if the request is authorized.

---

### Key Features of JWT Authentication:

- **Stateless**: The server does not need to store session data since all required information is embedded in the token.
- **Scalability**: Ideal for microservices and distributed systems because it simplifies authentication without needing centralized session management.
- **Security**: The token is signed, ensuring that it cannot be tampered with, and can include expiration times to limit its validity.

---

### JWT Authentication Workflow Benefits:

- **Efficiency**: JWT reduces server-side load as no session state is stored on the server.
- **Self-contained**: The token carries all the necessary data for the authentication process, allowing stateless communication.
- **Cross-domain**: JWTs work well across different domains and systems, making it easier to manage authentication in distributed systems.

In summary, JWT provides a lightweight, stateless way to authenticate users and is widely used in modern web applications due to its simplicity and security.