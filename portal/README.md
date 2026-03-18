# Client Portal — portal.duiprocess.com

**Next.js 14 + Supabase on Vercel**

## Features
- **Dashboard** — Case status, court dates, compliance progress
- **Document Management** — Upload police reports, MVD docs, court docs, discovery
- **AI Report Analyzer** — Claude-powered police report analysis
- **Case Timeline** — Visual timeline from arrest to resolution
- **Compliance Tracker** — Post-conviction requirements checklist

## Tech Stack
- Next.js 14 (App Router)
- Supabase (Auth + PostgreSQL + Storage)
- Claude API (AI document analysis)
- Tailwind CSS
- Deployed on Vercel

## Freemium Model
| Tier | Price | Features |
|------|-------|----------|
| Free | $0 | 1 doc upload, summary AI analysis |
| Premium | $49-99/mo | Unlimited uploads, full AI analysis, draft documents |
| Roth Law Client | Included | Everything + attorney review |

## Getting Started
```bash
cd portal
npm install
cp .env.example .env.local
# Add your Supabase and Claude API keys
npm run dev
```
