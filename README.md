## Hi there, I'm Swayam Patel 👋

I’m a computer science student at UIC. I build full-stack applications that help people make sense of data and check the evidence behind a result.

## 🔎 Featured project · [FinLens](https://github.com/swayam45-wq/Rag) · RAG for financial filings

[**Try the live demo**](https://finlens-filings.vercel.app/) · [Source code](https://github.com/swayam45-wq/Rag) · [Documentation](https://github.com/swayam45-wq/Rag/tree/main/docs) · [Evaluation results](https://github.com/swayam45-wq/Rag/blob/main/eval/results/phase-11.md)

**How much did Microsoft pay for Activision Blizzard?** I built FinLens so you can find the $75.4 billion purchase price and check it yourself on [page 79 of Microsoft’s FY2024 filing](https://annualreport.stocklight.com/nasdaq/msft/241157360.pdf#page=79).

The browser demo searches **1,587 pages across 15 annual reports** from Apple, Amazon, Alphabet, Microsoft and NVIDIA. The full local app generates answers with page-level citations and checks each claim against the original PDF.

[![FinLens browser demo with a filing selector and suggested research questions](https://raw.githubusercontent.com/swayam45-wq/Rag/main/docs/browser-demo.png)](https://finlens-filings.vercel.app/)

I tested eight search configurations on 30 questions. On the held-out set, hybrid search found a relevant page from every required filing for **5 of 10 questions**. Reranking raised that to **8 of 10**, but reduced coverage from 16 to 14 of 20 development questions. I kept reranking optional.

**Built with** Python · FastAPI · Qdrant · BM25 · BGE embeddings · Ollama · Ragas

---

## 📖 My Personal Story
I am currently a Computer Science student at the University of Illinois at Chicago (UIC), holding a 3.9 cumulative GPA.My journey into tech is driven by a desire to build things where users directly interact with what I create.It is incredibly rewarding for me to see how logic and code translate into a real user experience, whether that is a web project or an application.

I am passionate about building scalable web applications and thriving in fast-paced environments.The field of software engineering allows me to combine my interest in solving complex technical problems with my drive to create meaningful, user-centered experiences. 

When I am not coding, I am balancing my academic schedule by working as a Software Engineer Intern, providing real-time classroom technical support, and serving on the executive board for WeDesi at UIC.

---

## 🚀 More Projects

### ⚡ VoltWise — AI-Powered EV Charging Optimizer
VoltWise is a full-stack intelligent EV charging platform that tells you exactly when to charge your car, how much it'll cost, and how it'll affect your battery — using real optimization math and machine learning.

**The Optimizer:** Built a Linear Programming solver (PuLP + CBC) that finds the cheapest valid charging window across 24 hours, respecting departure time, charge rate, and battery constraints. Real operations research, not a heuristic.

**The ML Model:** Trained an XGBoost model (R² = 0.993) on 15,000 physics-informed synthetic sessions to predict battery degradation before you even plug in. Outperformed Ridge Regression and Random Forest.

**Real Vehicle Integration:** Integrated Smartcar OAuth 2.0 (30+ EV brands including Tesla, Ford, BMW, Hyundai, Rivian) and Tesla Fleet API so the app auto-fills battery %, capacity, and SoH from the actual vehicle.

**Live Electricity Pricing:** Pulls real-time spot market prices from the Awattar API (Europe) and EIA API (US). Built a ZIP/postal code auto-detection system that maps any code worldwide to the correct pricing region.

**Tech Stack:** Python · FastAPI · React · TypeScript · XGBoost · PuLP · Smartcar API · SQLAlchemy · Alembic · 62 passing tests

🔗 [View on GitHub](https://github.com/swayam45-wq/EV-prediction)

---

### 🛡️ ClaimGuard — Auto Repair Estimate Fraud Detection
ClaimGuard is a full-stack ML system that detects auto repair estimate fraud for P&C insurers, modeled on CCC ONE and CIECA BMS standards.

**Fraud Detection:** Uses XGBoost to flag inflated labor, marked-up parts, and phantom items (96.8% F1, 98.2% PR-AUC).

**Explainability:** Uses SHAP to explain model predictions.

**Tech Stack:** Python · FastAPI · XGBoost · SHAP · Next.js 14. Includes a sub-30ms FastAPI microservice and a dashboard with live analytics.

🔗 [View on GitHub](https://github.com/swayam45-wq/ClaimGuard) · [Live Demo](https://claim-guard-kappa.vercel.app)

---

## 💻 Skills & Tech Stack

Programming Languages: Python, JavaScript, C, C++, SQL. 
Frontend Development: React.js, Next.js, HTML, CSS, Tailwind CSS. 
Backend & Databases: Node.js, Python, FastAPI, MongoDB. 
Tools & Core Concepts: Git, GitHub, VS Code, Google Gemini API, REST APIs, OAuth 2.0.Object-Oriented Programming, Data Structures, Debugging, Performance Optimization. 

---

## 💼 Experience & Leadership

Software Development Intern @ Resilience: Collaborating within a 6-engineer Agile team to build *iRize*, a peer-to-peer disaster-relief accommodation marketplace, alongside an interactive EdTech platform. I have engineered 6+ reusable React components, integrated RESTful APIs, and refactored inefficient state management to reduce frontend load times by approximately 35%. 
Classroom Technology Support Specialist @ UIC: Resolving 120+ support tickets per semester, specializing in debugging Echo360 lecture capture systems and resolving Blackboard LMS synchronization errors to ensure seamless student access. 
Sophomore Representative @ WeDesi at UIC: Serving on the Executive Board of the largest South Asian student organization on campus, assisting in organizing large-scale cultural and professional events for 200+ attendees.

---

## 📫 Get in Touch
I am always open to collaborating on full-stack projects, hackathons, and innovative tech ideas!

Email: [patelswayam88@gmail.com](mailto:patelswayam88@gmail.com) 
LinkedIn: [Connect with me here](https://www.linkedin.com/in/swayam-patel-b51695347/) 
