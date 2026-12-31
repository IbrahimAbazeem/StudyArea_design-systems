# Day 1: What is system design? Start with one server

## Voice note

[Listen to the spoken lesson summary](audio/day-01.mp3)

**Track:** System design (main track), Module SD1: Fundamentals and trade-offs
**Course (backbone):** freeCodeCamp.org, *System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra*, developed by Hayk Simonyan (published April 2026)

## Watch today (about 7 minutes)

[System Design Course (freeCodeCamp.org)](https://www.youtube.com/watch?v=C842vFY5kRo&t=0s), from [0:00 to 7:12](https://www.youtube.com/watch?v=C842vFY5kRo&t=0s). Stop at 7:12, where the next chapter ("Databases: SQL, NoSQL, Graph") starts. Day 2 continues from there.

Chapters covered: Introduction (0:00 to 3:05); Single Server Setup (3:05 to 7:12).

## Short summary

System design is about making architecture decisions: how to structure a system, make it perform well, and store data well. The course says this is the skill that separates mid-level developers from senior developers. Every complex system starts simple, so the lesson begins with a single server that holds the web app, the database and the cache. It then follows one request: the client asks DNS for the server's IP address, sends an HTTP request to the server, and gets a response, such as an HTML page for a browser or JSON data for an app. A single server is fine for a small user base, but it can struggle under heavy traffic, and later lessons look at how to scale it.

## Screenshots and explanations

All screenshots below are real frames from the video (C842vFY5kRo), taken at the timestamp shown.

### 1. What the course covers (2:48)

![Course roadmap: Foundations, API Design, Databases, Caching, Big Data, Production Infra](images/day-01/01_2m48s_course_roadmap_9538.png)

The roadmap shows six areas: Foundations, API Design, Databases, Caching, Big Data and Production Infra. In the video, the instructor also mentions designing systems for interviews. Note: the video title mentions CDNs and load balancing, and these are covered inside the course, even though they are not separate boxes here. This gives you a map of the ideas you will meet in the next weeks.

### 2. The single-server setup (3:42)

![Diagram titled "Step 1: Building a Single-Server Setup" with one server holding a web app, a database and a cache](images/day-01/02_3m42s_single_server_setup_14aa.png)

For a small user base, everything runs on one server: the web application, the database, the cache and other components. Starting small lets you understand each core part before adding complexity. This is a useful habit for any project: begin with the simplest setup that works, and add parts only when you need them.

### 3. Finding the server: DNS, then an HTTP request (5:00)

![Diagram: web browser and mobile app ask DNS for app.demo.com and get IP 172.16.254.254, then send an HTTP request to the server](images/day-01/03_5m00s_dns_lookup_and_http_request_fe22.png)

The users are a web browser or a mobile app. They know the domain name, for example app.demo.com, but not the server's address. So the browser first contacts **DNS** (Domain Name System), which maps domain names to IP addresses. DNS sends back the server's IP address (in the example, 172.16.254.254). Then the user's device sends an **HTTP request** to the server asking for specific data.

### 4. The response: JSON data (6:06)

![A JSON response for "GET /products/:id - Retrieve details for product ID = 456" with productId, name, description, price, stock, categories and seller](images/day-01/04_6m06s_json_api_response_4596.png)

The example request is `GET /products/:id`, which asks for the details of the product with ID 456. The server sends back a **JSON** response with the product ID, name, description, price, stock, categories and seller. The lesson says JSON is often used for responses because it is lightweight and easy for mobile devices to read. The client then uses this data to show the product on the screen. (A small cursor highlight is visible on the first lines; the text is still readable.)

### 5. The full request flow (6:24)

![Diagram: client asks DNS, sends HTTP to the server, and the server returns HTML or JSON to the client](images/day-01/05_6m24s_response_back_to_client_bb97.png)

This diagram shows the whole trip: the client asks DNS for the IP address, sends an HTTP request to the server, and the server processes it and sends back the data. The response might be an HTML page for a browser, or JSON for an app. For web users, the server handles business logic, data storage and presentation (HTML, CSS and JavaScript). Mobile apps usually talk to the server through API calls over HTTP.

### Key takeaways from the lesson

- **Start small:** begin with a simple single-server setup to understand the basic parts.
- **Request flow:** understand how requests move through your system.
- **Traffic sources:** web and mobile apps use the server in different ways.

## Example: a Revit plugin connected to a cloud service (our own example, not from the course)

Imagine your Revit plugin checks a model and sends the results to a small company web dashboard, so managers can see model health.

Using today's ideas:
- **Client:** the Revit plugin is the client, like the mobile app in the video. It sends HTTP requests to your server.
- **Server:** one small server can hold the API, a database of check results, and maybe a cache. For a small team, one server is a fine start.
- **DNS:** the plugin calls a name like api.yourcompany.com, and DNS turns it into the server's IP address.
- **JSON:** the plugin sends the check results as JSON, for example `{ "modelId": "A-101", "warnings": 12 }`, and the dashboard reads the same JSON.
- **When to grow:** if many projects send large results at the same time, one server may become slow. Later lessons cover how to scale.

## Small exercise (10 minutes)

1. Draw the single-server setup from screenshot 2 on paper: client, DNS, server, web app, database, cache.
2. Add arrows for one request from start to finish, and label them: DNS lookup, HTTP request, response.
3. Now replace the client with "Revit plugin" and write one example request your plugin could send, and what JSON response it could get back.
4. Write one sentence: what could go wrong if many users send requests to this one server at the same time?

## Voice script

Good morning Ibrahim. Today we start the system design track, with day one of freeCodeCamp's System Design Course.

What is system design? It is about making architecture decisions. How should the system be structured? How do we make it fast? How do we store data well? The course says this is a skill that separates mid-level developers from senior developers.

Every complex system starts simple. So the lesson begins with one single server, which holds the web app, the database, and the cache.

Now follow one request. The user knows the domain name, but not the server's address. So the browser first asks DNS, the domain name system, and DNS sends back the server's IP address. Then the device sends an HTTP request to the server.

The server processes the request and sends back a response. For a browser, that might be an HTML page. For an app, it is often JSON, because JSON is light and easy to read.

One server is fine for a small user base, but it can struggle when traffic grows. Later lessons show how to scale it.

So remember: start small, understand how requests flow, and know who your clients are.

Your small task today: draw the single server setup, add the arrows for one request, and imagine your Revit plugin as the client. See you tomorrow.
