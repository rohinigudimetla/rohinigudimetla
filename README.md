<h1 align="center">Hi 👋, I'm Rohini</h1>
<h3 align="center">Full stack developer · Java and Spring Boot on the backend, React and TypeScript on the frontend</h3>

<p align="center">
<a href="https://rohinigudimetla.com"><img src="https://img.shields.io/badge/Portfolio-rohinigudimetla.com-111111?style=for-the-badge" alt="Portfolio" /></a>
<a href="https://rohinigudimetla.com/rohini-gudimetla-resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-111111?style=for-the-badge" alt="Resume" /></a>
<a href="https://linkedin.com/in/rohinigudimetla"><img src="https://img.shields.io/badge/LinkedIn-rohinigudimetla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:rohinigudimetla174@gmail.com"><img src="https://img.shields.io/badge/Email-rohinigudimetla174%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I build backend systems in Java and Spring Boot and the React frontends that sit on top of them. I have an M.S. in Software Development from Boston University and I'm based in Boston. I write an architecture decision record for every significant design choice, so you can see why things are built the way they are.

---

## 🔭 Featured projects

### [Clove](https://github.com/rohinigudimetla/clove) · [Live](https://clove.rohinigudimetla.com) · [System design](https://clove.rohinigudimetla.com/system-design/)
A self-hosted job queue. Applications submit long-running tasks over a REST API, and worker threads run them in the background so the caller isn't kept waiting.

- Prevented two workers from claiming the same job by comparing 4 concurrency-control approaches and choosing one where workers never block each other. A 200-job, 4-worker test found no job claimed twice.
- Designed separate queues, each with its own workers, so short jobs don't wait behind long ones. With every long-job worker busy, short jobs started within 1.6 seconds.
- At-least-once job execution with crash recovery: jobs interrupted by a server crash go back in the queue.
- Weighed 18 options across 7 architecture decision records, and published a system design document with diagrams and measured performance.

`Java` `Spring Boot` `PostgreSQL` `AWS S3` `Docker` `Testcontainers`

### [PocketLibrary](https://github.com/rohinigudimetla/Pocket-Library) · [Live](https://pocklib.site)
A full-stack book tracker, built up layer by layer with 16 architecture decision records.

- Spring Boot API on PostgreSQL, deployed to a Kubernetes cluster on EC2 through a GitHub Actions pipeline with rolling updates.
- Spring Security with JWT authentication, Redis-backed token revocation on logout, and rate limiting on login.
- React and TypeScript frontend on S3 and CloudFront, deployed by its own GitHub Actions pipeline.
- Tests across JUnit 5, Mockito, Vitest and React Testing Library, run on every push.

`Java` `Spring Boot` `PostgreSQL` `Redis` `React` `TypeScript` `Kubernetes` `AWS` `GitHub Actions`

---

## 💼 Experience

**Software Development Consultant** · Early Stage Digital Analytics Initiative · Oct – Nov 2025
Sole developer of a client booking system in Next.js and Supabase, with Google Calendar OAuth2 and transactional email. [Live](https://earlystage-analytics.vercel.app/) · [Code](https://github.com/rohinigudimetla/earlystage-digi-analytics)

**Front End Developer Intern** · World Salon · Jul 2024 – Jan 2025
Built responsive React pages from Figma designs for the live member-facing product. [world-salon.com](https://world-salon.com)

---

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | Java, TypeScript, JavaScript, SQL |
| **Frameworks** | Spring Boot, Spring Security, Hibernate, React, Next.js |
| **Databases** | PostgreSQL, Redis |
| **Infrastructure** | AWS (EC2, S3, RDS, CloudFront, CloudWatch), Docker, Kubernetes |
| **CI/CD** | GitHub Actions |
| **Testing** | JUnit 5, Mockito, Testcontainers, Vitest, React Testing Library |
| **Tools** | Maven, Flyway, Liquibase, Git, Tailwind CSS, Bootstrap |

<p align="left"> <a href="https://www.java.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="java" width="36" height="36"/> </a> <a href="https://spring.io/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/springio/springio-icon.svg" alt="spring" width="36" height="36"/> </a> <a href="https://www.postgresql.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="postgresql" width="36" height="36"/> </a> <a href="https://redis.io" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" alt="redis" width="36" height="36"/> </a> <a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="36" height="36"/> </a> <a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="react" width="36" height="36"/> </a> <a href="https://nextjs.org/" target="_blank" rel="noreferrer"> <img src="https://cdn.worldvectorlogo.com/logos/nextjs-2.svg" alt="nextjs" width="36" height="36"/> </a> <a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="aws" width="36" height="36"/> </a> <a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="docker" width="36" height="36"/> </a> <a href="https://kubernetes.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="36" height="36"/> </a> <a href="https://git-scm.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" width="36" height="36"/> </a> <a href="https://tailwindcss.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="tailwind" width="36" height="36"/> </a> </p>

---

## 🎓 Education

**Boston University** · M.S., Software Development · 2025
**Amrita School of Engineering**, Bangalore · B.Tech, Electronics and Computer Engineering · 2023

<p align="left">
<a href="https://www.leetcode.com/rohinigudimetla174" target="blank"><img src="https://img.shields.io/badge/LeetCode-rohinigudimetla174-FFA116?style=flat&logo=leetcode&logoColor=white" alt="LeetCode" /></a>
</p>
