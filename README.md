# Zhengjie Zhang

**Building AI-powered tools at the intersection of law, data, and automation.**

Licensed New York attorney turned engineer. I build things that actually work — live products, not demos.

---

## What I'm Building

### ⚖️ [Attorney Matchmaker](https://github.com/peterzhang12312-jpg/attorney-matchmaker) · [Live →](https://attorney-matchmaker.onrender.com)

AI legal matching engine powered by real federal court records — not paid rankings.

```
Client describes case → Gemini AI analyzes facts → semantic matching across 92 federal courts → ranked results
```

- CourtListener docket search across all 50 states
- 100-point scoring: specialization · jurisdiction · win rate · experience · availability
- B2B intake, white-label API, CRM webhooks, credit system
- Attorney profiles with court-verified track records

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi)
![React](https://img.shields.io/badge/React_18-20232A?style=flat&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-4285F4?style=flat&logo=google&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Opus-191918?style=flat)

---

### 🤖 [LinkedIn Bot](https://github.com/peterzhang12312-jpg/linkedin-bot)

AI outreach tool — scrapes profiles, generates 3 personalized messages under 280 characters, opens compose window. **You click send.**

```bash
python cli.py run --url https://www.linkedin.com/in/someone
# → Scraped profile + posts
# → 3 AI-drafted messages (Gemini, AI-speak filtered)
# → Opens LinkedIn compose window
# → You paste, review, send
```

- Playwright browser automation (persistent session, CAPTCHA recovery)
- Gemini 2.0 Flash message generation with AI-speak blocklist
- Multi-persona system, draft history, dry-run mode
- 127 passing tests

![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=flat&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.0_Flash-4285F4?style=flat&logo=google&logoColor=white)

---

## Stack

| Layer | Tools |
|---|---|
| **Languages** | Python · TypeScript · SQL |
| **AI** | Gemini API · Anthropic Claude · embeddings · semantic search |
| **Backend** | FastAPI · SQLAlchemy · PostgreSQL · JWT · Stripe |
| **Frontend** | React 18 · Vite · Tailwind CSS · TypeScript |
| **Automation** | Playwright · Typer CLI |
| **Infra** | Render · GitHub Actions · Resend |

---

## GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=peterzhang12312-jpg&show_icons=true&theme=default&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=peterzhang12312-jpg&layout=compact&hide_border=true&theme=default)

---

*Built with [Claude Code](https://claude.ai/code)*
