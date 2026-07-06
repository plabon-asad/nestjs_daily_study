# 🚀 NestJS Fast-Track Syllabus & MVP Roadmap
> **A practical, action-oriented guide designed for developers with prior Node.js/Express experience to master NestJS and build a real-time MVP in 5 Days.**

---

## 📌 Syllabus Overview
This syllabus skips unnecessary theories and focuses heavily on NestJS best practices, core building blocks, enterprise architecture, and real-time event-driven systems using the Nest CLI.

---

## 📅 5-Day Fast-Track Learning Path

### 🔹 Day 1: Core Architecture & CLI Magic
* **Concepts:** Modules (`@Module`), Controllers (`@Controller`), Providers/Services (`@Injectable`), Dependency Injection (DI).
* **🎯 Tasks:**
  - [ ] Install Nest CLI globally: `npm i -g @nestjs/cli`
  - [ ] Initialize a new project: `nest new ride-sharing-backend`
  - [ ] Explore the directory structure and understand how `main.ts` bootstraps the `AppModule`.
  - [ ] Generate a complete boilerplate resource using CLI: `nest g resource modules/trips`
  - [ ] Write your first custom `GET` and `POST` endpoints inside the generated controller.

### 🔹 Day 2: Request Validation, DTOs & Exception Handling
* **Concepts:** Data Transfer Objects (DTOs), Data Transformation, Global Validation Pipes, Built-in HTTP Exceptions.
* **🎯 Tasks:**
  - [ ] Install validation packages: `npm i --save class-validator class-transformer`
  - [ ] Bind `ValidationPipe` globally in `main.ts` using `app.useGlobalPipes(new ValidationPipe({ whitelist: true }))`.
  - [ ] Create a `CreateTripDto` with strict decorators like `@IsString()`, `@IsNumber()`, `@IsNotEmpty()`, and `@IsEnum()`.
  - [ ] Test malformed requests via Postman/Insomnia and observe NestJS automatically returning structural `400 Bad Request` responses.

### 🔹 Day 3: Database Integration & Environment Configuration
* **Concepts:** ConfigModule, Database Object Relational Mapping (ORM) via Prisma or TypeORM, Entities/Schemas.
* **🎯 Tasks:**
  - [ ] Install configuration module: `npm i --save @nestjs/config`
  - [ ] Setup `ConfigModule.forRoot({ isGlobal: true })` in your root module to manage `.env` files safely.
  - [ ] Choose and integrate an ORM (Prisma or TypeORM) with a database (PostgreSQL/MySQL/MongoDB).
  - [ ] Establish repository injections inside services to execute database operations.
  - [ ] Build a complete database-backed **CRUD** interface for managing resources.

### 🔹 Day 4: Authentication, Guards & Security
* **Concepts:** Passport Strategy, JWT Authentication, Custom Guards (`@UseGuards`), Request Context Extraction.
* **🎯 Tasks:**
  - [ ] Install auth prerequisites: `npm i --save @nestjs/jwt @nestjs/passport passport passport-jwt`
  - [ ] Create an `AuthModule` containing registration, password hashing (bcrypt), and login mechanics.
  - [ ] Implement a custom `JwtStrategy` and an accompanying `JwtAuthGuard`.
  - [ ] Protect specific trip endpoints with `@UseGuards(JwtAuthGuard)` to prevent unauthorized requests.
  - [ ] Extract user context payloads directly inside controllers using a custom `@CurrentUser()` param decorator.

### 🔹 Day 5: Real-time Architecture & Production Compilation
* **Concepts:** Event Triggers, Gateways, External Service Integration (Pusher/Socket.io), Production Builds.
* **🎯 Tasks:**
  - [ ] Setup a decoupled `PusherModule` and `PusherService` utilizing specialized dynamic environment keys.
  - [ ] Trigger custom events on channels structured explicitly around resource IDs (e.g., `trip-${tripId}`).
  - [ ] Compile your typescript application into highly optimized vanilla javascript using `npm run build`.
  - [ ] Test execution of the generated code inside the production-ready directory: `node dist/main.js`.

---

## 🏗️ The MVP Focus: Real-Time Mini Ride-Sharing Backend
Apply your daily knowledge directly into building a highly deployable Minimum Viable Product (MVP).

### 🛠️ Core Tech Stack
* **Framework:** NestJS (TypeScript)
* **Database:** PostgreSQL or MongoDB (via Prisma / TypeORM)
* **Real-time Engine:** Pusher (Dynamic channels)
* **Auth:** JWT (JSON Web Tokens)

### 📋 MVP Task List & Feature Requirements

#### 1. Authentication & User Management
- [ ] **User Registration & Roles:** Support `DRIVER` and `PASSENGER` role demarcations.
- [ ] **Secure Login:** Issue cryptographic JWT access tokens upon verification.

#### 2. Trip Management (Core CRUD)
- [ ] **Trip Creation:** Passengers can request a trip (`POST /trips`) by declaring coordinates.
- [ ] **Request Validation:** Reject invalid payloads immediately using strict DTO rules.
- [ ] **Trip Lifecycle Storage:** Log and fetch stateful trips directly from the active database.

#### 3. Real-Time Trip Synchronization (The Pusher Hook)
- [ ] **Trip Start Endpoint:** Secure driver-specific endpoint (`PATCH /trips/:id/start`).
- [ ] **Dynamic Channel Emission:** When the driver triggers this endpoint, emit an event out via Pusher to a dynamic channel named `trip-${tripId}` with an event signature `trip-started`.
- [ ] **Passenger Payload Delivery:** Send critical metadata (`tripId`, `status: "STARTED"`, `startTime`) in the message payload.

---

## 💻 Sample Implementation Code Snips

### 🛰️ 1. Real-time Pusher Service (`pusher.service.ts`)
```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as Pusher from 'pusher';

@Injectable()
export class PusherService {
  private pusher: Pusher;

  constructor(private configService: ConfigService) {
    this.pusher = new Pusher({
      appId: this.configService.get<string>('PUSHER_APP_ID'),
      key: this.configService.get<string>('PUSHER_KEY'),
      secret: this.configService.get<string>('PUSHER_SECRET'),
      cluster: this.configService.get<string>('PUSHER_CLUSTER'),
      useTLS: true,
    });
  }

  async trigger(channel: string, event: string, data: any): Promise<void> {
    await this.pusher.trigger(channel, event, data);
  }
}