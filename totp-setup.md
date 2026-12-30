# How TOTP Works (Like Google Authenticator)

TOTP (Time-Based One-Time Password) is the authentication mechanism used
by apps like **Google Authenticator**. It generates a 6-digit
verification code that changes every 30 seconds.

Let's understand how it works, from setup to login verification.

## 1. TOTP setup (user enables 2FA)

First, the server generates a secret key for the user. Both the server
and Google Authenticator will store the same secret.

``` mermaid
sequenceDiagram
    actor User
    participant App as Your Application
    participant Server
    participant GA as Google Authenticator

    User->>App: Enable 2FA
    App->>Server: Request 2FA setup
    Server->>Server: Generate secret key
    Server-->>App: Return secret + QR code
    App-->>User: Display QR code
    User->>GA: Scan QR code
    GA->>GA: Store secret key
    GA-->>User: Display 6-digit OTP
    User->>App: Enter OTP
    App->>Server: Verify OTP
    Server->>Server: Validate OTP using secret
    Server-->>App: 2FA enabled
```

**Important:** The QR code contains the secret key in an `otpauth://`
URI. Google Authenticator reads and stores that secret.

## 2. How Google Authenticator generates OTP

Google Authenticator doesn't need to contact your server every 30
seconds.

It generates OTP locally using three things:

1.  Secret key (shared during setup).
2.  Current Unix timestamp.
3.  TOTP algorithm (HMAC-based calculation).

``` mermaid
flowchart TD
    A[Stored Secret Key] --> D[TOTP Algorithm]
    B[Current Unix Timestamp] --> C[Divide timestamp by 30 seconds]
    C --> D
    D --> E[HMAC-SHA1]
    E --> F[Dynamic Truncation]
    F --> G[Convert to 6 digits]
    G --> H[Display OTP]
    H --> I[After 30 seconds]
    I --> B
```

For example:

  Time         Generated OTP
  ---------- ---------------
  10:00:00            482193
  10:00:30            719284
  10:01:00            105827
  10:01:30            638291

*These are illustrative codes, not actual generated OTPs.*

## 3. How login verification works

Now suppose the user logs in to your application.

The user enters their email and password, then the application asks for
a TOTP code.

``` mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Enter email and password
    Frontend->>Backend: Submit credentials
    Backend->>Database: Verify credentials
    Database-->>Backend: Credentials valid
    Backend-->>Frontend: Request 2FA code
    Frontend-->>User: Show OTP input
    User->>Frontend: Enter 6-digit code
    Frontend->>Backend: Submit OTP
    Backend->>Database: Retrieve user's TOTP secret
    Database-->>Backend: Return secret
    Backend->>Backend: Generate expected OTP
    Backend->>Backend: Compare submitted OTP
    alt OTP valid
        Backend-->>Frontend: Authentication successful
        Frontend-->>User: Login successful
    else OTP invalid
        Backend-->>Frontend: Authentication failed
        Frontend-->>User: Invalid OTP
    end
```

## 4. How does the backend know the correct OTP?

This is the most important concept.

The backend and Google Authenticator independently calculate the OTP
using the same:

-   Secret key.
-   Current time.
-   TOTP algorithm.

Because they use the same inputs, they generate the same code.

### Google Authenticator

``` text
Secret Key + Current Time
          |
          v
       482193
```

### Your Backend

``` text
Same Secret Key + Same Time
          |
          v
       482193
```

**Codes match → Verification successful.**

The backend doesn't receive the secret from Google Authenticator during
login. It already has its own copy stored securely.

## 5. What happens if the user's phone time is slightly different?

TOTP supports a small time window.

For example, your backend might accept:

-   Previous 30-second time window.
-   Current 30-second time window.
-   Next 30-second time window.

``` mermaid
flowchart TD
    A[User submits OTP] --> B[Backend checks OTP]
    B --> C{Matches current window?}
    C -->|Yes| D[Accept]
    C -->|No| E{Matches previous or next window?}
    E -->|Yes| D
    E -->|No| F[Reject]
```

## 6. What you need to implement in your backend

For a typical application, you need:

  Component           Responsibility
  ------------------- -----------------------------------------
  Secret generator    Generate a unique secret per user
  QR code generator   Generate QR code for authenticator apps
  TOTP library        Generate and verify OTP
  Database            Store encrypted TOTP secret
  2FA status          Track whether 2FA is enabled
  Backup codes        Allow account recovery
  Rate limiter        Prevent OTP brute-force attempts

**One important security rule:** Never store the TOTP secret as plain
text if you can avoid it. Encrypt it at rest and protect access to the
encryption key.

Also, don't enable 2FA immediately after displaying the QR code. First
ask the user to enter a valid OTP to prove that their authenticator has
successfully registered the secret.

## Key takeaway

Google Authenticator and your backend don't communicate with each other
during normal OTP generation. They independently generate the same
six-digit code using a shared secret and synchronized time. That's the
beauty of TOTP.
