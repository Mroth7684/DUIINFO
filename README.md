# Roth Law Digital Ecosystem

**Monorepo for all Roth Law & DUI defense web properties**

All sites funnel to **DUIINFO / AZDUIPROCESS** > **Roth Law** > **aesmain.com**

---

## Architecture Overview

```
                    ┌─────────────────────────────┐
                    │        aesmain.com           │
                    │   (Parent Company / AES)     │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │    rothlegalgroup.com        │
                    │    roth.law                  │
                    │    (Roth & Roth Law Firm)    │
                    └──────────────┬──────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
   ┌──────────┴──────────┐ ┌──────┴───────┐  ┌─────────┴─────────┐
   │  DUIINFO.NET        │ │ AZDUIPROCESS │  │ Client Portal     │
   │  DUIPROCESS.COM     │ │   .COM       │  │ portal.           │
   │  (Main DUI Hub)     │ │              │  │ duiprocess.com    │
   │  WordPress/GoDaddy  │ │  WordPress   │  │ Next.js/Vercel    │
   └──────────┬──────────┘ └──────────────┘  └───────────────────┘
              │
    ┌─────────┼──────────┬──────────────┬────────────────┐
    │         │          │              │                 │
 Interlock  Screening  Attorney    Insurance        Satellite
 Sites (14) Sites (4)  Sites (4)  Sites (2)        Sites (4)
```

## Repository Structure

```
DUIINFO/
├── sites/                          # All web properties
│   ├── duiinfo-duiprocess/         # MAIN HUB - DUIINFO.NET / DUIPROCESS.COM
│   │   ├── wordpress-theme/        # Go theme customizations
│   │   ├── plugins/                # Custom WP plugins
│   │   ├── content/                # Page content & copy
│   │   └── assets/                 # Images, PDFs, media
│   │
│   ├── azduiprocess/               # Arizona DUI Process site
│   │   ├── wordpress-theme/
│   │   └── content/
│   │
│   ├── rothlaw/                    # Roth & Roth Law Firm
│   │   ├── wordpress-theme/
│   │   └── content/
│   │
│   ├── aesmain/                    # AES Main / Parent Company
│   │   └── content/
│   │
│   ├── ignition-interlock/         # All interlock domains
│   │   └── content/
│   │
│   ├── alcohol-screening/          # Screening & class domains
│   │   └── content/
│   │
│   ├── dui-attorney/               # Attorney marketing domains
│   │   └── content/
│   │
│   └── satellite-sites/            # Other specialty domains
│       ├── defensive-driving/
│       ├── dui-insurance/
│       ├── traffic-survival/
│       └── learn-your-limit/
│
├── portal/                         # Next.js Client Portal
│   ├── src/
│   │   ├── app/                    # Next.js App Router pages
│   │   ├── components/             # React components
│   │   ├── lib/                    # Utilities, API clients
│   │   └── styles/                 # Tailwind/CSS
│   └── supabase/
│       └── migrations/             # Database schema
│
├── shared/                         # Cross-site shared resources
│   ├── branding/                   # Logos, brand guidelines
│   ├── components/                 # Reusable UI elements
│   ├── legal-templates/            # Motion templates, forms
│   └── motion-bank/                # 35+ motion templates
│
├── docs/                           # Project documentation
│   ├── DUI_Plan.pdf                # Master architecture plan
│   ├── DOMAIN_MAP.md               # All 30+ domains mapped
│   └── SITEMAP.md                  # Complete sitemap
│
└── .github/
    └── workflows/                  # CI/CD pipelines
```

## Domain Portfolio (30+ domains)

### Tier 1: Primary Sites
| Domain | Purpose | Status |
|--------|---------|--------|
| duiinfo.net | Main DUI information hub | Active - WordPress/GoDaddy |
| duiprocess.com | Primary DUI process site | Planned |
| arizonaduiprocess.com | AZ DUI process | Planned |
| rothlegalgroup.com | Law firm main site | Active |
| roth.law | Law firm short domain | Active |
| aesmain.com | Parent company | Active |

### Tier 2: Service-Specific Sites
| Domain Group | Domains | Funnel Target |
|-------------|---------|---------------|
| Ignition Interlock (14) | azignitioninterlock.com, aesinterlock.com, + 12 more | Roth Law |
| Alcohol Screening (4) | azalcoholscreening.com, azduiclass.com, + 2 more | DUIINFO |
| DUI Attorney (4) | phoenixduiexperts.com, duiattorneystempe.com, + 2 more | Roth Law |
| Specialty (4) | defensivedrivinginarizona.com, duiinsurancearizona.com, + 2 more | DUIINFO |

## Tech Stack

| Component | Technology | Hosting |
|-----------|-----------|---------|
| Public Sites | WordPress + Go Theme | GoDaddy Managed WP |
| Client Portal | Next.js 14 + Supabase | Vercel |
| AI Features | Claude API | Vercel Serverless |
| Database | Supabase (PostgreSQL) | Supabase Cloud |

## The Funnel

Every satellite site drives traffic through this path:

**Satellite Domain** → **DUIINFO.NET / AZDUIPROCESS.COM** → **Roth Law** → **aesmain.com**

---

*Roth & Roth Law Firm - Confidential*
