# BusBroker Quick-Start Development Guide

## 🚀 Get Started in 15 Minutes

This guide will help you set up the BusBroker development environment and have the MVP running locally.

### Prerequisites Checklist
- [ ] Node.js 20.x LTS installed
- [ ] Docker Desktop installed and running
- [ ] Git installed
- [ ] VS Code or preferred IDE

### Step 1: Clone and Setup (2 minutes)

```bash
# Create project directory
mkdir busbroker && cd busbroker

# Initialize git
git init
git remote add origin <your-repo-url>

# Create basic structure
mkdir backend frontend
touch docker-compose.yml .gitignore README.md
```

### Step 2: Backend Setup (5 minutes)

```bash
cd backend

# Initialize NestJS project
npx @nestjs/cli new . --skip-git --package-manager npm --strict

# Install all dependencies at once
npm install @nestjs/passport passport passport-jwt @nestjs/jwt @nestjs/config @nestjs/swagger @prisma/client prisma bcrypt class-validator class-transformer @nestjs-modules/mailer nodemailer @nestjs/throttler redis ioredis @nestjs/cache-manager cache-manager-ioredis

# Install dev dependencies
npm install -D @types/bcrypt @types/passport-jwt @types/nodemailer

# Initialize Prisma
npx prisma init
```

### Step 3: Frontend Setup (3 minutes)

```bash
cd ../frontend

# Create React app
npx create-react-app . --template typescript

# Install all dependencies
npm install react-router-dom axios antd @ant-design/icons react-hook-form yup @hookform/resolvers react-query zustand date-fns

# Install dev dependencies
npm install -D @types/react-router-dom
```

### Step 4: Docker Environment (2 minutes)

Create `docker-compose.yml` in root:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: busbroker
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

Start services:
```bash
docker-compose up -d
```

### Step 5: Quick Configuration (3 minutes)

#### Backend `.env`:
```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/busbroker"
JWT_SECRET=your-super-secret-jwt-key-change-this
PORT=3000
REDIS_HOST=localhost
REDIS_PORT=6379
```

#### Frontend `.env`:
```env
REACT_APP_API_URL=http://localhost:3000/api
PORT=3001
```

#### Update `backend/prisma/schema.prisma`:
Copy the complete schema from the Technical Implementation Guide.

### Step 6: Initialize Database

```bash
cd backend

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev --name init

# Seed database (create seed file first)
npx prisma db seed
```

### Step 7: Start Development Servers

Terminal 1 (Backend):
```bash
cd backend
npm run start:dev
```

Terminal 2 (Frontend):
```bash
cd frontend
npm start
```

### Verify Everything Works

1. **Backend API**: http://localhost:3000/api
2. **Frontend**: http://localhost:3001
3. **Swagger Docs**: http://localhost:3000/api/docs

### Default Login Credentials

- **Admin**: admin@busbroker.com / admin123
- **Operator**: operator@busbroker.com / operator123
- **Customer**: customer@example.com / customer123

---

## 🏗️ MVP Feature Checklist

### Week 1-2: Foundation
- [ ] Project setup and configuration
- [ ] Database schema implementation
- [ ] Authentication system (JWT + Google OAuth)
- [ ] Basic user management

### Week 3-4: Customer Features
- [ ] Multi-step quotation form
- [ ] Instant pricing calculation
- [ ] Customer dashboard
- [ ] Booking history view

### Week 5-6: Operator Features
- [ ] Operator dashboard
- [ ] Booking management (CRUD)
- [ ] Status workflow implementation
- [ ] Email notification system

### Week 7-8: Admin & Documents
- [ ] Admin dashboard
- [ ] Pricing configuration
- [ ] PDF generation
- [ ] Excel upload for pricing

### Week 9-10: Integration & Polish
- [ ] Email templates
- [ ] Error handling
- [ ] Loading states
- [ ] Form validations

### Week 11-12: Testing & Deployment
- [ ] Unit tests
- [ ] E2E tests
- [ ] Performance optimization
- [ ] Production deployment

---

## 📁 Essential Files to Create

### 1. Basic Prisma Seed (`backend/prisma/seed.ts`)

```typescript
import { PrismaClient } from '@prisma/client';
import * as bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  const passwordHash = await bcrypt.hash('admin123', 10);

  await prisma.user.create({
    data: {
      email: 'admin@busbroker.com',
      passwordHash,
      name: 'Admin User',
      role: 'ADMIN',
    },
  });
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

Add to `package.json`:
```json
"prisma": {
  "seed": "ts-node prisma/seed.ts"
}
```

### 2. Basic App Module (`backend/src/app.module.ts`)

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

### 3. Basic Frontend App (`frontend/src/App.tsx`)

```typescript
import React from 'react';
import { ConfigProvider } from 'antd';
import ptPT from 'antd/locale/pt_PT';
import 'antd/dist/reset.css';

function App() {
  return (
    <ConfigProvider locale={ptPT}>
      <div className="App">
        <h1>BusBroker MVP</h1>
      </div>
    </ConfigProvider>
  );
}

export default App;
```

---

## 🛠️ Common Development Tasks

### Add a New API Endpoint

```bash
# Generate a new module
cd backend
nest g module bookings
nest g controller bookings
nest g service bookings
```

### Add a New Frontend Page

```bash
cd frontend/src/pages
mkdir NewPage
touch NewPage/index.tsx NewPage/styles.css
```

### Run Database Migrations

```bash
cd backend

# Create a new migration
npx prisma migrate dev --name add_new_field

# Reset database (development only!)
npx prisma migrate reset
```

### Update Dependencies

```bash
# Backend
cd backend
npm update
npm audit fix

# Frontend
cd frontend
npm update
npm audit fix
```

---

## 🐛 Troubleshooting

### Problem: Database connection failed
```bash
# Check if PostgreSQL is running
docker-compose ps

# Restart PostgreSQL
docker-compose restart postgres

# Check logs
docker-compose logs postgres
```

### Problem: Port already in use
```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 <PID>

# Or change port in .env file
```

### Problem: Prisma client not generated
```bash
cd backend
npx prisma generate
npm run build
```

### Problem: CORS errors in frontend
Add to backend `main.ts`:
```typescript
app.enableCors({
  origin: 'http://localhost:3001',
  credentials: true,
});
```

---

## 📚 Useful Commands Reference

```bash
# Start everything
docker-compose up -d
cd backend && npm run start:dev
cd frontend && npm start

# Stop everything
docker-compose down
# Ctrl+C in terminal windows

# View logs
docker-compose logs -f postgres
docker-compose logs -f redis

# Database operations
npx prisma studio        # Visual database editor
npx prisma migrate dev   # Run migrations
npx prisma db seed       # Seed database

# Testing
npm test                 # Unit tests
npm run test:e2e        # E2E tests

# Build for production
cd backend && npm run build
cd frontend && npm run build
```

---

## 🚢 Next Steps

1. **Set up CI/CD**: Configure GitHub Actions for automated testing
2. **Add monitoring**: Integrate Sentry for error tracking
3. **Configure staging**: Set up a staging environment
4. **Documentation**: Generate API documentation with Swagger
5. **Security**: Run security audit and fix vulnerabilities

---

## 💡 Pro Tips

1. **Use VS Code Extensions**:
   - Prisma
   - ESLint
   - Prettier
   - Thunder Client (API testing)

2. **Git Commit Convention**:
   ```
   feat: Add user authentication
   fix: Resolve booking status update issue
   docs: Update API documentation
   chore: Update dependencies
   ```

3. **Keep It Simple**: Focus on MVP features only. Avoid premature optimization.

4. **Test Early**: Write tests as you build features, not after.

5. **Document as You Go**: Update README with any setup changes.

---

## 📞 Getting Help

- **NestJS Docs**: https://docs.nestjs.com
- **React Docs**: https://react.dev
- **Prisma Docs**: https://www.prisma.io/docs
- **Ant Design**: https://ant.design

Remember: The goal is to have a working MVP in 3 months. Focus on core features, keep the code clean, and iterate based on feedback.

Happy coding! 🚀