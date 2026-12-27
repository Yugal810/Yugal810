# Yugal Sonparate

**Backend Development | AI Applications**

B.Tech in Electronics and Computer Science at Ramdeobaba University, Nagpur (2024 – 2028). Seeking Backend and AI engineering roles.

[LinkedIn](https://www.linkedin.com/in/yugal-sonparate) · [LeetCode](https://leetcode.com/u/yugal_081/) · [Repositories](https://github.com/Yugal810?tab=repositories)

---

## About

I build backend services and the full-stack applications around them, and I am currently a Backend Developer Intern at MechHelp, TBI RCOEM.

My work centers on:

- **Backend engineering:** REST APIs with FastAPI and Express.js, JWT authentication, per-user access control, relational and document data modelling, and cloud file storage.
- **AI applications:** semantic search over video, object detection, speech-to-text, and assistants built on large language models.
- **Fundamentals:** data structures and algorithms, object-oriented programming, DBMS, operating systems, and computer networks.

---

## Technical Skills

### Used in projects

<p>
  <img src="https://skillicons.dev/icons?i=python,js,ts,nodejs,express,fastapi,flask,react,tailwind" alt="Python, JavaScript, TypeScript, Node.js, Express, FastAPI, Flask, React, Tailwind CSS" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,sqlite,aws,docker,githubactions,git,github,postman,vscode" alt="PostgreSQL, MongoDB, SQLite, AWS, Docker, GitHub Actions, Git, GitHub, Postman, VS Code" />
</p>

| Area | Technologies |
| :-- | :-- |
| Languages | Java, Python, JavaScript, TypeScript, SQL |
| Backend | FastAPI, Node.js, Express.js, Flask, SQLAlchemy, Mongoose, JWT, REST APIs |
| Frontend | React, Tailwind CSS, HTML5, CSS3 |
| Data and storage | PostgreSQL, MongoDB, SQLite, AWS S3 |
| AI | CLIP embeddings, YOLOX, Whisper, ONNX Runtime, LLM APIs |
| Tools and deployment | Git, GitHub, Docker, GitHub Actions, Postman, Swagger / OpenAPI, Vercel, Render |

### Currently learning

Retrieval-augmented generation with LangChain and LlamaIndex, vector databases (FAISS, Qdrant), and microservices architecture.

---

## Featured Projects

### Video RAG: Search CCTV Footage by Description

[Repository](https://github.com/Yugal810/videorag) · Team project

**Stack:** Python, FastAPI, CLIP, YOLOX, Whisper, ONNX Runtime, SQLite

<img src="https://skillicons.dev/icons?i=python,fastapi,sqlite" alt="Video RAG stack" />

Type a description such as "white car" or "woman in a red jacket" and get the timestamps where it appears.

- Analyses only the frames with movement, then detects people, vehicles, bags, and animals in them.
- Matches each detected object to the query with CLIP embeddings, with extra checks on object type and colour.
- Optionally transcribes speech with Whisper, so spoken content is searchable too.
- Resumes interrupted indexing and runs fully on a CPU, so footage never leaves the machine.
- Web interface that jumps to the matching moment and converts formats browsers cannot play.

```
Video
  |-- Motion filter --> YOLOX --> CLIP embeddings --|
  |-- Whisper --> text embeddings ------------------|
                                                    v
Query --> FastAPI --> similarity search <-------- SQLite
              |
              v
     Timestamped results
```

### CloudNest: Distributed File Storage System

[Repository](https://github.com/Yugal810/CloudNest)

**Stack:** React, FastAPI, PostgreSQL, SQLAlchemy, AWS S3, Docker

<img src="https://skillicons.dev/icons?i=react,fastapi,postgres,aws,docker,tailwind" alt="CloudNest stack" />

A multi-user cloud drive that splits files into chunks and stores them on AWS S3.

- Files are split into 1 MB chunks, spread across logical storage nodes, and reassembled on download.
- JWT authentication with bcrypt password hashing; users can access only their own files.
- Folders, search, and file moves, with metadata stored in PostgreSQL.
- Share links that expire, 24 hours by default.

### Think: Voice-Controlled Windows Assistant

[Repository](https://github.com/Yugal810/Think)

**Stack:** Python, PySide6, LLM APIs, Whisper, SQLite

<img src="https://skillicons.dev/icons?i=python,qt,sqlite" alt="Think stack" />

A Windows 11 desktop assistant that takes spoken commands in English and Hinglish.

- A vision agent reads the screen and performs one action at a time, asking for approval before AI input.
- Remembers approved tasks so they can be replayed later.
- Private mode that uses only local speech recognition and turns off cloud AI.

---

## Experience

**Backend Developer Intern, MechHelp, TBI RCOEM, Nagpur** (July 2026 – Present)

- Built a CRM and a WhatsApp sales automation bot, connected so that customer details and lead status update automatically, cutting manual data-entry time by 60–70%.
- Built a real-time sales call tool that finds nearby workshops and shows suitable service plans during customer calls.

---

## Other Repositories

| Repository | Description |
| :-- | :-- |
| [Stowage-Management-System](https://github.com/Yugal810/Stowage-Management-System) | FastAPI service for space station cargo: item placement, retrieval, waste handling, and return planning. |
| [MDM_TA](https://github.com/Yugal810/MDM_TA) | Hotel room booking system with Flask, SQLAlchemy, and pytest tests. |
| [Docker](https://github.com/Yugal810/Docker) | Student records REST API with Express.js and PostgreSQL. |
| [Python](https://github.com/Yugal810/Python) | Python fundamentals: lists, dictionaries, loops, functions, and string problems. |

---

## Achievements

- Top 10 in the National Space Hackathon organized by IIT Delhi
- [Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=5CC4DC54023B97D2B8C545BFD0675125608CEF576B42609EDACE7329F3906D7C)
- [Java: Linear Data Structures and Trees](https://coursera.org/share/77db768ff25faa7f425e716cd3bb6856), Coursera

---

## Problem Solving

Solved 250+ problems on LeetCode.

<p>
  <a href="https://leetcode.com/u/yugal_081/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/yugal_081?theme=dark&font=Fira%20Code&ext=heatmap" />
      <img src="https://leetcard.jacoblin.cool/yugal_081?theme=light&font=Fira%20Code&ext=heatmap" alt="LeetCode statistics and submission heatmap" />
    </picture>
  </a>
</p>

---

## Contact

Open to internships and collaboration on backend and AI projects.

- LinkedIn: [yugal-sonparate](https://www.linkedin.com/in/yugal-sonparate)
- LeetCode: [yugal_081](https://leetcode.com/u/yugal_081/)
