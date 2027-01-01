# Day 3: How systems grow: from one server to a distributed system

## Voice note

[Listen to the spoken lesson summary](audio/day-03.mp3)

**Track:** Software system design (Track 1)
**Module:** SD1 Fundamentals and trade-offs
**Video:** "System Design Primer ⭐️: How to start with distributed systems?" by Gaurav Sen
**Link:** https://www.youtube.com/watch?v=SqcXvc3ZmRU&t=0s (0:00 to 9:21, about 9 minutes, the whole video)
**Note:** The video is from 2019. The ideas are still valid.

## Summary

Day 1 showed the pieces of a system. Day 2 showed that every choice is a trade-off. Today shows *why* systems get those pieces, one problem at a time. Gaurav Sen uses one story: a pizza shop that keeps growing. Each business problem maps to a technical idea:

1. **Vertical scaling.** One chef can't keep up, so you pay them more and improve their process: more output from the same resource. For a computer, this means a bigger, faster machine.
2. **Preprocessing (cron jobs).** Make the pizza bases at 4 AM, when there are no orders, so the chef is free at peak time. In software: do heavy work ahead of time on a schedule.
3. **Backups.** If the only chef is sick, the shop makes nothing. That chef is a *single point of failure*. Keep a backup chef (a backup server).
4. **Horizontal scaling.** Hire more chefs of the same kind: buy more similar machines instead of one bigger one.
5. **Microservices.** Give chefs specialties (a pizza team and a garlic bread team), route each order to the right team, and scale each team at its own rate. Each service has one clear job.
6. **Distributed system.** A power cut or a lost license closes one shop, so open a second shop somewhere else. This adds fault tolerance and faster local service, but it is "probably the biggest step" in complexity, because the shops must communicate and requests must be routed.
7. **Load balancing.** A central router sends each order to the shop that will deliver fastest, using real-time updates, not random choice.
8. **Decoupling.** The delivery agent doesn't care if it carries pizza or burgers. The shop doesn't care who picks up. Separate these concerns so each part can be managed on its own.
9. **Logging and metrics.** Log every event (a faulty oven, a slow bike), then condense the events into metrics that make sense.
10. **Extensibility.** Don't rewrite code for every new purpose. The delivery system can carry burgers tomorrow, the way Amazon grew beyond parcels.

Finally, the video names the two levels: **high-level design** (servers and how systems interact, today's topic) and **low-level design** (classes, objects, functions and their signatures: how you actually write clean, efficient code).

## Screenshots

**1. 2:18 — The first three fixes** (`01_2m18s_vertical_scaling_cron_backups.png`)

![The first three fixes](images/day-03/01_2m18s_vertical_scaling_cron_backups_a7a4.png)

The whiteboard lists the first steps for "GKCS Pizza Parlour": optimize processes with the same resources → *vertical scaling*; prepare beforehand during non-peak hours → *preprocessing & cron job*; keep backups and avoid single points of failure → *backups*. Notice "1 chef" becoming "1 chef + 2 backup chefs".

**2. 3:56 — Microservices as specialist teams** (`02_3m56s_microservices_chef_teams.png`)

![Microservices as specialist teams](images/day-03/02_3m56s_microservices_chef_teams_d673.png)

Inside the pizza shop, orders are routed by type: pizzas go to the Chef 1 team (3 chefs) and Chef 3 team (4 chefs), garlic bread goes to the Chef 2 team (3 chefs). Each team has one clear responsibility and grows at its own rate. That is the core of a microservice architecture.

**3. 6:24 — A load balancer picks the fastest shop** (`03_6m24s_load_balancer_routing.png`)

![A load balancer picks the fastest shop](images/day-03/03_6m24s_load_balancer_routing_2b9c.png)

The customer's order goes to a central router (the small circle). Pizza Shop 1 would take 1 hour wait + 5 minutes to make + 10 minutes to deliver = 1 hr 15 min. Pizza Shop 2 adds up to 1 hr 5 min. So the router sends the order to Shop 2. A smart load balancer routes on a clear measure, using live updates.

**4. 8:24 — Problems mapped to solutions** (`04_8m24s_problems_to_solutions_hld.png`)

![Problems mapped to solutions](images/day-03/04_8m24s_problems_to_solutions_hld_56ee.png)

The recap: order overload → recruitment (scaling); complexity → separation of concerns; mishaps → fault tolerance. Thinking at this level, about problems and the big blocks that solve them, is called *high-level design*.

**5. 8:45 — Low-level design example** (`05_8m45s_low_level_design_chess.png`)

![Low-level design example](images/day-03/05_8m45s_low_level_design_chess_f92f.png)

A short cut-in showing "Chess System Design": classes like Board, Piece (with King, Rook, Pawn under it), Square (with int x, int y) and Move, and how they relate. This is *low-level design*: the classes, objects and functions inside one program.

## Applied example (our own example, not from the course)

**Growing a Revit "Auto-Tag & Export" cloud service.** Imagine your plugin sends Revit views to a cloud service that tags elements and exports PDFs/IFC for many firms. Walk it through the same story:

- **Vertical scaling:** At first, one server runs everything. When it gets slow, move it to a bigger VM.
- **Preprocessing:** Build family/type lookup caches and template data nightly (a cron job), not while a user is waiting.
- **Backups:** Keep a standby server and database replica, so one crash doesn't stop every firm's exports.
- **Horizontal scaling:** Run several identical export workers behind the API.
- **Microservices:** Split into a *Tagging service*, an *Export service* (PDF/IFC) and a *License service*. Export is heavy, so it gets more workers. Licensing is light, so it needs few.
- **Distributed system + load balancing:** Run in two regions (for example Europe and the Middle East). A load balancer sends each job to the region with the shortest queue or nearest location. If one region goes down, the other keeps working.
- **Decoupling:** The Export service doesn't care whether the request came from the Revit plugin, a web portal or a scheduled job. It just reads a job from a queue.
- **Logging and metrics:** Log each job (model, size, duration, errors). Turn them into metrics like "average export time per firm" and "failure rate per Revit version".
- **Extensibility:** Design the job format so adding "export to DWG" or support for a new Revit version is a new worker, not a rewrite.
- **Low-level design:** Inside the plugin: classes such as `ExportJob`, `ViewSelector`, `JobClient` and clear method signatures.

## Exercise (10 minutes)

Pick one tool you have built or used (a Revit plugin, a Dynamo script, a small web app). Write one line for each question:
1. What is its single point of failure today?
2. If 10 times more users came tomorrow, would you scale it vertically or horizontally first? Why?
3. Name two parts you could decouple into separate services.
4. What one metric would tell you it is getting slow?

Bonus: sketch it as boxes and arrows, the way Gaurav draws the pizza shop.

## Voice script (about 80 seconds)

Good morning Ibrahim. Today's video is by Gaurav Sen, and it tells the whole story of system design through one pizza shop.

At first there is one chef. When orders pile up, you make that chef faster. That is vertical scaling. You prepare pizza bases at four in the morning, when nobody orders. That is preprocessing with a cron job. If the only chef gets sick, the shop closes, so you keep a backup chef and avoid a single point of failure. Then you hire more chefs, which is horizontal scaling. You give them specialties, a pizza team and a garlic bread team, and that is the idea behind microservices.

Next you open a second shop in another place. Now you have a distributed system. It survives a power cut, but it adds real complexity. A load balancer sends each order to the shop that will deliver fastest. You decouple delivery from cooking, log everything, turn logs into metrics, and keep the system easy to extend.

Think of a Revit export service. One server first, then more workers, then separate tagging, export and license services, running in two regions.

Your exercise: find the single point of failure in one of your tools. See you tomorrow.
