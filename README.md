# DP Messenger

A full-stack real-time messaging application built with Next.js, MongoDB, Socket.IO, Cloudinary, and React. The application provides user authentication, one-to-one messaging, real-time message delivery, read receipts, friend management, profile customization, user search, notifications, and profile discovery features.

---

## 1. Overview

DP Messenger is a social messaging platform built using the Next.js App Router.

The application combines:

```text
Next.js Frontend
       |
       v
Next.js API Routes
       |
   +---+------------------+
   |                      |
   v                      v
MongoDB                Cloudinary
   |                      |
   v                      v
Users / Messages      Profile Images
   |
   v
Socket.IO
   |
   v
Real-Time Messaging
```

The application separates persistent data from real-time communication:

- MongoDB stores users, messages, friend relationships, requests, and stalking/profile-view information.
- Socket.IO handles real-time messages and notifications.
- Cloudinary stores profile images.
- Session Storage maintains the currently signed-in username on the client.

---

# 2. Features

## Authentication

- User registration
- Username/password sign-in
- Password hashing with bcrypt
- Client-side session state using `sessionStorage`
- Sign-out through client session cleanup

## Messaging

- One-to-one text messaging
- Persistent message storage in MongoDB
- Real-time message delivery through Socket.IO
- Chat history retrieval
- Message timestamps
- Read/unread status
- WhatsApp-style seen indicators

## Social Features

- Friend requests
- Accept friend requests
- Cancel friend requests
- Unfriend users
- Friend list management
- Search users by username
- Public profile pages
- Profile view / stalking frequency tracking

## Profiles

- Edit name
- Edit bio
- Upload profile picture
- Cloudinary image storage
- Default profile picture
- Fetch another user's profile

## Notifications

Socket.IO is also used for real-time notifications such as:

```text
message
seen
```

The sidebar exposes unread message and friend-request counts.

---

# 3. Technology Stack

| Layer | Technology |
|---|---|
| Framework | Next.js |
| UI | React |
| Language | JavaScript / JSX |
| Database | MongoDB |
| Authentication | bcrypt + client sessionStorage |
| Real-time | Socket.IO |
| Image Storage | Cloudinary |
| UI Components | Material UI |
| Icons | Lucide React |
| Multipart Uploads | Formidable |
| Styling | CSS |
| Runtime | Node.js |

Current repository versions include Next.js `15.4.10` and React `19.1.0`.

---

# 4. Architecture

```text
                         +------------------+
                         |      Browser     |
                         +--------+---------+
                                  |
                    +-------------+-------------+
                    |                           |
                    v                           v
             Next.js App Router          Socket.IO Client
                    |                           |
                    v                           v
             Next.js API Routes          Socket Server
                    |
          +---------+----------+
          |                    |
          v                    v
      MongoDB              Cloudinary
          |                    |
          v                    v
 Users / Messages        Profile Images
 Friend Requests
 Stalker Records
```

---

# 5. Data Model

## CREDENTIALS

User documents contain fields such as:

```text
USERNAME
PASSWORD
NAME
BIO
PHOTO
FRIENDS
```

A newly registered account is initialized with:

- Empty name
- Empty bio
- Default profile image
- Empty friend list

Passwords are hashed using bcrypt during signup.

## MESSAGES

Messages contain:

```text
CID
FROM
TO
TEXT
TIME
SEEN
```

The conversation identifier is constructed from the sender and receiver.

## FRIEND-REQ

Friend-request records contain:

```text
FROM
TO
SEEN
TIME
```

## STALKERS

Profile-view tracking stores:

```text
STALKER
STALKED
FREQUENCY
```

Repeated profile visits increase `FREQUENCY`.

---

# 6. Authentication Flow

## Signup

```text
Username + Password
        |
        v
POST /api/signup
        |
        v
Check existing user
        |
        v
bcrypt.hash(password)
        |
        v
Insert into CREDENTIALS
```

## Signin

```text
Username + Password
        |
        v
POST /api/signin
        |
        v
Fetch user
        |
        v
bcrypt.compare()
        |
        v
Success
        |
        v
sessionStorage.setItem("dpusername", username)
        |
        v
Connect Socket.IO
```

The client stores the logged-in username as:

```text
dpusername
```

---

# 7. Real-Time Messaging

The frontend uses a Socket.IO client connection.

The socket is configured from:

```text
NEXT_PUBLIC_SOCKET_URL
```

When the user connects, the client registers the user:

```text
connect
  |
  v
register-user
  |
  v
user identified on socket server
```

Messages are emitted using:

```text
send-message
```

Incoming messages are received through:

```text
receive-message
```

Notifications are handled using:

```text
send-notification
notification
```

This allows the application to update conversations without repeatedly polling for new messages.

---

# 8. Message Delivery Flow

Sending a message performs two operations:

```text
                   User sends message
                           |
              +------------+------------+
              |                         |
              v                         v
        Socket.IO event           MongoDB API
              |                         |
              v                         v
       Real-time receiver        Persistent message
                                      storage
```

The message is immediately emitted through Socket.IO while the REST API persists it in MongoDB.

The stored message includes:

```text
FROM
TO
TEXT
TIME
SEEN=false
```

---

# 9. Read Receipts

Messages use the `SEEN` field.

When a recipient opens a conversation:

```text
Open Chat
   |
   v
POST /api/seen
   |
   v
Update unseen messages
   |
   v
SEEN = true
```

The application also emits a Socket.IO `seen` notification so the sender can update the UI in real time.

The chat UI displays different indicators depending on whether the outgoing message has been seen.

---

# 10. Conversation History

The chat page retrieves the conversation using:

```text
POST /api/chatbox
```

The backend fetches messages where either:

```text
FROM = userA AND TO = userB
```

or:

```text
FROM = userB AND TO = userA
```

Results are sorted chronologically.

---

# 11. Messaging Sidebar

The application provides a compact conversation/sidebar view.

The messages API returns:

```text
mp
cnt
```

where:

- `mp` contains the latest message per conversation
- `cnt` contains unread message counts per user

Unread messages are calculated using:

```text
TO = current user
SEEN = false
```

The sidebar also exposes unread friend-request counts.

---

# 12. Friend System

The friend system supports:

```text
Send Request
Accept Request
Cancel Request
Unfriend
```

The main friend-management endpoint is:

```text
POST /api/handle
```

with operations:

```text
send
accept
cancel
unfriend
```

When a request is accepted, both users' `FRIENDS` arrays are updated.

---

# 13. User Search

Users can search for accounts by username.

The search API uses a case-insensitive regular expression and limits results to 10 users.

```text
POST /api/search
        |
        v
MongoDB CREDENTIALS
        |
        v
Username regex search
        |
        v
Maximum 10 results
```

Returned profile information includes:

```text
USERNAME
NAME
PHOTO
```

---

# 14. Profile Management

Profile information includes:

```text
Name
Bio
Profile Photo
```

Profile images are uploaded to Cloudinary.

The backend uses:

```text
Formidable
    |
    v
Multipart request
    |
    v
Cloudinary upload stream
    |
    v
Secure image URL
    |
    v
MongoDB profile update
```

Cloudinary stores profile pictures under:

```text
profile_photos
```

---

# 15. Profile Discovery / Stalking

The application tracks profile visits.

When a user views another profile:

```text
POST /api/stalk
```

The backend checks whether a stalk record already exists.

If not:

```text
FREQUENCY = 1
```

Otherwise:

```text
FREQUENCY = FREQUENCY + 1
```

The friends page can retrieve stalkers ordered by frequency.

---

# 16. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/signup` | Create user |
| POST | `/api/signin` | Authenticate user |
| POST | `/api/send` | Persist message |
| POST | `/api/messages` | Get latest conversation information |
| POST | `/api/chatbox` | Get complete chat history |
| POST | `/api/seen` | Mark messages as seen |
| POST | `/api/search` | Search users |
| POST | `/api/friends` | Get friend requests / stalkers |
| POST | `/api/handle` | Send/accept/cancel/unfriend |
| POST | `/api/profile` | Check relationship status |
| POST | `/api/fetchprofile` | Fetch profile |
| POST | `/api/editprofile` | Update profile |
| POST | `/api/stalk` | Record profile visit |
| POST | `/api/sidebar` | Get unread counts |
| POST | `/api/chatbox` | Retrieve conversation history |

---

# 17. MongoDB Connection Management

The project uses a shared MongoDB client promise.

During development, the connection promise is stored globally:

```text
global._mongoClientPromise
```

This prevents repeatedly opening MongoDB connections during Next.js development hot reloads.

MongoDB is configured using:

```text
MONGODB_URI
```

The main database is:

```text
DP_MESSAGING
```

---

# 18. Client-Side State

The application uses browser session storage for the current username:

```text
sessionStorage
    |
    +--> dpusername
```

Chat pages use this value to determine the currently logged-in user.

This state is used together with the Socket.IO registration mechanism.

---

# 19. Frontend Pages

The application contains pages for:

```text
Sign In
Sign Up
Profile
Edit Profile
Friends
Search
Messages
Chat
```

Dynamic routes are used for:

```text
/profile/[username]
/chatbox/[username]
```

The chat route loads a specific user's conversation dynamically.

---

# 20. Project Structure

```text
DP_MESSAGING/
│
├── app/
│   ├── api/
│   │   ├── chatbox/
│   │   ├── editprofile/
│   │   ├── fetchprofile/
│   │   ├── friends/
│   │   ├── handle/
│   │   ├── messages/
│   │   ├── profile/
│   │   ├── search/
│   │   ├── seen/
│   │   ├── send/
│   │   ├── sidebar/
│   │   ├── signin/
│   │   ├── signup/
│   │   └── stalk/
│   │
│   ├── chatbox/
│   ├── editprofile/
│   ├── friends/
│   ├── message/
│   ├── profile/
│   ├── searchbar/
│   ├── searchbar2/
│   ├── sidebar/
│   ├── signup/
│   ├── mongodb.js
│   ├── socket.js
│   ├── layout.js
│   └── page.jsx
│
├── styles/
├── next.config.mjs
├── package.json
└── README.md
```

---

# 21. Local Setup

## Requirements

- Node.js
- MongoDB
- Cloudinary account
- Socket.IO server configured for the frontend client

## Install

```bash
git clone https://github.com/debugaditya/DP_MESSAGING.git
cd DP_MESSAGING

npm install
```

Create environment configuration:

```text
MONGODB_URI=your_mongodb_uri
NEXT_PUBLIC_SOCKET_URL=your_socket_server
CLOUDINARY_URL=your_cloudinary_configuration
```

Run development server:

```bash
npm run dev
```

The Next.js application will run on the configured local development port.

---

# 22. Production Considerations

The repository demonstrates a working full-stack messaging architecture, but further production hardening would include:

- Server-side authentication/session management
- Authorization checks on API routes
- CSRF protection where applicable
- Input validation and sanitization
- Rate limiting
- MongoDB indexes
- Unique constraints for usernames/friend requests
- Socket authentication
- Message authorization
- Stronger relationship validation
- Pagination for large chat histories
- Message search optimization

The current implementation should therefore be viewed as a project/demo messaging platform rather than a production-ready secure messaging service.

---

# 23. Project Goals

The project explores:

```text
Next.js App Router
        +
MongoDB
        +
Real-Time Socket.IO
        +
REST APIs
        +
Authentication
        +
Cloudinary
        +
Social Graph Features
        +
Read Receipts
        +
Persistent Messaging
```

The main engineering focus is integrating persistent data storage with real-time communication inside a full-stack JavaScript application.

---

# 24. Conclusion

DP Messenger demonstrates a complete web-based one-to-one communication system built around Next.js and MongoDB.

The project includes:

- Authentication
- Password hashing
- Persistent messages
- Real-time Socket.IO messaging
- Read receipts
- Friend requests
- Friends management
- User search
- Profile customization
- Cloudinary image storage
- Profile discovery
- Notification events
- Unread counters
- Dynamic user/chat routes

The architecture provides a foundation for extending the application with stronger authentication, message pagination, media messaging, scalable socket infrastructure, and production-grade authorization.
