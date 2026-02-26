# SEOFlow AI - AI-Powered SEO SaaS Platform

A comprehensive, production-ready SEO analytics and audit platform with AI-powered tools, subscription management, and role-based access control.

## Features

### Core Modules

1. **Authentication System**
   - JWT-based authentication with refresh tokens
   - Email verification and password reset
   - Role-based access control (User/Admin/SuperAdmin)

2. **User Dashboard**
   - Overview statistics and usage tracking
   - Subscription status and management
   - SEO score overview

3. **Website SEO Audit**
   - Comprehensive website crawling and analysis
   - Meta tags, headings, images, and links analysis
   - Technical SEO checks (SSL, robots.txt, sitemap)
   - AI-generated improvement suggestions
   - SEO score calculation (0-100)

4. **Keyword Research**
   - AI-powered keyword expansion
   - Search volume and difficulty estimation
   - Related keywords, long-tail keywords, question keywords
   - Content suggestions

5. **Competitor Analysis**
   - Domain metrics comparison
   - Keyword gap analysis
   - Backlink comparison
   - AI-generated competitive insights

6. **Rank Tracking**
   - Keyword ranking monitoring
   - Historical tracking with charts
   - SERP feature detection
   - Estimated traffic calculation

7. **AI Tools**
   - Meta tag generator
   - Blog outline generator
   - Content improvement suggestions
   - Backlink idea generator

8. **Subscription System**
   - Free, Pro, and Enterprise plans
   - Stripe payment integration
   - Webhook handling
   - Usage-based limits

9. **Admin Panel**
   - User management
   - Revenue analytics
   - Usage logs
   - System statistics

## Tech Stack

### Backend
- **Node.js** + **Express.js**
- **PostgreSQL** with Sequelize ORM
- **Redis** for caching and sessions
- **JWT** authentication
- **Stripe** payment processing
- **OpenAI API** integration
- **Winston** logging

### Frontend
- **Next.js 14** with App Router
- **React 18** + **TypeScript**
- **Tailwind CSS** + **shadcn/ui**
- **Chart.js** for analytics
- **Zustand** state management
- **Axios** for API calls

### Infrastructure
- **Nginx** reverse proxy
- **PM2** process manager
- **Let's Encrypt** SSL
- **Docker** + **Docker Compose**

## Project Structure

```
ai-seo-saas/
├── backend/
│   ├── src/
│   │   ├── config/         # Database, Redis config
│   │   ├── controllers/    # Route controllers
│   │   ├── middleware/     # Auth, validation, error handling
│   │   ├── models/         # Sequelize models
│   │   ├── routes/         # API routes
│   │   ├── services/       # Business logic
│   │   └── utils/          # Utilities
│   ├── .env.example
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── app/                # Next.js app router
│   ├── components/         # React components
│   ├── hooks/              # Custom hooks
│   ├── lib/                # Utilities
│   ├── .env.example
│   ├── Dockerfile
│   └── package.json
├── database/
│   └── schema.sql          # PostgreSQL schema
├── nginx/
│   └── seoflow.conf        # Nginx configuration
├── docs/
│   └── DEPLOYMENT.md       # Deployment guide
├── docker-compose.yml
├── ecosystem.config.js     # PM2 configuration
└── README.md
```

## Quick Start

### Prerequisites
- Node.js 20+
- PostgreSQL 15+
- Redis 7+

### Local Development

1. **Clone and setup:**
```bash
git clone <repo-url>
cd ai-seo-saas
```

2. **Backend setup:**
```bash
cd backend
cp .env.example .env
# Edit .env with your configuration
npm install
npm run dev
```

3. **Frontend setup:**
```bash
cd frontend
cp .env.example .env.local
# Edit .env.local with your configuration
npm install
npm run dev
```

4. **Database setup:**
```bash
# Create PostgreSQL database
createdb seoflow

# Run schema
psql -d seoflow -f database/schema.sql
```

### Docker Deployment

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### VPS Production Deployment

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for detailed instructions.

Quick deploy:
```bash
# On your VPS
git clone <repo-url>
cd ai-seo-saas

# Setup environment
sudo ./scripts/setup-vps.sh

# Deploy
pm2 start ecosystem.config.js
```

## Environment Variables

### Backend (.env)
```
NODE_ENV=production
PORT=5000
DB_HOST=localhost
DB_NAME=seoflow
DB_USER=postgres
DB_PASSWORD=your_password
REDIS_HOST=localhost
JWT_ACCESS_SECRET=your_secret
JWT_REFRESH_SECRET=your_secret
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
OPENAI_API_KEY=sk-...
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
```

## API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password

### SEO Endpoints
- `POST /api/seo/audit` - Perform SEO audit
- `GET /api/seo/audits` - Get all audits
- `GET /api/seo/audit/:id` - Get audit by ID

### Keyword Endpoints
- `POST /api/keywords/research` - Research keyword
- `GET /api/keywords/researches` - Get all researches

### Subscription Endpoints
- `GET /api/subscription/plans` - Get all plans
- `POST /api/subscription/checkout` - Create checkout session
- `POST /api/subscription/webhook` - Stripe webhook

### Admin Endpoints
- `GET /api/admin/users` - Get all users
- `GET /api/admin/stats` - Get dashboard stats
- `GET /api/admin/revenue` - Get revenue stats

## Default Credentials

**Admin Account:**
- Email: `admin@seoflow.ai`
- Password: `Admin@123` (change immediately!)

## Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## Security Features

- JWT authentication with refresh tokens
- Password hashing with bcrypt (12 rounds)
- Rate limiting on API endpoints
- Helmet.js security headers
- CORS configuration
- Input validation with Joi
- SQL injection prevention
- XSS protection

## License

MIT License - see LICENSE file for details.

## Support

For support, email support@seoflow.ai or join our Discord community.

---

Built with ❤️ by the SEOFlow AI Team
