# Built with BESSER

A curated catalog of tools and applications built using the [BESSER](https://github.com/BESSER-PEARL/BESSER) low-code platform.

BESSER enables rapid development of full-stack applications through model-driven engineering. The tools listed here demonstrate the platform's capabilities across different domains and use cases.

---

## At a glance

| Application | Category | What it is | Scope | Built with | Maturity | BESSER version | Built | Live demo |
|-------------|----------|------------|-------|------------|----------|----------------|-------|-----------|
| [Warehouse Stock](#warehouse-stock) | Business & operations | Stock, suppliers and movements | Backend · Front end · Custom logic | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Dec 2026 | |
| [Event Registration](#event-registration) | Bookings & scheduling | Events, tickets and check-in | Backend · Front end · Custom logic | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Dec 2026 | |
| [Clinic Appointments](#clinic-appointments) | Bookings & scheduling | Appointments and prescriptions | Backend · Front end · Custom logic | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Dec 2026 | |
| [Library Loans](#library-loans) | Business & operations | Book loans and reservations | Backend · Front end · Custom logic | Spec-Driven Agent | Evolved in BESSER | 8.11.0 | Dec 2026 | |
| [Pockindle](#pockindle) | Personal productivity | Personal finance and cashflow forecast | Backend · Front end · Custom logic | Spec-Driven Agent | Evolved in BESSER | 8.10.1 | Nov 2026 | |
| [Newton's Cartoon Lab](#newtons-cartoon-lab) | Education & research | Cartoon physics lesson player | Backend · Front end | Spec-Driven Agent | Generated | 8.10.1 | Nov 2026 | |
| [New Year Resolution Tracker](#new-year-resolution-tracker) | Personal productivity | Resolutions, habits and progress | Backend · Front end · Custom logic | Spec-Driven Agent | Generated | 8.10.1 | Nov 2026 | |
| [Recommendations Tracker](#recommendations-tracker) | Personal productivity | Books, podcasts and places to try | Backend · Front end | Spec-Driven Agent | Generated | 8.10.1 | Nov 2026 | |
| [FOQUS](#foqus) | Education & research | Quizzes from JSON, Word or PDF files | Backend · Front end · Custom logic · AI agent | Spec-Driven Agent | Evolved in BESSER | 8.10.1 | Nov 2026 | |
| [Grand Hotel Bookings](#grand-hotel-bookings) | Bookings & scheduling | Rooms, guests, bookings and payments | Backend · Front end | Spec-Driven Agent | Generated | 8.6.1 | Oct 2026 | |
| [Win11 Todo](#win11-todo) | Personal productivity | Windows desktop todo app | Desktop | Spec-Driven Agent | Generated | 8.6.1 | Oct 2026 | |
| [Trade Lens](#trade-lens) | Data, analytics & AI | Trade dashboard with BAF agents and forecasts | Backend · Front end · AI agent · ML model | Python code | Hand-extended | 8.1.0 (patched) | Oct 2026 | [Open](https://trade-lens.besser-pearl.org) |
| [Taskflow](#taskflow) | Personal productivity | Todo lists with login and attachments | Backend · Front end · Auth | Spec-Driven Agent | Generated | not recorded | Sep 2026 | |
| [Stock Market Analyser](#stock-market-analyser) | Data, analytics & AI | Stock prices and short-term forecast | Backend · Front end · Custom logic | not recorded | Generated | not recorded | Sep 2026 | |
| [BESSER Website Chatbot](#besser-website-chatbot) | Conversational agents | RAG assistant for the BESSER website | AI agent | Editor + generator | Hand-extended | not recorded | Aug 2026 | |
| [DiscoStore](#discostore) | Business & operations | Music e-commerce store | Backend · Front end | Editor + generator | Generated | not recorded | May 2026 | [Open](https://discostore-frontend-b9354b.onrender.com/user) |
| [H-Index Predictor](#h-index-predictor) | Data, analytics & AI | Neural-network H-Index forecast | Backend · Front end · ML model | Editor + generator | Hand-extended | not recorded | Apr 2026 | |
| [Luxembourgish Leaderboard](#luxembourgish-leaderboard) | Data, analytics & AI | LLM benchmark on Luxembourgish exams | Backend · Front end · AI agent | Editor + generator | Hand-extended | not recorded | Mar 2026 | [Open](https://leaderboard-letz.besser-pearl.org) |
| [Luxembourg AI Factory Dashboard](#luxembourg-ai-factory-dashboard) | Data, analytics & AI | AI assessment dashboard (private) | Backend · Front end · Custom logic | not recorded | Hand-extended | not recorded | not recorded | |
| [SkillMatcher](#skillmatcher) | Education & research | Match learners with teachers | Backend · Front end · Custom logic | Editor + generator | Generated | not recorded | Mar 2026 | [Open](https://skillset-matcher.onrender.com/home) |
| [Publication Repository](#publication-repository) | Education & research | Research publications and citations | Backend · Front end · Custom logic | Editor + generator | Generated | not recorded | Mar 2026 | |
| [NexaCRM](#nexacrm) | Business & operations | CRM with AI lead scoring | Backend · Front end · Auth · AI agent | Editor + generator | Hand-extended | not recorded | Feb 2026 | [Open](https://nexacrm.besser-pearl.org/login) |
| [ConferenceEventPlanner](#conferenceeventplanner) | Bookings & scheduling | Sessions, speakers and rooms | Backend · Front end | Editor + generator | Generated | not recorded | Feb 2026 | |
| [Ask Safely](#ask-safely) | Conversational agents | Privacy-aware knowledge-graph Q&A | AI agent | Python code (BAF) | Hand-extended | not recorded | Nov 2025 | |

### By category

- **Business & operations:** [Warehouse Stock](#warehouse-stock), [Library Loans](#library-loans), [DiscoStore](#discostore), [NexaCRM](#nexacrm)
- **Bookings & scheduling:** [Event Registration](#event-registration), [Clinic Appointments](#clinic-appointments), [Grand Hotel Bookings](#grand-hotel-bookings), [ConferenceEventPlanner](#conferenceeventplanner)
- **Personal productivity:** [Pockindle](#pockindle), [New Year Resolution Tracker](#new-year-resolution-tracker), [Recommendations Tracker](#recommendations-tracker), [Win11 Todo](#win11-todo), [Taskflow](#taskflow)
- **Education & research:** [Newton's Cartoon Lab](#newtons-cartoon-lab), [FOQUS](#foqus), [SkillMatcher](#skillmatcher), [Publication Repository](#publication-repository)
- **Data, analytics & AI:** [Trade Lens](#trade-lens), [Stock Market Analyser](#stock-market-analyser), [H-Index Predictor](#h-index-predictor), [Luxembourgish Leaderboard](#luxembourgish-leaderboard), [Luxembourg AI Factory Dashboard](#luxembourg-ai-factory-dashboard)
- **Conversational agents:** [BESSER Website Chatbot](#besser-website-chatbot), [Ask Safely](#ask-safely)

### How to read the labels

**Scope** says what the application contains, as a rough measure of its size and complexity (for the latest version):

| Label | Meaning |
|-------|---------|
| Backend | API and database |
| Front end | Web user interface |
| Desktop | Desktop application |
| Auth | User accounts and login |
| Custom logic | Business rules or computations beyond create, read, update and delete |
| AI agent | A conversational or LLM-driven agent |
| ML model | A trained machine-learning model |

**Built with** says how the application was made:

| Label | Meaning |
|-------|---------|
| Spec-Driven Agent | Built through the agentic interface of the [online editor](https://editor.besser-pearl.org/): from a natural-language request or a model, the Spec-Driven Agent wrote the app on top of a BESSER generator. |
| Editor + generator | Modeled in the online editor (class diagram, GUI model, agent diagram) and generated by a BESSER generator, with no AI writing code. |
| Python code | Models written in Python with the BESSER library, or an agent written with the [BESSER Agentic Framework (BAF)](https://github.com/BESSER-PEARL/BESSER-Agentic-Framework), with generators run from code. |

**Maturity** says what happened after generation, for the latest version:

| Label | Meaning |
|-------|---------|
| Generated | The output as BESSER produced it. |
| Evolved in BESSER | Changed afterwards through BESSER: the model edited and the app regenerated, or further requests to the agent. |
| Hand-extended | Developers wrote code by hand on top of what BESSER generated or provides. |

**BESSER version** is the release that generated the code, as recorded in the repository's `BESSER_GENERATION.md` or requirements. "not recorded" means the repository does not state it.

---

## Applications

Applications are listed newest first.

### Warehouse Stock

*Built in December 2026 · Business & operations*

A warehouse stock application for warehouses, products, suppliers and stock movements. Each movement updates the product's quantity, outgoing movements larger than the stock are refused, and a list shows the products to reorder.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Web app generated with the WebAppGenerator from a natural-language request, then evolved through three change requests: a new Supplier class and a movement reason (both changed in the model and regenerated), and the stock logic (custom logic) | [Repository](https://github.com/ArmenSl/warehouse_stock) |

### Event Registration

*Built in December 2026 · Bookings & scheduling*

An event registration application for events, venues, organisers, participants and registrations, with ticket types, a capacity guard and a check-in action on the day of the event.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Web app generated with the WebAppGenerator from a natural-language request, then evolved through three change requests: a ticket type and the renaming of Attendee to Participant (both changed in the model and regenerated), and the capacity guard and check-in (custom logic) | [Repository](https://github.com/ArmenSl/event_registration) |

### Clinic Appointments

*Built in December 2026 · Bookings & scheduling*

A clinic application for patients, doctors, staff, appointments and prescriptions, where a doctor cannot have two overlapping appointments.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 9.0.0 (dev build) | Web app generated with the WebAppGenerator from a natural-language request, then evolved through three change requests: a new Prescription class and the removal of the patients' phone (both changed in the model and regenerated), and the overlap rule (custom logic) | [Repository](https://github.com/ArmenSl/clinic_appointments_v9) |

### Library Loans

*Built in December 2026 · Business & operations*

A library application for books, members, librarians, loans and reservations. A member can have at most three loans not yet returned, and lending or returning a book updates its available copies.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 8.11.0 | Web app generated with the WebAppGenerator from a natural-language request, then evolved through three change requests: a book genre and a new Reservation class (both changed in the model and regenerated), and the loan limits (custom logic) | [Repository](https://github.com/ArmenSl/library_loans) |

### Pockindle

*Built in November 2026 · Personal productivity*

A personal finance web app that shows where your money stands today and where it is heading. It tracks multiple accounts (EUR, BRL, USD), account groups, fixed, variable and extraordinary income and expenses, recurring entries and transfers, then projects monthly cashflow and balances forward. The dashboard flags missing amounts, off-plan entries and upcoming low balances.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 8.10.1 | Full-stack app (React + Vite frontend, FastAPI/SQLAlchemy/SQLite backend) generated end to end by the Spec-Driven Agent on top of the FastAPI generator from a B-UML domain model, then refined over several conversational iterations | [Repository](https://github.com/maurodlt/Pockindle) |

### Newton's Cartoon Lab

*Built in November 2026 · Education & research*

A web app that plays a three-minute cartoon lesson teaching Newton's three laws of motion to secondary school students, with scenes, characters, subtitles, audio tracks and playback settings.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | 8.10.1 | FastAPI backend generated from a B-UML class diagram and a React + Vite front end written by the agent | [Repository](https://github.com/natarajan-chidambaram/TeachUsingAIVideo) |

### New Year Resolution Tracker

*Built in November 2026 · Personal productivity*

A web app to plan and follow New Year resolutions: resolutions grouped by category, sub-goals, recurring habits and progress entries, with each resolution's completion computed from the progress logged.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | 8.10.1 | Web app (FastAPI backend, React front end) generated with the WebAppGenerator from a class diagram and a GUI model | [Repository](https://github.com/FitashUlHaq/new_year_resolution_tracker) |

### Recommendations Tracker

*Built in November 2026 · Personal productivity*

A web app to keep recommendations in one place, organised by type (books, articles, podcasts, places and more). It has a home page with a summary per category, the latest additions and a distribution chart, a table with category and status filters, and a form to add entries.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | 8.10.1 | Web app generated with the WebAppGenerator from a natural-language description of the app's features | [Repository](https://github.com/DaoudiNadia/Recommendations-Tracker) |

### FOQUS

*Built in November 2026 · Education & research*

FOQUS (Free and Open QUiz System) is a quiz application that turns an uploaded JSON, Word or PDF file of multiple-choice questions into an interactive quiz, with quiz configuration (mode, difficulty, order, timer), a quiz session and a results screen.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Evolved in BESSER | 8.10.1 | Web app built with the WebAppGenerator, refined over several conversational iterations | [Repository](https://github.com/natarajan-chidambaram/quizapplication) |

### Grand Hotel Bookings

*Built in October 2026 · Bookings & scheduling*

A hotel booking application: hotels, rooms, guests, bookings, payments, amenities and reviews.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | 8.6.1 | FastAPI backend generated from a B-UML class diagram, with the front end written by the agent | [Repository](https://github.com/ArmenSl/grand_hotel_bookings) |

### Win11 Todo

*Built in October 2026 · Personal productivity*

A local Windows 11 desktop todo app (Python, Tkinter, SQLite) with lists, priorities, statuses, tags, reminders, comments and attachments, generated from one B-UML class diagram.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | 8.6.1 | Desktop app produced from the request "I want a todo app as windows 11 app" and a 7-class domain model | [Repository](https://github.com/ArmenSl/todowindows) |

### Trade Lens

*Built in October 2026 · Data, analytics & AI*

Luxembourg's external trade explored by country × good × significance, built by the BESSER team for the STATEC Hackathon 2026. An SDMX importer turns Eurostat's description of the data into a BESSER class diagram, and the dashboard is generated from that model. BAF agents answer questions by editing the page's view spec.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Python code | Generated | 8.1.0 (patched) | React frontend and FastAPI/SQLAlchemy backend from the WebAppGenerator (class diagram imported from SDMX + GUI model), plus a custom InsightsGenerator for the analytics API (regenerate with `python generate.py`) | [Repository](https://github.com/BESSER-PEARL/Trade-Lens) |
| v2 | Python code | Hand-extended | 8.1.0 (patched) | Spec-driven agents: the page is a declarative view spec that BAF agents edit through typed, validated ops to answer questions with charts. Adds forecasting with B-UML neural-network models generated by BESSER's PytorchGenerator and TFGenerator | [Repository](https://github.com/BESSER-PEARL/Trade-Lens) · [Live demo](https://trade-lens.besser-pearl.org) |

### Taskflow

*Built in September 2026 · Personal productivity*

A task management application with JWT authentication, user-owned todo lists, priorities, tags, reminders, comments, and authenticated file attachments.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Spec-Driven Agent | Generated | not recorded | Full-stack app (FastAPI backend and React front end), domain model included, produced by the agent | [Repository](https://github.com/ArmenSl/taskflow-besser) |

### Stock Market Analyser

*Built in September 2026 · Data, analytics & AI*

An application to analyse the stocks at hand. You can add the stocks that you want to monitor, see each one's price for the last seven days and a forecast for the next two days.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | not recorded | Generated | not recorded | End-to-end development with BESSER | [Repository](https://github.com/natarajan-chidambaram/stock-market-analyzer) |

### BESSER Website Chatbot

*Built in August 2026 · Conversational agents*

A conversational Q&A assistant for the BESSER website, built with the BESSER Agentic Framework (BAF). It uses hybrid RAG (BM25 + vector search) over live BESSER documentation and supports multilingual questions out of the box.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Hand-extended | not recorded | Agent structure (HybridRAG configuration, states, WebSocket platform) modeled in the online editor and generated, then extended by hand | [Repository](https://github.com/BESSER-PEARL/chatbot-agent) |

### DiscoStore

*Built in May 2026 · Business & operations*

A web e-commerce platform enabling album browsing, cart management, order tracking, shipping coordination, and customer feedback collection.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | Initial release generated from visual models in the online editor | [Repository](https://github.com/theiari/discostore) · [Live demo](https://discostore-frontend-b9354b.onrender.com/user) |

### H-Index Predictor

*Built in April 2026 · Data, analytics & AI*

An academic impact forecasting tool generated with BESSER, predicting a researcher's H-Index 5 years ahead using a neural network trained on Semantic Scholar data.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | App generated with the WebAppGenerator from a B-UML class diagram, and PyTorch training code generated with the PytorchGenerator from a B-UML neural-network model | [Repository](https://github.com/DaoudiNadia/HIndexPredictor-BESSER/tree/master) |
| v2 | Editor + generator | Hand-extended | not recorded | UI improvements written on top of the generated code | [Repository](https://github.com/DaoudiNadia/HIndexPredictor-BESSER/tree/v2-improved) |

### Luxembourgish Leaderboard

*Built in March 2026 · Data, analytics & AI*

A collaborative evaluation dashboard built with BESSER to benchmark large language models on Luxembourgish language proficiency exams across multiple CEFR levels and linguistic skills.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | Initial dashboard scaffold based on the Luxembourg AI Factory data model | |
| v2 | Editor + generator | Hand-extended | not recorded | Filter block for the bar chart visualization and dark mode | [Repository](https://github.com/ivan-alfonso/leaderboard) · [Live demo](https://leaderboard-letz.besser-pearl.org) |

### Luxembourg AI Factory Dashboard

*Build date not recorded · Data, analytics & AI*

A collaborative AI assessment dashboard built with BESSER for the Luxembourg AI Factory Sandbox, showing how generated full-stack applications can be extended with reusable comments and custom data visualizations.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | not recorded | Generated | not recorded | Dashboard scaffold generated from the Luxembourg AI Factory data model, the full-stack foundation before the collaboration and visualization work | Private |
| v2 | not recorded | Hand-extended | not recorded | Nested comments, dummy users for collaboration, and custom stacked-bar plots on top of the generated scaffold | Private |

### SkillMatcher

*Built in March 2026 · Education & research*

A skill matching application that lets colleagues or fellow students find teachers to learn skills from. The app matches learners and teachers automatically, sets up learning sessions and collects reviews.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | Backend and front end generated from visual models in the online editor | [Repository](https://github.com/natarajan-chidambaram/skillset-match) · [Live demo](https://skillset-matcher.onrender.com/home) |

### Publication Repository

*Built in March 2026 · Education & research*

A web application for managing research publications, supporting BibTeX import, citation retrieval via OpenAlex, and publication analytics.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | Application generated from models in the online editor | [Repository](https://github.com/maurodlt/PublicationRepository) |

### NexaCRM

*Built in February 2026 · Business & operations*

A Customer Relationship Management system generated with BESSER, showcasing how domain modeling translates into a complete working application.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | CRM generated by the WebAppGenerator from a class diagram and a GUI model, with no hand-written code | [Repository](https://github.com/ArmenSl/NexaCRM-BESSER/tree/master) |
| v2 | Editor + generator | Hand-extended | not recorded | Authentication, AI lead scoring, an email assistant and more, written on top of v1 | [Repository](https://github.com/ArmenSl/NexaCRM-BESSER/tree/v2_modified) · [Live demo](https://nexacrm.besser-pearl.org/login) · [Render mirror](https://nexacrm-app-xwsw.onrender.com/login) |

### ConferenceEventPlanner

*Built in February 2026 · Bookings & scheduling*

A conference event planning application generated with BESSER, managing sessions, speakers, rooms, and schedules from a single domain model.

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Editor + generator | Generated | not recorded | Session scheduling, speaker assignment, room allocation and dashboard analytics generated from the model; only the Docker Compose setup was added by hand | [Repository](https://github.com/AtefehNirumandJazi/ConferenceEventPlanner) |

### Ask Safely

*Built in November 2025 · Conversational agents*

A BAF agent that helps users safely query Knowledge Graphs (KGs) while preventing potential disclosure of sensitive data to large language models (LLMs).

| Version | Built with | Maturity | BESSER | What was done | Links |
|---------|------------|----------|--------|---------------|-------|
| v1 | Python code (BAF) | Hand-extended | not recorded | Safe knowledge-graph querying agent written with the [BESSER Agentic Framework (BAF)](https://github.com/BESSER-PEARL/BESSER-Agentic-Framework) | [Repository](https://github.com/BESSER-PEARL/BESSER-Ask-Safely) |

---

## How to Add Your Tool

If you have built an application using BESSER and want it listed here:

1. Fork this repository
2. Add a row to the **At a glance** table and the app to **By category**
3. Add a section to **Applications**, in date order (newest first), following the format above
4. Open a Pull Request

Please include:
- **Name**, a one-line summary and a short description
- **Category**: one of Business & operations, Bookings & scheduling, Personal productivity, Education & research, Data, analytics & AI, Conversational agents (or propose a new one)
- **Scope**: which of Backend, Front end, Desktop, Auth, Custom logic, AI agent, ML model the app contains
- **Built with**: Spec-Driven Agent, Editor + generator, or Python code (see [How to read the labels](#how-to-read-the-labels))
- **Maturity** of each version: Generated, Evolved in BESSER, or Hand-extended
- **BESSER version**: apps generated in the online editor record it in `BESSER_GENERATION.md`; otherwise use the version you installed (`pip show besser`)
- Which BESSER generators or features were used (e.g., WebAppGenerator, Django, FastAPI)
- **Links**: the repository and, if there is one, a live demo

---

## About BESSER

BESSER is a low-code platform for smart software modeling, developed by the [BESSER-PEARL](https://github.com/BESSER-PEARL) team.

- Documentation: https://besser.readthedocs.io/
- Online Editor: https://editor.besser-pearl.org/
- Main Repository: https://github.com/BESSER-PEARL/BESSER
