# BusBroker Technical Implementation Guide

## Project Setup Instructions

### Prerequisites
- Node.js 20.x LTS
- PostgreSQL 15.x
- Redis 7.x
- Docker & Docker Compose
- Git

### Repository Structure
```
busbroker/
├── backend/
│   ├── src/
│   │   ├── auth/
│   │   ├── bookings/
│   │   ├── users/
│   │   ├── pricing/
│   │   ├── email/
│   │   ├── common/
│   │   └── main.ts
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── test/
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   ├── utils/
│   │   └── App.tsx
│   ├── public/
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## Backend Implementation Guide

### 1. Initial Setup

```bash
# Create backend directory and initialize NestJS
mkdir backend && cd backend
npm install -g @nestjs/cli
nest new . --skip-git --package-manager npm

# Install essential dependencies
npm install @nestjs/passport passport passport-jwt @nestjs/jwt
npm install @nestjs/config @nestjs/swagger
npm install @prisma/client prisma
npm install bcrypt class-validator class-transformer
npm install @nestjs-modules/mailer nodemailer
npm install @nestjs/throttler
npm install redis ioredis @nestjs/cache-manager cache-manager-ioredis

# Install dev dependencies
npm install -D @types/bcrypt @types/passport-jwt
npm install -D @types/nodemailer
```

### 2. Prisma Setup

Create `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  CUSTOMER
  OPERATOR
  ADMIN
}

enum BookingStatus {
  RESERVA
  CONFIRMADO
  PAGO
  EXECUTADO
}

enum TransportType {
  BUS
  VAN
  MINIBUS
  TRUCK
}

enum PricingTier {
  BASIC
  PREMIUM
  LUXURY
}

model User {
  id           String    @id @default(uuid())
  email        String    @unique
  passwordHash String?   @map("password_hash")
  name         String
  role         UserRole  @default(CUSTOMER)
  companyName  String?   @map("company_name")
  taxId        String?   @map("tax_id")
  phone        String?
  googleId     String?   @unique @map("google_id")
  isActive     Boolean   @default(true) @map("is_active")
  createdAt    DateTime  @default(now()) @map("created_at")
  updatedAt    DateTime  @updatedAt @map("updated_at")

  bookings     Booking[]

  @@map("users")
}

model Booking {
  id              String        @id @default(uuid())
  referenceNumber String        @unique @map("reference_number")
  customerId      String        @map("customer_id")
  origin          String
  destination     String
  startDate       DateTime      @map("start_date")
  endDate         DateTime      @map("end_date")
  passengerCount  Int?          @map("passenger_count")
  transportType   TransportType @map("transport_type")
  selectedTier    PricingTier   @map("selected_tier")
  quotedPrice     Decimal       @map("quoted_price")
  finalPrice      Decimal?      @map("final_price")
  status          BookingStatus @default(RESERVA)
  supplierName    String?       @map("supplier_name")
  supplierNotes   String?       @map("supplier_notes")
  internalNotes   String?       @map("internal_notes")
  createdAt       DateTime      @default(now()) @map("created_at")
  updatedAt       DateTime      @updatedAt @map("updated_at")

  customer        User          @relation(fields: [customerId], references: [id])
  emailHistory    EmailHistory[]
  statusHistory   StatusHistory[]

  @@map("bookings")
}

model PricingRule {
  id                String    @id @default(uuid())
  routeFrom         String?   @map("route_from")
  routeTo           String?   @map("route_to")
  transportType     TransportType? @map("transport_type")
  basePricePerKm    Decimal   @map("base_price_per_km")
  vehicleMultiplier Decimal   @map("vehicle_multiplier")
  marginPercentage  Decimal   @map("margin_percentage")
  seasonalAdjustment Json?    @map("seasonal_adjustment")
  isActive          Boolean   @default(true) @map("is_active")
  createdAt         DateTime  @default(now()) @map("created_at")
  updatedAt         DateTime  @updatedAt @map("updated_at")

  @@map("pricing_rules")
}

model EmailTemplate {
  id          String    @id @default(uuid())
  name        String    @unique
  subject     String
  body        String
  variables   Json?
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")

  @@map("email_templates")
}

model EmailHistory {
  id             String    @id @default(uuid())
  bookingId      String    @map("booking_id")
  recipientEmail String    @map("recipient_email")
  subject        String
  body           String
  status         String
  sentAt         DateTime  @default(now()) @map("sent_at")

  booking        Booking   @relation(fields: [bookingId], references: [id])

  @@map("email_history")
}

model StatusHistory {
  id          String        @id @default(uuid())
  bookingId   String        @map("booking_id")
  fromStatus  BookingStatus @map("from_status")
  toStatus    BookingStatus @map("to_status")
  changedBy   String        @map("changed_by")
  changedAt   DateTime      @default(now()) @map("changed_at")
  notes       String?

  booking     Booking       @relation(fields: [bookingId], references: [id])

  @@map("status_history")
}
```

### 3. Environment Configuration

Create `.env.example`:

```env
# Application
NODE_ENV=development
PORT=3000
API_PREFIX=api

# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/busbroker"

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Email
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your-sendgrid-api-key
SMTP_FROM=noreply@busbroker.com

# Frontend URL
FRONTEND_URL=http://localhost:3001

# File Storage
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=busbroker-pdfs
AWS_REGION=eu-west-1
```

### 4. Core Module Implementations

#### Auth Module Structure

```typescript
// src/auth/auth.module.ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { JwtStrategy } from './strategies/jwt.strategy';
import { GoogleStrategy } from './strategies/google.strategy';
import { UsersModule } from '../users/users.module';

@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      useFactory: () => ({
        secret: process.env.JWT_SECRET,
        signOptions: { expiresIn: process.env.JWT_EXPIRES_IN },
      }),
    }),
    UsersModule,
  ],
  providers: [AuthService, JwtStrategy, GoogleStrategy],
  controllers: [AuthController],
  exports: [AuthService],
})
export class AuthModule {}
```

#### JWT Strategy Implementation

```typescript
// src/auth/strategies/jwt.strategy.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { UsersService } from '../../users/users.service';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private usersService: UsersService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: process.env.JWT_SECRET,
    });
  }

  async validate(payload: any) {
    const user = await this.usersService.findById(payload.sub);
    if (!user || !user.isActive) {
      throw new UnauthorizedException();
    }
    return user;
  }
}
```

#### Auth Guard with Roles

```typescript
// src/auth/guards/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { UserRole } from '@prisma/client';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.get<UserRole[]>('roles', context.getHandler());
    if (!requiredRoles) {
      return true;
    }
    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.includes(user.role);
  }
}
```

### 5. Pricing Engine Implementation

```typescript
// src/pricing/pricing.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { TransportType, PricingTier } from '@prisma/client';

interface PricingRequest {
  origin: string;
  destination: string;
  startDate: Date;
  endDate: Date;
  transportType: TransportType;
  passengerCount?: number;
}

interface PricingResponse {
  basic: number;
  premium: number;
  luxury: number;
}

@Injectable()
export class PricingService {
  constructor(private prisma: PrismaService) {}

  async calculatePricing(request: PricingRequest): Promise<PricingResponse> {
    // Get base pricing rule
    const rule = await this.getApplicableRule(request);

    // Calculate distance (simplified for MVP - use static distances)
    const distance = this.calculateDistance(request.origin, request.destination);

    // Calculate base price
    let basePrice = distance * Number(rule.basePricePerKm) * Number(rule.vehicleMultiplier);

    // Apply seasonal adjustments
    basePrice = this.applySeasonalAdjustment(basePrice, request.startDate);

    // Apply margin
    const margin = Number(rule.marginPercentage) / 100;
    basePrice = basePrice * (1 + margin);

    // Calculate tier prices
    return {
      basic: Math.round(basePrice * 100) / 100,
      premium: Math.round(basePrice * 1.3 * 100) / 100,
      luxury: Math.round(basePrice * 1.6 * 100) / 100,
    };
  }

  private async getApplicableRule(request: PricingRequest) {
    // Try to find specific rule
    let rule = await this.prisma.pricingRule.findFirst({
      where: {
        routeFrom: request.origin,
        routeTo: request.destination,
        transportType: request.transportType,
        isActive: true,
      },
    });

    // Fall back to default rule
    if (!rule) {
      rule = await this.prisma.pricingRule.findFirst({
        where: {
          routeFrom: null,
          routeTo: null,
          transportType: request.transportType,
          isActive: true,
        },
      });
    }

    if (!rule) {
      throw new Error('No pricing rule found');
    }

    return rule;
  }

  private calculateDistance(origin: string, destination: string): number {
    // MVP: Use a static distance table
    const distances: Record<string, number> = {
      'Lisboa-Porto': 313,
      'Porto-Lisboa': 313,
      'Lisboa-Faro': 278,
      'Faro-Lisboa': 278,
      'Porto-Faro': 553,
      'Faro-Porto': 553,
    };

    const key = `${origin}-${destination}`;
    return distances[key] || 100; // Default 100km
  }

  private applySeasonalAdjustment(price: number, date: Date): number {
    const month = date.getMonth();

    // Summer months (June-August)
    if (month >= 5 && month <= 7) {
      return price * 1.15;
    }

    // Holiday season (December)
    if (month === 11) {
      return price * 1.20;
    }

    return price;
  }
}
```

### 6. Email Service Implementation

```typescript
// src/email/email.service.ts
import { Injectable } from '@nestjs/common';
import { MailerService } from '@nestjs-modules/mailer';
import { PrismaService } from '../prisma/prisma.service';
import { Booking } from '@prisma/client';

@Injectable()
export class EmailService {
  constructor(
    private mailerService: MailerService,
    private prisma: PrismaService,
  ) {}

  async sendBookingConfirmation(booking: Booking) {
    const template = await this.prisma.emailTemplate.findUnique({
      where: { name: 'booking_confirmation' },
    });

    if (!template) {
      throw new Error('Email template not found');
    }

    const html = this.replaceVariables(template.body, {
      customerName: booking.customer.name,
      referenceNumber: booking.referenceNumber,
      origin: booking.origin,
      destination: booking.destination,
      startDate: booking.startDate.toLocaleDateString('pt-PT'),
      price: booking.quotedPrice.toFixed(2),
    });

    try {
      await this.mailerService.sendMail({
        to: booking.customer.email,
        subject: this.replaceVariables(template.subject, { referenceNumber: booking.referenceNumber }),
        html,
      });

      await this.prisma.emailHistory.create({
        data: {
          bookingId: booking.id,
          recipientEmail: booking.customer.email,
          subject: template.subject,
          body: html,
          status: 'SENT',
        },
      });
    } catch (error) {
      await this.prisma.emailHistory.create({
        data: {
          bookingId: booking.id,
          recipientEmail: booking.customer.email,
          subject: template.subject,
          body: html,
          status: 'FAILED',
        },
      });
      throw error;
    }
  }

  private replaceVariables(template: string, variables: Record<string, string>): string {
    let result = template;
    Object.keys(variables).forEach(key => {
      result = result.replace(new RegExp(`{{${key}}}`, 'g'), variables[key]);
    });
    return result;
  }
}
```

---

## Frontend Implementation Guide

### 1. Initial Setup

```bash
# Create React app with TypeScript
npx create-react-app frontend --template typescript
cd frontend

# Install dependencies
npm install react-router-dom axios
npm install antd @ant-design/icons
npm install react-hook-form yup @hookform/resolvers
npm install react-query
npm install zustand
npm install date-fns

# Install dev dependencies
npm install -D @types/react-router-dom
```

### 2. Project Structure Setup

```typescript
// src/App.tsx
import React from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { QueryClient, QueryClientProvider } from 'react-query';
import { ConfigProvider } from 'antd';
import ptPT from 'antd/locale/pt_PT';

import Layout from './components/Layout';
import ProtectedRoute from './components/ProtectedRoute';

// Pages
import HomePage from './pages/HomePage';
import QuotationForm from './pages/QuotationForm';
import Login from './pages/Login';
import CustomerDashboard from './pages/CustomerDashboard';
import OperatorDashboard from './pages/OperatorDashboard';
import AdminDashboard from './pages/AdminDashboard';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ConfigProvider locale={ptPT}>
        <BrowserRouter>
          <Routes>
            <Route path="/" element={<Layout />}>
              <Route index element={<HomePage />} />
              <Route path="quotation" element={<QuotationForm />} />
              <Route path="login" element={<Login />} />

              <Route element={<ProtectedRoute role="CUSTOMER" />}>
                <Route path="dashboard" element={<CustomerDashboard />} />
              </Route>

              <Route element={<ProtectedRoute role="OPERATOR" />}>
                <Route path="operator" element={<OperatorDashboard />} />
              </Route>

              <Route element={<ProtectedRoute role="ADMIN" />}>
                <Route path="admin" element={<AdminDashboard />} />
              </Route>
            </Route>
          </Routes>
        </BrowserRouter>
      </ConfigProvider>
    </QueryClientProvider>
  );
}

export default App;
```

### 3. Authentication Store with Zustand

```typescript
// src/store/auth.store.ts
import create from 'zustand';
import { persist } from 'zustand/middleware';
import axios from 'axios';

interface User {
  id: string;
  email: string;
  name: string;
  role: 'CUSTOMER' | 'OPERATOR' | 'ADMIN';
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  loginWithGoogle: (googleToken: string) => Promise<void>;
  logout: () => void;
  refreshToken: () => Promise<void>;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,

      login: async (email, password) => {
        try {
          const response = await axios.post('/api/auth/login', { email, password });
          const { user, token } = response.data;

          set({
            user,
            token,
            isAuthenticated: true,
          });

          // Set axios default header
          axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
        } catch (error) {
          throw error;
        }
      },

      loginWithGoogle: async (googleToken) => {
        try {
          const response = await axios.post('/api/auth/google', { token: googleToken });
          const { user, token } = response.data;

          set({
            user,
            token,
            isAuthenticated: true,
          });

          axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
        } catch (error) {
          throw error;
        }
      },

      logout: () => {
        set({
          user: null,
          token: null,
          isAuthenticated: false,
        });

        delete axios.defaults.headers.common['Authorization'];
      },

      refreshToken: async () => {
        try {
          const response = await axios.post('/api/auth/refresh');
          const { token } = response.data;

          set({ token });
          axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
        } catch (error) {
          set({
            user: null,
            token: null,
            isAuthenticated: false,
          });
          throw error;
        }
      },
    }),
    {
      name: 'auth-storage',
    }
  )
);
```

### 4. Multi-Step Quotation Form

```typescript
// src/pages/QuotationForm/index.tsx
import React, { useState } from 'react';
import { Steps, Form, Button, message } from 'antd';
import { useNavigate } from 'react-router-dom';
import { useMutation } from 'react-query';
import axios from 'axios';

import Step1TripDetails from './Step1TripDetails';
import Step2ServiceSelection from './Step2ServiceSelection';
import Step3ContactInfo from './Step3ContactInfo';

const { Step } = Steps;

interface FormData {
  // Step 1
  origin: string;
  destination: string;
  startDate: Date;
  endDate: Date;
  transportType: string;
  passengerCount?: number;
  tripType: 'ONE_WAY' | 'ROUND_TRIP';

  // Step 2
  selectedTier: 'BASIC' | 'PREMIUM' | 'LUXURY';
  quotedPrice: number;
  additionalRequirements?: string;

  // Step 3
  name: string;
  email: string;
  phone: string;
  companyName?: string;
  taxId?: string;
}

export default function QuotationForm() {
  const [currentStep, setCurrentStep] = useState(0);
  const [formData, setFormData] = useState<Partial<FormData>>({});
  const [pricing, setPricing] = useState(null);
  const navigate = useNavigate();
  const [form] = Form.useForm();

  // Calculate pricing mutation
  const calculatePricingMutation = useMutation(
    (data: any) => axios.post('/api/quotations/calculate', data),
    {
      onSuccess: (response) => {
        setPricing(response.data);
        setCurrentStep(1);
      },
    }
  );

  // Submit quotation mutation
  const submitQuotationMutation = useMutation(
    (data: FormData) => axios.post('/api/quotations/submit', data),
    {
      onSuccess: (response) => {
        message.success('Orçamento solicitado com sucesso!');
        navigate(`/confirmation/${response.data.referenceNumber}`);
      },
    }
  );

  const steps = [
    {
      title: 'Detalhes da Viagem',
      content: <Step1TripDetails form={form} />,
    },
    {
      title: 'Seleção de Serviço',
      content: <Step2ServiceSelection form={form} pricing={pricing} />,
    },
    {
      title: 'Informações de Contato',
      content: <Step3ContactInfo form={form} />,
    },
  ];

  const handleNext = async () => {
    try {
      const values = await form.validateFields();
      const newFormData = { ...formData, ...values };
      setFormData(newFormData);

      if (currentStep === 0) {
        // Calculate pricing before moving to step 2
        calculatePricingMutation.mutate(values);
      } else if (currentStep === 1) {
        setCurrentStep(2);
      } else if (currentStep === 2) {
        // Submit the complete form
        submitQuotationMutation.mutate(newFormData as FormData);
      }
    } catch (error) {
      console.error('Validation failed:', error);
    }
  };

  const handlePrevious = () => {
    setCurrentStep(currentStep - 1);
  };

  return (
    <div className="quotation-form">
      <Steps current={currentStep}>
        {steps.map(item => (
          <Step key={item.title} title={item.title} />
        ))}
      </Steps>

      <div className="steps-content">
        {steps[currentStep].content}
      </div>

      <div className="steps-action">
        {currentStep > 0 && (
          <Button onClick={handlePrevious}>
            Anterior
          </Button>
        )}
        {currentStep < steps.length - 1 && (
          <Button
            type="primary"
            onClick={handleNext}
            loading={calculatePricingMutation.isLoading}
          >
            Próximo
          </Button>
        )}
        {currentStep === steps.length - 1 && (
          <Button
            type="primary"
            onClick={handleNext}
            loading={submitQuotationMutation.isLoading}
          >
            Solicitar Orçamento
          </Button>
        )}
      </div>
    </div>
  );
}
```

### 5. Operator Dashboard Implementation

```typescript
// src/pages/OperatorDashboard/BookingList.tsx
import React, { useState } from 'react';
import { Table, Tag, Button, Space, Input, DatePicker, Select } from 'antd';
import { SearchOutlined } from '@ant-design/icons';
import { useQuery, useMutation, useQueryClient } from 'react-query';
import axios from 'axios';

const { RangePicker } = DatePicker;
const { Option } = Select;

const statusColors = {
  RESERVA: 'blue',
  CONFIRMADO: 'green',
  PAGO: 'gold',
  EXECUTADO: 'gray',
};

export default function BookingList() {
  const [filters, setFilters] = useState({
    status: null,
    dateRange: null,
    search: '',
  });

  const queryClient = useQueryClient();

  // Fetch bookings
  const { data: bookings, isLoading } = useQuery(
    ['operator-bookings', filters],
    () => axios.get('/api/operator/bookings', { params: filters })
  );

  // Update booking status
  const updateStatusMutation = useMutation(
    ({ id, status }: any) =>
      axios.put(`/api/operator/bookings/${id}`, { status }),
    {
      onSuccess: () => {
        queryClient.invalidateQueries('operator-bookings');
      },
    }
  );

  const columns = [
    {
      title: 'Referência',
      dataIndex: 'referenceNumber',
      key: 'referenceNumber',
      fixed: 'left',
    },
    {
      title: 'Cliente',
      dataIndex: ['customer', 'name'],
      key: 'customerName',
    },
    {
      title: 'Origem → Destino',
      key: 'route',
      render: (record: any) => `${record.origin} → ${record.destination}`,
    },
    {
      title: 'Data',
      dataIndex: 'startDate',
      key: 'startDate',
      render: (date: string) => new Date(date).toLocaleDateString('pt-PT'),
    },
    {
      title: 'Status',
      dataIndex: 'status',
      key: 'status',
      render: (status: string) => (
        <Tag color={statusColors[status]}>
          {status}
        </Tag>
      ),
    },
    {
      title: 'Valor',
      dataIndex: 'quotedPrice',
      key: 'quotedPrice',
      render: (price: number) => `€${price.toFixed(2)}`,
    },
    {
      title: 'Ações',
      key: 'actions',
      fixed: 'right',
      render: (record: any) => (
        <Space>
          <Button
            type="link"
            onClick={() => window.location.href = `/operator/bookings/${record.id}`}
          >
            Detalhes
          </Button>
          {record.status === 'RESERVA' && (
            <Button
              type="primary"
              size="small"
              onClick={() => updateStatusMutation.mutate({
                id: record.id,
                status: 'CONFIRMADO'
              })}
            >
              Confirmar
            </Button>
          )}
        </Space>
      ),
    },
  ];

  return (
    <div>
      <div className="filters">
        <Space>
          <Input
            placeholder="Buscar por cliente ou referência"
            prefix={<SearchOutlined />}
            value={filters.search}
            onChange={e => setFilters({ ...filters, search: e.target.value })}
            style={{ width: 250 }}
          />
          <Select
            placeholder="Filtrar por status"
            value={filters.status}
            onChange={value => setFilters({ ...filters, status: value })}
            style={{ width: 150 }}
            allowClear
          >
            <Option value="RESERVA">Reserva</Option>
            <Option value="CONFIRMADO">Confirmado</Option>
            <Option value="PAGO">Pago</Option>
            <Option value="EXECUTADO">Executado</Option>
          </Select>
          <RangePicker
            onChange={dates => setFilters({ ...filters, dateRange: dates })}
          />
        </Space>
      </div>

      <Table
        columns={columns}
        dataSource={bookings?.data}
        rowKey="id"
        loading={isLoading}
        scroll={{ x: 1000 }}
      />
    </div>
  );
}
```

---

## Docker Setup

### docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: busbroker
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    networks:
      - busbroker-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - busbroker-network

  backend:
    build: ./backend
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:password@postgres:5432/busbroker
      - REDIS_HOST=redis
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    volumes:
      - ./backend:/app
      - /app/node_modules
    networks:
      - busbroker-network

  frontend:
    build: ./frontend
    environment:
      - REACT_APP_API_URL=http://localhost:3000
    ports:
      - "3001:3000"
    depends_on:
      - backend
    volumes:
      - ./frontend:/app
      - /app/node_modules
    networks:
      - busbroker-network

volumes:
  postgres_data:

networks:
  busbroker-network:
    driver: bridge
```

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY prisma ./prisma
RUN npx prisma generate

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "start:dev"]
```

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

---

## Database Seed Data

```typescript
// backend/prisma/seed.ts
import { PrismaClient, UserRole, TransportType } from '@prisma/client';
import * as bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  // Create default users
  const adminPassword = await bcrypt.hash('admin123', 10);
  const operatorPassword = await bcrypt.hash('operator123', 10);
  const customerPassword = await bcrypt.hash('customer123', 10);

  await prisma.user.createMany({
    data: [
      {
        email: 'admin@busbroker.com',
        passwordHash: adminPassword,
        name: 'Admin User',
        role: 'ADMIN',
      },
      {
        email: 'operator@busbroker.com',
        passwordHash: operatorPassword,
        name: 'Operator User',
        role: 'OPERATOR',
      },
      {
        email: 'customer@example.com',
        passwordHash: customerPassword,
        name: 'Test Customer',
        role: 'CUSTOMER',
        companyName: 'Example Company',
        taxId: '123456789',
      },
    ],
  });

  // Create default pricing rules
  await prisma.pricingRule.createMany({
    data: [
      {
        transportType: 'BUS',
        basePricePerKm: 0.80,
        vehicleMultiplier: 1.0,
        marginPercentage: 20,
      },
      {
        transportType: 'VAN',
        basePricePerKm: 0.60,
        vehicleMultiplier: 1.2,
        marginPercentage: 20,
      },
      {
        transportType: 'MINIBUS',
        basePricePerKm: 0.70,
        vehicleMultiplier: 1.1,
        marginPercentage: 20,
      },
      {
        transportType: 'TRUCK',
        basePricePerKm: 1.20,
        vehicleMultiplier: 1.5,
        marginPercentage: 25,
      },
    ],
  });

  // Create email templates
  await prisma.emailTemplate.createMany({
    data: [
      {
        name: 'booking_confirmation',
        subject: 'Confirmação de Reserva - {{referenceNumber}}',
        body: `
          <h2>Olá {{customerName}},</h2>
          <p>A sua reserva foi confirmada com sucesso!</p>
          <p><strong>Número de Referência:</strong> {{referenceNumber}}</p>
          <p><strong>Origem:</strong> {{origin}}</p>
          <p><strong>Destino:</strong> {{destination}}</p>
          <p><strong>Data:</strong> {{startDate}}</p>
          <p><strong>Valor:</strong> €{{price}}</p>
          <p>Em breve entraremos em contato com mais detalhes.</p>
          <p>Atenciosamente,<br>Equipa BusBroker</p>
        `,
        variables: {
          customerName: 'string',
          referenceNumber: 'string',
          origin: 'string',
          destination: 'string',
          startDate: 'string',
          price: 'string',
        },
      },
    ],
  });

  console.log('Seed data created successfully');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

---

## Testing Strategy

### Backend Testing

```typescript
// backend/test/bookings.e2e-spec.ts
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Bookings (e2e)', () => {
  let app: INestApplication;
  let authToken: string;

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();

    // Login to get auth token
    const loginResponse = await request(app.getHttpServer())
      .post('/api/auth/login')
      .send({
        email: 'operator@busbroker.com',
        password: 'operator123',
      });

    authToken = loginResponse.body.token;
  });

  it('/api/operator/bookings (GET)', () => {
    return request(app.getHttpServer())
      .get('/api/operator/bookings')
      .set('Authorization', `Bearer ${authToken}`)
      .expect(200)
      .expect((res) => {
        expect(res.body).toHaveProperty('data');
        expect(Array.isArray(res.body.data)).toBe(true);
      });
  });

  afterAll(async () => {
    await app.close();
  });
});
```

### Frontend Testing

```typescript
// frontend/src/pages/QuotationForm/Step1TripDetails.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Form } from 'antd';
import Step1TripDetails from './Step1TripDetails';

describe('Step1TripDetails', () => {
  it('renders all required fields', () => {
    const [form] = Form.useForm();
    render(<Step1TripDetails form={form} />);

    expect(screen.getByLabelText(/origem/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/destino/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/data de partida/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/tipo de transporte/i)).toBeInTheDocument();
  });

  it('validates required fields', async () => {
    const [form] = Form.useForm();
    render(<Step1TripDetails form={form} />);

    // Try to submit without filling fields
    await expect(form.validateFields()).rejects.toThrow();
  });
});
```

---

## Deployment Checklist

### Pre-deployment
- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Database migrations run
- [ ] Seed data loaded
- [ ] SSL certificates obtained
- [ ] Domain configured

### Security
- [ ] CORS configured properly
- [ ] Rate limiting enabled
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention verified
- [ ] XSS protection enabled
- [ ] Security headers configured

### Performance
- [ ] Database indexes created
- [ ] Redis caching configured
- [ ] Frontend bundle optimized
- [ ] Images optimized
- [ ] Gzip compression enabled

### Monitoring
- [ ] Error tracking setup (Sentry)
- [ ] Application monitoring (New Relic/DataDog)
- [ ] Log aggregation configured
- [ ] Health check endpoints
- [ ] Uptime monitoring

### Documentation
- [ ] API documentation generated
- [ ] Deployment guide written
- [ ] Operator manual created
- [ ] Admin guide completed

---

## Common Commands

```bash
# Development
npm run dev           # Start development server
npm run build         # Build for production
npm run test          # Run tests
npm run test:e2e      # Run e2e tests

# Database
npx prisma migrate dev     # Create migration
npx prisma migrate deploy  # Deploy migrations
npx prisma generate        # Generate client
npx prisma seed           # Seed database

# Docker
docker-compose up -d       # Start all services
docker-compose down        # Stop all services
docker-compose logs -f     # View logs
docker-compose exec backend sh  # Access backend shell

# Production
pm2 start ecosystem.config.js  # Start with PM2
pm2 logs                      # View logs
pm2 restart all               # Restart all processes
```

This technical implementation guide provides a solid foundation for building the BusBroker MVP. Remember to focus on core features first and iterate based on user feedback.