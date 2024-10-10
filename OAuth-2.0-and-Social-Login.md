# OAuth 2.0 Documentation with Social Login Integration

OAuth 2.0 is an authorization framework that allows third-party services to exchange limited access to resources on behalf of a user, without exposing their credentials. It is commonly used for securing APIs, user authentication, and authorization. OAuth 2.0 also powers **social login** functionalities, where users can log into a third-party application using their existing credentials from platforms like Google, Facebook, GitHub, and more.

## Key Concepts

- **Resource Owner**: The user who owns the resource and grants access to it.
- **Client**: The application requesting access to the resource on behalf of the user (in the case of social login, this is the third-party app or website).
- **Authorization Server**: The server responsible for authenticating the user and issuing tokens (in social login, this is the social platform like Google, Facebook, etc.).
- **Resource Server**: The server that hosts the protected resources and accepts access tokens.
  
In social login, the OAuth 2.0 flow is typically handled by the social platform (e.g., Facebook, Google) which serves as the **Authorization Server**. The user grants permission for the third-party application to access their profile information or other resources from the social platform.

## OAuth 2.0 Grant Types

OAuth 2.0 defines several grant types to obtain an access token, each designed for specific use cases. The **Authorization Code Grant** is most commonly used in social login scenarios because it provides enhanced security by exchanging the authorization code for an access token.

### Key Social Platforms for OAuth 2.0 Integration
- **Google**: Uses OAuth 2.0 for Google Sign-In.
- **Facebook**: Provides an OAuth 2.0-based Facebook Login.
- **GitHub**: OAuth 2.0 powers GitHub authentication.
- **Twitter**: Supports OAuth 2.0 for login (though initially based on OAuth 1.0a).

## Social Login Flow with OAuth 2.0

The typical OAuth 2.0 flow for social login integrates a third-party application with the social platform's OAuth authorization server. Here's a breakdown of how this works:

1. **Third-Party App (Client)**: The application (e.g., an e-commerce website) wants to allow users to log in using a social platform like Google or Facebook.
2. **Social Platform (Authorization Server)**: The OAuth 2.0 flow is managed by the social platform, which handles user authentication and issues access tokens.
3. **User (Resource Owner)**: The user consents to the third-party app accessing certain profile information from the social platform.

### Sequence Diagram for Social Login using OAuth 2.0 (Authorization Code Flow)

```mermaid
sequenceDiagram
    participant User
    participant Client as Third-Party App
    participant AuthServer as Social Platform (e.g., Google, Facebook)
    participant ResourceServer as Social API (Profile Data)

    User->>Client: Click "Login with Google/Facebook"
    Client->>AuthServer: Redirect to Authorization Server (Login Page)
    AuthServer->>User: Social Platform Login/Consent Screen
    User-->>AuthServer: Enter credentials and approve
    AuthServer->>Client: Authorization Code
    Client->>AuthServer: Request Access Token with Authorization Code
    AuthServer->>Client: Access Token (and optionally, Refresh Token)
    Client->>ResourceServer: Access User Profile with Access Token
    ResourceServer->>Client: User Profile Data
    Client->>User: Log User In with Profile Data
```

### Steps in the Flow

1. **User Initiates Social Login**: The user clicks on a button such as "Login with Google" or "Login with Facebook" in the third-party application.
2. **Redirect to Social Platform Authorization Server**: The client redirects the user to the social platform’s OAuth 2.0 authorization endpoint. This prompts the user to log in to their social account.
3. **User Authentication and Authorization**: The user is authenticated by the social platform (Google, Facebook, etc.), and then asked to grant the third-party app permissions (like accessing profile data).
4. **Authorization Code Issuance**: Once the user consents, the social platform returns an **authorization code** to the third-party app.
5. **Token Exchange**: The third-party app exchanges the authorization code for an **access token** by making a server-to-server request to the social platform's token endpoint.
6. **Accessing Protected Resources**: With the access token, the third-party app can request the user’s profile data or other authorized information from the social platform's resource server.
7. **Login Completion**: The third-party app logs the user in and optionally creates an account based on the retrieved profile data (e.g., email, name, avatar).

## Security Considerations

### State Parameter

When implementing social login, OAuth 2.0 provides the ability to mitigate CSRF (Cross-Site Request Forgery) attacks using the **state** parameter. The client application should generate a unique state token and pass it along with the authorization request. When the authorization server redirects back to the client, the client should verify that the state matches the initial request.

### Secure Token Storage

The **access token** and **refresh token** must be securely stored by the third-party application to prevent unauthorized access. For mobile or browser-based applications, it is important to store these tokens in a secure manner (e.g., HTTP-only cookies, or secure storage mechanisms).

## Common Social Login Errors

### Invalid Redirect URI

A common error occurs when the **redirect URI** registered in the social platform's OAuth settings doesn't match the URI that the third-party app is using during the OAuth flow. Ensure that the redirect URI is correctly configured in the social platform’s developer console.

### Token Expiry

Access tokens typically have a short lifespan. If the token expires, the application may request a new access token using the **refresh token** (if provided). This minimizes the need to ask the user to reauthenticate frequently.

## Social Login Example (Google)

### Google OAuth 2.0 Flow

1. **Obtain Client Credentials**: You need to create a project in the [Google Developer Console](https://console.developers.google.com/) and get your **Client ID** and **Client Secret**.
2. **Redirect User for Authentication**: When the user clicks "Login with Google", they are redirected to the Google OAuth 2.0 authorization endpoint.
3. **Handle the Callback**: After Google authenticates the user and obtains consent, Google redirects back to your specified **redirect URI** with an authorization code.
4. **Exchange the Authorization Code for an Access Token**: The client application makes a request to Google's token endpoint to obtain an access token.
5. **Access Google APIs**: Use the access token to retrieve the user’s profile information from Google.

### Example Sequence Diagram for Google Social Login

```mermaid
sequenceDiagram
    participant User
    participant Client as Web App
    participant Google as Google OAuth Server
    participant GoogleAPI as Google User Info API

    User->>Client: Click "Login with Google"
    Client->>Google: Redirect to Google Authorization Server
    Google->>User: Google Login Screen
    User-->>Google: Enter credentials and approve
    Google->>Client: Authorization Code
    Client->>Google: Request Access Token with Authorization Code
    Google->>Client: Access Token
    Client->>GoogleAPI: Access User Profile with Access Token
    GoogleAPI->>Client: User Profile Data
    Client->>User: Log User In with Google Profile
```

## Conclusion

OAuth 2.0 serves as the backbone for social login systems, allowing third-party applications to authenticate users using their existing credentials from platforms like Google, Facebook, and others. By following the OAuth 2.0 flow, these applications securely access user data while avoiding direct handling of sensitive credentials.

This documentation provides a comprehensive overview of OAuth 2.0, how it integrates with social login providers, and the relevant sequence diagrams. Social logins simplify the user experience and reduce friction in sign-up processes while ensuring secure authorization flows.