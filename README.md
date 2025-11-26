# Flood Victim Connection System

A real-time emergency response platform that connects relatives searching for missing flood victims with rescue centers, volunteers, and civilians through LINE Official Account integration, intelligent chatbot, and AI-powered matching.

## 🚨 Emergency Use Case

**Problem:** During floods, relatives cannot find missing family members and don't know if they're safe.

**Solution:**

- Relatives report missing persons → Fill name + contact info
- Rescue centers/volunteers/civilians → Report found persons with location
- AI system matches → Notifies both parties → Connects them directly
- Relatives know where missing person is and how to contact them

## 🏗️ Project Structure

```text
flood-victim-connection/
├── README.md
├── package.json
├── tsconfig.json
├── .env.example
├── docker-compose.yml
│
├── src/
│   ├── api/                          # API Gateway Layer
│   │   ├── controllers/
│   │   │   ├── chatbot.controller.ts
│   │   │   ├── reports.controller.ts
│   │   │   ├── matches.controller.ts
│   │   │   └── emergency.controller.ts
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── validation.middleware.ts
│   │   │   ├── rate-limit.middleware.ts
│   │   │   └── security.middleware.ts
│   │   ├── routes/
│   │   │   ├── line-webhook.routes.ts
│   │   │   ├── api.routes.ts
│   │   │   └── websocket.routes.ts
│   │   └── gateway.ts
│   │
│   ├── services/                     # Business Logic Layer
│   │   ├── chatbot/
│   │   │   ├── chatbot.service.ts
│   │   │   ├── conversation.manager.ts
│   │   │   ├── language.detector.ts
│   │   │   └── form.collector.ts
│   │   ├── matching/
│   │   │   ├── matching.service.ts
│   │   │   ├── ai-engine.ts
│   │   │   ├── confidence.calculator.ts
│   │   │   └── ranking.service.ts
│   │   ├── notification/
│   │   │   ├── notification.service.ts
│   │   │   ├── line.messenger.ts
│   │   │   ├── sms.messenger.ts
│   │   │   └── retry.manager.ts
│   │   └── user/
│   │       ├── user.service.ts
│   │       └── session.manager.ts
│   │
│   ├── ai/                          # AI/ML Layer
│   │   ├── algorithms/
│   │   │   ├── name-matching.ts
│   │   │   ├── location-intelligence.ts
│   │   │   ├── phonetic-matching.ts
│   │   │   └── thai-language.ts
│   │   ├── models/
│   │   │   ├── confidence-model.ts
│   │   │   └── pattern-recognition.ts
│   │   └── generators/
│   │       ├── test-data.generator.ts
│   │       └── synthetic-data.ts
│   │
│   ├── data/                        # Data Layer
│   │   ├── entities/
│   │   │   ├── missing-person.entity.ts
│   │   │   ├── found-person.entity.ts
│   │   │   ├── match-record.entity.ts
│   │   │   └── user.entity.ts
│   │   ├── repositories/
│   │   │   ├── missing-person.repository.ts
│   │   │   ├── found-person.repository.ts
│   │   │   ├── match.repository.ts
│   │   │   └── user.repository.ts
│   │   ├── migrations/
│   │   │   └── [timestamp]-initial-schema.ts
│   │   └── database.ts
│   │
│   ├── integrations/                # External Services
│   │   ├── line/
│   │   │   ├── line-api.client.ts
│   │   │   ├── webhook.handler.ts
│   │   │   └── message.builder.ts
│   │   ├── sms/
│   │   │   └── sms-gateway.client.ts
│   │   ├── emergency/
│   │   │   └── emergency-services.client.ts
│   │   └── cache/
│   │       └── redis.client.ts
│   │
│   ├── security/                    # Security Layer
│   │   ├── encryption/
│   │   │   ├── data.encryptor.ts
│   │   │   └── transmission.security.ts
│   │   ├── auth/
│   │   │   ├── jwt.handler.ts
│   │   │   └── access.control.ts
│   │   └── audit/
│   │       ├── audit.logger.ts
│   │       └── security.monitor.ts
│   │
│   ├── monitoring/                  # Monitoring & Analytics
│   │   ├── metrics/
│   │   │   ├── performance.tracker.ts
│   │   │   ├── success-rate.tracker.ts
│   │   │   └── response-time.tracker.ts
│   │   ├── logging/
│   │   │   ├── system.logger.ts
│   │   │   └── error.logger.ts
│   │   ├── alerts/
│   │   │   ├── alert.manager.ts
│   │   │   └── diagnostic.generator.ts
│   │   └── reports/
│   │       └── operational.reporter.ts
│   │
│   ├── utils/                       # Utilities
│   │   ├── validation/
│   │   │   ├── data.validator.ts
│   │   │   ├── phone.validator.ts
│   │   │   └── location.validator.ts
│   │   ├── helpers/
│   │   │   ├── date.helper.ts
│   │   │   ├── string.helper.ts
│   │   │   └── location.helper.ts
│   │   └── constants/
│   │       ├── error-codes.ts
│   │       ├── message-templates.ts
│   │       └── config.constants.ts
│   │
│   ├── types/                       # TypeScript Definitions
│   │   ├── api.types.ts
│   │   ├── database.types.ts
│   │   ├── line.types.ts
│   │   ├── matching.types.ts
│   │   └── common.types.ts
│   │
│   └── app.ts                       # Application Entry Point
│
├── tests/                           # Test Suite
│   ├── unit/
│   │   ├── services/
│   │   ├── ai/
│   │   ├── data/
│   │   └── utils/
│   ├── integration/
│   │   ├── api/
│   │   ├── line-integration/
│   │   └── database/
│   ├── property/                    # Property-Based Tests
│   │   ├── validation.properties.ts
│   │   ├── matching.properties.ts
│   │   ├── notification.properties.ts
│   │   └── security.properties.ts
│   ├── e2e/
│   │   ├── complete-workflow.test.ts
│   │   └── emergency-scenarios.test.ts
│   ├── fixtures/
│   │   ├── test-data.ts
│   │   └── mock-responses.ts
│   └── setup/
│       ├── test-database.ts
│       └── test-config.ts
│
├── web/                             # Web Interface (Fallback)
│   ├── public/
│   │   ├── index.html
│   │   ├── styles/
│   │   └── scripts/
│   ├── components/
│   │   ├── report-form.ts
│   │   ├── status-display.ts
│   │   └── notification-panel.ts
│   └── app.js
│
├── config/                          # Configuration
│   ├── database.config.ts
│   ├── line.config.ts
│   ├── redis.config.ts
│   ├── security.config.ts
│   └── environment.config.ts
│
├── scripts/                         # Deployment & Maintenance
│   ├── setup-database.ts
│   ├── seed-test-data.ts
│   ├── backup-data.ts
│   └── deploy.sh
│
├── docs/                           # Documentation
│   ├── api/
│   │   ├── openapi.yaml
│   │   └── endpoints.md
│   ├── deployment/
│   │   ├── docker.md
│   │   └── production.md
│   ├── line-integration/
│   │   ├── webhook-setup.md
│   │   └── chatbot-flow.md
│   └── emergency-procedures/
│       ├── incident-response.md
│       └── scaling-guide.md
│
└── .kiro/                          # Kiro Specifications
    └── specs/
        └── flood-victim-connection/
            ├── requirements.md
            ├── design.md
            └── tasks.md
```

## 🔄 System Architecture Diagrams

### Overall System Architecture

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│ Flood Victim Connection System Architecture                                    │
│                                                                                │
│ Input: Missing Person Reports + Found Person Reports                           │
│                                                                                │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ User Interface Layer                                                    │ │
│    │ • LINE OA Chatbot (Primary)                                             │ │
│    │ • Web Interface (Fallback)                                              │ │
│    │ • Mobile App (Future)                                                   │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ API Gateway Layer                                                       │ │
│    │ • LINE Webhook Handler                                                  │ │
│    │ • REST API Gateway                                                      │ │
│    │ • WebSocket Gateway                                                     │ │
│    │ • Rate Limiting & Security                                              │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Business Logic Layer                                                    │ │
│    │ • Chatbot Service (Thai/English)                                        │ │
│    │ • Matching Service                                                      │ │
│    │ • Notification Service                                                  │ │
│    │ • User Management Service                                               │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ AI/ML Processing Layer                                                  │ │
│    │ • Name Matching AI (Phonetic + Fuzzy)                                   │ │
│    │ • Location Intelligence                                                 │ │
│    │ • Confidence Scoring Engine                                             │ │
│    │ • Thai Language Processing                                              │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Data Storage Layer                                                      │ │
│    │ • PostgreSQL (Encrypted Data)                                           │ │
│    │ • Redis Cache (Sessions)                                                │ │
│    │ • File Storage (Media)                                                  │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│ Output: Matched Connections + Emergency Alerts                                 │
└────────────────────────────────────────────────────────────────────────────────┘
```

### AI Matching Engine Flow

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│ AI Matching Engine: Processing Pipeline                                        │
│                                                                                │
│ Input: New Report (Missing or Found Person)                                    │
│                                                                                │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Feature Extraction Layer                                                │ │
│    │ • Name normalization (Thai romanization)                                │ │
│    │ • Location parsing (GPS + Address)                                      │ │
│    │ • Temporal analysis (Time windows)                                      │ │
│    │ • Description processing (NLP)                                          │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Matching Algorithms Layer                                               │ │
│    │ • Soundex Algorithm (Phonetic matching)                                 │ │
│    │ • Levenshtein Distance (String similarity)                              │ │
│    │ • Geographic Proximity (Haversine formula)                              │ │
│    │ • Thai Language Specific (Tone matching)                                │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Confidence Scoring Layer                                                │ │
│    │ • Weighted score calculation                                            │ │
│    │ • Name similarity: 40%                                                  │ │
│    │ • Location proximity: 30%                                               │ │
│    │ • Time correlation: 20%                                                 │ │
│    │ • Description match: 10%                                                │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Decision Engine                                                         │ │
│    │ • Score >= 0.8: Auto Match (High Confidence)                            │ │
│    │ • Score 0.5-0.79: Manual Review (Medium Confidence)                     │ │
│    │ • Score < 0.5: No Match (Store for future)                              │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│ Output: Match Decision + Confidence Score                                      │
└────────────────────────────────────────────────────────────────────────────────┘
```

### User Journey Flow - Missing Person Report

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│ User Journey: Relative Reports Missing Person                                  │
│                                                                                │
│ Relative ──► LINE OA ──► Chatbot ──► Validation ──► Storage ──► Matching       │
│                                                                                │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Step 1: Initial Contact                                                 │ │
│    │ • Relative opens LINE OA                                                │ │
│    │ • Language detection (Thai/English)                                     │ │
│    │ • Display main menu options                                             │ │
│    │ • Select "Report Missing Person"                                        │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Step 2: Data Collection                                                 │ │
│    │ • Request missing person's name                                         │ │
│    │ • Request last known location                                           │ │
│    │ • Request contact information                                           │ │
│    │ • Request relationship to missing person                                │ │
│    │ • Optional: Physical description                                        │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Step 3: Validation & Storage                                            │ │
│    │ • Validate required fields                                              │ │
│    │ • Check phone number format                                             │ │
│    │ • Verify location data                                                  │ │
│    │ • Encrypt sensitive information                                         │ │
│    │ • Store in database                                                     │ │
│    │ • Generate tracking ID: MP-2024-001234                                  │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Step 4: Confirmation & Matching                                         │ │
│    │ • Send confirmation message                                             │ │
│    │ • Provide tracking ID                                                   │ │
│    │ • Trigger AI matching process                                           │ │
│    │ • Set up notification preferences                                       │ │
│    │ • Promise updates within 30 seconds                                     │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│ Result: Missing Person Report Stored + Matching Process Started                │
└────────────────────────────────────────────────────────────────────────────────┘
```

### Notification System Architecture

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│ Multi-Channel Notification System                                              │
│                                                                                │
│ Input: Match Confirmed (High Confidence Score >= 0.8)                          │
│                                                                                │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Message Generation Layer                                                │ │
│    │ • Create personalized message content                                   │ │
│    │ • Include contact information                                           │ │
│    │ • Add location details with map link                                    │ │
│    │ • Generate direct communication channel                                 │ │
│    │ • Apply language localization                                           │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Primary Channel: LINE Messaging                                         │ │
│    │ • Send rich message with buttons                                        │ │
│    │ • Include contact card                                                  │ │
│    │ • Add location sharing                                                  │ │
│    │ • Enable direct chat connection                                         │ │
│    │ • Track delivery status                                                 │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Delivery Confirmation & Retry Logic                                     │ │
│    │ • Check delivery receipt                                                │ │
│    │ • If failed: Wait 30 seconds, retry                                     │ │
│    │ • If failed again: Wait 60 seconds, retry                               │ │
│    │ • If still failed: Escalate to SMS                                      │ │
│    │ • Maximum 3 LINE attempts                                               │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Fallback Channel: SMS Gateway                                           │ │
│    │ • Send essential information only                                       │ │
│    │ • Include contact number                                                │ │
│    │ • Add location coordinates                                              │ │
│    │ • Provide web link for full details                                     │ │
│    │ • Track SMS delivery status                                             │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Success Tracking & Case Resolution                                      │ │
│    │ • Log successful delivery                                               │ │
│    │ • Enable direct communication                                           │ │
│    │ • Monitor connection success                                            │ │
│    │ • Mark case as resolved when connected                                  │ │
│    │ • Generate success metrics                                              │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│ Output: Both Parties Connected + Case Resolved                                 │
└────────────────────────────────────────────────────────────────────────────────┘
```

### Emergency Services Integration

```text
┌────────────────────────────────────────────────────────────────────────────────┐
│ Emergency Services Integration & Alert System                                  │
│                                                                                │
│ Trigger: Critical Match Detected OR Emergency Alert Issued                     │
│                                                                                │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Critical Match Processing                                               │ │
│    │ • Detect high-priority cases                                            │ │
│    │ • Medical emergency indicators                                          │ │
│    │ • Missing vulnerable persons (children/elderly)                         │ │
│    │ • Disaster zone locations                                               │ │
│    │ • Time-sensitive situations                                             │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Emergency Services API Integration                                      │ │
│    │ • Authenticate with emergency services                                  │ │
│    │ • Format data for official systems                                      │ │
│    │ • Send to rescue coordination center                                    │ │
│    │ • Notify medical response teams                                         │ │
│    │ • Alert local authorities                                               │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Broadcast Alert System                                                  │ │
│    │ • Send to all active users in area                                      │ │
│    │ • Notify emergency services network                                     │ │
│    │ • Alert media channels (if authorized)                                  │ │
│    │ • Update rescue operation status                                        │ │
│    │ • Coordinate with official response                                     │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                           │
│                                    ▼                                           │
│    ┌─────────────────────────────────────────────────────────────────────────┐ │
│    │ Status Integration & Updates                                            │ │
│    │ • Receive rescue operation updates                                      │ │
│    │ • Incorporate into matching algorithm                                   │ │
│    │ • Update affected case statuses                                         │ │
│    │ • Notify relevant parties of changes                                    │ │
│    │ • Maintain coordination with officials                                  │ │
│    └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│ Output: Coordinated Emergency Response + Official Integration                  │
└────────────────────────────────────────────────────────────────────────────────┘
```

## 🚀 Key Features

### Core Functionality

- **LINE OA Integration** - Primary interface through LINE chatbot
- **AI-Powered Matching** - Intelligent person matching with confidence scoring
- **Multi-Channel Notifications** - LINE messages with SMS fallback
- **Real-time Processing** - 30-second matching requirement
- **Multilingual Support** - Thai and English language detection

### Reliability & Security

- **Data Encryption** - All sensitive information encrypted at rest and in transit
- **Security Controls** - Authentication, authorization, and audit logging
- **Error Handling** - Circuit breakers, retry logic, graceful degradation
- **Auto-scaling** - Handles emergency surge scenarios
- **Monitoring** - Comprehensive logging and performance tracking

### Emergency Integration

- **Emergency Services API** - Coordination with official rescue operations
- **Alert Broadcasting** - System-wide emergency notifications
- **Priority Matching** - Critical cases get immediate attention
- **Recovery Mode** - Post-emergency operational transition

## 🛠️ Technology Stack

### Backend

- **Runtime:** Node.js with TypeScript
- **Framework:** Express.js with WebSocket support
- **Database:** PostgreSQL with Redis caching
- **AI/ML:** Custom matching algorithms with fast-check property testing
- **Security:** JWT authentication, data encryption, audit logging

### Integrations

- **LINE Messaging API** - Primary communication channel
- **SMS Gateway** - Fallback notification system
- **Emergency Services API** - Official coordination
- **Geographic Services** - Location intelligence

### Infrastructure

- **Containerization:** Docker with docker-compose
- **Monitoring:** Custom metrics and alerting system
- **Testing:** Jest with property-based testing (fast-check)
- **Documentation:** OpenAPI specification

## 📋 Implementation Status

This project follows a spec-driven development approach with:

- ✅ **Requirements** - 8 detailed requirements with 40 acceptance criteria
- ✅ **Design** - Complete technical architecture with 27 correctness properties
- ✅ **Tasks** - 14 sequential implementation tasks ready for execution

## 🏃‍♂️ Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Redis 6+
- LINE Developer Account
- SMS Gateway Account (optional)

### Quick Start

1. **Clone and Setup**

   ```bash
   git clone <repository>
   cd flood-victim-connection
   npm install
   ```

2. **Environment Configuration**

   ```bash
   cp .env.example .env
   # Configure LINE_CHANNEL_SECRET, DATABASE_URL, etc.
   ```

3. **Database Setup**

   ```bash
   npm run db:migrate
   npm run db:seed
   ```

4. **Start Development**

   ```bash
   npm run dev
   ```

### Implementation Guide

To begin implementation, open `.kiro/specs/flood-victim-connection/tasks.md` and click "Start task" next to any task item. The tasks are designed to build incrementally:

1. **Infrastructure Setup** (Task 1)
2. **Core Data Models** (Task 2)
3. **LINE Integration** (Task 3)
4. **AI Matching Engine** (Task 4)
5. **Notification System** (Task 6)
6. **Security Controls** (Task 7)
7. **Monitoring & Analytics** (Task 8)
8. **Emergency Integration** (Task 9)
9. **Final Integration** (Tasks 10-14)

## 🧪 Testing Strategy

### Property-Based Testing

- **27 Correctness Properties** - Derived from requirements
- **100+ Iterations** per property test for statistical confidence
- **Custom Generators** - Thai names, locations, phone numbers
- **Realistic Test Data** - Reflects actual usage patterns

### Test Coverage

- **Unit Tests** - Individual component validation
- **Integration Tests** - Service interaction validation
- **End-to-End Tests** - Complete user journey validation
- **Load Tests** - Emergency surge scenario validation
- **Security Tests** - Penetration testing and vulnerability assessment

## 🚨 Emergency Deployment

### High Availability Setup

- **Load Balancing** - Multiple server instances
- **Database Replication** - Master-slave PostgreSQL setup
- **Redis Clustering** - Distributed caching
- **CDN Integration** - Static asset delivery
- **Health Monitoring** - Automatic failover

### Scaling Considerations

- **Horizontal Scaling** - Auto-scaling based on load
- **Database Optimization** - Indexing for fast matching queries
- **Caching Strategy** - Redis for session and frequently accessed data
- **Message Queuing** - Async processing for notifications

## 📞 Support & Contact

For emergency deployment assistance or technical support:

- **Documentation:** `/docs` directory
- **API Reference:** `/docs/api/openapi.yaml`
- **Emergency Procedures:** `/docs/emergency-procedures/`

## 📄 License

This project is designed for emergency response and humanitarian use.

---

**⚡ Ready for Implementation:** Open `tasks.md` and start with Task 1 to begin building this critical emergency response system.
