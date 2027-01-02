# Day 4: API design basics

## Voice note

[Listen to the spoken lesson summary](audio/day-04.mp3)

**Track:** Software system design (Track 1)
**Module:** SD2 Networking and APIs
**Video:** "System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra" by freeCodeCamp.org (the course backbone), chapter "API Design"
**Link:** https://www.youtube.com/watch?v=C842vFY5kRo&t=1861s (31:01 to 47:17, about 16 minutes)
**Note:** This chapter is 16 minutes, longer than the usual 5-10 minutes. It was kept whole so the day ends on a chapter boundary. Screenshots are real frames from the video. Blue hand-drawn lines on some frames are the instructor's own highlights.

## Summary

Days 1-3 gave the big picture of a system. Today starts the networking module with the part every developer touches: the API. The chapter covers five things:

1. **What an API is.** A contract between a client and a server: what requests can be made, how to make them, and what responses to expect.
2. **Three API styles.** REST (most common, resource-based, uses HTTP methods), GraphQL (one endpoint, the client asks for exactly what it needs) and gRPC (fast, binary, best between internal services).
3. **REST vs GraphQL in practice.** Three REST calls vs one GraphQL query for the same data, and how versioning and caching differ.
4. **Four design principles.** Consistency, simplicity, security and performance.
5. **Protocols, the design process and the lifecycle.** The protocol (HTTP, WebSockets, gRPC) shapes the API. Design starts from requirements, and an API lives from design all the way to retirement.

## Screenshots

### 1. What is an API? (32:31)
![What is an API](images/day-04/01_32m31s_what_is_an_api_e111.png)

The client (a browser or phone) sends a request, and the server sends a response. The API sits in the middle as a **contract**: which endpoints exist, which methods you can use, and what comes back. The instructor gives it two key characteristics:
- **Abstraction mechanism:** you can call "save this user" without knowing anything about how the server does it.
- **Service boundaries:** clear interfaces let you split work across servers, for example one server for users and another for posts.

### 2. Core API styles (33:33)
![Core API styles](images/day-04/02_33m33s_core_api_styles_7305.png)

- **REST** is organized around resources and uses HTTP methods: GET to fetch, POST to store, PUT or PATCH to update, DELETE to delete. It is **stateless**: each request carries everything needed to process it. It is the usual choice for web and mobile apps.
- **GraphQL** is a query language with a single endpoint. Reads are *queries*, writes are *mutations*, and *subscriptions* give real-time updates. It cuts round trips, so it suits complex UIs.
- **gRPC** uses Protocol Buffers (binary data with a schema). Methods are defined as RPCs in `.proto` files, and it supports streaming in both directions. The instructor calls it the least common of the three, but excellent for microservices and server-to-server calls.

### 3. REST vs GraphQL (39:21)
![REST vs GraphQL](images/day-04/03_39m21s_rest_vs_graphql_623f.png)

To show a user with their posts and followers, REST needs **three requests** (`/api/v1/users/123`, `.../posts`, `.../followers`), each with a fixed response shape. GraphQL does it in **one query** where the client lists exactly the fields it wants. Other differences from the slide:
- REST uses explicit versions (`/v1/`, `/v2/`). GraphQL usually evolves its schema without versions (sometimes by adding fields like `followersV2`).
- REST can use built-in **HTTP caching** through request headers. GraphQL relies on **application-level caching**.

### 4. Key design principles (41:57)
![Key design principles](images/day-04/04_41m57s_key_design_principles_2c99.png)

- **Consistency:** the same naming, casing and patterns everywhere. Don't mix camelCase and snake_case.
- **Simplicity:** focus on the core use cases. An endpoint should do only what its name says. A "get user" call that also changes followers is a bad API.
- **Security:** authentication, authorization, input validation and rate limiting, as the minimum.
- **Performance:** caching, pagination (limit and offset instead of returning thousands of rows), small payloads and fewer round trips.

The slide's motto: *"The best API is one developers can use without reading documentation."*

### 5. API lifecycle management (46:03)
![API lifecycle](images/day-04/05_46m03s_api_lifecycle_51f2.png)

An API is more than coding: **Design → Development → Deployment & Monitoring → Maintenance → Deprecation & Retirement.** When you move from v1 to v2, v1 enters deprecation. Keeping the API simple makes the long maintenance phase easier.

Just before this slide, the chapter covers two more points:
- **Protocols shape the API (42:02):** HTTP fits REST because of its methods and status codes. WebSockets give real-time, two-way communication, for example chat. GraphQL normally runs over HTTP. gRPC makes service-to-service calls faster than HTTP.
- **Design process (43:21):** start from requirements (core use cases, scope, performance needs, security). Then pick an approach: **top-down** (from requirements and workflows, common in interviews), **bottom-up** (from the data models you already have, common in companies) or **contract-first** (define the requests and responses before you build).

## Applied example: a cloud API for a Revit plugin (our own example, not from the course)

Say you build a Revit add-in that sends model data to a cloud service. The service runs checks (room areas, missing parameters, clash rules), and a web dashboard shows the results.

- **Plugin → cloud (REST):** a simple, stateless, versioned API.
  - `POST /api/v1/projects/{projectId}/checks` uploads an extract of the model and starts a check.
  - `GET /api/v1/checks/{checkId}` returns the status and the results.
  - `GET /api/v1/checks/{checkId}/issues?limit=50&offset=0` returns issues **paginated**, since a big model can have thousands.
- **Dashboard → cloud (GraphQL, optional):** one screen needs the project, its latest check, the issue counts per category and the model's author. One query fetches all of that instead of four REST calls.
- **Cloud internal services (gRPC):** the "check runner" and the "geometry service" talk to each other over gRPC for speed.
- **Principles applied:** the same casing everywhere (`projectId`, `checkId`); `GET` never changes data; every call needs an Autodesk or company login token (authentication) and permission for that project (authorization); uploads are validated; each plugin user is rate-limited.
- **Lifecycle:** when the extract format changes, publish `/api/v2/`, keep `/v1/` working for older plugin versions that users haven't updated, and announce a retirement date.

## Exercise

Design a small API for a **"Revit Family Library"** cloud service that the plugin uses to search, download and upload families.
1. Write 4-6 REST endpoints with their HTTP methods (for example, search families, get one family, download its .rfa file, upload a new version).
2. Pick one endpoint that could return a lot of data, and add pagination to it.
3. Write one sentence on which of the four principles each of your design choices serves.
4. Bonus: would GraphQL help anywhere here? Name one screen where it would.

## Voice script

Welcome to day four. Today is all about API design, from the freeCodeCamp system design course.
An API is a contract between a client and a server. It says what requests you can make, how to make them, and what answers you will get back. It also hides the messy details inside the server, and it draws clear lines between services.
There are three main styles. REST is the most common. It is built around resources like users or posts, and it uses normal HTTP methods: GET, POST, PUT, PATCH and DELETE. GraphQL has one endpoint, and the client asks for exactly the data it needs in one request. That makes it great for complex screens. gRPC is fast and binary, and it fits best between internal services.
A good API follows four principles: be consistent, keep it simple, make it secure, and make it fast. The instructor puts it nicely: the best API is one you can use without reading the docs.
Finally, remember that an API has a whole life: design, development, deployment and monitoring, maintenance, and finally retirement.
Your exercise today: sketch the REST endpoints for a small Revit family library service. See you tomorrow.
