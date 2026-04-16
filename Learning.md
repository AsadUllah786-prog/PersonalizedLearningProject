# LearnSmart – Personalized Learning System (Lean Spec)

**Version:** 1.1 | **Status:** Production Ready | **Solo Developer**  
**Tech Stack:** Django 5 + HTML/CSS/JS + PostgreSQL + Render + OpenAI (optional)

---

## Executive Summary

LearnSmart is a B2B/B2C SaaS platform that personalizes learning using student behaviour + grades. Teachers get instant weak‑student alerts. Schools get affordable, zero‑code personalization.

**Key Differentiators:**

- Behaviour + grade analysis
- Teacher‑first dashboard (Django admin)
- Rule‑based + optional AI (OpenAI)
- Freemium from $2/student/month
- Zero upfront investment

---

## 1. Business Model & Pricing (Realistic Storage)

| Plan       | Monthly | Students  | Teachers  | Storage | AI Queries/mo |
| ---------- | ------- | --------- | --------- | ------- | ------------- |
| Free       | $0      | ≤50       | 2         | 1 GB    | 50            |
| Starter    | $29     | ≤200      | 5         | 10 GB   | 500           |
| Pro        | $99     | ≤1000     | 20        | 50 GB   | 2000          |
| School     | $299    | Unlimited | Unlimited | 200 GB  | Unlimited     |
| Enterprise | Custom  | Unlimited | Unlimited | Custom  | Unlimited     |

**Per‑student B2B pricing:**  
<100 students → $3/student/mo | 100–500 → $2 | 500–2000 → $1.50 | >2000 → $1

**Premium Add‑ons**

- AI Tutor (ChatGPT) → +$29/mo
- White Label (custom domain, no branding) → +$99/mo
- Parent Portal → +$49/mo
- Bulk CSV import → $49 one‑time

**Revenue streams:** subscriptions, overage fees, add‑ons, one‑time services (data migration $99, training $79/hr).

---

## 2. Core Features

**Student Dashboard**

- Marks table + graph, weak/avg/strong labels
- Daily study recommendations, AI Tutor (optional), study timer

**Teacher Dashboard (Django Admin + custom views)**

- Weak student list, add/edit students, enter marks, class averages, download CSV/PDF, send notifications

**Analytics Engine**

- Weak subject (score <50%) → flag
- Trend (3 decreasing tests) → alert teacher
- Study time correlation → suggest more practice

**Integrations**

- Embeddable widget (iframe), LTI 1.3 (Moodle/Canvas), REST API

---

## 3. Tech Stack (Zero‑Investment First)

| Layer      | Choice                          |
| ---------- | ------------------------------- |
| Frontend   | HTML5, Tailwind CSS, Vanilla JS |
| Backend    | Django 5 + DRF                  |
| Database   | SQLite → Neon PostgreSQL (free) |
| AI/ML      | Rule‑based + OpenAI API (opt)   |
| Task queue | Celery + Upstash Redis (free)   |
| Storage    | Local → AWS S3 (5GB free)       |
| Auth       | Django + SimpleJWT              |
| Deployment | Replit → Render (free tier)     |
| Monitoring | Sentry + Uptime Robot (free)    |

**Monthly cost (MVP):** $0–$25 (AI optional).  
**After growth (500+ students):** $30–$150/mo.

---

## 4. AI & Analytics Pipeline

**Rule‑based (no cost):**

- Score <50% → “Needs attention”
- Score <35% → alert teacher
- Increasing 3 scores → “Keep it up!”
- Decreasing 3 scores → teacher notification
- Study time <30 min/week → recommend more practice

**AI Tutor (OpenAI, ~$0.002/query):**  
Prompt: _“You scored {score}% in {subject}. Explain {topic} simply and give 2 practice questions.”_

**Pipeline:** Marks → percentage → weak/avg/strong → combine with study logs → teacher dashboard.

---

## 5. Security & Performance

**Rate limits (School plan):** Login 100/min, Marks write 1000/min, AI Tutor 200/min.  
**Token expiry:** Access 1h, Refresh 7d, API key never.  
**Privacy:** Student data never sold, encrypted at rest, GDPR ready.  
**Performance:** Dashboard <2s, marks entry <500ms, AI <3s, uptime >99.5%.

**Testing:** Chrome/Safari on Win/Mac/Android/iOS (P0).

---

## 6. Go‑to‑Market Strategy

**Phase 1 (Months 1‑3):** Local tuition centers – WhatsApp, cold email, Product Hunt – Target 10 schools, $500 MRR.  
**Phase 2 (Months 4‑6):** WordPress plugin, Google Ads ($500/mo), affiliate program – Target 50 customers, $3k MRR.  
**Phase 3 (Months 7‑12):** School districts – conferences ($500), direct sales – Target 200 customers, $25k MRR.  
**Phase 4 (Year 2):** Paid ads, international, LMS partnerships – Target 1k+ customers, $100k MRR.

---

## 7. Competitor Analysis

| Platform         | Weakness               | Our Edge                    |
| ---------------- | ---------------------- | --------------------------- |
| Google Classroom | No personalization     | Behaviour + AI              |
| Moodle           | Complex hosting        | Zero‑code, teacher friendly |
| PowerSchool      | $10/student, expensive | 80% cheaper                 |
| LearnSmart       | New brand              | Affordable, personalised    |

**Market gap:** PowerSchool (expensive) ↔ Google Classroom (no personal) → Our target $2‑$5/student.

---

## 8. Unique Selling Points

- **Behaviour + Grades** – track study time & marks
- **Teacher‑First** – instant weak student identification
- **Zero‑Code** – 10 min setup, CSV upload
- **Affordable** – free tier, $2/student for schools
- **AI Optional** – rule‑based or ChatGPT

---

## 9. Metrics & KPIs

**Product:** DAU >1000, study time >60 min/week, weak subject improvement >40%, AI usage >20%.  
**Business (Year 1 → Year 3):** MRR $5k → $100k, Customers 50 → 500, CAC <$50 → <$100, LTV >$500 → >$2k, Churn <3% → <2%.  
**Conversion:** Trial→Paid >15%, teacher→active class >60%, student engagement >70%.

---

## 10. Future Roadmap

**Q4 2026:** Parent portal, bulk email, quiz engine, gamification.  
**Q1 2027:** AI worksheets, mobile PWA, video upload, attendance.  
**2027+:** LTI deep integration, predictive analytics, marketplace, voice assistant.

---

## 11. Legal & Compliance

**Required pages:** Privacy Policy (P0), Terms of Service (P0), Cookie Policy (P1).  
**GDPR/COPPA:** Parental consent for under‑13, right to be forgotten, data export, no ads.  
**Data retention:** Marks until deletion, study logs 3 years, AI queries 30 days (anonymised).

---

## Appendix A: 14‑Day MVP Plan

| Day | Task                          |
| --- | ----------------------------- |
| 1   | Scope + wireframes            |
| 2   | Django + models               |
| 3   | Auth + roles                  |
| 4   | Teacher dashboard (basic)     |
| 5   | Student CRUD                  |
| 6   | Marks entry                   |
| 7   | Weak subject detection (rule) |
| 8   | Student dashboard             |
| 9   | Teacher weak list             |
| 10  | UI polish (Bootstrap)         |
| 11  | AI Tutor (optional)           |
| 12  | Role‑based access             |
| 13  | Deploy to Render              |
| 14  | Pricing + Stripe              |
