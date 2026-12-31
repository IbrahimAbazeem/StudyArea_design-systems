# Day 2: Trade-offs: SQL vs NoSQL, CAP, consistency, batch vs stream

## Voice note

[Listen to the spoken lesson summary](audio/day-02.mp3)

**Track:** Software system design (Track 1)
**Module:** SD1 Fundamentals and trade-offs
**Video:** "System Design Was HARD - Until You Knew the Trade-Offs" by ByteByteGo
**Link:** https://www.youtube.com/watch?v=1nENigGr-a0&t=0s (0:00 to 5:09, about 5 minutes)

## Summary

Yesterday we saw the big picture of a system. Today is about the main idea behind every design decision: there is no perfect choice, only trade-offs. The video covers five of them, all about data:

1. **SQL vs NoSQL.** SQL gives strong consistency, structured schemas and powerful queries, but is harder to scale horizontally and to change. NoSQL gives up some consistency and query power to gain horizontal scaling and a flexible schema.
2. **Normalization vs denormalization.** Normalization stores each fact in one place (clean, safe data). Denormalization copies data on purpose to avoid slow joins (faster reads, harder writes, risk of mismatched copies). Big systems usually start normalized and denormalize only where speed demands it.
3. **Consistency vs availability (CAP theorem).** When the network splits, a distributed system must choose: always return the latest data, or always stay up. Banks lean to consistency; social media leans to availability.
4. **Strong vs eventual consistency.** Consistency is a spectrum. Strong means every node sees an update right away (needs syncing, slower). Eventual means updates spread with a delay (faster, scales better, but users may briefly see old data).
5. **Batch vs stream processing.** Batch collects data and processes it on a schedule (efficient and simple, but results arrive late). Stream handles data as it arrives (instant results, but out-of-order data makes it complex). Many systems use both.

The closing message: there are no universally correct choices, only trade-offs that fit your use case better.

## Screenshots

**1. 0:17 — The trade-offs map** (`01_0m17s_tradeoffs_overview.png`)

![The trade-offs map](images/day-02/01_0m17s_tradeoffs_overview_0e02.png)

The video's overview of today's five trade-offs around one circle: SQL vs NoSQL, batch vs stream, normalization vs denormalization, consistency vs availability, and strong vs eventual consistency. Keep this as your map for the lesson.

**2. 1:53 — Denormalization** (`02_1m53s_denormalization.png`)

![Denormalization](images/day-02/02_1m53s_denormalization_89dc.png)

Three separate tables (Products, Customers, Orders) are copied into one wide "Customers Orders" table. The slide says it plainly: reduce complex joins to improve query performance. The cost is that the same customer name now lives in many rows, so updates are harder and copies can drift apart.

**3. 2:59 — Consistency vs availability** (`03_2m59s_consistency_vs_availability.png`)

![Consistency vs availability](images/day-02/03_2m59s_consistency_vs_availability_9e31.png)

Two people look at the same "first commenter wins" post. Jen and Dav each see a different list of comments, because the comment "may not be visible to the other user" yet. A social app accepts this to stay available. A bank would not.

**4. 3:30 — Strong vs eventual consistency** (`04_3m30s_primary_replica_consistency.png`)

![Strong vs eventual consistency](images/day-02/04_3m30s_primary_replica_consistency_81ff.png)

A write goes to the Primary database (1), the Primary answers (2), and the change is then copied to the Replica (3). If someone reads the Replica before step 3 finishes, they see old data. That gap is eventual consistency. Strong consistency waits until all copies agree, which costs speed.

**5. 4:22 — The hard part of stream processing** (`05_4m22s_stream_out_of_order.png`)

![The hard part of stream processing](images/day-02/05_4m22s_stream_out_of_order_8e9f.png)

Data arrives continuously and is processed right away, but results come out in the order 2, 4, 3, 1, with a warning clock. This is the complexity the video names: out-of-order arrivals and variable delay can break correctness, so stream systems need careful state handling.

## Applied example (our own example, not from the course)

**A cloud "Model Health Dashboard" for a Revit plugin.** Picture a plugin that sends model data (element counts, warnings, file size, sync times) from many Revit users to a cloud service, where a BIM manager sees a dashboard.

- **SQL vs NoSQL:** Projects, users and licenses are structured and must stay correct, so they go in a SQL database (for example PostgreSQL). Raw element snapshots differ between Revit versions and categories, so a flexible document store (or a JSON column) fits better.
- **Normalization vs denormalization:** Keep Projects, Models and Users normalized. For the dashboard, build one denormalized "ModelSummary" table (project name, model name, warning count, last sync) so the page loads with no joins.
- **Consistency vs availability:** License checks and billing need consistency: better to refuse than to be wrong. The dashboard charts can favor availability: showing numbers that are a minute old is fine.
- **Strong vs eventual:** Write sync events to the primary database. Let the dashboard read from a replica, and accept a few seconds of delay.
- **Batch vs stream:** Stream "sync failed" events so the BIM manager gets an alert right away. Run a nightly batch job for the weekly model health report.

## Exercise (10 minutes)

Pick a Revit plugin or AEC tool you have built or used. For three pieces of its data, write one line each:
1. SQL or NoSQL, and why?
2. Does it need strong consistency, or is eventual consistency OK? What goes wrong if a user sees data 30 seconds old?
3. Should it be processed as a stream (right away) or a batch (on a schedule)?

Bonus: name one place where you would denormalize, and what copy could go out of date.

## Spoken script (about 75 seconds)

Good morning Ibrahim. Today's lesson is about one idea that sits under every system design decision: trade-offs. The video is a short five-minute piece from ByteByteGo.

It walks through five choices. First, SQL versus NoSQL. SQL gives you strong consistency, clear schemas and powerful queries, but it is harder to scale out. NoSQL gives up some of that to scale and stay flexible. Second, normalization versus denormalization. Store each fact once to keep data clean, or copy data on purpose so reads are fast, and accept that the copies can drift. Third, the CAP theorem. When the network breaks, you choose between always correct data and always being up. A bank picks correct. A social app picks up. Fourth, consistency is a spectrum, from strong, where every copy updates right away, to eventual, where copies catch up after a short delay. And fifth, batch versus stream. Process data on a schedule, or the moment it arrives.

Think of a Revit plugin that reports model health to a cloud dashboard. License checks must be exactly right. Dashboard charts can be a minute old. Sync failures should alert right away, and the weekly report can run overnight.

Your exercise: take a tool you know and make those three choices for its data. The big takeaway: there is no right answer, only the trade-off that fits.
