# BusBroker MVP Implementation Plan

## Executive Summary

This document outlines the implementation plan for the BusBroker MVP, designed to be completed within 3 months. The plan focuses on delivering core functionality that provides immediate value while laying a solid foundation for future enhancements.

### MVP Scope
- **Customer Frontend**: Quotation request form with instant AI pricing
- **Operator Backend**: Basic CRM for booking management
- **Core Integrations**: Authentication, email notifications, PDF generation
- **Basic Admin**: Pricing management and system monitoring

### Out of Scope for MVP
- Mobile applications
- Advanced analytics
- Supplier portal
- Multi-language support (only Portuguese in MVP)
- Payment gateway integration (manual payment tracking in MVP)

---

## Technology Stack Recommendation

### Frontend
- **Framework**: React 18 with TypeScript
- **UI Library**: Ant Design or Material-UI
- **State Management**: Zustand (simpler than Redux for MVP)
- **Forms**: React Hook Form
- **API Client**: Axios with React Query

### Backend
- **Runtime**: Node.js 20 LTS
- **Framework**: NestJS (provides structure and scalability)
- **API**: REST (GraphQL can be added later)
- **Database**: PostgreSQL 15 with Prisma ORM
- **Cache**: Redis for sessions and rate limiting

### Infrastructure
- **Deployment**: Docker containers
- **Hosting**: AWS EC2 or DigitalOcean (cost-effective for MVP)
- **File Storage**: AWS S3 for PDFs
- **Email**: SendGrid for transactional emails

### AI Pricing Engine
- **Approach**: Rule-based system for MVP (ML can be added later)
- **Language**: TypeScript (integrated with backend)

---

## Sprint Plan (12 Weeks)

### Sprint 1-2: Foundation (Weeks 1-2)
**Goal**: Set up development environment and core architecture

#### Tasks:
1. **Development Environment Setup**
   - Git repository setup with branching strategy
   - Docker configuration for local development
   - CI/CD pipeline with GitHub Actions
   - Environment variables management

2. **Database Design & Setup**
   - PostgreSQL installation and configuration
   - Prisma schema definition
   - Initial migrations for core entities:
     - Users (combined customers/operators/admins)
     - Bookings
     - Pricing Rules
     - Email Templates

3. **Backend Project Scaffolding**
   - NestJS project setup with modular architecture
   - Authentication module (JWT-based)
   - Basic error handling and logging
   - API documentation with Swagger

4. **Frontend Project Setup**
   - React project with TypeScript
   - Routing setup (React Router)
   - UI component library integration
   - Basic layout components

### Sprint 3-4: Authentication & User Management (Weeks 3-4)
**Goal**: Implement secure authentication and user management

#### Tasks:
1. **Backend Authentication**
   - JWT token generation and validation
   - Password hashing with bcrypt
   - Role-based access control (Customer, Operator, Admin)
   - Session management with Redis

2. **Frontend Authentication**
   - Login/Register pages
   - Protected route implementation
   - Token storage and management
   - Auto-logout on token expiration

3. **Google OAuth Integration**
   - OAuth2 flow implementation
   - Account linking for existing users
   - Profile data synchronization

4. **User Profile Management**
   - Profile update endpoints
   - Password reset functionality
   - Email verification (simplified for MVP)

### Sprint 5-6: Customer Quotation Flow (Weeks 5-6)
**Goal**: Build the core customer-facing quotation system

#### Tasks:
1. **Multi-Step Form Implementation**
   - Step 1: Trip Details Form
     - Date pickers for start/end dates
     - Location autocomplete (using static list for MVP)
     - Transport type selection
     - Passenger/cargo details
   - Step 2: Service Selection
     - Display 3 pricing tiers
     - Feature comparison
     - Additional requirements field
   - Step 3: Contact Information
     - Auto-fill for logged-in users
     - Company details (optional)
     - Terms acceptance

2. **Form State Management**
   - Persist form data between steps
   - Validation at each step
   - Progress indicator
   - Back navigation handling

3. **Pricing Engine (Basic Version)**
   - Rule-based calculation:
     ```typescript
     basePrice = distanceKm * pricePerKm * vehicleMultiplier
     premiumPrice = basePrice * 1.3
     luxuryPrice = basePrice * 1.6
     ```
   - Seasonal adjustments (summer +15%, holidays +20%)
   - Company margin application

4. **Quotation Submission**
   - API endpoint for quotation creation
   - Email notification to operators
   - Confirmation page with reference number
   - PDF generation placeholder

### Sprint 7-8: Operator CRM Core (Weeks 7-8)
**Goal**: Build essential operator tools for booking management

#### Tasks:
1. **Operator Dashboard**
   - Booking list with filters:
     - Status (RESERVA, CONFIRMADO, PAGO, EXECUTADO)
     - Date range
     - Customer name
   - Visual status indicators (color coding)
   - Quick actions menu

2. **Booking Management**
   - Detailed booking view
   - Status update workflow
   - Add internal notes
   - Customer contact information display

3. **Email Notifications**
   - Template system for common emails:
     - Booking confirmation
     - Status updates
     - Payment reminders
   - Send email functionality
   - Email history tracking

4. **Basic Supplier Management**
   - Static supplier list (no portal yet)
   - Assign supplier to booking
   - Supplier contact details
   - Manual price negotiation notes

### Sprint 9-10: Admin Features & PDF Generation (Weeks 9-10)
**Goal**: Implement admin controls and document generation

#### Tasks:
1. **Admin Dashboard**
   - System overview metrics:
     - Total bookings
     - Revenue (manual calculation)
     - Booking by status
   - User management (basic CRUD)

2. **Pricing Configuration**
   - Upload Excel with pricing rules
   - Base prices by route
   - Vehicle type multipliers
   - Margin configuration
   - Preview pricing changes

3. **PDF Generation**
   - Quotation PDF template
   - Booking confirmation PDF
   - Dynamic data insertion
   - Company branding
   - Email attachment capability

4. **System Configuration**
   - Email template management
   - Company information settings
   - Business rules configuration

### Sprint 11-12: Integration, Testing & Deployment (Weeks 11-12)
**Goal**: Final integration, testing, and production deployment

#### Tasks:
1. **Integration Testing**
   - End-to-end flow testing
   - API integration tests
   - Form validation testing
   - Email delivery testing

2. **Performance Optimization**
   - Frontend bundle optimization
   - Database query optimization
   - Caching implementation
   - Load testing (target: 100 concurrent users)

3. **Security Hardening**
   - Input validation on all endpoints
   - SQL injection prevention
   - XSS protection
   - Rate limiting implementation
   - Security headers configuration

4. **Production Deployment**
   - Production environment setup
   - SSL certificate configuration
   - Domain setup
   - Monitoring tools (basic)
   - Backup configuration

5. **Documentation & Training**
   - Operator user guide
   - Admin configuration guide
   - API documentation
   - Deployment procedures

---

## Database Schema (MVP)

```sql
-- Users table (combines all user types)
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL CHECK (role IN ('CUSTOMER', 'OPERATOR', 'ADMIN')),
  company_name VARCHAR(255),
  tax_id VARCHAR(50),
  phone VARCHAR(50),
  google_id VARCHAR(255) UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bookings table
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reference_number VARCHAR(20) UNIQUE NOT NULL,
  customer_id UUID REFERENCES users(id),
  origin VARCHAR(255) NOT NULL,
  destination VARCHAR(255) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  passenger_count INTEGER,
  transport_type VARCHAR(50) NOT NULL,
  selected_tier VARCHAR(20) NOT NULL,
  quoted_price DECIMAL(10, 2) NOT NULL,
  final_price DECIMAL(10, 2),
  status VARCHAR(20) NOT NULL DEFAULT 'RESERVA',
  supplier_name VARCHAR(255),
  supplier_notes TEXT,
  internal_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pricing rules table
CREATE TABLE pricing_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  route_from VARCHAR(255),
  route_to VARCHAR(255),
  transport_type VARCHAR(50),
  base_price_per_km DECIMAL(10, 2),
  vehicle_multiplier DECIMAL(4, 2),
  margin_percentage DECIMAL(5, 2),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Email templates table
CREATE TABLE email_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  subject VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  variables JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Email history table
CREATE TABLE email_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID REFERENCES bookings(id),
  recipient_email VARCHAR(255) NOT NULL,
  template_id UUID REFERENCES email_templates(id),
  sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  status VARCHAR(20) NOT NULL
);
```

---

## API Endpoints (MVP)

### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/google
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/me
```

### Customer Endpoints
```
POST   /api/quotations/calculate    # Calculate pricing
POST   /api/quotations/submit      # Submit quotation request
GET    /api/customer/bookings      # Get customer's bookings
GET    /api/customer/bookings/:id  # Get specific booking
```

### Operator Endpoints
```
GET    /api/operator/bookings      # List all bookings
GET    /api/operator/bookings/:id  # Get booking details
PUT    /api/operator/bookings/:id  # Update booking
POST   /api/operator/bookings/:id/email  # Send email
GET    /api/operator/suppliers     # List suppliers
```

### Admin Endpoints
```
GET    /api/admin/dashboard        # Dashboard metrics
GET    /api/admin/users           # List users
POST   /api/admin/users           # Create user
PUT    /api/admin/users/:id       # Update user
DELETE /api/admin/users/:id       # Delete user
POST   /api/admin/pricing/upload   # Upload pricing Excel
GET    /api/admin/pricing/rules    # Get pricing rules
PUT    /api/admin/pricing/rules/:id # Update pricing rule
```

---

## Risk Mitigation Strategies

### Technical Risks
1. **Pricing Accuracy**
   - Start with simple rule-based system
   - Manual override capability for operators
   - Extensive testing with real scenarios

2. **Performance Issues**
   - Implement caching early
   - Database indexing on key fields
   - Monitor query performance

3. **Security Vulnerabilities**
   - Regular dependency updates
   - Input validation on all endpoints
   - Security testing before launch

### Business Risks
1. **User Adoption**
   - Beta testing with select customers
   - Feedback incorporation
   - Simple, intuitive interface

2. **Operational Complexity**
   - Comprehensive operator training
   - Clear documentation
   - Support channel setup

---

## Success Criteria for MVP Launch

### Functional Criteria
- [ ] Customer can request quotation and receive instant pricing
- [ ] Operator can manage bookings through all status stages
- [ ] Admin can upload pricing and manage users
- [ ] Email notifications work reliably
- [ ] PDFs generate correctly

### Performance Criteria
- [ ] Quotation calculation < 3 seconds
- [ ] Page loads < 2 seconds
- [ ] Supports 100 concurrent users
- [ ] 99% uptime during testing

### Quality Criteria
- [ ] No critical bugs
- [ ] Mobile responsive design
- [ ] Cross-browser compatibility (Chrome, Firefox, Safari)
- [ ] Basic accessibility compliance

---

## Post-MVP Priorities

After successful MVP launch, prioritize:
1. **Payment Gateway Integration** (Month 4)
2. **Mobile Optimization** (Month 4)
3. **Advanced Analytics** (Month 5)
4. **Supplier Portal** (Month 5)
5. **Multi-language Support** (Month 6)

---

## Team Structure Recommendation

### Core Team (MVP)
- **1 Full-Stack Developer** (Lead)
- **1 Frontend Developer**
- **1 Backend Developer**
- **1 UI/UX Designer** (Part-time)
- **1 QA Tester** (Part-time from Week 8)
- **1 Project Manager**

### Extended Team (Post-MVP)
- **+1 DevOps Engineer**
- **+1 Mobile Developer**
- **+1 Data Analyst**

---

## Budget Estimation (MVP)

### Development Costs
- Team salaries (3 months): €60,000
- Infrastructure (3 months): €1,500
- Third-party services: €500
- **Total: €62,000**

### Ongoing Costs (Monthly)
- Hosting: €200
- Email service: €100
- Domain & SSL: €50
- **Total: €350/month**

---

## Conclusion

This MVP implementation plan provides a clear path to launch BusBroker within 3 months. By focusing on core features and using proven technologies, we can deliver a functional platform that provides immediate value while maintaining the flexibility to scale and add features based on user feedback and business needs.

The key to success is maintaining focus on the essential features, avoiding scope creep, and ensuring quality through continuous testing and user feedback incorporation.