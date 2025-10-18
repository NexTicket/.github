# NexTicket - Event Management & Ticketing Platform

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D16.0.0-brightgreen)](https://nodejs.org)
[![Next.js](https://img.shields.io/badge/next.js-15.0-black)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue)](https://www.typescriptlang.org)
[![Organization](https://img.shields.io/badge/GitHub-NexTicket-181717?logo=github)](https://github.com/NexTicket)

A comprehensive event management and ticketing platform built with modern microservices architecture. NexTicket enables organizers to create events, manage venues, sell tickets, and handle check-ins efficiently.

## Github Organization Link : [text](https://github.com/NexTicket)
## Deployed Link :  [text](https://nexticket-delta.vercel.app/)

## 📁 Repository Structure

NexTicket is organized as a **GitHub Organization** with separate repositories for each service:

- **[Frontend](https://github.com/NexTicket/Frontend)** - Next.js web application
- **[ApiGateway](https://github.com/NexTicket/ApiGateway)** - API Gateway and authentication layer
- **[Event_and_Venue_Service](https://github.com/NexTicket/Event_and_Venue_Service)** - Event and venue management
- **[User-Service](https://github.com/NexTicket/User_Service)** - User management and authentication
- **[Ticket_and_Order_Service](https://github.com/NexTicket/Ticket_and_Order_Service)** - Ticket and order processing
- **[Notification_Service](https://github.com/NexTicket/Notification_Service)** - Push notifications and alerts

Each repository is independently deployable and maintainable, following microservices best practices.

## 🏗️ Architecture Overview

NexTicket follows a **microservices architecture** with the following components:

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js)                       │
│                    Hosted on Vercel / Cloud Run                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway (Node.js)                       │
│          • Firebase Authentication & Token Verification          │
│          • Request Routing & Load Balancing                      │
│          • Rate Limiting & CORS Management                       │
└─────┬──────────┬──────────┬──────────┬──────────┬───────────────┘
      │          │          │          │          │
      ▼          ▼          ▼          ▼          ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ 
│  Event   │ │   User   │ │  Ticket  │ │  Notif   │ 
│ Service  │ │ Service  │ │ Service  │ │ Service  │ 
│          │ │          │ │          │ │          │
│PostgreSQL│ │Firestore │ │PostgreSQL│ │PostgreSQL│ 
└──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### Key Architectural Patterns

- **API Gateway Pattern**: Centralized authentication, routing, and request handling
- **Service-to-Service Communication**: X-User-* headers for authenticated context propagation
- **Multi-Tenancy**: Tenant isolation for organizers, venues, and events
- **Role-Based Access Control (RBAC)**: Admin, Organizer, Venue Owner, Event Admin, Checkin Officer, Customer roles
- **Cloud-Native**: Containerized services deployed on Google Cloud Run

## 📦 Services Overview

### 1. Frontend (Next.js 15)
**Repository:** [github.com/NexTicket/Frontend](https://github.com/NexTicket/Frontend)  
**Tech Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui  
**Deployment:** Vercel / Cloud Run  
**Port:** 3000 (dev)

**Features:**
- Server-side rendering (SSR) and static site generation (SSG)
- Firebase client authentication
- Admin dashboard for user management and event approval
- Organizer dashboard for event creation and staff assignment
- Customer portal for browsing events and purchasing tickets
- Check-in officer and event admin interfaces
- Real-time notifications and booking management

**Key Scripts:**
```bash
npm run dev          # Start development server
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
```

### 2. API Gateway
**Repository:** [github.com/NexTicket/ApiGateway](https://github.com/NexTicket/ApiGateway)  
**Tech Stack:** Node.js, Express.js, Firebase Admin SDK  
**Deployment:** Google Cloud Run  
**Port:** 5050 (dev)

**Responsibilities:**
- Firebase token verification and validation
- Extract user claims (uid, email, role) and forward as headers
- Route requests to appropriate backend services
- CORS management and security headers
- Health checks and monitoring

**Authentication Flow:**
```
1. Client sends: Authorization: Bearer <firebase-token>
2. Gateway verifies token with Firebase Admin SDK
3. Gateway extracts: uid, email, role (from custom claims)
4. Gateway forwards: X-User-ID, X-User-Email, X-User-Role headers
5. Backend services trust these headers
```

**Key Scripts:**
```bash
npm start            # Start server
npm run dev          # Start with nodemon
```

### 3. Event and Venue Service
**Repository:** [github.com/NexTicket/Event_and_Venue_Service](https://github.com/NexTicket/Event_and_Venue_Service)  
**Tech Stack:** Node.js, TypeScript, Express.js, Prisma, PostgreSQL  
**Deployment:** Google Cloud Run (asia-south1)  
**Port:** 8080 (dev)
**Deployment:** Google Cloud Run (asia-south1)  
**Port:** 8080 (dev)

**Database:** PostgreSQL (via Prisma ORM)

**Core Entities:**
- **Tenant**: Multi-tenant isolation (organizers, venue owners)
- **Venue**: Physical locations with seating layouts
- **Events**: Movies and events with dates, times, categories
- **Seat Layout**: Configurable seating with sections and pricing
- **Seat Reservations**: Real-time seat locking and booking

**Features:**
- Event creation, approval workflow (admin approval required)
- Venue management with capacity and seat layouts
- Staff assignment (event admins, checkin officers)
- Multi-tier pricing (VIP, Premium, Regular)
- Tenant auto-creation and management
- Real-time seat availability

**Key Scripts:**
```bash
npm run dev          # Start dev server with tsx watch
npm run build        # TypeScript compilation
npm test             # Run Jest tests
npx prisma migrate dev    # Run database migrations
npx prisma studio    # Open Prisma Studio GUI
```

**API Endpoints:**
- `GET /api/events` - List all events (approved for public, all for admin)
- `POST /api/events` - Create event (organizer/admin)
- `GET /api/venues` - List venues
- `POST /api/venues` - Create venue
- `GET /api/my-venues` - Get venues owned by authenticated user
- `POST /api/tenants/ensure` - Ensure tenant exists (service-to-service)

### 4. User Service
**Repository:** [github.com/NexTicket/User_Service](https://github.com/NexTicket/User_Service)  
**Tech Stack:** Node.js, TypeScript, Express.js, Firestore, Firebase Admin SDK  
**Deployment:** Local / Cloud Run  
**Port:** 4001 (dev)

**Database:** Firestore (Firebase)

**Core Responsibilities:**
- User profile management (create, read, update)
- Firebase custom claims management (`role` claim)
- Role request and approval workflow
- Tenant creation coordination with Event Service
- Firebase user listing for staff assignment
- Admin bootstrapping

**User Roles:**
- `admin` - Full system access, approve roles/events
- `organizer` - Create events, manage staff
- `venue_owner` - Manage venues
- `event_admin` - Manage assigned events
- `checkin_officer` - Check-in attendees
- `customer` - Default role, book tickets

**Key Scripts:**
```bash
npm run dev          # Start dev server
npm run build        # TypeScript compilation
npm test             # Run tests
```

**API Endpoints:**
- `POST /api/users/set-claims` - Set Firebase custom claims (admin only)
- `POST /api/users/bootstrap-admin` - Bootstrap first admin user
- `POST /api/users/ensure-tenant` - Ensure user has tenant record
- `POST /api/users/fetch-firebase-users` - Get users by role (admin/organizer)
- `GET /api/users/:uid` - Get user profile
- `POST /api/users` - Create user profile

### 5. Ticket and Order Service
**Repository:** [github.com/NexTicket/Ticket_and_Order_Service](https://github.com/NexTicket/Ticket_and_Order_Service)  
**Tech Stack:** Python 3.10+, FastAPI, SQLite, Firebase Admin SDK  
**Deployment:** Local / Cloud Run  
**Port:** 8000 (dev)

**Database:** SQLite (local development)

**Core Responsibilities:**
- Ticket creation and management
- Order processing and payment integration
- QR code generation for tickets
- Ticket validation and check-in
- Order history and analytics

**Key Scripts:**
```bash
python main.py       # Start FastAPI server
pip install -r requirements.txt  # Install dependencies
```

**API Endpoints:**
- `POST /api/tickets` - Create ticket
- `GET /api/tickets/:id` - Get ticket details
- `POST /api/orders` - Create order
- `GET /api/orders/user/:uid` - Get user orders

### 6. Notification Service
**Repository:** [github.com/NexTicket/Notification_Service](https://github.com/NexTicket/Notification_Service)  
**Tech Stack:** Node.js, Firebase Cloud Messaging (FCM)  
**Port:** 6000 (dev)

**Features:**
- Push notifications for order confirmations
- Event reminders and updates
- Admin notifications for pending approvals
- Email notifications (planned)

## 🚀 Getting Started

### Prerequisites

- **Node.js** >= 16.0.0
- **npm** or **pnpm**
- **Python** 3.10+ (for Ticket Service)
- **PostgreSQL** (for Event Service)
- **Firebase Project** with Authentication and Firestore enabled
- **Google Cloud Project** (for Cloud Run deployment)

### Environment Setup

#### 1. Clone the Repositories

Since NexTicket is organized as separate repositories under the [NexTicket GitHub Organization](https://github.com/NexTicket), clone each service you need:

```bash
# Clone all repositories
git clone https://github.com/NexTicket/Frontend.git
git clone https://github.com/NexTicket/ApiGateway.git
git clone https://github.com/NexTicket/Event_and_Venue_Service.git
git clone https://github.com/NexTicket/User_Service.git
git clone https://github.com/NexTicket/Ticket_and_Order_Service.git
git clone https://github.com/NexTicket/Notification_Service.git

# Or clone specific services as needed
git clone https://github.com/NexTicket/Frontend.git
cd Frontend
```

#### 2. Firebase Configuration

1. Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Firebase Authentication** (Email/Password, Google, etc.)
3. Enable **Firestore Database**
4. Generate a **Firebase Admin SDK service account key**:
   - Go to Project Settings → Service Accounts
   - Click "Generate new private key"
   - Save as `firebase-service-account.json` in each service directory

5. Get your **Firebase Web Config**:
   - Go to Project Settings → General → Your apps
   - Copy the config object

#### 3. Environment Variables

#### 3. Environment Variables

Create `.env` files in each repository:

**Frontend** (`.env.local` in Frontend repo):
```env
# Firebase Client Config
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# API Gateway URL
NEXT_PUBLIC_API_GATEWAY_URL=http://localhost:5050

# Service URLs (via Gateway)
NEXT_PUBLIC_EVENT_SERVICE_URL=http://localhost:5050/event_service
NEXT_PUBLIC_USER_SERVICE_URL=http://localhost:5050/user_service
NEXT_PUBLIC_TICKET_SERVICE_URL=http://localhost:5050/ticket_service
```

**API Gateway** (`.env` in ApiGateway repo):
```env
PORT=5050
NODE_ENV=development

# Firebase Admin
FIREBASE_PROJECT_ID=your_project_id

# Service URLs
EVENT_SERVICE_URL=http://localhost:8080
USER_SERVICE_URL=http://localhost:4001
TICKET_SERVICE_URL=http://localhost:8000
NOTIFICATION_SERVICE_URL=http://localhost:6000

# CORS
CORS_ORIGIN=http://localhost:3000
```

**Event Service** (`.env` in Event_and_Venue_Service repo):
```env
PORT=8080
NODE_ENV=development

# PostgreSQL Database
DATABASE_URL="postgresql://user:password@localhost:5432/nexticket?schema=public"

# Cloudinary (for image uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# User Service URL
USER_SERVICE_URL=http://localhost:4001
```

**User Service** (`.env` in User-Service repo):
```env
PORT=4001
NODE_ENV=development

# Firebase Admin
FIREBASE_PROJECT_ID=your_project_id

# Event Service URL
EVENT_SERVICE_URL=http://localhost:8080
```

**Ticket Service** (`.env` in Ticket_and_Order_Service repo):
```env
PORT=8000
DATABASE_URL=sqlite:///./ticket_service.db

# Firebase Admin
FIREBASE_PROJECT_ID=your_project_id
```

#### 4. Database Setup

**PostgreSQL (Event Service):**
```bash
cd Event_and_Venue_Service  # Navigate to the Event_and_Venue_Service repository

# Install dependencies
npm install

# Run Prisma migrations
npx prisma migrate dev

# (Optional) Seed database
npx prisma db seed

# Open Prisma Studio to view data
npx prisma studio
```

**Firestore (User Service):**
- Firestore is automatically provisioned via Firebase Console
- No manual setup required
- Collections: `users`, `roleRequests`

**SQLite (Ticket Service):**
```bash
cd Ticket_and_Order_Service  # Navigate to the Ticket_and_Order_Service repository
pip install -r requirements.txt
# Database auto-created on first run
python main.py
```

### Running Services Locally

Each service runs in its own repository. Open separate terminal windows for each:

#### Option 1: Run All Services Individually

**Terminal 1 - API Gateway:**
```bash
cd ApiGateway  # Navigate to the ApiGateway repository
npm install
npm start
# Running on http://localhost:5050
```

**Terminal 2 - Frontend:**
```bash
cd Frontend  # Navigate to the Frontend repository
npm install
npm run dev
# Running on http://localhost:3000
```

**Terminal 3 - Event Service:**
```bash
cd Event_and_Venue_Service  # Navigate to the Event_and_Venue_Service repository
npm install
npm run dev
# Running on http://localhost:8080
```

**Terminal 4 - User Service:**
```bash
cd User_Service  # Navigate to the User-Service repository
npm install
npm run dev
# Running on http://localhost:4001
```

**Terminal 5 - Ticket Service:**
```bash
cd Ticket_and_Order_Service  # Navigate to the Ticket_and_Order_Service repository
pip install -r requirements.txt
python main.py
# Running on http://localhost:8000
```

#### Option 2: Use Docker Compose (Coming Soon)
```bash
docker-compose up
```

### First-Time Setup: Bootstrap Admin

1. Open the frontend: `http://localhost:3000`
2. Sign up with your admin email (e.g., `admin@nexticket.com`)
3. Go to Admin Dashboard → Users
4. Click "Bootstrap My Admin Role" button
5. Logout and login again to refresh your token
6. You now have admin access to approve users and events

## 🔐 Authentication & Authorization

### Authentication Flow

```
┌─────────┐      ┌──────────────┐      ┌─────────────┐      ┌─────────────┐
│ Client  │──1──▶│   Firebase   │──2──▶│ API Gateway │──3──▶│  Services   │
│         │      │     Auth     │      │             │      │             │
└─────────┘      └──────────────┘      └─────────────┘      └─────────────┘

1. Client authenticates with Firebase (email/password, Google, etc.)
2. Firebase returns JWT token with custom claims (role)
3. Client sends token in Authorization header
4. API Gateway verifies token with Firebase Admin SDK
5. Gateway extracts uid, email, role and forwards as X-User-* headers
6. Services trust headers and enforce role-based access control
```

### Custom Claims

Firebase custom claims store the user's role:
```json
{
  "role": "organizer"
}
```

**Important:** Custom claims are set by admins via the User Service endpoint:
```
POST /user_service/api/users/set-claims
Body: { "firebaseUid": "...", "claims": { "role": "organizer" } }
```

**Users must logout and login after role changes to get new token with updated claims.**


## 🗄️ Database Schema

### Event Service (PostgreSQL - Prisma)

**Tenant Table:**
```prisma
model Tenant {
  id          Int      @id @default(autoincrement())
  name        String
  firebaseUid String   @unique
  email       String?
  role        String?
  venues      Venue[]
  events      Events[]
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

**Events Table:**
```prisma
model Events {
  id                  Int      @id @default(autoincrement())
  title               String
  description         String?
  startDate           DateTime
  endDate             DateTime?
  startTime           String?
  endTime             String?
  category            String
  type                EventType // MOVIE | EVENT
  status              EventStatus @default(PENDING) // PENDING | APPROVED | REJECTED
  image               String?
  venueId             Int?
  tenantId            Int
  eventAdminUid       String?
  checkinOfficerUids  String[] // Array of Firebase UIDs
  tenant              Tenant   @relation(fields: [tenantId], references: [id])
  venue               Venue?   @relation(fields: [venueId], references: [id])
  seatReservations    SeatReservation[]
  createdAt           DateTime @default(now())
  updatedAt           DateTime @updatedAt
}
```

**Venue Table:**
```prisma
model Venue {
  id          Int      @id @default(autoincrement())
  name        String
  location    String
  capacity    Int
  description String?
  image       String?
  tenantId    Int
  tenant      Tenant   @relation(fields: [tenantId], references: [id])
  events      Events[]
  seatLayouts SeatLayout[]
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### User Service (Firestore)

**users Collection:**
```typescript
{
  uid: string,              // Firebase UID
  email: string,
  displayName?: string,
  firstName?: string,
  lastName?: string,
  role: string,             // admin | organizer | venue_owner | event_admin | checkin_officer | customer
  phoneNumber?: string,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**roleRequests Collection:**
```typescript
{
  id: string,
  uid: string,              // Firebase UID
  email: string,
  requestedRole: string,
  status: string,           // pending | approved | rejected
  reason?: string,
  createdAt: Timestamp,
  processedAt?: Timestamp,
  processedBy?: string      // Admin UID
}
```

### Ticket Service (SQLite)

**Tickets Table:**
```sql
CREATE TABLE tickets (
    id INTEGER PRIMARY KEY,
    event_id INTEGER,
    user_uid TEXT,
    seat_number TEXT,
    price REAL,
    qr_code TEXT,
    status TEXT,  -- active | used | cancelled
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

## 🚢 Deployment

### Google Cloud Run Deployment

#### Prerequisites
- Google Cloud SDK installed
- Docker installed
- GCP project created with billing enabled
- Cloud Run API enabled

#### Deploy Event Service

```bash
cd Event_and_Venue_Service

# Build Docker image
docker build -t gcr.io/YOUR_PROJECT_ID/event-service .

# Push to Google Container Registry
docker push gcr.io/YOUR_PROJECT_ID/event-service

# Deploy to Cloud Run
gcloud run deploy event-and-venue-service \
  --image gcr.io/YOUR_PROJECT_ID/event-service \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars "DATABASE_URL=YOUR_POSTGRES_URL,NODE_ENV=production"
```

#### Deploy API Gateway

```bash
cd ApiGateway

# Build and deploy
docker build -t gcr.io/YOUR_PROJECT_ID/api-gateway .
docker push gcr.io/YOUR_PROJECT_ID/api-gateway

gcloud run deploy api-gateway \
  --image gcr.io/YOUR_PROJECT_ID/api-gateway \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars "EVENT_SERVICE_URL=https://event-service-url,USER_SERVICE_URL=https://user-service-url"
```

#### Deploy Frontend (Vercel)

```bash
cd Frontend

# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Or connect GitHub repo to Vercel for automatic deployments
```

### Environment Variables for Production

Update `.env` files with production URLs:
- Replace `localhost` URLs with Cloud Run service URLs
- Use production Firebase project
- Configure production database (Cloud SQL for PostgreSQL)
- Set up Cloud Storage for images
- Enable Cloud Run authentication if needed

## 🧪 Testing

### Event Service Tests
```bash
cd Event_and_Venue_Service
npm test                    # Run all tests
npm test -- --coverage      # With coverage report
```

### Integration Tests
```bash
# Test cross-service flows
node test-seat-reservation-workflow.js
node test-multi-user-booking.js
node test-cross-service.js
```

### Manual Testing Workflows

**1. Create Organizer and Event:**
```bash
# 1. Sign up as new user
# 2. Admin approves user with 'organizer' role
# 3. User logs out and back in
# 4. Create event via organizer dashboard
# 5. Admin approves event
# 6. Event appears in public listing
```

**2. Seat Reservation Flow:**
```bash
# 1. Browse approved events
# 2. Select event and venue with seat layout
# 3. Choose available seats
# 4. Reserve seats (temporary lock)
# 5. Complete payment
# 6. Seats marked as booked
```

## 🐛 Troubleshooting

### Common Issues

#### 1. **401 Unauthorized / Missing Custom Claims**
**Symptom:** User authenticated but gets 401 on protected routes, API Gateway logs show role: 'customer' for organizer

**Solution:**
- Verify custom claims set: Admin must call `POST /user_service/api/users/set-claims`
- User must **logout and login** to refresh token with new claims
- Check token in browser console:
  ```javascript
  const token = await firebase.auth().currentUser.getIdTokenResult()
  console.log(token.claims.role) // Should show correct role
  ```

#### 2. **Event Creation Fails: "Tenant ID is missing or invalid"**
**Symptom:** Organizer gets 400 error when creating events

**Solution:**
- Ensure tenant exists: Call `POST /user_service/api/users/ensure-tenant`
- Event Service will now auto-create tenant as fallback (recent fix)
- Check Event Service logs for tenant creation attempts
- Verify User Service → Event Service connectivity

#### 3. **Services Can't Connect**
**Symptom:** API Gateway can't reach backend services, connection refused

**Solution:**
- Verify all services are running on correct ports
- Check `.env` files have correct service URLs
- For Cloud Run: verify service URLs are public or properly authenticated
- Check firewall/security group rules

#### 4. **Prisma Migration Errors**
**Symptom:** Prisma can't connect to database, migration fails

**Solution:**
```bash
# Reset database (development only)
npx prisma migrate reset

# Generate Prisma Client
npx prisma generate

# Run migrations
npx prisma migrate dev
```

#### 5. **Firebase Admin SDK Errors**
**Symptom:** "Failed to initialize Firebase Admin SDK" or auth errors

**Solution:**
- Verify `firebase-service-account.json` exists in service directory
- Check file permissions (should be readable)
- Verify Firebase project ID matches in service account JSON
- For Cloud Run: use Secret Manager to store service account key

### Debug Tips

**Enable Verbose Logging:**
```bash
# API Gateway
DEBUG=express:* npm start

# Event Service
LOG_LEVEL=debug npm run dev
```

**Check Service Health:**
```bash
# API Gateway
curl http://localhost:5050/health

# Event Service
curl http://localhost:8080/api/health

# User Service
curl http://localhost:4001/api/health
```

**Inspect Database:**
```bash
# PostgreSQL (Event Service)
npx prisma studio

# Firestore (User Service)
# Visit Firebase Console → Firestore

# SQLite (Ticket Service)
sqlite3 ticket_service.db
```

## 📚 API Documentation

### API Gateway Routes

All routes are prefixed and proxied:

| Route Prefix | Target Service | Example |
|-------------|----------------|---------|
| `/event_service/*` | Event & Venue Service | `/event_service/api/events` |
| `/user_service/*` | User Service | `/user_service/api/users` |
| `/ticket_service/*` | Ticket & Order Service | `/ticket_service/api/tickets` |
| `/notification_service/*` | Notification Service | `/notification_service/api/notify` |

### Key Endpoints

**Authentication (via API Gateway):**
- `POST /auth/signup` - Create new user account
- `POST /auth/login` - Login user
- `POST /auth/logout` - Logout user
- `GET /auth/verify` - Verify token

**Events (Event Service):**
- `GET /event_service/api/events` - List events (public: approved only, admin: all)
- `GET /event_service/api/events?status=PENDING` - List pending events (admin only)
- `POST /event_service/api/events` - Create event (organizer/admin)
- `GET /event_service/api/events/:id` - Get event details
- `PUT /event_service/api/events/:id` - Update event
- `PATCH /event_service/api/events/:id/approve` - Approve event (admin)
- `PATCH /event_service/api/events/:id/reject` - Reject event (admin)

**Venues (Event Service):**
- `GET /event_service/api/venues` - List all venues
- `POST /event_service/api/venues` - Create venue (venue_owner/admin)
- `GET /event_service/api/my-venues` - Get my venues (authenticated)
- `GET /event_service/api/venues/:id` - Get venue details
- `PUT /event_service/api/venues/:id` - Update venue

**Users (User Service):**
- `GET /user_service/api/users/:uid` - Get user profile
- `POST /user_service/api/users` - Create user profile
- `PUT /user_service/api/users/:uid` - Update user profile
- `POST /user_service/api/users/set-claims` - Set custom claims (admin)
- `POST /user_service/api/users/bootstrap-admin` - Bootstrap admin user
- `POST /user_service/api/users/ensure-tenant` - Ensure tenant exists
- `POST /user_service/api/users/fetch-firebase-users` - List users by role

**Tickets (Ticket Service):**
- `GET /ticket_service/api/tickets` - List all tickets
- `POST /ticket_service/api/tickets` - Create ticket
- `GET /ticket_service/api/tickets/:id` - Get ticket details
- `POST /ticket_service/api/orders` - Create order
- `GET /ticket_service/api/orders/user/:uid` - Get user orders

For detailed API documentation, see [PUBLIC_API_ROUTES_REFERENCE.md](PUBLIC_API_ROUTES_REFERENCE.md)

## 🛠️ Development Workflows

### Adding a New Feature

1. **Fork the relevant repository** (or create feature branch if you have write access)

2. **Create feature branch:**
   ```bash
   cd <repository-name>  # e.g., cd Frontend
   git checkout -b feature/new-feature-name
   ```

3. **Make changes in the service**

4. **Update database schema (if needed in Event Service):**
   ```bash
   cd Event_and_Venue_Service
   # Edit prisma/schema.prisma
   npx prisma migrate dev --name add_new_field
   ```

5. **Test locally:**
   ```bash
   npm test
   # Manual testing
   ```

6. **Commit and push:**
   ```bash
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/new-feature-name
   ```

7. **Create pull request to the respective repository**

### Database Migrations

**Event Service (Prisma):**
```bash
# Create migration
npx prisma migrate dev --name migration_name

# Apply migrations in production
npx prisma migrate deploy

# Reset database (dev only)
npx prisma migrate reset
```

### Adding New API Endpoint

1. **Define route in service** (`routes/`)
2. **Implement controller** (`controllers/`)
3. **Add middleware** (auth, validation) (`middlewares/`)
4. **Update API Gateway proxy** (if needed)
5. **Add tests**
6. **Update API documentation**

## 🤝 Contributing

We welcome contributions to any of the NexTicket repositories! Please follow these guidelines:

### Code Style

- **TypeScript/JavaScript**: Follow ESLint config, use Prettier
- **Python**: Follow PEP 8, use Black formatter
- **Commits**: Use conventional commits (feat, fix, docs, etc.)

### Pull Request Process

1. Fork the specific repository you want to contribute to
2. Create feature branch from `main`
3. Make changes with clear, descriptive commits
4. Write/update tests
5. Ensure all tests pass
6. Update documentation
7. Submit pull request to the respective repository with detailed description

### Repositories

Each service has its own repository under the [NexTicket Organization](https://github.com/NexTicket):

- **Frontend Issues**: [github.com/NexTicket/Frontend/issues](https://github.com/NexTicket/Frontend/issues)
- **API Gateway Issues**: [github.com/NexTicket/ApiGateway/issues](https://github.com/NexTicket/ApiGateway/issues)
- **Event Service Issues**: [github.com/NexTicket/Event_and_Venue_Service/issues](https://github.com/NexTicket/Event_and_Venue_Service/issues)
- **User Service Issues**: [github.com/NexTicket/User_Service/issues](https://github.com/NexTicket/User_Service/issues)
- **Ticket Service Issues**: [github.com/NexTicket/Ticket_and_Order_Service/issues](https://github.com/NexTicket/Ticket_and_Order_Service/issues)
- **Notification Service Issues**: [github.com/NexTicket/Notification_Service/issues](https://github.com/NexTicket/Notification_Service/issues)

### Branch Naming Convention

- `feature/feature-name` - New features
- `fix/bug-description` - Bug fixes
- `docs/documentation-update` - Documentation
- `refactor/refactor-description` - Code refactoring
- `test/test-description` - Test additions/updates

## 📄 License

This project is licensed under the MIT License - see the LICENSE file in each repository for details.

## 🙏 Acknowledgments

- Next.js and React teams for amazing frameworks
- Firebase for authentication and database
- Prisma for database ORM
- shadcn/ui for beautiful UI components
- Google Cloud for hosting infrastructure

## 📞 Support

- **Organization**: [github.com/NexTicket](https://github.com/NexTicket)
- **Report Issues**: Open an issue in the specific repository
- **Email**: support@nexticket.com


---

**Built by the NexTicket Team**

