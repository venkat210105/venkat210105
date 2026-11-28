# Hi, I'm Venkata Karthik Sai Mariserla

Software engineer (SDET) at **Juspay** in Bengaluru, working on **Hyperswitch**, an open-source payments platform. I build backend services, test infrastructure and automation, and I like understanding systems down to the mechanics.

B.Tech in Information Technology, MLR Institute of Technology (CGPA 8.95/10, 2026).

[Portfolio](https://venkatportfolio-roan.vercel.app) · [LinkedIn](https://linkedin.com/in/venkata-karthik-sai-mariserla) · [LeetCode](https://leetcode.com/u/venkat210604) · [Hyperswitch contributions](https://github.com/venkatakarthikm-maker)

## What I'm working on

- **At Juspay:** a proxy-based (MITM) record/replay testing system that took connector-test coverage in GitHub Actions from 8 to 25 connectors, so tests no longer depend on unstable third-party sandboxes. I also own CI/CD health across GitHub Actions and Jenkins (50+ connectors) and reliability for a distributed payments backend.
- **Open source:** 21 changes merged into Hyperswitch, plus code review and CI work, from [my contributions account](https://github.com/venkatakarthikm-maker). [View the merged pull requests](https://github.com/juspay/hyperswitch/pulls?q=is%3Apr+is%3Amerged+author%3Avenkatakarthikm-maker).

## Featured project

### [vector-db](https://github.com/venkat210105/vector): a vector database built from scratch in Python

Not a wrapper around FAISS or Pinecone. It implements the internals:

- **HNSW** approximate nearest-neighbor index (layered graph, greedy descent, neighbor-selection heuristic) alongside an exact flat index used as ground truth.
- **Durability:** write-ahead log with fsync, snapshots, WAL truncation, and crash recovery. A load test with concurrent writers exposed a durability bug, which was found, fixed and documented in [SETBACKS](https://github.com/venkat210105/vector/blob/master/docs/SETBACKS.md).
- **Tombstone deletion** validated at 100% recall@10 on surviving vectors.
- **Benchmarked against `faiss-cpu`**, with batching that made queries 25-40% faster.
- **FastAPI** REST API and a **React explorer** that replays an HNSW search step by step.

`Python` `FastAPI` `NumPy` `React`

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [DBS Feedback System](https://github.com/venkat210105/dbs_devops2) ([live](https://dbs-feedback-frontend.netlify.app)) | Feedback app with Hugging Face sentiment classification and Google OAuth/Calendar auto-scheduling, deployed on Docker and AWS EC2 | Spring Boot, React, Python |
| [Full-stack auth app](https://github.com/venkat210105/django-react-app-2.0) | Signup and JWT login with hashed passwords, validation and profile APIs | Django REST, React, MongoDB |

## Skills

**Languages:** Python, Java, JavaScript, SQL
**Backend and web:** FastAPI, Spring Boot, Django, React, REST APIs, JWT, OAuth 2.0
**Testing, CI/CD and cloud:** GitHub Actions, Jenkins, Docker, AWS (EC2, S3, RDS), Cypress, Grafana
**Data and AI:** MongoDB, MySQL, vector search, LangChain, scikit-learn, PyTorch, TensorFlow

## Experience

- **Juspay**, SDET, Feb 2026 to present
- **DBS Tech**, AI DevOps Intern, Jun 2025 to Feb 2026: procurement chatbot, Python ETL scripts, Jenkins pipelines
