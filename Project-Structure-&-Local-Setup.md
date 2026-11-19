Project name: Enterprise Knowledge Copilot
Domain: Enterprise internal knowledge management / employee productivity
Duration to describe: 3 months
Role: Full-Stack AI Engineer
Technology: React, Node.js, Express, Python optional, OpenAI/Azure OpenAI, AWS, Docker, Kubernetes

Welcome to the enterprise-rag-api wiki!

1. Where is your actual project stored?
Your project is physically stored on your Windows 11 computer, not inside Docker Desktop.

For example, if you extracted it here:
C:\Projects\enterprise-rag-api\


That's your actual project location.








[microsoft.github.io](https://microsoft.github.io/TechExcel-Modernize-applications-to-be-AI-ready/Docs/Ex03/0301.html?utm_source=chatgpt.com)


Your project structure looks something like this:
enterprise-rag-api/
│
├── src/
│   ├── server.js
│   ├── routes/
│   ├── services/
│   └── middleware/
│
├── Dockerfile
├── docker-compose.yml
├── package.json
├── .env
└── README.md


VS Code edits these Windows files.
2. What exactly does Docker Desktop do?
Think of Docker Desktop as a manager that runs isolated environments called containers.

Your architecture currently looks like this:
Windows 11 — Your computer

Actual source code resides here
C:\Projects\enterprise-rag-api

VS Code · Docker Desktop · Postman · DBeaver


Docker Desktop manages containers

Docker containers
Backend
Node.js + ExpressPort 5000


Database
PostgreSQL + pgvectorPort 5432



 Docker volume
Persistent database files, separate from the container's temporary writable layer.


3. What happens when you change code in VS Code?
Let's take a real example.

Suppose you open:

src/server.js

And change:
console.log("Server started");


to:
console.log("Enterprise RAG AI server started");


Will the running Docker container automatically get this change?

It depends on how your Docker Compose file is configured.

There are two important scenarios.
Scenario A: Without volume mounting (likely your current setup)
Your Dockerfile builds an image containing a copy of your application code.
VS Code — Windows source code

server.js (new changes)

Changes do not automatically reach the container
Running container

server.js (old copied version)


You need to rebuild and recreate the container:
docker compose up --build -d


Now Docker builds a new image with your updated code and starts the updated application.
Scenario B: With volume mounting
Developers often configure Docker Compose to mount their local project folder into the container.

Example:
services:
  api:
    volumes:
      - .:/app
      - /app/node_modules


This means:
- Windows project folder is mounted into /app inside the container.
- Changes in VS Code become visible inside the container immediately.
- A development server such as Nodemon can restart Node.js automatically.
This is commonly used for local development.
4. What about the database?
This is different from application code.

Your PostgreSQL database stores records separately from your Node.js source code.

For example:
PostgreSQL
   |
   └── ragdb
        |
        └── public
             |
             ├── documents
             ├── document_chunks
             └── conversations


Your actual table names may vary depending on the project's schema.

When you upload a PDF:
1. Postman sends the PDF to your Node.js API.
2. Node.js processes the PDF.
3. Text gets split into chunks.
4. Embeddings are generated.
5. PostgreSQL stores the document and its searchable chunks.
DBeaver lets you inspect those records.

Important: Docker volumes preserve database data when containers are recreated, provided the Compose configuration uses a persistent volume. Removing a volume can permanently delete that data.
5. Let's inspect your actual project configuration
I want you to understand your own setup, not just memorize Docker concepts.

Open your docker-compose.yml in VS Code.

Look for these two sections:
services:


And:
volumes:


Also open your Dockerfile and look for:
COPY


These tell us:
- Where Docker copies your source code.
- Which directory your Node.js application runs from.
- Whether your Windows files are mounted into the container.
- Where PostgreSQL persists its data.

6. Three commands I want you to learn
Run these in the VS Code terminal:

See running containers:
docker compose ps


See your backend container's files:
docker compose exec <backend-service-name> sh


Then inside the container:
pwd
ls -la


See Docker volumes:
docker volume ls