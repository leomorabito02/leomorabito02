# Leonardo Carmelo Morabito
## Software Engineer | Cloud & DevOps Enthusiast

### 💻 About Me
Final-year Systems Engineering student (expected graduation: Feb 2027) focused on Backend Engineering, Cloud Infrastructure, and DevOps practices. 

Experienced in designing and deploying both event-driven microservices and monolithic architectures using Go, Node.js/NestJS, Python, and Docker. Strong background in database design (relational & serverless DBaaS), CI/CD automation, code quality enforcement (SAST, SonarQube), and high-availability cloud deployments (GCP, Cloudflare).

### 🛠️ Technical Stack

#### Languages & Frameworks
<div align="center">
  <img src="https://img.shields.io/badge/Go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
</div>

#### Cloud & DevOps
<div align="center">
  <img src="https://img.shields.io/badge/Google_Cloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white" alt="GCP" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</div>

#### Databases & Messaging
<div align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-%2300000f.svg?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
</div>

#### Quality, Security & Project Management
<div align="center">
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube" />
  <img src="https://img.shields.io/badge/Semgrep-1B2C3F?style=for-the-badge&logo=semgrep&logoColor=white" alt="Semgrep" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira" />
</div>

---

### 🚀 Featured Engineering Projects

#### 🏛️ Buen Vivir – Community Center Platform (Engineering Thesis)
* Co-led the end-to-end architecture of a distributed platform serving a real-world community center.
* Architected a **7-microservice ecosystem** deployed on Google Cloud (Cloud Run + API Gateway), combining Angular (delivered via Cloudflare) with automated CI/CD staging/production pipelines.
* Integrated external services including Contentful CMS, self-hosted Reactive Resume, and the Gemini API.
* Implemented distributed persistence across PostgreSQL (Neon DBaaS) and Firestore, fortified with OWASP security practices and static analysis (SonarQube, Semgrep).
* **Stack:** Go, Angular, Google Cloud Platform, Cloudflare, NeonDB, Firestore, Docker, GitHub Actions.

#### 🎫 Event Access & Ticketing Management System
* Engineered an end-to-end event access management monolith using Golang (MVC) for a private client.
* Implemented tokenized entry validation with **strict SQL transaction isolation levels** to prevent race conditions across parallel checkpoints (gate entrance vs. catering access).
* Integrated Firebase Authentication with sliding refresh-token rotation and strict OWASP session governance.
* Built automated multi-environment (dev/staging/prod) CI/CD pipelines to GCP with SonarQube quality gates and centralized secret management.
* **Stack:** Golang, PostgreSQL, GCP, Docker, Firebase Auth, SonarQube, CI/CD.

#### ⚙️ Tinotime – Operations & Workforce Management Platform
* Spearheaded DevOps migration to Docker Compose, achieving local-to-cloud environment parity.
* Structured scalable serverless relational databases via Neon PostgreSQL and enforced secure access control via OAuth 2.0 / Google Sign-In.
* Configured automated GitHub Actions pipelines with deployment KPI tracking, minimizing lead time to production under GitFlow workflows.
* **Stack:** NestJS, PostgreSQL/Neon, Docker Compose, GitHub Actions, OAuth 2.0.

#### 🚘 Automated Number Plate Recognition (ANPR) Access Gate
* Built a real-time computer vision access control system triggering virtual barrier operations upon license plate verification.
* Trained and deployed a YOLOv8 detection pipeline on GCP, backed by comprehensive unit and integration testing suites.
* Modeled persistence via serverless PostgreSQL on NeonDB; standardized and validated API contracts using Postman collections managed via Jira sprints.
* **Stack:** Python, YOLOv8, FastAPI, Google Cloud, NeonDB, CI/CD, Postman.

#### 🍕 [Sales Management System](https://github.com/leomorabito02/pizzas-ecos)
* Production web application built to digitize ordering, inventory, and point-of-sale workflows for a social youth organization.
* Implemented an administrative analytical dashboard tracking sales performance metrics and transactional states.
* Containerized with Docker and deployed to Google Cloud with automated CI/CD pipelines; client served via Netlify.
* **Live Demo:** [qa-ecos-ventas-pizzas.netlify.app](https://qa-ecos-ventas-pizzas.netlify.app/)
* **Stack:** Golang, PostgreSQL, JavaScript, Docker, Google Cloud, Netlify.

#### 🔥 [Fire & Smoke Detection Pipeline](https://github.com/ossanaTomas/FireDetection_withYOLOv8)
* Custom computer vision engine fine-tuned on custom datasets via Google Colab.
* Implemented a FastAPI inference backend offering 3 modes: static image analysis, video decoding, and real-time webcam streaming.
* Balanced inference latency versus precision by optimizing confidence thresholds and frame sample rates.
* **Stack:** Python, YOLOv8, FastAPI, OpenCV, React.

#### 📈 [Fixed Income & Yield Calculator](https://github.com/leomorabito02/Calculo-tasa)
* Financial calculator analyzing fixed-term deposit yields, compound interest compounding frequencies, and fintech wallet returns.
* Pure vanilla JavaScript financial calculation engine with client-side Local Storage persistence.
* **Live Demo:** [leo-calcu-tasa.netlify.app](https://leo-calcu-tasa.netlify.app/)
* **Stack:** JavaScript (ES6+), CSS3, HTML5, Netlify.

---

### 📬 Contact & Links
* **LinkedIn:** [leonardo-morabito](https://linkedin.com/in/leonardo-morabito)
* **GitHub:** [leomorabito02](https://github.com/leomorabito02)
* **Email:** leonardomorabito02@gmail.com
* **Location:** Córdoba, Argentina
