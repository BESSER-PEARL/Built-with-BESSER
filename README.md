# Built with BESSER

A curated catalog of tools and applications built using the [BESSER](https://github.com/BESSER-PEARL/BESSER) low-code platform.

BESSER enables rapid development of full-stack applications through model-driven engineering. The tools listed here demonstrate the platform's capabilities across different domains and use cases.

---

## Applications

Applications are listed newest first.

### Warehouse Stock

*Built in December 2026*

A warehouse stock application for warehouses, products, suppliers and stock movements. Each movement updates the product's quantity, outgoing movements larger than the stock are refused, and a list shows the products to reorder.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Generated and evolved | Web app generated with the WebAppGenerator through BESSER's agentic interface from a natural-language request, then evolved through three change requests: a new Supplier class and a movement reason (both changed in the model and regenerated), and the stock logic (custom logic) | [Repository](https://github.com/ArmenSl/warehouse_stock) | |

### Event Registration

*Built in December 2026*

An event registration application for events, venues, organisers, participants and registrations, with ticket types, a capacity guard and a check-in action on the day of the event.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Generated and evolved | Web app generated with the WebAppGenerator through BESSER's agentic interface from a natural-language request, then evolved through three change requests: a ticket type and the renaming of Attendee to Participant (both changed in the model and regenerated), and the capacity guard and check-in (custom logic) | [Repository](https://github.com/ArmenSl/event_registration) | |

### Clinic Appointments

*Built in December 2026*

A clinic application for patients, doctors, staff, appointments and prescriptions, where a doctor cannot have two overlapping appointments.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Generated and evolved | Web app generated with the WebAppGenerator through BESSER's agentic interface from a natural-language request, then evolved through three change requests: a new Prescription class and the removal of the patients' phone (both changed in the model and regenerated), and the overlap rule (custom logic) | [Repository](https://github.com/ArmenSl/clinic_appointments_v9) | |

### Library Loans

*Built in December 2026*

A library application for books, members, librarians, loans and reservations. A member can have at most three loans not yet returned, and lending or returning a book updates its available copies.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Generated and evolved | Web app generated with the WebAppGenerator through BESSER's agentic interface from a natural-language request, then evolved through three change requests: a book genre and a new Reservation class (both changed in the model and regenerated), and the loan limits (custom logic) | [Repository](https://github.com/ArmenSl/library_loans) | |

### Pockindle

*Built in November 2026*

A personal finance web app that shows where your money stands today and where it is heading. It tracks multiple accounts (EUR, BRL, USD), account groups, fixed, variable and extraordinary income and expenses, recurring entries and transfers, then projects monthly cashflow and balances forward. The dashboard flags missing amounts, off-plan entries and upcoming low balances.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Full-stack app (React + Vite frontend, FastAPI/SQLAlchemy/SQLite backend) generated end to end through BESSER's agentic interface (Spec-Driven Agent on top of the FastAPI generator) from a B-UML domain model, then refined over several conversational iterations | [Repository](https://github.com/maurodlt/Pockindle) | |

### Newton's Cartoon Lab

*Built in November 2026*

A web app that plays a three-minute cartoon lesson teaching Newton's three laws of motion to secondary school students, with scenes, characters, subtitles, audio tracks and playback settings.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | FastAPI backend generated from a B-UML class diagram and React + Vite front end, built through BESSER's agentic interface | [Repository](https://github.com/natarajan-chidambaram/TeachUsingAIVideo) | |

### New Year Resolution Tracker

*Built in November 2026*

A web app to plan and follow New Year resolutions: resolutions grouped by category, sub-goals, recurring habits and progress entries, with each resolution's completion computed from the progress logged.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Web app (FastAPI backend, React front end) generated through BESSER's agentic interface with the WebAppGenerator from a class diagram and a GUI model | [Repository](https://github.com/FitashUlHaq/new_year_resolution_tracker) | |

### Recommendations Tracker

*Built in November 2026*

A web app to keep recommendations in one place, organised by type (books, articles, podcasts, places and more). It has a home page with a summary per category, the latest additions and a distribution chart, a table with category and status filters, and a form to add entries.  

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Web app generated with the BESSER Spec-Driven Agent from a natural language description of the app's features | [Repository](https://github.com/DaoudiNadia/Recommendations-Tracker) | |

### FOQUS — Free and Open QUiz System

*Built in November 2026*

A quiz application that turns an uploaded JSON, Word or PDF file of multiple-choice questions into an interactive quiz, with quiz configuration (mode, difficulty, order, timer), a quiz session and a results screen.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Web app built through BESSER's agentic interface with the WebAppGenerator, refined over several conversational iterations | [Repository](https://github.com/natarajan-chidambaram/quizapplication) | |

### Grand Hotel Bookings

*Built in October 2026*

A hotel booking application: hotels, rooms, guests, bookings, payments, amenities and reviews.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | FastAPI backend generated from a B-UML class diagram, with the front end written by BESSER's agentic interface | [Repository](https://github.com/ArmenSl/grand_hotel_bookings) | |

### Win11 Todo

*Built in October 2026*

A local Windows 11 desktop todo app (Python, Tkinter, SQLite) with lists, priorities, statuses, tags, reminders, comments and attachments, generated from one B-UML class diagram.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Desktop app produced by the BESSER Spec-Driven Agent from the request "I want a todo app as windows 11 app" and a 7-class domain model | [Repository](https://github.com/ArmenSl/todowindows) | |

### Trade Lens

*Built in October 2026*

Luxembourg's external trade explored by country × good × significance, built by the BESSER team for the STATEC Hackathon 2026. An SDMX importer turns Eurostat's description of the data into a BESSER class diagram, and the dashboard is generated from that model. BAF agents answer questions by editing the page's view spec.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | React frontend and FastAPI/SQLAlchemy backend from the WebAppGenerator (class diagram imported from SDMX + GUI model), plus a custom InsightsGenerator for the analytics API (regenerate with `python generate.py`) | [Repository](https://github.com/BESSER-PEARL/Trade-Lens) | |
| v2 — Enhanced | Spec-driven agents: the page is a declarative view spec that BAF (BESSER Agentic Framework) agents edit through typed, validated ops to answer questions with charts. Adds forecasting with B-UML neural-network models generated by BESSER's PytorchGenerator and TFGenerator | [Repository](https://github.com/BESSER-PEARL/Trade-Lens) | https://trade-lens.besser-pearl.org |

### Taskflow

*Built in September 2026*

A task management application with JWT authentication, user-owned todo lists, priorities, tags, reminders, comments, and authenticated file attachments.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Full-stack app — FastAPI backend and React front end — produced through BESSER's agentic interface | [Repository](https://github.com/ArmenSl/taskflow-besser) |

### Stock Market Analyser

*Built in September 2026*

An application to analyse the stocks at hand. You can add the stocks that you want to monitor. You can get its price for the last seven days and a forecast for the next two days for each stock added to the list.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | End-to-end development with BESSER | [Repository](https://github.com/natarajan-chidambaram/stock-market-analyzer)

### Chatbot

*Built in August 2026*

A conversational Q&A assistant for the BESSER website, built with the BESSER Agentic Framework (BAF). It uses hybrid RAG (BM25 + vector search) over live BESSER documentation and supports multilingual questions out of the box.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated+manually updated | Backend agent developed with BESSER | [Repository](https://github.com/BESSER-PEARL/chatbot-agent)

### DiscoStore

*Built in May 2026*

A web e-commerce platform enabling album browsing, cart management, order tracking, shipping coordination, and customer feedback collection.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | Initial release generated from BESSER | [Repository](https://github.com/theiari/discostore) | https://discostore-frontend-b9354b.onrender.com/user

### H-Index Predictor

*Built in April 2026*

An academic impact forecasting tool generated with BESSER, predicting a researcher's H-Index 5 years ahead using a neural network trained on Semantic Scholar data.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | Initial app generated directly from BESSER | [Repository](https://github.com/DaoudiNadia/HIndexPredictor-BESSER/tree/master) |
| v2 — Enhanced | Extended with UI improvements on top of the generated code | [Repository](https://github.com/DaoudiNadia/HIndexPredictor-BESSER/tree/v2-improved) |

### Luxembourgish Leaderboard

*Built in March 2026*

A collaborative evaluation dashboard built with BESSER to benchmark large language models on Luxembourgish language proficiency exams across multiple CEFR levels and linguistic skills.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | Initial BESSER-generated dashboard scaffold based on the Luxembourg AI Factory data model. | | |
| v2 — Enhanced | Extended dashboard with filter block for barchart visualization  and dark mode. | [Repository](https://github.com/ivan-alfonso/leaderboard) |leaderboard-letz.besser-pearl.org |

### Luxembourg AI Factory Dashboard

A collaborative AI assessment dashboard built with BESSER for the Luxembourg AI Factory Sandbox, showing how generated full-stack applications can be extended with reusable comments and custom data visualizations.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | Initial BESSER-generated dashboard scaffold based on the Luxembourg AI Factory data model, providing the generated full-stack foundation before collaborative and visualization enhancements. | Private |
| v2 — Enhanced | Dashboard with nested comments, dummy users for collaboration, and custom stacked-bar plots on top of a BESSER-generated scaffold. | Private |

### SkillMatcher

*Built in March 2026*

A skill matching application that lets colleages or fellow students to look for their teachers to learn skills. The app can match learners and teachers automatically, setup sessions to learn an collect reviews too. This app is generated with BESSER.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1.0.0 — Raw Generated | Backend and Frontend developed with BESSER | [Repository](https://github.com/natarajan-chidambaram/skillset-match) |https://skillset-matcher.onrender.com/home|

### Publication Repository

*Built in March 2026*
A web application for managing research publications, supporting BibTeX import, citation retrieval via OpenAlex, and publication analytics.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Publication Repository | Application generated with BESSER for managing research publications | [Repository](https://github.com/maurodlt/PublicationRepository) |

### NexaCRM

*Built in February 2026*

A Customer Relationship Management system generated with BESSER, showcasing how domain modeling translates into a complete working application.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Raw Generated | Initial CRM generated directly from BESSER models | [Repository](https://github.com/ArmenSl/NexaCRM-BESSER/tree/master) |
| v2 — Enhanced | Extended with authentication, AI lead scoring, email assistant, and more | [Repository](https://github.com/ArmenSl/NexaCRM-BESSER/tree/v2_modified) | https://nexacrm-app-xwsw.onrender.com/login https://nexacrm.besser-pearl.org/login |

### ConferenceEventPlanner

*Built in February 2026*

A conference event planning application generated with BESSER, managing sessions, speakers, rooms, and schedules from a single domain model.

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — Generated | Event planner generated from BESSER models with session scheduling, speaker assignment, room allocation, and dashboard analytics | [Repository](https://github.com/AtefehNirumandJazi/ConferenceEventPlanner) |

### Ask Safely

*Built in November 2025*
A BAF agent that helps users safely query Knowledge Graphs (KGs) while preventing potential disclosure of sensitive data to large language models (LLMs).

| Version | Description | Link |Deployement URL|
|---------|-------------|------|------|
| v1 — safe KG querying | Initial agent generated using the [BESSER Agentic Framework (BAF)](https://github.com/BESSER-PEARL/BESSER-Agentic-Framework) | [Repository](https://github.com/BESSER-PEARL/BESSER-Ask-Safely) |

---

## How to Add Your Tool

If you have built an application using BESSER and want it listed here:

1. Fork this repository
2. Add your tool to the **Applications** section following the format above
3. Open a Pull Request

Please include:
- **Name** and brief description
- **Link** to the repository
- Which BESSER generators/features were used (e.g., WebAppGenerator, Django, FastAPI)

---

## About BESSER

BESSER is a low-code platform for smart software modeling, developed by the [BESSER-PEARL](https://github.com/BESSER-PEARL) team.

- Documentation: https://besser.readthedocs.io/
- Online Editor: https://editor.besser-pearl.org/
- Main Repository: https://github.com/BESSER-PEARL/BESSER
