# AI SEO SaaS Platform - System Architecture

## Project Overview
**Platform Name**: SEOFlow AI  
**Type**: AI-powered SEO Analytics & Audit SaaS Platform  
**Stack**: Next.js + Node.js/Express + PostgreSQL + Stripe + OpenAI

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  Next.js     │  │  TailwindCSS │  │  Chart.js    │  │  Axios       │    │
│  │  (Frontend)  │  │  (Styling)   │  │  (Analytics) │  │  (API Calls) │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY (Nginx)                               │
│                      SSL/TLS | Rate Limiting | CORS                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                             BACKEND LAYER                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Express.js Application Server                     │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐        │   │
│  │  │ Auth       │ │ SEO Audit  │ │ Keywords   │ │ Competitor │        │   │
│  │  │ Controller │ │ Controller │ │ Controller │ │ Controller │        │   │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘        │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐        │   │
│  │  │ Rank Track │ │ AI Tools   │ │ Stripe     │ │ Admin      │        │   │
│  │  │ Controller │ │ Controller │ │ Controller │ │ Controller │        │   │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Middleware Layer                             │   │
│  │  JWT Auth | Role Check | Usage Limits | Error Handler | Logger       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SERVICE LAYER                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ AuthService  │  │ SEOService   │  │ AIService    │  │ StripeService│    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ EmailService │  │ CrawlerSvc   │  │ ReportSvc    │  │ UsageService │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────────┐  ┌────────────────────┐  ┌────────────────────┐    │
│  │    PostgreSQL      │  │      Redis         │  │   External APIs    │    │
│  │  (Primary Database)│  │  (Cache/Sessions)  │  │                    │    │
│  │                    │  │                    │  │  - OpenAI API      │    │
│  │  - Users           │  │  - Rate limiting   │  │  - Stripe API      │    │
│  │  - Subscriptions   │  │  - Session store   │  │  - Web Crawler     │    │
│  │  - SEO Audits      │  │  - Cache layer     │  │                    │    │
│  │  - Keywords        │  │                    │  │                    │    │
│  │  - Rankings        │  │                    │  │                    │    │
│  └────────────────────┘  └────────────────────┘  └────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Folder Structure

```
ai-seo-saas/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   ├── redis.js
│   │   │   └── stripe.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── userController.js
│   │   │   ├── seoAuditController.js
│   │   │   ├── keywordController.js
│   │   │   ├── competitorController.js
│   │   │   ├── rankTrackingController.js
│   │   │   ├── aiToolsController.js
│   │   │   ├── subscriptionController.js
│   │   │   └── adminController.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── roleCheck.js
│   │   │   ├── usageLimit.js
│   │   │   ├── errorHandler.js
│   │   │   └── validator.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Subscription.js
│   │   │   ├── SeoAudit.js
│   │   │   ├── Keyword.js
│   │   │   ├── Competitor.js
│   │   │   ├── RankTracking.js
│   │   │   ├── UsageLog.js
│   │   │   └── Payment.js
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── user.js
│   │   │   ├── seo.js
│   │   │   ├── keywords.js
│   │   │   ├── competitor.js
│   │   │   ├── rank.js
│   │   │   ├── ai-tools.js
│   │   │   ├── subscription.js
│   │   │   └── admin.js
│   │   ├── services/
│   │   │   ├── authService.js
│   │   │   ├── seoService.js
│   │   │   ├── aiService.js
│   │   │   ├── stripeService.js
│   │   │   ├── emailService.js
│   │   │   ├── crawlerService.js
│   │   │   ├── reportService.js
│   │   │   └── usageService.js
│   │   ├── utils/
│   │   │   ├── jwt.js
│   │   │   ├── password.js
│   │   │   ├── seoScorer.js
│   │   │   ├── helpers.js
│   │   │   └── logger.js
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   └── e2e/
│   │   └── app.js
│   ├── .env.example
│   ├── .env.test
│   ├── package.json
│   ├── jest.config.js
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   ├── forgot-password/
│   │   │   │   └── reset-password/
│   │   │   ├── (dashboard)/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── seo-audit/
│   │   │   │   ├── keywords/
│   │   │   │   ├── competitor/
│   │   │   │   ├── rank-tracking/
│   │   │   │   ├── ai-tools/
│   │   │   │   ├── reports/
│   │   │   │   └── settings/
│   │   │   ├── (admin)/
│   │   │   │   └── admin/
│   │   │   ├── api/
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── seo/
│   │   │   ├── charts/
│   │   │   └── layout/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── services/
│   │   ├── store/
│   │   ├── types/
│   │   └── utils/
│   ├── public/
│   ├── .env.example
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── package.json
├── database/
│   ├── schema.sql
│   ├── migrations/
│   └── seeds/
├── docs/
│   ├── API.md
│   ├── DEPLOYMENT.md
│   └── TESTING.md
├── nginx/
│   └── seoflow.conf
├── scripts/
│   ├── deploy.sh
│   └── setup-vps.sh
└── docker-compose.yml
```

---

## Technology Stack Details

### Frontend
| Technology | Purpose | Version |
|------------|---------|---------|
| Next.js | React Framework | 14.x |
| React | UI Library | 18.x |
| TypeScript | Type Safety | 5.x |
| TailwindCSS | Styling | 3.x |
| shadcn/ui | UI Components | Latest |
| Chart.js | Data Visualization | 4.x |
| Axios | HTTP Client | 1.x |
| Zustand | State Management | 4.x |
| React Query | Data Fetching | 5.x |

### Backend
| Technology | Purpose | Version |
|------------|---------|---------|
| Node.js | Runtime | 20.x LTS |
| Express.js | Web Framework | 4.x |
| PostgreSQL | Database | 15.x |
| Redis | Cache/Session | 7.x |
| JWT | Authentication | 9.x |
| Bcrypt | Password Hashing | 5.x |
| Sequelize | ORM | 6.x |
| Joi | Validation | 17.x |
| Winston | Logging | 3.x |
| Helmet | Security | 7.x |
| CORS | Cross-Origin | 2.x |
| Rate Limit | API Protection | 7.x |

### External APIs
| Service | Purpose |
|---------|---------|
| OpenAI API | AI-powered SEO suggestions |
| Stripe API | Payment processing |
| SendGrid/Mailgun | Email delivery |

---

## Security Architecture

### Authentication Flow
```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Client │────▶│   Login     │────▶│   Verify    │────▶│   Generate  │
│         │     │   Endpoint  │     │   Password  │     │   Tokens    │
└─────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                               │
                                                               ▼
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Client │◀────│   Store     │◀────│   Return    │◀────│   Access +  │
│         │     │   Tokens    │     │   Tokens    │     │   Refresh   │
└─────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### Security Measures
1. **JWT Tokens**: Short-lived access tokens (15 min) + long-lived refresh tokens (7 days)
2. **Password Security**: Bcrypt with salt rounds 12
3. **Rate Limiting**: 100 requests per 15 minutes per IP
4. **Helmet.js**: Security headers (CSP, HSTS, X-Frame-Options)
5. **Input Validation**: Joi schema validation on all inputs
6. **SQL Injection Prevention**: Parameterized queries via Sequelize
7. **XSS Protection**: Input sanitization
8. **CORS**: Whitelist-based cross-origin policy

---

## API Architecture

### RESTful Endpoints Structure

```
/api/v1/
├── /auth
│   ├── POST /register
│   ├── POST /login
│   ├── POST /logout
│   ├── POST /refresh
│   ├── POST /forgot-password
│   └── POST /reset-password
├── /user
│   ├── GET /profile
│   ├── PUT /profile
│   ├── GET /usage
│   └── GET /subscription
├── /seo
│   ├── POST /audit
│   ├── GET /audit/:id
│   ├── GET /audits
│   └── DELETE /audit/:id
├── /keywords
│   ├── POST /research
│   ├── GET /research/:id
│   ├── GET /researches
│   ├── POST /save
│   └── DELETE /:id
├── /competitor
│   ├── POST /analyze
│   ├── GET /analysis/:id
│   └── GET /analyses
├── /rank
│   ├── POST /track
│   ├── GET /tracking/:id
│   ├── GET /trackings
│   ├── GET /history/:keywordId
│   └── DELETE /:id
├── /ai-tools
│   ├── POST /meta-generator
│   ├── POST /blog-outline
│   ├── POST /content-improve
│   └── POST /backlink-ideas
├── /subscription
│   ├── GET /plans
│   ├── POST /checkout
│   ├── POST /cancel
│   ├── GET /invoices
│   └── POST /webhook
└── /admin
    ├── GET /users
    ├── GET /user/:id
    ├── PUT /user/:id
    ├── DELETE /user/:id
    ├── GET /stats
    ├── GET /revenue
    └── GET /usage-logs
```

---

## Database Architecture

### Entity Relationship Diagram

```
┌─────────────┐       ┌─────────────────┐       ┌─────────────┐
│    users    │       │  subscriptions  │       │    plans    │
├─────────────┤       ├─────────────────┤       ├─────────────┤
│ id (PK)     │◀─────│ id (PK)         │──────▶│ id (PK)     │
│ email       │       │ user_id (FK)    │       │ name        │
│ password    │       │ plan_id (FK)    │       │ price       │
│ name        │       │ status          │       │ interval    │
│ role        │       │ current_period  │       │ features    │
│ is_active   │       │ stripe_sub_id   │       │ limits      │
│ created_at  │       │ created_at      │       │ created_at  │
└─────────────┘       └─────────────────┘       └─────────────┘
        │
        │             ┌─────────────────┐
        │             │   seo_audits    │
        │             ├─────────────────┤
        └────────────▶│ id (PK)         │
                      │ user_id (FK)    │
                      │ url             │
                      │ score           │
                      │ meta_data       │
                      │ headings        │
                      │ images          │
                      │ links           │
                      │ suggestions     │
                      │ created_at      │
                      └─────────────────┘
        │
        │             ┌─────────────────┐
        │             │    keywords     │
        │             ├─────────────────┤
        └────────────▶│ id (PK)         │
                      │ user_id (FK)    │
                      │ keyword         │
                      │ volume          │
                      │ difficulty      │
                      │ cpc             │
                      │ related_terms   │
                      │ created_at      │
                      └─────────────────┘
        │
        │             ┌─────────────────┐
        │             │  rank_tracking  │
        │             ├─────────────────┤
        └────────────▶│ id (PK)         │
                      │ user_id (FK)    │
                      │ keyword_id (FK) │
                      │ domain          │
                      │ current_rank    │
                      │ previous_rank   │
                      │ created_at      │
                      └─────────────────┘
        │
        │             ┌─────────────────┐
        │             │  usage_logs     │
        │             ├─────────────────┤
        └────────────▶│ id (PK)         │
                      │ user_id (FK)    │
                      │ feature         │
                      │ credits_used    │
                      │ created_at      │
                      └─────────────────┘
```

---

## Subscription & Usage System

### Plan Structure

| Plan | Price | Monthly Credits | Features |
|------|-------|-----------------|----------|
| Free | $0 | 50 | Basic audit, 5 keywords |
| Pro | $49/mo | 500 | Full features, unlimited keywords |
| Enterprise | $199/mo | Unlimited | All features + API access |

### Usage Tracking Flow
```
User Request ──▶ Check Subscription ──▶ Validate Credits ──▶ Process Request
                      │                       │
                      ▼                       ▼
                Check Plan Limits      Deduct Credits
                      │                       │
                      └──────────┬────────────┘
                                 ▼
                          Log Usage
```

---

## AI Integration Architecture

### OpenAI Service Flow
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Request   │────▶│  Validate   │────▶│  Build      │────▶│   Call      │
│   Data      │     │  Input      │     │  Prompt     │     │   OpenAI    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                   │
                                                                   ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Return    │◀────│   Parse     │◀────│   Validate  │◀────│   Receive   │
│   Response  │     │   Response  │     │   Output    │     │   Response  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### AI Tools Implemented
1. **Meta Tag Generator**: Generates optimized title and description
2. **Blog Outline Generator**: Creates SEO-optimized article structure
3. **Content Improver**: Suggests improvements for existing content
4. **Backlink Idea Generator**: Suggests backlink opportunities

---

## Deployment Architecture

### VPS Production Setup
```
┌─────────────────────────────────────────────────────────────────┐
│                        Ubuntu 22.04 VPS                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Nginx (Reverse Proxy)                 │   │
│  │              SSL (Let's Encrypt) | HTTP/2                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                      │
│           ┌───────────────┼───────────────┐                      │
│           ▼               ▼               ▼                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Next.js    │  │  Express    │  │  PostgreSQL │              │
│  │  (Port 3000)│  │  (Port 5000)│  │  (Port 5432)│              │
│  │  PM2 Managed│  │  PM2 Managed│  │             │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                           │      │
│  ┌─────────────┐                                          │      │
│  │    Redis    │◀─────────────────────────────────────────┘      │
│  │  (Cache)    │                                                 │
│  └─────────────┘                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Performance Optimization

### Caching Strategy
| Layer | Technology | TTL | Use Case |
|-------|------------|-----|----------|
| API Response | Redis | 5 min | SEO audit results |
| Session | Redis | 24 hours | User sessions |
| Static Assets | CDN | 1 year | Images, CSS, JS |
| Database | PostgreSQL | - | Primary data |

### Database Indexing
- `users.email` - Unique index
- `seo_audits.user_id` - Foreign key index
- `seo_audits.created_at` - Sorting index
- `keywords.user_id` - Foreign key index
- `rank_tracking.keyword_id` - Foreign key index
- `usage_logs.user_id` - Foreign key index
- `usage_logs.created_at` - Date range queries

---

## Monitoring & Logging

### Winston Logger Configuration
- **Error**: File + Console
- **Warn**: File + Console
- **Info**: File
- **Debug**: File (development only)

### Key Metrics to Monitor
1. API response times
2. Error rates
3. Database query performance
4. AI API usage and costs
5. Stripe webhook success rate
6. User registration/login success

---

## Next Steps

1. ✅ Architecture Planning (Complete)
2. 🔄 Database Schema Implementation
3. ⏳ Backend Core Setup
4. ⏳ Frontend Initialization
5. ⏳ Authentication System
6. ⏳ Feature Modules
7. ⏳ Testing Suite
8. ⏳ Production Deployment
