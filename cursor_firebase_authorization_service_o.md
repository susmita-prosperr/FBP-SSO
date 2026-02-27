# Firebase authorization service overview
_Exported on 27/02/2026 at 13:38:49 GMT+5:30 from Cursor (2.4.35)_

---

**User**

This is the existing FirebaseAuthorizationService and authentication through OTP + mobile/email flow. 

Here is a detailed explanation of each function defined in the FirebaseAuthorizationService interface and how it works in the implementation:
generateAccessToken: 
Purpose: Generates a full Firebase access token for a mobile/employee user.How it works (3-step flow):
createCustomToken(...) — Builds a Firebase custom JWT with user claims (mobile, email, papiEmployeeId, papiOrgId, and role-based access_paths).
getIdToken(customToken) — Exchanges the custom token with Firebase's Identity Toolkit API (signInWithCustomToken) to get a short-lived ID token and a refresh token.
getAccessToken(refreshToken) — Exchanges the refresh token with Firebase's Secure Token API to get the final long-lived FirebaseAccessTokenContent (access token + refresh token + expiry).


generateAccessTokenCMS: 
Purpose: Generates a Firebase access token for a CMS (Content Management System) user — typically an admin/back-office user who logs in with email + password.How it works: Same 3-step flow as above, but uses createCustomTokenCMS(...) instead. This variant sets email and password as custom claims directly on the Firebase user (via setCustomUserClaims) and then creates a custom token from them. No role-based access_paths are embedded here.
3. generateNewAccessToken(String refreshToken):
Purpose: Refreshes an expired access token using a valid refresh token — the standard "token refresh" flow.How it works:
Calls getAccessToken(refreshToken) which hits Firebase's Secure Token API (/v1/token) with grant_type=refresh_token.
Maps the result into AccessTokenResponseContent (the app's own DTO).
If the refresh token is itself expired/revoked, Firebase returns a 400 Bad Request, which is caught and re-thrown as a user-visible REFRESH_TOKEN_REVOKED error.
4. decodeAccessToken:
Purpose: Validates an incoming access token and extracts the authenticated user's identity and permissions. This is the authorization gate used on every protected API call.How it works:
Uses Firebase Admin SDK's verifyIdToken(token) to cryptographically verify the token's signature and expiry.
Extracts the access_paths claim (a list of allowed API route patterns like "GET /employer/123/**") that was embedded during token generation.
Returns an AuthDecodedUser containing the userId (Firebase UID) and the list of permitted accessPaths.
If the token is invalid or expired, throws InvalidRequestException.
5. createFirebaseUserByMobile: 

Purpose: Registers a new Firebase user identified by their phone number.How it works: Creates a CreateRequest with the app's internal userId as the Firebase UID and the mobile number as the phone number. Calls firebaseAuth.createUser(...) to provision the account in Firebase. Any failure wraps the exception as a RuntimeException.

6. createFirebaseUserByEmail:

Purpose: Registers a new Firebase user identified by email only (no password).How it works: Same as createFirebaseUserByMobile, but sets the email instead of a phone number. Useful when a user account needs to exist in Firebase but password-based login is not required at creation time.

7. createFirebaseUserByEmailAndPassword:

Purpose: Registers a new Firebase user with both email and password — typically used for CMS/admin users.How it works: Builds a CreateRequest with UID, lowercased email, and password. Unlike the other two create methods, exceptions are declared and propagated to the caller (not silently wrapped), giving the caller control over error handling.

8. deleteFirebaseUser and revokeRefreshTokens:


So, there are total 3 types of tokens are there for server->firebase->client api call

Stage 1           Stage 2              		Stage 3
Custom Token  →  ID Token +       →   		Final Access Token
(short-lived)    Refresh Token        			+ New Refresh Token
                 	(from Firebase)      				(long-lived)
It is sent to firebase	Firebase's /v1/token endpoint
signInWithCustomToken
endpoint


accessToken — what the mobile client uses to call your APIs
refreshToken — a new refresh token (rotated) for future refreshes
expirationTime — when the access token expires


Token
Created By
Purpose
Lifespan
Custom Token
Your server
Vouch for user to Firebase
~1 hour, one-time use
ID Token
Firebase
Verify identity
~1 hour
Access Token
Firebase
Client uses this for API calls
~1 hour
Refresh Token
Firebase
Get new access tokens without re-login
Long-lived



This is the total firebase service flow:
generateAccessToken(mobile, email, userId, papiEmployeeId, papiOrgId)
         │
         ▼
createCustomToken(...)
  ├─ Build claims map (mobile, email, papiEmployeeId, papiOrgId)
  ├─ Fetch access_paths from DB based on user's role
  └─ firebaseAuth.createCustomToken(userId, claims)
         │  Firebase Admin SDK signs a JWT using Service Account key
         │
         ▼  returns String "eyJhbGci...."  ← Custom Token
         │
         ▼
getIdToken(customToken)
  ├─ Puts customToken in HTTP POST body
  └─ POST → identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken
         │  Firebase verifies signature, reads claims, creates session
         │
         ▼  returns IdTokenContent { idToken, refreshToken }
         │                                    │
         │                    only this is kept ▼
         ▼
getAccessToken(refreshToken)
  └─ POST → securetoken.googleapis.com/v1/token
         │
         ▼  returns FirebaseAccessTokenContent
              { accessToken, refreshToken, expirationTime, userId }
                      ↑
              This is what the CLIENT receives and uses


And this is the full Login Flow:

Client sends: { mobileNumber, otp }
        │
        ▼
Step 1 — OTP Verification
  isValidOtp(mobileNumber, otp)
  └─ checks DynamoDB: does stored OTP match submitted OTP?
  └─ returns true/false only
        │
        ▼ (only if OTP is valid)
Step 2 — Fetch userId from DB
  userService.findAppUserByMobileNumber(mobileNumber)
  └─ queries User table by mobile number
  └─ returns User object with its pre-existing ID (UUID)
        │
        ▼
Step 3 — Generate Firebase Token
  generateAccessToken(mobile, email, user.getId(), ...)
                                      ↑
                              userId from DB, NOT from OTP
        │
        ▼
Step 4 — Return to Client
  { userId, accessToken, refreshToken, expirationTime }





Make a document with proper flow diagram readable format and dont add any files in the repo. give it here





---

**Cursor**

# Firebase Authorization & OTP Login Flow — Complete Documentation

---

## 1. Token Lifecycle Overview

There are **3 stages** of tokens in the server-to-Firebase-to-client flow:

```
┌──────────────────┐      ┌─────────────────────┐      ┌──────────────────────────┐
│   STAGE 1        │      │   STAGE 2            │      │   STAGE 3                │
│                  │      │                      │      │                          │
│  Custom Token    │ ───▶ │  ID Token            │ ───▶ │  Final Access Token      │
│  (short-lived)   │      │  + Refresh Token     │      │  + New Refresh Token     │
│                  │      │  (from Firebase)     │      │  (long-lived)            │
└──────────────────┘      └─────────────────────┘      └──────────────────────────┘
   Created by:               Created by:                  Created by:
   Your Server               Firebase Identity             Firebase Secure
   (Admin SDK)               Toolkit API                   Token API
```

### Token Summary Table

| Token | Created By | Purpose | Lifespan |
|-------|-----------|---------|----------|
| **Custom Token** | Your server (Firebase Admin SDK) | Vouch for the user to Firebase | ~1 hour, one-time use |
| **ID Token** | Firebase (Identity Toolkit) | Verify identity | ~1 hour |
| **Access Token** | Firebase (Secure Token API) | Client uses this for API calls | ~1 hour |
| **Refresh Token** | Firebase (Secure Token API) | Get new access tokens without re-login | Long-lived |

**What the client ultimately receives:**
- `accessToken` — used to call your protected APIs
- `refreshToken` — used to silently obtain a new access token when the current one expires
- `expirationTime` — when the access token expires

---

## 2. FirebaseAuthorizationService — Function-by-Function Breakdown

### 2.1 `generateAccessToken(mobile, email, userId, papiEmployeeId, papiOrgId)`

**Purpose:** Generates a full Firebase access token for a mobile/employee user.

**Flow (3 steps):**

```
generateAccessToken(mobile, email, userId, papiEmployeeId, papiOrgId)
│
├──▶ Step A: createCustomToken(userId, mobile, email, papiEmployeeId, papiOrgId)
│       │
│       ├─ Build claims map:
│       │     { mobile, email, papiEmployeeId, papiOrgId }
│       │
│       ├─ Fetch access_paths from DB based on user's role
│       │     e.g. ["GET /employer/123/**", "POST /employee/**"]
│       │
│       └─ firebaseAuth.createCustomToken(userId, claims)
│              │
│              └─▶ Returns: Custom Token (JWT signed by service account)
│                    "eyJhbGci...."
│
├──▶ Step B: getIdToken(customToken)
│       │
│       ├─ HTTP POST to:
│       │     identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken
│       │
│       └─ Firebase verifies signature, reads claims, creates session
│              │
│              └─▶ Returns: IdTokenContent { idToken, refreshToken }
│                                              │
│                              (only refreshToken is kept)
│
└──▶ Step C: getAccessToken(refreshToken)
        │
        ├─ HTTP POST to:
        │     securetoken.googleapis.com/v1/token
        │     Body: grant_type=refresh_token&refresh_token=<token>
        │
        └─▶ Returns: FirebaseAccessTokenContent
               {
                 accessToken,      ◄── client uses this for API calls
                 refreshToken,     ◄── rotated refresh token
                 expirationTime,   ◄── when access token expires
                 userId
               }
```

---

### 2.2 `generateAccessTokenCMS(email, password, userId)`

**Purpose:** Generates a Firebase access token for a CMS/admin/back-office user who logs in with email + password.

**Flow:** Same 3-step process as above, but uses `createCustomTokenCMS(...)` instead:

```
generateAccessTokenCMS(email, password, userId)
│
├──▶ createCustomTokenCMS(userId, email, password)
│       │
│       ├─ Sets email and password as custom claims on the Firebase user
│       │     via firebaseAuth.setCustomUserClaims(uid, claims)
│       │
│       └─ firebaseAuth.createCustomToken(userId, claims)
│              (No role-based access_paths embedded)
│
├──▶ getIdToken(customToken)         ◄── same as above
│
└──▶ getAccessToken(refreshToken)    ◄── same as above
```

**Key difference:** No `access_paths` are embedded in the token. CMS users are authorized differently.

---

### 2.3 `generateNewAccessToken(refreshToken)`

**Purpose:** Refreshes an expired access token using a valid refresh token — the standard "silent refresh" flow.

```
generateNewAccessToken(refreshToken)
│
├──▶ getAccessToken(refreshToken)
│       │
│       └─ POST → securetoken.googleapis.com/v1/token
│              Body: grant_type=refresh_token
│
├─── Success ──▶ Returns: AccessTokenResponseContent
│                  { accessToken, refreshToken, expirationTime }
│
└─── Failure ──▶ Firebase returns HTTP 400 Bad Request
                   │
                   └─▶ Caught and re-thrown as:
                         InvalidRequestException(REFRESH_TOKEN_REVOKED)
                         (user-visible error, forces re-login)
```

---

### 2.4 `decodeAccessToken(token)`

**Purpose:** Validates an incoming access token and extracts the user's identity and permissions. This is the **authorization gate** used on every protected API call.

```
decodeAccessToken(token)
│
├──▶ firebaseAuth.verifyIdToken(token)
│       │
│       ├─ Cryptographically verifies:
│       │     ✓ Token signature (against Firebase public keys)
│       │     ✓ Token expiry
│       │     ✓ Token audience & issuer
│       │
│       └─▶ Returns: FirebaseToken (decoded JWT payload)
│
├──▶ Extract access_paths claim
│       │
│       └─ e.g. ["GET /employer/123/**", "POST /employee/**"]
│
├──▶ Build and return AuthDecodedUser
│       {
│         userId: <Firebase UID>,
│         accessPaths: [<list of permitted route patterns>]
│       }
│
└─── On any error ──▶ throws InvalidRequestException
                        (token invalid, expired, or tampered)
```

---

### 2.5 Firebase User Creation Methods

```
┌─────────────────────────────────┐
│  createFirebaseUserByMobile     │
│                                 │
│  Input: userId, mobileNumber    │
│                                 │
│  ┌───────────────────────┐      │
│  │ CreateRequest          │      │
│  │   .setUid(userId)      │      │
│  │   .setPhoneNumber(mob) │      │
│  └───────────┬────────────┘      │
│              ▼                   │
│  firebaseAuth.createUser(req)    │
│                                  │
│  Error: wrapped as               │
│         RuntimeException         │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│  createFirebaseUserByEmail      │
│                                 │
│  Input: userId, email           │
│                                 │
│  ┌───────────────────────┐      │
│  │ CreateRequest          │      │
│  │   .setUid(userId)      │      │
│  │   .setEmail(email)     │      │
│  └───────────┬────────────┘      │
│              ▼                   │
│  firebaseAuth.createUser(req)    │
│                                  │
│  Error: wrapped as               │
│         RuntimeException         │
└─────────────────────────────────┘

┌──────────────────────────────────────┐
│  createFirebaseUserByEmailAndPassword│
│                                      │
│  Input: userId, email, password      │
│                                      │
│  ┌─────────────────────────────┐     │
│  │ CreateRequest                │     │
│  │   .setUid(userId)            │     │
│  │   .setEmail(email.lowercase) │     │
│  │   .setPassword(password)     │     │
│  └───────────┬──────────────────┘     │
│              ▼                        │
│  firebaseAuth.createUser(req)         │
│                                       │
│  Error: declared & propagated         │
│         (caller controls handling)    │
└──────────────────────────────────────┘
```

---

### 2.6 `deleteFirebaseUser(userId)` and `revokeRefreshTokens(userId)`

```
deleteFirebaseUser(userId)              revokeRefreshTokens(userId)
│                                       │
└──▶ firebaseAuth.deleteUser(uid)       └──▶ firebaseAuth.revokeRefreshTokens(uid)
                                                │
                                                └─ All existing refresh tokens
                                                   for this user become invalid.
                                                   Next API call with old token
                                                   returns REFRESH_TOKEN_REVOKED.
```

---

## 3. Full OTP + Mobile Login Flow (End-to-End)

This is the complete journey from the client submitting an OTP to receiving a usable access token:

```
╔══════════════════════════════════════════════════════════════════════════╗
║                        CLIENT (Mobile App)                             ║
║                                                                        ║
║   User enters: { mobileNumber: "+91XXXXXXXXXX", otp: "123456" }       ║
║                                                                        ║
╚══════════════════════════════════╤═══════════════════════════════════════╝
                                   │
                                   ▼
          ┌────────────────────────────────────────────┐
          │         STEP 1 — OTP Verification          │
          │                                            │
          │  isValidOtp(mobileNumber, otp)             │
          │     │                                      │
          │     ├─ Query DynamoDB for stored OTP        │
          │     │  matching this mobile number          │
          │     │                                      │
          │     ├─ Compare: stored OTP == submitted OTP │
          │     │                                      │
          │     └─▶ Returns: true / false              │
          │                                            │
          └──────────────────┬─────────────────────────┘
                             │
                     ┌───────┴───────┐
                     │  OTP Valid?   │
                     └───────┬───────┘
                    No ◄─────┤─────▶ Yes
                     │               │
                     ▼               ▼
              Return Error    Continue to Step 2
              (401/400)
                             │
                             ▼
          ┌────────────────────────────────────────────┐
          │       STEP 2 — Fetch User from DB          │
          │                                            │
          │  userService.findAppUserByMobileNumber(    │
          │      mobileNumber                          │
          │  )                                         │
          │     │                                      │
          │     ├─ Query User table by mobile number   │
          │     │                                      │
          │     └─▶ Returns: User object               │
          │            {                               │
          │              id: "uuid-...",    ◄── pre-   │
          │              mobile: "+91...",   existing   │
          │              email: "...",       user ID    │
          │              papiEmployeeId,               │
          │              papiOrgId                     │
          │            }                               │
          │                                            │
          │  NOTE: userId comes from YOUR database,    │
          │        NOT from the OTP payload.            │
          │                                            │
          └──────────────────┬─────────────────────────┘
                             │
                             ▼
          ┌────────────────────────────────────────────┐
          │     STEP 3 — Generate Firebase Token       │
          │                                            │
          │  generateAccessToken(                      │
          │      mobile,                               │
          │      email,                                │
          │      user.getId(),    ◄── from DB          │
          │      papiEmployeeId,                       │
          │      papiOrgId                             │
          │  )                                         │
          │     │                                      │
          │     ├─▶ createCustomToken(...)              │
          │     │      └─ signs JWT with claims         │
          │     │                                      │
          │     ├─▶ getIdToken(customToken)             │
          │     │      └─ Firebase verifies & returns   │
          │     │         idToken + refreshToken        │
          │     │                                      │
          │     └─▶ getAccessToken(refreshToken)        │
          │            └─ Firebase returns final        │
          │               access token + refresh token  │
          │                                            │
          └──────────────────┬─────────────────────────┘
                             │
                             ▼
          ┌────────────────────────────────────────────┐
          │       STEP 4 — Return to Client            │
          │                                            │
          │  Response:                                 │
          │  {                                         │
          │    userId:         "uuid-...",              │
          │    accessToken:    "eyJhbGci...",           │
          │    refreshToken:   "AMf-vBx...",           │
          │    expirationTime: "3600"                   │
          │  }                                         │
          │                                            │
          └────────────────────────────────────────────┘
                             │
                             ▼
╔══════════════════════════════════════════════════════════════════════════╗
║                        CLIENT (Mobile App)                             ║
║                                                                        ║
║   Stores accessToken + refreshToken locally                            ║
║   Uses accessToken in Authorization header for all API calls           ║
║   When accessToken expires → calls refresh endpoint with refreshToken  ║
║                                                                        ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## 4. Token Refresh Flow (Post-Login)

When the client's access token expires (after ~1 hour), it silently refreshes:

```
Client detects: accessToken expired (or gets 401)
│
├──▶ POST /api/refresh
│       Body: { refreshToken: "AMf-vBx..." }
│
│       Server calls:
│       generateNewAccessToken(refreshToken)
│          │
│          └──▶ getAccessToken(refreshToken)
│                  │
│                  └─ POST → securetoken.googleapis.com/v1/token
│
├─── Success ──────────────────────────────────────┐
│    Response:                                     │
│    {                                             │
│      accessToken:    "eyJhbG...(new)",           │
│      refreshToken:   "AMf-vB...(rotated)",       │
│      expirationTime: "3600"                      │
│    }                                             │
│                                                  │
│    Client replaces stored tokens with new ones   │
└──────────────────────────────────────────────────┘
│
└─── Failure (refresh token revoked) ──────────────┐
     Response: 400 / REFRESH_TOKEN_REVOKED          │
                                                    │
     Client must: redirect user to login screen     │
     User must: re-enter mobile + OTP               │
└───────────────────────────────────────────────────┘
```

---

## 5. API Request Authorization Flow

Every protected API call goes through `decodeAccessToken`:

```
Client sends:
  GET /api/employer/123/employees
  Authorization: Bearer eyJhbGci...
│
▼
Server middleware / filter
│
├──▶ decodeAccessToken(token)
│       │
│       ├─ verifyIdToken(token)  ──▶  ✓ valid signature
│       │                             ✓ not expired
│       │                             ✓ correct audience
│       │
│       ├─ Extract access_paths:
│       │     ["GET /employer/123/**"]
│       │
│       └─ Return AuthDecodedUser {
│              userId: "uuid-...",
│              accessPaths: ["GET /employer/123/**"]
│          }
│
├──▶ Path matching:
│       Requested: GET /employer/123/employees
│       Allowed:   GET /employer/123/**
│       Result:    ✓ MATCH → proceed
│
└──▶ Execute business logic → return response
```

---

## 6. CMS Login Flow (Email + Password)

```
CMS Admin sends: { email, password }
│
▼
Server:
├──▶ Validate credentials against your DB
│
├──▶ generateAccessTokenCMS(email, password, userId)
│       │
│       ├─▶ createCustomTokenCMS(userId, email, password)
│       │      ├─ setCustomUserClaims(uid, {email, password})
│       │      └─ createCustomToken(userId, claims)
│       │
│       ├─▶ getIdToken(customToken)
│       │
│       └─▶ getAccessToken(refreshToken)
│
└──▶ Return { accessToken, refreshToken, expirationTime }
```

---

## 7. Summary: All Entry Points at a Glance

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FirebaseAuthorizationService                     │
├─────────────────────────┬───────────────────────────────────────────┤
│  TOKEN GENERATION       │                                           │
│                         │                                           │
│  generateAccessToken    │  Mobile/Employee login (OTP flow)         │
│  generateAccessTokenCMS │  CMS/Admin login (email+password)        │
│  generateNewAccessToken │  Silent token refresh                     │
├─────────────────────────┼───────────────────────────────────────────┤
│  TOKEN VALIDATION       │                                           │
│                         │                                           │
│  decodeAccessToken      │  Authorize every protected API call       │
├─────────────────────────┼───────────────────────────────────────────┤
│  USER MANAGEMENT        │                                           │
│                         │                                           │
│  createFirebaseUser     │  ByMobile / ByEmail / ByEmailAndPassword  │
│  deleteFirebaseUser     │  Remove user from Firebase                │
│  revokeRefreshTokens    │  Invalidate all sessions for a user       │
└─────────────────────────┴───────────────────────────────────────────┘
```

---

This covers the entire Firebase authorization and OTP login architecture. The key takeaway is the **3-stage token pipeline** (Custom Token → ID Token → Access Token) and how the OTP verification is completely separate from Firebase — your server validates the OTP against DynamoDB first, then uses the pre-existing user ID from your own database to mint a Firebase custom token.

---

**User**

can you create these diagrams using creating commands for sequencediagram.org

---

**Cursor**

Let me review the code to make sure the diagrams accurately reflect the implementation.

Now let me check the site's syntax format to make sure I provide the correct commands.

Now I have the full syntax reference. Here are all the diagrams as sequencediagram.org source code:

---

## Diagram 1: Generate Access Token (Mobile/Employee Login)

Copy-paste this into sequencediagram.org:

```
title Generate Access Token (Mobile/Employee User)

participant "**Your Server**" as Server
database "**PostgreSQL DB**" as DB
participant "**Firebase\nAdmin SDK**" as AdminSDK
participant "**Identity Toolkit\n(googleapis.com)**" as IdToolkit
participant "**Secure Token API\n(googleapis.com)**" as TokenAPI

note over Server:generateAccessToken(\nmobile, email, userId,\npapiEmployeeId, papiOrgId)

==Step A: Create Custom Token==

activate Server
Server-DB:Fetch access_paths\nfor user's role
activate DB
DB--Server:List<Role> + employerId
deactivate DB

note right of Server:Build claims map:\n{ mobile, email,\npapiEmployeeId, papiOrgId,\naccess_paths: [...] }

Server-AdminSDK:createCustomToken(userId, claims)
activate AdminSDK
note right of AdminSDK:Signs JWT using\nService Account key
AdminSDK--Server:Custom Token\n"eyJhbGci...."
deactivate AdminSDK

==Step B: Exchange for ID Token==

Server-IdToolkit:POST /v1/accounts:\nsignInWithCustomToken\n{ token, returnSecureToken: true }
activate IdToolkit
note right of IdToolkit:Verifies signature,\nreads claims,\ncreates session
IdToolkit--Server:{ idToken, refreshToken }
deactivate IdToolkit

note over Server:Discard idToken,\nkeep refreshToken only

==Step C: Exchange for Access Token==

Server-TokenAPI:POST /v1/token\n{ grant_type: refresh_token,\nrefreshToken }
activate TokenAPI
TokenAPI--Server:FirebaseAccessTokenContent\n{ accessToken, refreshToken,\nexpirationTime, userId }
deactivate TokenAPI
deactivate Server

note over Server #lightgreen:Return to caller:\n{ accessToken, refreshToken,\nexpirationTime, userId }
```

---

## Diagram 2: Generate Access Token CMS (Admin/Email+Password Login)

```
title Generate Access Token CMS (Admin User)

participant "**Your Server**" as Server
participant "**Firebase\nAdmin SDK**" as AdminSDK
participant "**Identity Toolkit\n(googleapis.com)**" as IdToolkit
participant "**Secure Token API\n(googleapis.com)**" as TokenAPI

note over Server:generateAccessTokenCMS(\nemail, password, userId)

==Step A: Create Custom Token (CMS)==

activate Server
Server-AdminSDK:setCustomUserClaims(userId,\n{ email, password })
activate AdminSDK
AdminSDK--Server:OK
deactivate AdminSDK

Server-AdminSDK:createCustomToken(userId,\n{ email, password })
activate AdminSDK
note right of AdminSDK:No access_paths\nembedded for CMS
AdminSDK--Server:Custom Token
deactivate AdminSDK

==Step B: Exchange for ID Token==

Server-IdToolkit:POST /v1/accounts:\nsignInWithCustomToken
activate IdToolkit
IdToolkit--Server:{ idToken, refreshToken }
deactivate IdToolkit

==Step C: Exchange for Access Token==

Server-TokenAPI:POST /v1/token\n{ grant_type: refresh_token }
activate TokenAPI
TokenAPI--Server:{ accessToken, refreshToken,\nexpirationTime, userId }
deactivate TokenAPI
deactivate Server

note over Server #lightgreen:Return to caller
```

---

## Diagram 3: Full OTP + Mobile Login Flow (End-to-End)

```
title Full OTP + Mobile Login Flow

actor "**Mobile App\n(Client)**" as Client
participant "**API Server**" as Server
database "**DynamoDB**" as Dynamo
database "**PostgreSQL\nUser Table**" as UserDB
participant "**Firebase\nAdmin SDK**" as AdminSDK
participant "**Identity Toolkit\n(googleapis.com)**" as IdToolkit
participant "**Secure Token API\n(googleapis.com)**" as TokenAPI

Client-Server:POST /auth/login\n{ mobileNumber, otp }
activate Server

==Step 1: OTP Verification==

Server-Dynamo:getItem(mobileNumber)
activate Dynamo
Dynamo--Server:OTPDetails\n{ otp, attempts }
deactivate Dynamo

alt OTP matches & attempts < 3
note over Server #lightgreen:OTP Valid ✓

Server-Dynamo:deleteOtp(mobileNumber)

else OTP invalid or max attempts
note over Server #salmon:OTP Invalid ✗
Server--Client:401 / 400 Error\n"verification code invalid"
end

==Step 2: Fetch User from DB==

Server-UserDB:findAppUserByMobileNumber(\nmobileNumber)
activate UserDB
UserDB--Server:User { id, mobile,\nemail, papiEmployeeId,\npapiOrgId }
deactivate UserDB

note over Server:userId comes from\nYOUR database,\nNOT from OTP payload

==Step 3: Generate Firebase Token==

Server-AdminSDK:createCustomToken(\nuserId, claims)
activate AdminSDK
AdminSDK--Server:Custom Token (JWT)
deactivate AdminSDK

Server-IdToolkit:POST signInWithCustomToken
activate IdToolkit
IdToolkit--Server:{ idToken, refreshToken }
deactivate IdToolkit

Server-TokenAPI:POST /v1/token\n{ grant_type: refresh_token }
activate TokenAPI
TokenAPI--Server:{ accessToken,\nrefreshToken,\nexpirationTime }
deactivate TokenAPI

==Step 4: Return to Client==

Server--Client:200 OK\n{ userId, accessToken,\nrefreshToken, expirationTime }
deactivate Server

note over Client #lightblue:Stores accessToken\n+ refreshToken locally.\nUses accessToken in\nAuthorization header\nfor all API calls.
```

---

## Diagram 4: Token Refresh Flow

```
title Token Refresh Flow

actor "**Mobile App\n(Client)**" as Client
participant "**API Server**" as Server
participant "**Secure Token API\n(googleapis.com)**" as TokenAPI

note over Client:accessToken expired\n(~1 hour) or got 401

Client-Server:POST /auth/refresh-token\n{ refreshToken }
activate Server

Server-TokenAPI:POST /v1/token\n{ grant_type: refresh_token,\nrefreshToken }
activate TokenAPI

alt Success
TokenAPI--Server:{ accessToken (new),\nrefreshToken (rotated),\nexpirationTime }
deactivate TokenAPI
Server--Client:200 OK\n{ accessToken, refreshToken,\nexpirationTime }
note over Client #lightgreen:Replace stored tokens\nwith new ones

else Refresh token revoked/expired
TokenAPI--Server:400 Bad Request
Server--Client:Error\nREFRESH_TOKEN_REVOKED
deactivate Server
note over Client #salmon:Redirect to login screen.\nUser must re-enter\nmobile + OTP.
end
```

---

## Diagram 5: API Request Authorization (decodeAccessToken)

```
title API Request Authorization Flow

actor "**Mobile App\n(Client)**" as Client
participant "**API Server\n(Filter/Middleware)**" as Server
participant "**Firebase\nAdmin SDK**" as AdminSDK

Client-Server:GET /employer/123/employees\nAuthorization: Bearer eyJhbG...
activate Server

==Token Verification==

Server-AdminSDK:verifyIdToken(token)
activate AdminSDK

alt Token valid
note right of AdminSDK:✓ Valid signature\n✓ Not expired\n✓ Correct audience
AdminSDK--Server:FirebaseToken\n{ uid, claims }
deactivate AdminSDK

note over Server:Extract access_paths\nfrom claims:\n["GET /employer/123/**"]

==Path Matching==

note over Server:Requested:\nGET /employer/123/employees\n\nAllowed:\nGET /employer/123/**\n\nResult: ✓ MATCH

Server-Server:Execute business logic
Server--Client:200 OK + response body

else Token invalid/expired
AdminSDK--Server:FirebaseAuthException
deactivate AdminSDK
Server--Client:401 Unauthorized\nInvalidRequestException
deactivate Server
end
```

---

## Diagram 6: Firebase User Creation Methods

```
title Firebase User Creation Methods

participant "**Your Server**" as Server
participant "**Firebase\nAdmin SDK**" as AdminSDK

==createFirebaseUserByMobile==

activate Server
note over Server:createFirebaseUserByMobile(\nmobile, userId)
Server-AdminSDK:createUser(\n{ uid: userId,\nphoneNumber: mobile })
activate AdminSDK
AdminSDK--Server:UserRecord
deactivate AdminSDK
note right of Server:Error → RuntimeException

==createFirebaseUserByEmail==

note over Server:createFirebaseUserByEmail(\nemail, userId)
Server-AdminSDK:createUser(\n{ uid: userId,\nemail: email })
activate AdminSDK
AdminSDK--Server:UserRecord
deactivate AdminSDK
note right of Server:Error → RuntimeException

==createFirebaseUserByEmailAndPassword==

note over Server:createFirebaseUserByEmailAndPassword(\nemail, password, userId)
Server-AdminSDK:createUser(\n{ uid: userId,\nemail: email.lowercase,\npassword: password })
activate AdminSDK
AdminSDK--Server:UserRecord
deactivate AdminSDK
note right of Server:Error → declared,\npropagated to caller
deactivate Server
```

---

## Diagram 7: OTP Generation Flow (Mobile + Email)

```
title OTP Generation Flow

actor "**Client**" as Client
participant "**API Server**" as Server
database "**DynamoDB**" as Dynamo
participant "**SMS Service\n(SNS/Bolna)**" as SMS
participant "**Email Service**" as Email

==Mobile OTP Flow==

Client-Server:POST /auth/generate-otp\n{ countryCode, mobileNumber,\notpType: MOBILE }
activate Server

Server-Dynamo:getItem(mobileNumber)
activate Dynamo
Dynamo--Server:OTPDetails (or null)
deactivate Dynamo

alt No existing OTP
note over Server:Generate random OTP\n(111111–999999)
Server-Dynamo:persistOtp({ otp, mobileNumber })
Server-SMS:sendOtpSMS(mobileNumber, otp)\nvia AWS SNS
activate SMS
SMS--Server:OK
deactivate SMS

else OTP exists but expired
Server-Dynamo:deleteOtp(mobileNumber)
note over Server:Generate new OTP
Server-Dynamo:persistOtp({ otp, mobileNumber })
Server-SMS:bolnaService.makeCall(\nmobileNumber, otp)
activate SMS
SMS--Server:OK
deactivate SMS

else OTP exists and still valid
note over Server #yellow:Already sent (code 410)
end

Server--Client:{ message, code: 200/410 }
deactivate Server

==Email OTP Flow==

Client-Server:POST /auth/generate-otp\n{ email, otpType: EMAIL }
activate Server

Server-Dynamo:getItem(email)
activate Dynamo
Dynamo--Server:OTPDetails (or null)
deactivate Dynamo

note over Server:Generate random OTP
Server-Dynamo:persistOtp({ otp, email })
Server-Email:sendEmailNotification(\n{ email, otp })
activate Email
Email--Server:OK
deactivate Email

Server--Client:{ message: "otp sent to email",\ncode: 200 }
deactivate Server
```

---

## How to use

1. Go to [sequencediagram.org](https://sequencediagram.org)
2. Clear the default text in the source editor (left panel)
3. Paste any of the diagram source blocks above
4. The diagram renders instantly in the right panel
5. Use the export button to save as SVG, PNG, or PDF

Each diagram is self-contained — paste them one at a time to view each flow separately.

---

**User**

Can you write in a way Firebase Authorization & OTP Login Flow — Complete Documentation so that i am able to copy and paste in docx and it should be formatted in a good way and presentable way

---

**Cursor**

Here's the complete document formatted for clean copy-paste into a Word document:

---

**Firebase Authorization & OTP Login Flow — Complete Documentation**

*Prosperr FBP Platform — Internal Technical Reference*

---

**Document Version:** 1.0
**Last Updated:** February 27, 2026
**Author:** Engineering Team

---

**Table of Contents**

1. Overview
2. Token Lifecycle
3. FirebaseAuthorizationService — Function Reference
   - 3.1 generateAccessToken
   - 3.2 generateAccessTokenCMS
   - 3.3 generateNewAccessToken
   - 3.4 decodeAccessToken
   - 3.5 createFirebaseUserByMobile
   - 3.6 createFirebaseUserByEmail
   - 3.7 createFirebaseUserByEmailAndPassword
   - 3.8 deleteFirebaseUser
   - 3.9 revokeRefreshTokens
4. Full OTP + Mobile Login Flow (End-to-End)
5. Token Refresh Flow
6. API Request Authorization Flow
7. CMS Login Flow (Email + Password)
8. OTP Generation Flow
9. Role-Based Access Paths
10. Sequence Diagrams (sequencediagram.org)

---

**1. Overview**

The Firebase Authorization Service is the central authentication and authorization layer of the Prosperr FBP platform. It manages three key responsibilities:

- **Token Generation** — Creating and issuing Firebase-backed access tokens for mobile users (via OTP) and CMS/admin users (via email + password).
- **Token Validation** — Verifying incoming access tokens on every protected API call and extracting the user's identity and permissions.
- **User Management** — Creating, deleting, and revoking Firebase user accounts and their sessions.

The system uses a 3-stage token pipeline where the server creates a custom token, exchanges it with Firebase for an ID token and refresh token, and then exchanges the refresh token for the final access token that the client uses.

---

**2. Token Lifecycle**

There are three stages of tokens in the server-to-Firebase-to-client flow:

| Stage | Token | Created By | Purpose | Lifespan |
|-------|-------|-----------|---------|----------|
| Stage 1 | Custom Token | Your Server (Firebase Admin SDK) | Vouch for the user to Firebase; contains custom claims | ~1 hour, one-time use |
| Stage 2 | ID Token + Refresh Token | Firebase Identity Toolkit API | Verify identity; the ID token is discarded, only the refresh token is kept | ID Token: ~1 hour |
| Stage 3 | Access Token + Refresh Token | Firebase Secure Token API | Client uses the access token for API calls; refresh token is rotated | Access Token: ~1 hour; Refresh Token: long-lived |

**What the client ultimately receives:**

| Field | Description |
|-------|-------------|
| accessToken | The token the mobile/web client includes in the Authorization header for every API call |
| refreshToken | Used to silently obtain a new access token when the current one expires, without requiring the user to log in again |
| expirationTime | The number of seconds until the access token expires (typically 3600) |
| userId | The Firebase UID of the authenticated user |

---

**3. FirebaseAuthorizationService — Function Reference**

**Interface:** io.prosperr.fbp.services.internal.firebase.FirebaseAuthorizationService
**Implementation:** io.prosperr.fbp.services.internal.firebase.impl.FirebaseAuthorizationServiceImpl

---

**3.1 generateAccessToken**

- **Signature:** FirebaseAccessTokenContent generateAccessToken(String mobile, String email, String userId, String papiEmployeeId, String papiOrgId)
- **Purpose:** Generates a full Firebase access token for a mobile/employee user.
- **Used By:** Mobile app login flow (after OTP verification).

**How it works (3-step flow):**

Step A — createCustomToken:
1. Builds a claims map containing: mobile, email, papiEmployeeId, papiOrgId.
2. Fetches the user's active roles from the database (ADMIN, HR, PAYROLL).
3. Generates role-based access_paths (a list of allowed API route patterns like "GET /employer/123/**").
4. Calls firebaseAuth.createCustomToken(userId, claims) which signs a JWT using the service account key.
5. Returns a Custom Token string.

Step B — getIdToken:
1. Sends the custom token in an HTTP POST to identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken.
2. Firebase verifies the signature, reads the claims, and creates a session.
3. Returns an IdTokenContent containing an idToken and a refreshToken.
4. The idToken is discarded; only the refreshToken is kept.

Step C — getAccessToken:
1. Sends the refresh token in an HTTP POST to securetoken.googleapis.com/v1/token with grant_type=refresh_token.
2. Firebase returns a FirebaseAccessTokenContent containing the final accessToken, a rotated refreshToken, expirationTime, and userId.
3. This is what the client receives and uses.

---

**3.2 generateAccessTokenCMS**

- **Signature:** FirebaseAccessTokenContent generateAccessTokenCMS(String email, String password, String userId)
- **Purpose:** Generates a Firebase access token for a CMS (Content Management System) user — typically an admin or back-office user who logs in with email + password.
- **Used By:** CMS/admin portal login.

**How it works:**

Same 3-step flow as generateAccessToken, but uses createCustomTokenCMS instead of createCustomToken.

**Key differences from generateAccessToken:**
- Sets email and password as custom claims on the Firebase user via firebaseAuth.setCustomUserClaims(userId, claims).
- Then creates a custom token from those claims.
- No role-based access_paths are embedded in the token. CMS users are authorized through a different mechanism.

---

**3.3 generateNewAccessToken**

- **Signature:** AccessTokenResponseContent generateNewAccessToken(String refreshToken)
- **Purpose:** Refreshes an expired access token using a valid refresh token — the standard "silent refresh" flow.
- **Used By:** Token refresh endpoint called by the client when the access token expires.

**How it works:**

1. Calls getAccessToken(refreshToken), which hits Firebase's Secure Token API (/v1/token) with grant_type=refresh_token.
2. Maps the result into an AccessTokenResponseContent (the application's own DTO) containing: accessToken, refreshToken (rotated), expirationTime, and userId.

**Error handling:**
- If the refresh token is expired or revoked, Firebase returns an HTTP 400 Bad Request.
- This is caught and re-thrown as a UserVisibleException with error code REFRESH_TOKEN_REVOKED.
- The client must redirect the user to the login screen to re-authenticate.

---

**3.4 decodeAccessToken**

- **Signature:** AuthDecodedUser decodeAccessToken(String token)
- **Purpose:** Validates an incoming access token and extracts the authenticated user's identity and permissions. This is the authorization gate used on every protected API call.
- **Used By:** API middleware/filter on every incoming authenticated request.

**How it works:**

1. Calls firebaseAuth.verifyIdToken(token) from the Firebase Admin SDK.
2. Firebase cryptographically verifies the token's signature against Firebase's public keys, checks the token's expiry, and validates the audience and issuer.
3. Extracts the access_paths claim from the decoded token — a list of allowed API route patterns (e.g., "GET /employer/123/**", "POST /employee/**") that were embedded during token generation.
4. Returns an AuthDecodedUser containing:
   - userId: The Firebase UID.
   - accessPaths: The list of permitted route patterns.

**Error handling:**
- If the token is invalid, expired, or tampered with, throws an InvalidRequestException.

---

**3.5 createFirebaseUserByMobile**

- **Signature:** void createFirebaseUserByMobile(String mobile, String userId)
- **Purpose:** Registers a new Firebase user identified by their phone number.

**How it works:**
1. Creates a CreateRequest with the application's internal userId as the Firebase UID and the mobile number as the phone number.
2. Calls firebaseAuth.createUser(createRequest) to provision the account in Firebase.

**Error handling:** Any FirebaseAuthException is wrapped as a RuntimeException.

---

**3.6 createFirebaseUserByEmail**

- **Signature:** void createFirebaseUserByEmail(String email, String userId)
- **Purpose:** Registers a new Firebase user identified by email only (no password).

**How it works:**
Same as createFirebaseUserByMobile, but sets the email instead of a phone number. Useful when a user account needs to exist in Firebase but password-based login is not required at creation time.

**Error handling:** Any FirebaseAuthException is wrapped as a RuntimeException.

---

**3.7 createFirebaseUserByEmailAndPassword**

- **Signature:** void createFirebaseUserByEmailAndPassword(String email, String password, String userId)
- **Purpose:** Registers a new Firebase user with both email and password — typically used for CMS/admin users.

**How it works:**
1. Builds a CreateRequest with UID, lowercased email, and password.
2. Calls firebaseAuth.createUser(createRequest).

**Error handling:** Unlike the other two create methods, exceptions are declared and propagated to the caller (not silently wrapped), giving the caller control over error handling.

---

**3.8 deleteFirebaseUser**

- **Signature:** void deleteFirebaseUser(String userId)
- **Purpose:** Permanently deletes a user from Firebase.

**How it works:**
Calls firebaseAuth.deleteUser(userId). Any failure is wrapped as a RuntimeException.

---

**3.9 revokeRefreshTokens**

- **Signature:** void revokeRefreshTokens(List\<String\> uids)
- **Purpose:** Invalidates all existing refresh tokens for the specified users, effectively logging them out of all sessions.

**How it works:**
Iterates through the list of UIDs and calls FirebaseAuth.getInstance().revokeRefreshTokens(uid) for each. Errors are logged but do not stop processing of remaining UIDs.

**Effect:** Any subsequent API call using the old refresh token will return a REFRESH_TOKEN_REVOKED error, forcing the user to re-login.

---

**4. Full OTP + Mobile Login Flow (End-to-End)**

This is the complete journey from the client submitting an OTP to receiving a usable access token.

**Step 1 — OTP Verification**

1. The client sends a POST request with { mobileNumber, otp }.
2. The server calls isValidOtp(mobileNumber, otp).
3. This queries DynamoDB for the stored OTP matching the mobile number.
4. It compares the stored OTP with the submitted OTP.
5. It also checks that the maximum attempt count (3) has not been exceeded.
6. If the OTP is valid, it deletes the OTP record from DynamoDB and proceeds.
7. If the OTP is invalid or attempts are exhausted, it returns an error to the client.

**Step 2 — Fetch User from Database**

1. The server calls userService.findAppUserByMobileNumber(mobileNumber).
2. This queries the User table in PostgreSQL by mobile number.
3. Returns the User object with its pre-existing ID (UUID), along with mobile, email, papiEmployeeId, and papiOrgId.

Important: The userId comes from YOUR database, NOT from the OTP payload.

**Step 3 — Generate Firebase Token**

1. The server calls generateAccessToken(mobile, email, user.getId(), papiEmployeeId, papiOrgId).
2. This executes the 3-step token pipeline described in Section 3.1:
   - createCustomToken — signs a JWT with user claims and access_paths.
   - getIdToken — exchanges the custom token with Firebase for an ID token and refresh token.
   - getAccessToken — exchanges the refresh token for the final access token.

**Step 4 — Return to Client**

The server returns a response containing:
- userId — the user's UUID.
- accessToken — the Firebase access token for API calls.
- refreshToken — for future token refreshes.
- expirationTime — when the access token expires.

The client stores these tokens locally and includes the accessToken in the Authorization header of every subsequent API call.

---

**5. Token Refresh Flow**

When the client's access token expires (after approximately 1 hour), it performs a silent refresh.

1. The client detects that the access token has expired (either by checking expirationTime or by receiving a 401 response).
2. The client sends a POST request to /auth/refresh-token with the stored refreshToken.
3. The server calls generateNewAccessToken(refreshToken).
4. This calls getAccessToken(refreshToken), which sends a POST to securetoken.googleapis.com/v1/token.

**Success case:**
- Firebase returns a new accessToken, a rotated refreshToken, and a new expirationTime.
- The server returns these to the client.
- The client replaces its stored tokens with the new ones and retries the failed request.

**Failure case (refresh token revoked):**
- Firebase returns an HTTP 400 Bad Request.
- The server throws a UserVisibleException with error code REFRESH_TOKEN_REVOKED.
- The client redirects the user to the login screen, where the user must re-enter their mobile number and OTP.

---

**6. API Request Authorization Flow**

Every protected API call goes through the decodeAccessToken method.

1. The client sends a request with the Authorization header: Bearer \<accessToken\>.
2. The server middleware/filter extracts the token and calls decodeAccessToken(token).
3. Firebase Admin SDK's verifyIdToken checks:
   - Valid cryptographic signature (against Firebase's public keys).
   - Token has not expired.
   - Correct audience and issuer.
4. The server extracts the access_paths claim from the decoded token.
5. The server performs path matching:
   - Example: Requested path is "GET /employer/123/employees".
   - Allowed pattern is "GET /employer/123/**".
   - Result: Match — the request is authorized.
6. If authorized, the business logic executes and the response is returned.
7. If the token is invalid or expired, a 401 Unauthorized response is returned.

---

**7. CMS Login Flow (Email + Password)**

1. The CMS admin submits their email and password.
2. The server validates the credentials against the database.
3. The server calls generateAccessTokenCMS(email, password, userId).
4. This executes the CMS-specific 3-step token pipeline:
   - createCustomTokenCMS — sets email and password as custom claims via setCustomUserClaims, then creates a custom token.
   - getIdToken — exchanges the custom token with Firebase.
   - getAccessToken — exchanges the refresh token for the final access token.
5. The server returns { accessToken, refreshToken, expirationTime } to the CMS client.

Key difference from mobile login: No access_paths are embedded. CMS users do not go through OTP verification.

---

**8. OTP Generation Flow**

**Mobile OTP Generation:**

1. The client sends a POST request with { countryCode, mobileNumber, otpType: MOBILE }.
2. The server validates the country code (must be +91) and mobile number format (must match ^[6-9]\d{9}$).
3. The server checks DynamoDB for an existing OTP for this mobile number.
   - If no existing OTP: Generates a random 6-digit OTP (111111–999999), stores it in DynamoDB, and sends it via SMS (AWS SNS).
   - If existing OTP but expired (reGenerateTime has passed): Deletes the old OTP, generates a new one, stores it, and delivers it via voice call (Bolna service).
   - If existing OTP and still valid: Returns a 410 response ("already sent").
4. Returns a response with a message and status code (200 or 410).

**Email OTP Generation:**

1. The client sends a POST request with { email, otpType: EMAIL }.
2. The server validates that the email exists in the Employee table or User table (PORTAL_USER or CMS_USER types).
3. The server checks DynamoDB for an existing OTP for this email.
   - If no existing OTP or expired: Generates a new OTP, stores it in DynamoDB, and sends it via email notification.
   - If existing OTP and still valid: Returns a 410 response ("already sent").
4. Returns a response with a message and status code.

**OTP Verification:**

1. The server retrieves the OTP record from DynamoDB by the identifier (mobile number or email).
2. It checks that the maximum attempt count (3) has not been reached.
3. It increments the attempt counter.
4. It compares the submitted OTP with the stored OTP.
5. If the OTP matches, it deletes the record from DynamoDB and returns isValidOtp: true.
6. If the OTP does not match, it returns isValidOtp: false.
7. If maximum attempts are reached, it returns a message: "You have tried many times wrong otp, please try after sometime."

**Bypass mechanisms (for testing/development):**
- Auto-login: If enabled, mobile numbers starting with a configured prefix are automatically verified without OTP.
- Bypass login: If enabled, a specific configured mobile number with a specific OTP bypasses DynamoDB verification entirely.

---

**9. Role-Based Access Paths**

Access paths are generated based on the user's active roles in the system. The server fetches roles from the UserRole table and the employer ID from the PortalUserMapping table.

**ADMIN role — Full access:**
- GET, POST, PUT on /employer/{employerId}/** (virtually all employer APIs)
- GET, POST on /allocation-config/**
- GET, POST on /report/**
- POST on /logBook/**
- POST on /expense/recurring-expense
- POST on /activity-log/** and /activity-logs/**
- GET on /user/reimbursement-roles
- GET, POST, PUT on /rule-engine/**
- GET on /auth/refresh-token
- GET on /employer/{employerId}/portal-user/{portalUserId}

**PAYROLL role — Limited access:**
- GET on /employer/{employerId}/employees (list employees)
- GET on /employer/{employerId}/employee/** (view employee details)
- POST on /employer/{employerId}/employees/v2 (create employees)
- GET on /employer/{employerId} (view employer)
- GET on /user/reimbursement-roles
- GET on /auth/refresh-token

**HR role — Moderate access:**
- GET, PUT on /employer/{employerId}/employee/** (view and update employees)
- POST on /employer/{employerId}/employee (create employee)
- GET on /employer/{employerId}/employees (list employees)
- PUT on /employer/{employerId}/employees/update-status
- POST, GET on /employer/{employerId}/document/**
- GET on /employer/{employerId}/hrms/create-connection
- GET, POST on /allocation-config/**
- POST on /activity-log/** and /activity-logs/**
- GET on /auth/refresh-token

The {employerId} and {portalUserId} placeholders are replaced with actual values before the access paths are stored in the token.

---

**10. Sequence Diagrams**

The following sequence diagram source code can be pasted directly into sequencediagram.org to generate visual diagrams.

**Diagram 1 — generateAccessToken (3-Step Token Pipeline):**

title Generate Access Token (Mobile/Employee User)
participant "Your Server" as Server
database "PostgreSQL DB" as DB
participant "Firebase Admin SDK" as AdminSDK
participant "Identity Toolkit" as IdToolkit
participant "Secure Token API" as TokenAPI
(See Section 3.1 for full diagram source)

**Diagram 2 — Full OTP + Mobile Login Flow:**

title Full OTP + Mobile Login Flow
actor "Mobile App (Client)" as Client
participant "API Server" as Server
database "DynamoDB" as Dynamo
database "PostgreSQL User Table" as UserDB
participant "Firebase Admin SDK" as AdminSDK
participant "Identity Toolkit" as IdToolkit
participant "Secure Token API" as TokenAPI
(See Section 4 for full diagram source)

**Diagram 3 — Token Refresh Flow:**

title Token Refresh Flow
actor "Mobile App (Client)" as Client
participant "API Server" as Server
participant "Secure Token API" as TokenAPI
(See Section 5 for full diagram source)

**Diagram 4 — API Request Authorization:**

title API Request Authorization Flow
actor "Mobile App (Client)" as Client
participant "API Server (Filter/Middleware)" as Server
participant "Firebase Admin SDK" as AdminSDK
(See Section 6 for full diagram source)

---

*End of Document*

---

This is formatted for direct copy-paste into Word. The formatting uses standard conventions that Word recognizes well:

- **Bold text** using asterisks translates to bold in Word when pasting as plain text (you may need to manually bold headings after paste).
- Horizontal rules (`---`) create visual section separators.
- Tables are structured with pipes and will paste into Word as text — you can select each table and use Word's "Insert > Table > Convert Text to Table" (delimiter: pipe character) to turn them into formatted Word tables.

**Tip for best results in Word:** After pasting, select all text (Ctrl+A), set the body font to Calibri 11pt, then manually apply Heading 1 / Heading 2 / Heading 3 styles to the section headers. This gives you an auto-generated Table of Contents and a polished, professional look.

