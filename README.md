# ShareHub

A Community Resource Share Platform — the backend API for ShareHub.

ShareHub lets people in a community share resources with each other. Users can list tools they own, browse available tools, book a tool, and message other users.

This repository is the backend only. The front-end is in a separate repository: [ShareHub-Front-End](https://github.com/farhanik/ShareHub-Front-End) — a React app with Tailwind CSS.

> Note: ShareHub is in early development and works as a demo. Data is stored in memory, so it resets when the app restarts.

## Features

### User management
- Register a new user
- Log in with email and password
- Get, update, or delete a user by ID

### Tool management
- Add a tool for others to use
- Get a tool by ID, or all tools for one owner
- List available tools
- Search tools by keyword
- Update or delete a tool you own

### Bookings
- Create a booking for a tool
- Get a booking by ID, or all bookings for one borrower
- Update a booking status
- Cancel a booking

### Messaging
- Send a message to another user
- Get the conversation between two users
- Get unread messages for a user
- Mark a message as read, or delete it

## Tech stack

- Java 22
- Spring Boot 3.3.5
- Maven
- Spring Boot Starter Web — REST API
- Lombok 1.18.28 — less boilerplate code
- Spring Boot Starter Test — unit testing
- In-memory HashMap storage — no database yet

## Project structure

```
ShareHub/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── src/
│   ├── main/
│   │   ├── java/com/sharehub/
│   │   │   ├── ShareHubApplication.java
│   │   │   ├── config/
│   │   │   │   └── CorsConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── ApiResponse.java
│   │   │   │   ├── BookingController.java
│   │   │   │   ├── MessageController.java
│   │   │   │   ├── ToolController.java
│   │   │   │   └── UserController.java
│   │   │   ├── model/
│   │   │   │   ├── Booking.java
│   │   │   │   ├── LoginRequest.java
│   │   │   │   ├── Message.java
│   │   │   │   ├── Tool.java
│   │   │   │   └── User.java
│   │   │   └── service/
│   │   │       ├── BookingService.java
│   │   │       ├── MessageService.java
│   │   │       ├── ToolService.java
│   │   │       ├── UserService.java
│   │   │       └── impl/
│   │   │           ├── BookingServiceImpl.java
│   │   │           ├── MessageServiceImpl.java
│   │   │           ├── ToolServiceImpl.java
│   │   │           └── UserServiceImpl.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/sharehub/
│           └── ShareHubApplicationTests.java
```

## How to run

### What you need
- Java 22
- Maven — or use the included Maven wrapper, no install needed

### Run the app

```bash
./mvnw spring-boot:run
```

The app runs at `http://localhost:8080`.

### Run the tests

```bash
./mvnw test
```

## Configuration

Set in `src/main/resources/application.properties`:

- App name: `ShareHub`
- Port: `8080`
- CORS: allowed for all origins (`*`), so the front-end or Postman can call the API from another domain

## API

Base URL: `http://localhost:8080`

All responses use the same shape:

```json
{
  "success": true,
  "message": "Tool added successfully",
  "data": { }
}
```

### Users — `/api/users`

| Method | Endpoint | What it does |
| --- | --- | --- |
| POST | `/api/users/register` | Register a new user |
| POST | `/api/users/login` | Log in with email and password |
| GET | `/api/users/{id}` | Get a user by ID |
| PUT | `/api/users/{id}` | Update a user |
| DELETE | `/api/users/{id}` | Delete a user |

### Tools — `/api/tools`

| Method | Endpoint | What it does |
| --- | --- | --- |
| POST | `/api/tools` | Add a tool |
| GET | `/api/tools/{id}` | Get a tool by ID |
| GET | `/api/tools/owner/{ownerId}` | Get all tools for one owner |
| GET | `/api/tools/available` | Get all available tools |
| GET | `/api/tools/search?keyword=` | Search tools by keyword |
| PUT | `/api/tools/{id}` | Update a tool |
| DELETE | `/api/tools/{id}` | Delete a tool |

### Bookings — `/api/bookings`

| Method | Endpoint | What it does |
| --- | --- | --- |
| POST | `/api/bookings` | Create a booking for a tool |
| GET | `/api/bookings/{id}` | Get a booking by ID |
| GET | `/api/bookings/borrower/{borrowerId}` | Get all bookings for one borrower |
| PUT | `/api/bookings/{id}/status?status=` | Update a booking status |
| POST | `/api/bookings/{id}/cancel` | Cancel a booking |

### Messages — `/api/messages`

| Method | Endpoint | What it does |
| --- | --- | --- |
| POST | `/api/messages/send` | Send a message |
| GET | `/api/messages/conversation?senderId=&receiverId=` | Get the conversation between two users |
| GET | `/api/messages/unread/{userId}` | Get unread messages for a user |
| PUT | `/api/messages/{messageId}/read` | Mark a message as read |
| DELETE | `/api/messages/{messageId}` | Delete a message |

## Front-end

The React front-end is here: [farhanik/ShareHub-Front-End](https://github.com/farhanik/ShareHub-Front-End)

It covers the same four areas — users, tools, bookings, and messaging — and calls this API.

## What is next

- Replace in-memory HashMap storage with a real database, so data stays after a restart
- Add proper authentication and authorisation, instead of the current simple login check
- Add validation and error handling for all inputs
