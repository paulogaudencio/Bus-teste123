# BusBroker Architecture Decisions & Key Choices

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         Users                               │
├─────────────┬─────────────┬────────────┬───────────────────┤
│  Customer   │  Operator   │   Admin    │   Supplier        │
│  (B2C)      │  (Internal) │ (Internal) │  (Future)         │
└──────┬──────┴──────┬──────┴─────┬──────┴───────────────────┘
       │             │            │
       ▼             ▼            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Frontend Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │   Public    │ │  Operator   │ │    Admin    │          │
│  │   Website   │ │  Dashboard  │ │  Dashboard  │          │
│  │  (React)    │ │   (React)   │ │   (React)   │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────┬───────────────────────────────────┘
                          │ REST API
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend Layer                            │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │    Auth     │ │   Booking   │ │   Pricing   │          │
│  │   Service   │ │   Service   │ │   Engine    │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │    Email    │ │     PDF     │ │   Payment   │          │
│  │   Service   │ │  Generator  │ │  (Future)   │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────┐
│                    Data Layer                               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │ PostgreSQL  │ │    Redis    │ │     S3      │          │
│  │  (Primary)  │ │   (Cache)   │ │   (Files)   │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## 🎯 Key Architecture Decisions

### 1. Monolithic vs Microservices

**Decision: Modular Monolith**

**Rationale:**
- MVP needs to be built in 3 months
- Team size is small (3-4 developers)
- Easier deployment and maintenance
- Can evolve to microservices later

**Implementation:**
- Single NestJS backend with modular structure
- Each module (auth, bookings, pricing) is self-contained
- Clear boundaries between modules
- Ready to extract to microservices if needed

### 2. Frontend Framework

**Decision: React with TypeScript**

**Rationale:**
- Large ecosystem and community support
- Team familiarity
- Excellent TypeScript support
- Rich component libraries (Ant Design)

**Alternatives Considered:**
- Vue.js: Less ecosystem support
- Angular: Too heavy for MVP
- Next.js: Server-side complexity not needed yet

### 3. Backend Framework

**Decision: NestJS**

**Rationale:**
- Enterprise-grade structure out of the box
- Built-in dependency injection
- Excellent TypeScript support
- Modular architecture
- Great testing support

**Alternatives Considered:**
- Express.js: Too minimal, requires more setup
- Fastify: Less mature ecosystem
- Python/Django: Different tech stack

### 4. Database

**Decision: PostgreSQL with Prisma ORM**

**Rationale:**
- ACID compliance for financial data
- JSON support for flexible data
- Excellent performance
- Prisma provides type safety
- Easy migrations

**Alternatives Considered:**
- MySQL: Less feature-rich
- MongoDB: Not ideal for relational data
- TypeORM: Less developer-friendly than Prisma

### 5. Authentication Strategy

**Decision: JWT with Refresh Tokens**

**Rationale:**
- Stateless authentication
- Scalable
- Works well with SPAs
- Industry standard

**Implementation Details:**
- Access token: 15 minutes
- Refresh token: 7 days
- Stored in httpOnly cookies
- Redis for token blacklisting

### 6. State Management (Frontend)

**Decision: Zustand**

**Rationale:**
- Simpler than Redux
- TypeScript-first
- Small bundle size
- Easy to learn

**Alternatives Considered:**
- Redux: Too complex for MVP
- Context API: Not ideal for complex state
- MobX: Steeper learning curve

### 7. API Design

**Decision: REST for MVP, GraphQL later**

**Rationale:**
- Faster to implement
- Well understood by team
- Easier caching
- Simple tooling

**Future Consideration:**
- Add GraphQL endpoint for complex queries
- Use for mobile app when built

### 8. Deployment Strategy

**Decision: Docker on Single VPS for MVP**

**Rationale:**
- Cost-effective for MVP
- Simple deployment
- Easy to manage
- Can scale to Kubernetes later

**Deployment Architecture:**
```
VPS Server (8GB RAM, 4 CPU)
├── Nginx (Reverse Proxy)
├── Docker Containers
│   ├── Frontend (React)
│   ├── Backend (NestJS)
│   ├── PostgreSQL
│   └── Redis
└── File System (PDFs)
```

### 9. Email Service

**Decision: SendGrid**

**Rationale:**
- Reliable delivery
- Good developer experience
- Reasonable pricing
- Template support
- Analytics

**Alternatives Considered:**
- AWS SES: More complex setup
- Mailgun: Similar but less features
- Self-hosted: Not reliable enough

### 10. PDF Generation

**Decision: Puppeteer with HTML templates**

**Rationale:**
- Full control over design
- Can reuse frontend components
- Supports complex layouts
- Good Portuguese language support

**Implementation:**
- HTML templates with Handlebars
- Puppeteer for rendering
- Store in S3 or local filesystem

## 📊 Data Flow Decisions

### Quotation Flow

```
Customer Request
    │
    ▼
[Validation Layer]
    │
    ▼
[Pricing Engine]
    │
    ├──→ [Rule-based Calculation]
    │
    ├──→ [Margin Application]
    │
    └──→ [Three-tier Pricing]
         │
         ▼
    [Response Cache]
         │
         ▼
    Customer Response
```

### Booking Status Flow

```
RESERVA (Initial)
    │
    ├──→ [Operator Validation]
    │
    ▼
CONFIRMADO (Confirmed)
    │
    ├──→ [Payment Request]
    │
    ▼
PAGO (Paid)
    │
    ├──→ [Service Execution]
    │
    ▼
EXECUTADO (Completed)
```

## 🔐 Security Decisions

### API Security
- Rate limiting: 100 requests/minute per IP
- CORS: Whitelist frontend domain only
- Input validation: All endpoints
- SQL injection: Parameterized queries via Prisma
- XSS: Content Security Policy headers

### Data Security
- Passwords: bcrypt with 10 rounds
- Sensitive data: Encrypted at rest
- PII: Masked in logs
- Sessions: Redis with TTL
- File uploads: Virus scanning (Phase 2)

## 📈 Performance Decisions

### Caching Strategy
1. **Redis Caching:**
   - Session data
   - Frequently accessed pricing rules
   - API rate limiting

2. **Application Caching:**
   - Pricing calculations (5 min TTL)
   - Static data (locations, vehicle types)

3. **Frontend Caching:**
   - React Query for API responses
   - Service Worker for offline support (Phase 2)

### Database Optimization
```sql
-- Key Indexes
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_customer_id ON bookings(customer_id);
CREATE INDEX idx_bookings_date_range ON bookings(start_date, end_date);
CREATE INDEX idx_users_email ON users(email);
```

## 🚀 Scaling Decisions

### Phase 1 (MVP): Single Server
- All services on one VPS
- Suitable for < 1000 daily users
- Cost: ~€50/month

### Phase 2: Horizontal Scaling
- Separate database server
- Multiple app instances
- Load balancer
- Cost: ~€200/month

### Phase 3: Full Scale
- Kubernetes cluster
- Auto-scaling
- Multi-region deployment
- CDN for static assets
- Cost: ~€1000+/month

## 🎨 UI/UX Decisions

### Design System
**Decision: Ant Design**

**Rationale:**
- Complete component library
- Portuguese localization
- Professional appearance
- Good accessibility
- Responsive by default

### Mobile Strategy
**Decision: Responsive Web First**

**Rationale:**
- Faster to develop
- Single codebase
- Native app in Phase 2
- PWA capabilities

### Form UX
**Decision: Multi-step with Progress**

**Rationale:**
- Reduces cognitive load
- Better completion rates
- Clear progression
- Easy to save progress

## 📝 Development Workflow Decisions

### Git Strategy
```
main
├── develop
│   ├── feature/user-auth
│   ├── feature/booking-system
│   └── feature/pricing-engine
└── release/v1.0.0
```

### Code Review Process
1. Feature branch created
2. Development complete
3. PR created with checklist
4. Code review by peer
5. Tests must pass
6. Merge to develop

### Testing Strategy
- Unit tests: 80% coverage target
- Integration tests: Critical paths
- E2E tests: Main user flows
- Manual testing: Before release

## 🔄 API Versioning Strategy

**Decision: URL Path Versioning**

```
/api/v1/bookings
/api/v1/quotations
```

**Rationale:**
- Clear and explicit
- Easy to route
- Simple to deprecate
- Works well with REST

## 💾 Backup Strategy

### Database Backups
- Automated daily backups
- 30-day retention
- Point-in-time recovery
- Offsite storage

### File Backups
- PDFs backed up to S3
- Email templates in git
- Configuration in git

## 📊 Monitoring Decisions

### MVP Monitoring
- Uptime monitoring (UptimeRobot)
- Basic error logging
- Database slow query logs

### Future Monitoring
- APM (New Relic/DataDog)
- Error tracking (Sentry)
- User analytics (Mixpanel)
- Performance monitoring

## 🌐 Internationalization Decision

**Decision: Portuguese First, i18n Ready**

**Rationale:**
- Primary market is Portugal
- Structure supports future languages
- Use i18next for translations

**Implementation:**
```typescript
// Structured for future i18n
const translations = {
  pt: {
    booking: {
      title: "Solicitar Orçamento",
      submit: "Enviar Pedido"
    }
  }
};
```

## 📋 Technical Debt Acceptance

### Accepted for MVP
1. Basic pricing algorithm (no ML)
2. Manual payment tracking
3. Simple email templates
4. Basic error handling
5. Minimal analytics

### Must Fix Post-MVP
1. Automated testing suite
2. Comprehensive error handling
3. Performance optimization
4. Security hardening
5. Documentation

## 🎯 Success Metrics

### Technical Success
- Page load < 2 seconds
- API response < 500ms
- 99.9% uptime
- Zero critical security issues

### Business Success
- 25% quotation conversion
- < 30 second quotation time
- 90% customer satisfaction
- 50% reduction in manual work

## 📚 Documentation Strategy

### Code Documentation
- JSDoc for all public methods
- README in each module
- API documentation via Swagger
- Architecture Decision Records (ADRs)

### User Documentation
- Operator manual
- Admin guide
- API integration guide
- Video tutorials (Phase 2)

---

This architecture provides a solid foundation for the MVP while maintaining flexibility for future growth. Focus on implementing the core decisions first, and defer complex optimizations until after launch.