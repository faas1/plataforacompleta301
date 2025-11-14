# ExecutiveAI Pro

### Overview
ExecutiveAI Pro is a comprehensive SaaS platform for business management, integrating AI capabilities, an Executive Dashboard, WhatsApp Business features, a Notion-style Workspace, and connectivity with over 200 Brazilian banks. The platform aims to streamline business operations with real-time metrics, advanced communication tools, and robust financial integrations.

### Recent Changes (November 14, 2025)

**Import Status: ✅ COMPLETE - Redis + Multi-Tenant Cache Optimized**

- ✅ **GitHub import completed and restored** (all dependencies and database schema configured)
- ✅ **All dependencies installed** (npm install completed - 883 packages)
- ✅ **Database schema synchronized** (PostgreSQL + Drizzle ORM with 7 default WhatsApp labels)
- ✅ **Required secrets configured**: JWT_SECRET, SESSION_SECRET, REDIS_URL, REDIS_TOKEN
- ✅ **Redis cache optimized**: Upstash Redis connected (0% usage, 0/500K commands/month)
- ✅ **Multi-tenant cache isolation**: All cache keys include clientId + tenantId
- ✅ **Circuit breakers implemented**: Protection against infinite loops in background jobs
- ✅ **Supabase multi-tenant ready**: Global credentials configured, individual clients can add their own
- ✅ **Development server running**: Integrated Express + Vite on port 5000
- ✅ **Workflow configured**: dev workflow running `npm run dev` with port 5000 webview
- ✅ **Vite configuration verified**: allowedHosts: ['all'], host: 0.0.0.0, HMR over WSS for Replit proxy
- ✅ **Background jobs initialized**: Form sync, automation, monitoring, alerting (all active with circuit breakers)
- ✅ **Beautiful UI**: Premium dark theme with Nexus Intelligence branding
- ✅ **PWA ready**: Installable as Progressive Web App with biometric auth support
- ✅ **Deployment configured**: VM deployment with build and start commands
- ✅ **Documentation created**: REDIS_VIA_UI_COMPLETO.md with complete Redis setup guide
- 🔐 **Default login**: admin@example.com / 123456 (or daviemericko@gmail.com / 123456)
- 📊 **Service status**: Redis 0%, Supabase bandwidth 0%, PostgreSQL active, 7 WhatsApp labels seeded

**Latest Optimization (Redis + Multi-Tenant):**
- Multi-tenant isolation in ALL cache operations
- No hardcoded clientId or tenantId
- Circuit breakers in queues to prevent Redis quota exhaustion
- TTL strategy: HOT(2min), WARM(30min), COLD(6h)
- Free tier optimized: Redis 500K/month, Supabase 2GB bandwidth
- Graceful degradation: automatic fallback to in-memory cache

### User Preferences
No specific user preferences were provided in the original document.

### System Architecture

**UI/UX Decisions:**
- **Frontend Framework:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive design.
- **Routing:** Wouter for efficient client-side navigation.
- **Theming:** Premium dark theme with glassmorphism effects.
- **PWA:** Installable Progressive Web App with push notifications.

**Technical Implementations:**
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL managed with Drizzle ORM.
- **Authentication:** JWT and session-based authentication with WebAuthn biometric support.
- **Multi-tenancy:** Full multi-tenant support with isolated data and cache per client/tenant.
- **WhatsApp Business Integration:** Evolution API with Redis caching (multi-tenant isolation).
- **Workspace:** Notion-like editor with rich content, databases, and Kanban boards.
- **File Management:** Upload capabilities with OCR via N8N integration.
- **Caching Strategy:** 
  - **Redis (Primary)**: Upstash Redis for distributed caching with multi-tenant isolation
  - **Memory (Fallback)**: Automatic fallback to in-memory cache if Redis unavailable
  - **TTL Optimization**: HOT data (2min), WARM data (30min), COLD data (6h)
  - **Circuit Breakers**: Prevent infinite loops and quota exhaustion
  - **Namespace Pattern**: `{resource}:{clientId}:{tenantId}:{identifier}`
- **Development Environment:** Configured for Replit with Vite's `allowedHosts: ['all']` and HMR over WSS.
- **Deployment:** VM-based deployment with `npm run build` and `npm start` commands.

**Feature Specifications:**
- **Executive Dashboard:** Real-time business metrics and analytics with Redis caching.
- **Google Calendar:** Synchronization capabilities.
- **WhatsApp Labels System:** Automatically syncs Supabase forms with colored labels for workflow management.
- **Pluggy Banking:** Integration with over 200 Brazilian banks for financial transactions and data.
- **Redis Management:** Full UI-based configuration via /configuracoes (no Secrets required).

### External Dependencies

**Currently Active:**
- **PostgreSQL:** Primary database for persistent data storage (Replit-managed, active).
- **Drizzle ORM:** Used for database schema synchronization and object-relational mapping with PostgreSQL.
- **Redis/Upstash:** Connected and active via Secrets (REDIS_URL, REDIS_TOKEN) - 0% usage.

**Configured via Database (app_settings):**
- **Supabase:** Global credentials configured in database (optional per-client credentials).
- All integration credentials can be managed via UI in /configuracoes.

**Optional (Can be Configured via UI):**
- **Evolution API:** Third-party API for WhatsApp Business integration.
- **N8N:** Used for OCR processing during file management workflows.
- **Google Calendar API:** For calendar synchronization features.
- **Pluggy Banking API:** For integration with Brazilian banking institutions.
- **Sentry:** Error monitoring and tracking.
- **Resend:** Email functionality.
- **Better Stack:** Enhanced logging.
- **Cloudflare:** CDN and caching.

### Cache Architecture (Multi-Tenant)

**Namespace Pattern:**
All cache keys follow the pattern: `{resource}:{clientId}:{tenantId}:{identifier}`

**Examples:**
- WhatsApp chats: `wa:chats:1:tenant_a`
- Evolution contacts: `evolution:contacts:1:tenant_a:instance`
- Dashboard data: `dashboard:1:tenant_a:calendar`
- Forms: `forms:1:tenant_a:identifier`
- Products: `products:1:tenant_a:catalog:identifier`

**Benefits:**
- Complete isolation between clients
- No data leakage
- Easy cache invalidation per client
- Supports unlimited tenants

**Circuit Breakers:**
- Background job queues: Stop processing if Redis unavailable
- Rate limiting: Prevent quota exhaustion
- Graceful degradation: Automatic fallback to memory cache

### Optional Configuration

**Redis (Recommended for Performance):**
Can be configured via **Replit Secrets** OR **UI (/configuracoes)**:
- `REDIS_URL` - Upstash Redis URL (rediss://...)
- `REDIS_TOKEN` - Upstash Redis token (optional)

See **REDIS_VIA_UI_COMPLETO.md** for complete setup guide.

**Supabase (for cloud sync and additional storage):**
Can be configured via **UI (/configuracoes)** OR **Replit Secrets**:
- `REACT_APP_SUPABASE_URL` - Your Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Your Supabase anonymous key

**Other Services (via UI):**
- `SENTRY_DSN` - For error monitoring
- `RESEND_API_KEY` - For email functionality
- `BETTER_STACK_SOURCE_TOKEN` - For enhanced logging

The application will automatically detect and use these configurations if available.

### Documentation

**Complete Guides:**
- **REDIS_VIA_UI_COMPLETO.md** - Complete Redis setup guide (14KB)
- **DOCUMENTATION.md** - Technical documentation
- **README.md** - Quick start guide
- **WHATSAPP_LABELS_AUTO_SYNC.md** - WhatsApp labels system

**Key Features:**
- UI-based configuration (no Secrets editing required for most features)
- Multi-tenant support with complete isolation
- Free tier optimized (Redis 500K/month, Supabase 2GB bandwidth)
- Circuit breakers and graceful degradation
- Production-ready with VM deployment
