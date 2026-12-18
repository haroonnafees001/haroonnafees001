from pathlib import Path

readme = r"""# Hi, I'm Muhammad Haroon Nafees 👋

### Lead Full-Stack & AI Engineer | AI-Augmented Delivery | AWS Cloud | MENA & GCC

I'm a technical leader and hands-on engineer with **9+ years of experience** building and delivering production-grade software across Pakistan, Bahrain, and the wider GCC region.

I work at the intersection of **full-stack engineering, applied AI, cloud infrastructure, and technical delivery**. I enjoy turning complex business requirements into reliable products, leading engineering teams, and helping organisations move from ideas to production.

I also work directly with clients and founders: clarifying requirements, shaping architecture, aligning design and engineering, and taking ownership of delivery end to end.

---

## 🚀 What I Do

- **Build AI-powered products:** RAG systems, semantic search, LLM integrations, guardrails, multilingual voice pipelines, and AI-enabled workflows.

- **Engineer full-stack applications:** scalable backend services, APIs, web applications, and cross-platform mobile apps.

- **Lead technical delivery:** architecture decisions, engineering prioritisation, mentoring, and coordination across frontend, backend, and DevOps.

- **Improve engineering velocity:** introduce AI-assisted development workflows and practical tooling that help teams deliver faster.

- **Build and operate cloud systems:** AWS infrastructure, CI/CD, containerisation, performance optimisation, and disaster recovery.

## 🧠 Areas of Expertise

| Area | Technologies & Focus |

|---|---|

| **AI & Automation** | OpenAI API, LangChain, RAG, Qdrant, pgvector, Whisper (STT), LLM guardrails, multilingual NLP, OCR, Docling, MCP, agentic coding, context engineering |

| **Backend Engineering** | Node.js, Express.js, NestJS, Python, FastAPI, GraphQL, REST APIs, microservices, API gateways, JWT, RBAC |

| **Frontend Engineering** | React, Next.js, TypeScript, JavaScript, Tailwind CSS, Redux Toolkit, TanStack Query, SSR, RTL/bidirectional interfaces |

| **Mobile Development** | React Native, Expo, Ionic, cross-platform application development |

| **Cloud & DevOps** | AWS, Docker, Kubernetes, Nginx, PM2, Vercel, GitHub Actions, CI/CD, multi-region architecture, disaster recovery |

| **Data & Real-Time Systems** | PostgreSQL, MySQL, MongoDB, Redis, Qdrant, WebSocket, WebRTC, Server-Sent Events, Supabase Realtime |

| **Quality & Performance** | Jest, React Testing Library, Cypress, Swagger/OpenAPI, Lighthouse, Core Web Vitals |

## 💡 What I'm Interested In

The work I've pursued reflects a strong interest in:

- **Applied AI and LLM-powered applications** that solve practical product and business problems.

- **RAG and knowledge retrieval** — making organisational information searchable and useful through semantic search.

- **Voice AI and multilingual experiences**, especially products that work across languages such as English and Arabic.

- **AI-assisted and agentic software development**, including tools and workflows that improve engineering productivity.

- **Workflow automation and integrations** that reduce repetitive work and connect business systems.

- **Scalable product architecture**, cloud reliability, performance, and developer experience.

- **Engineering leadership and mentoring** — helping teams make sound technical decisions and deliver with confidence.

## 🏗️ Selected Work & Impact

### Multilingual AI Learning Platform — Cntxt AI

A teacher and student learning platform featuring institute-based multi-tenancy, multilingual voice processing, AI-powered content retrieval, and role-aware experiences.

- Built a voice pipeline using **OpenAI Whisper** with automatic language detection for English, Arabic, and German.

- Developed FastAPI services for voice processing, language detection, and LLM orchestration.

- Integrated **Qdrant** for vector search and retrieval-augmented generation.

- Implemented LLM guardrails and document processing with Docling and OCR.

- Delivered bilingual English/Arabic mobile experiences with RTL-ready screens and role-based access.

### RAG Pipeline for ERP Knowledge — Disrupt.com

Built a LangChain-based RAG pipeline over an ERP knowledge base for document question-answering and support automation.

- Reduced support tickets by **70%**.

- Cut information search time from **2 hours to 10 minutes**.

### AI Workflow Automation Platform — Disrupt.com

Built a visual workflow automation platform using React Flow, Pipedream SDK, Python, FastAPI, and OpenAI API.

- Connected workflows to **1,000+ third-party integrations**.

- Helped reduce client automation setup from weeks to hours.

### Engineering Platform & Delivery Improvements — Hollyoud Ventures

- Consolidated three separate repositories into a unified monorepo with shared CI/CD, reducing cross-package dependency overhead by approximately **40%**.

- Built a cross-platform React Native application from the ground up.

- Led production disaster recovery following an AWS outage, restoring database and S3 assets through multi-region failover with an **RTO under two hours**.

- Delivered a real-time AI chatbot using WebSockets, and led a major UI revamp and performance improvements.

### High-Traffic eCommerce — Squatwolf

Worked on a Next.js and TypeScript eCommerce platform serving customers in **120+ countries**, with server-side rendering, dynamic caching, and performance optimisation. Achieved and sustained Lighthouse scores above 90.

## 📈 Engineering Highlights

- **10x feature delivery velocity:** helped introduce AI-assisted engineering workflows that reduced per-feature delivery time from 4–5 days to 4–5 hours.

- **70% fewer support tickets:** through an ERP knowledge-base RAG pipeline.

- **2 hours → 10 minutes:** reduced information search time with semantic retrieval.

- **1,000+ integrations:** enabled through an AI-powered workflow automation platform.

- **Under 2 hours RTO:** restored production database and S3 assets during an AWS disaster recovery effort.

- **40 → 80 Lighthouse score:** improved a product's performance through systematic Core Web Vitals work.

## 💼 Professional Experience

- **Lead Full-Stack & AI Engineer — Cntxt AI** · Jul 2026–Present · Abu Dhabi, UAE (Remote)

- **Lead Full-Stack & AI Engineer — Hollyoud Ventures** · Nov 2025–Jun 2026 · Bahrain

- **Lead AI & Full-Stack Engineer — Disrupt.com** · Apr 2019–Oct 2025 · Karachi, Pakistan

- **Senior Frontend Developer — Squatwolf** · 2019–2020 · Dubai, UAE (Remote)

- **Frontend Developer — TCSECOM** · Aug 2017–Apr 2019 · Karachi, Pakistan

- **Web Developer — Grappetite** · Jul 2015–Aug 2017 · Karachi, Pakistan

## 🎓 Education

**BSc Computer Science**  

Bahria University, Karachi · 2011–2015

## 🤝 How I Work

I value practical architecture, clear communication, ownership, and measurable outcomes. I aim to understand the problem before choosing the technology, keep engineering decisions connected to product goals, and build systems that are maintainable as well as useful.

I'm comfortable moving between hands-on implementation and technical leadership — from designing an API or AI pipeline to aligning delivery with a client or mentoring an engineering team.

## 📫 Connect With Me

- **Email:** [mharoonnafees@gmail.com](mailto:mharoonnafees@gmail.com)

- **LinkedIn:** [linkedin.com/in/haroon-nafees](https://www.linkedin.com/in/haroon-nafees)

- **Location:** Karachi, Pakistan

- **Relocation:** Open to relocation

---

*Thanks for visiting my profile. I'm interested in building useful technology, solving challenging engineering problems, and creating products where AI and software make a measurable difference.*

"""

path = Path("/mnt/data/README.md")

path.write_text(readme, encoding="utf-8")

print(f"Created {path} ({len(readme.splitlines())} lines, {path.stat().st_size} bytes)")
