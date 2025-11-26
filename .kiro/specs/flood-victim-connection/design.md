# Design Document

## Overview

The Flood Victim Connection System is a real-time emergency response platform that leverages LINE Official Account integration, intelligent chatbot interfaces, and AI-powered matching algorithms to connect relatives with missing flood victims. The system processes reports from both searchers and finders, uses machine learning to identify potential matches, and facilitates immediate communication between parties.

The architecture prioritizes reliability, scalability, and rapid response times essential for emergency situations, while maintaining data security and privacy standards.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        A[LINE OA Chatbot]
        B[Web Interface]
        C[Mobile App]
    end

    subgraph "API Gateway Layer"
        D[LINE Webhook Handler]
        E[REST API Gateway]
        F[WebSocket Gateway]
    end

    subgraph "Application Layer"
        G[Chatbot Service]
        H[Matching Service]
        I[Notification Service]
        J[User Management Service]
    end

    subgraph "AI/ML Layer"
        K[Name Matching AI]
        L[Location Intelligence]
        M[Confidence Scoring]
    end

    subgraph "Data Layer"
        N[PostgreSQL Database]
        O[Redis Cache]
        P[File Storage]
    end

    subgraph "External Services"
        Q[LINE Messaging API]
        R[Emergency Services API]
        S[SMS Gateway]
    end

    A --> D
    B --> E
    C --> E
    D --> G
    E --> G
    E --> H
    E --> I
    G --> H
    H --> K
    H --> L
    H --> M
    I --> Q
    I --> S
    G --> N
    H --> N
    I --> O
    J --> N
```

### System Components

1. **Frontend Layer**: LINE OA chatbot as primary interface, with web and mobile fallbacks
2. **API Layer**: Handles LINE webhooks, REST APIs, and real-time WebSocket connections
3. **Business Logic**: Core services for chatbot interactions, matching, and notifications
4. **AI/ML Layer**: Intelligent matching algorithms with confidence scoring
5. **Data Layer**: Persistent storage with caching for performance
6. **Integration Layer**: External service connections for messaging and emergency coordination

## Components and Interfaces

### Chatbot Service

- **Purpose**: Handles conversational flow and user interactions
- **Key Functions**:
  - Natural language processing for Thai and English
  - Form validation and data collection
  - Context management for multi-step conversations
  - Error handling and user guidance

### Matching Service

- **Purpose**: Core matching logic using AI algorithms
- **Key Functions**:
  - Real-time processing of new reports
  - Fuzzy name matching with phonetic algorithms
  - Location-based proximity matching
  - Confidence score calculation and threshold management

### Notification Service

- **Purpose**: Multi-channel communication management
- **Key Functions**:
  - LINE message delivery with rich media support
  - SMS fallback for critical notifications
  - Delivery confirmation and retry logic
  - Emergency broadcast capabilities

### AI Matching Engine

- **Purpose**: Intelligent person identification and matching
- **Key Functions**:
  - Name similarity algorithms (Soundex, Levenshtein, Thai-specific)
  - Location intelligence and geographic proximity
  - Temporal correlation analysis
  - Machine learning model for pattern recognition

## Data Models

### Missing Person Report

```typescript
interface MissingPersonReport {
  id: string;
  reporterId: string;
  personName: string;
  personAge?: number;
  personDescription?: string;
  lastKnownLocation: Location;
  contactPhone: string;
  relationshipToReporter: string;
  reportTimestamp: Date;
  status: ReportStatus;
  urgencyLevel: UrgencyLevel;
}
```

### Found Person Report

```typescript
interface FoundPersonReport {
  id: string;
  reporterId: string;
  personName?: string;
  personDescription: string;
  currentLocation: Location;
  foundTimestamp: Date;
  reporterType: ReporterType; // RESCUE_CENTER | VOLUNTEER | CIVILIAN
  contactInfo: ContactInfo;
  personCondition: PersonCondition;
  status: ReportStatus;
}
```

### Match Record

```typescript
interface MatchRecord {
  id: string;
  missingReportId: string;
  foundReportId: string;
  confidenceScore: number;
  matchingFactors: MatchingFactor[];
  status: MatchStatus;
  createdAt: Date;
  confirmedAt?: Date;
  reviewedBy?: string;
}
```

### Location

```typescript
interface Location {
  latitude: number;
  longitude: number;
  address: string;
  district: string;
  province: string;
  landmark?: string;
}
```

## Correctness Properties

_A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees._

Before defining the correctness properties, let me analyze the acceptance criteria for testability:

### Property Reflection

After reviewing all properties identified in the prework, I've identified several areas for consolidation:

**Redundancy Analysis:**

- Properties 1.2, 2.2, and 6.1 all test validation behavior - can be combined into comprehensive validation property
- Properties 1.3 and 2.4 both test confirmation behavior - can be combined into universal confirmation property
- Properties 4.1, 4.2, and 4.3 all test notification delivery - can be combined into comprehensive notification property
- Properties 6.2, 6.3 test different aspects of security - should remain separate as they test distinct security measures
- Properties 3.2 and 3.3 test different aspects of matching - confidence scoring vs ranking, should remain separate

**Consolidated Properties:**

- Combined validation properties into single comprehensive validation property
- Combined confirmation properties into universal confirmation property
- Combined notification delivery properties into comprehensive notification property
- Maintained separation for distinct security, matching, and error handling properties

Property 1: Report validation and storage
_For any_ submitted report (missing person or found person), the system should validate all required fields and store valid reports while rejecting invalid ones with appropriate error messages
**Validates: Requirements 1.2, 2.2, 6.1**

Property 2: Universal confirmation with tracking
_For any_ successfully submitted report, the system should provide confirmation receipt and generate a unique tracking reference
**Validates: Requirements 1.3, 2.4**

Property 3: Incomplete data handling
_For any_ report with missing required fields, the system should identify and request exactly the missing fields without accepting the incomplete submission
**Validates: Requirements 1.4, 2.3**

Property 4: Report modification capability
_For any_ existing valid report, authorized users should be able to update the report information successfully
**Validates: Requirements 1.5, 2.5**

Property 5: AI processing time constraint
_For any_ new report submission, the AI matching algorithm should complete processing within 30 seconds
**Validates: Requirements 3.1**

Property 6: Confidence score calculation
_For any_ potential match identified by the AI, a confidence score should be calculated and assigned
**Validates: Requirements 3.2**

Property 7: Match ranking by confidence
_For any_ set of multiple potential matches, they should be ranked in descending order of confidence scores
**Validates: Requirements 3.3**

Property 8: Automatic high-confidence notifications
_For any_ match with confidence score exceeding the threshold, both parties should receive automatic notifications
**Validates: Requirements 3.4**

Property 9: Manual review flagging
_For any_ match with confidence between minimum and threshold values, the match should be flagged for manual review
**Validates: Requirements 3.5**

Property 10: Comprehensive notification delivery
_For any_ confirmed match, both parties should receive LINE notifications containing contact information, location details, and direct communication channels
**Validates: Requirements 4.1, 4.2, 4.3**

Property 11: Notification retry mechanism
_For any_ failed notification delivery, the system should attempt delivery using alternative contact methods
**Validates: Requirements 4.4**

Property 12: Case resolution marking
_For any_ successful connection between parties, the case should be automatically marked as resolved
**Validates: Requirements 4.5**

Property 13: Language detection and response
_For any_ user interaction, the system should detect language preference and respond in the appropriate language
**Validates: Requirements 5.1**

Property 14: Help instruction provision
_For any_ help request, the system should provide clear step-by-step instructions
**Validates: Requirements 5.2**

Property 15: Error correction guidance
_For any_ user error, the system should provide helpful correction guidance
**Validates: Requirements 5.3**

Property 16: Action completion confirmation
_For any_ completed user action, the system should provide confirmation and next steps
**Validates: Requirements 5.5**

Property 17: Data encryption requirement
_For any_ sensitive personal information stored in the system, the data should be encrypted
**Validates: Requirements 6.2**

Property 18: Secure transmission protocols
_For any_ data transmission, secure communication protocols should be used
**Validates: Requirements 6.3**

Property 19: Security breach response
_For any_ unauthorized access attempt, the system should log the attempt and block the suspicious activity
**Validates: Requirements 6.4**

Property 20: Automatic data purging
_For any_ personal information that exceeds retention periods, the data should be automatically purged
**Validates: Requirements 6.5**

Property 21: Comprehensive system logging
_For any_ user interaction or system response, appropriate logs should be generated and stored
**Validates: Requirements 7.1**

Property 22: Match metrics tracking
_For any_ match made by the system, success rates and response times should be tracked
**Validates: Requirements 7.2**

Property 23: Error alerting and diagnostics
_For any_ system error, alerts and diagnostic information should be generated
**Validates: Requirements 7.3**

Property 24: Emergency service notification
_For any_ critical match confirmation, relevant emergency services should be automatically notified
**Validates: Requirements 8.1**

Property 25: Authorized data access
_For any_ authorized emergency service data request, aggregated information should be provided
**Validates: Requirements 8.2**

Property 26: Rescue operation integration
_For any_ official rescue operation status update, the information should be incorporated into the matching process
**Validates: Requirements 8.3**

Property 27: Emergency alert broadcasting
_For any_ emergency alert issued, warnings should be broadcast to all active users
**Validates: Requirements 8.4**

## Error Handling

### Error Categories and Responses

1. **Input Validation Errors**

   - Invalid phone numbers, missing required fields, malformed data
   - Response: Clear error messages with correction guidance
   - Retry mechanism with field-specific validation feedback

2. **System Integration Errors**

   - LINE API failures, database connection issues, AI service unavailability
   - Response: Graceful degradation with fallback mechanisms
   - User notification of temporary service limitations

3. **Matching Algorithm Errors**

   - AI model failures, confidence calculation errors, timeout issues
   - Response: Fallback to rule-based matching algorithms
   - Manual review queue for failed automatic matches

4. **Communication Errors**

   - Message delivery failures, network connectivity issues
   - Response: Multi-channel retry logic (LINE → SMS → Email)
   - Delivery confirmation tracking and escalation

5. **Security and Privacy Errors**
   - Unauthorized access attempts, data breach detection
   - Response: Immediate blocking, security team alerts
   - Audit logging and incident response procedures

### Error Recovery Strategies

- **Circuit Breaker Pattern**: Prevent cascade failures in external service integrations
- **Retry with Exponential Backoff**: Handle temporary service unavailability
- **Graceful Degradation**: Maintain core functionality during partial system failures
- **Dead Letter Queues**: Capture and process failed messages for later retry
- **Health Checks**: Continuous monitoring with automatic failover capabilities

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage and correctness validation.

**Unit Testing Focus:**

- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Integration points between components
- Error handling scenarios
- API endpoint validation

**Property-Based Testing Focus:**

- Universal properties that should hold across all inputs
- Correctness properties derived from requirements
- Data validation and transformation properties
- Security and privacy compliance properties
- Performance and scalability properties

### Property-Based Testing Framework

**Framework Selection:** We will use **fast-check** for JavaScript/TypeScript property-based testing, which provides:

- Comprehensive data generators for complex objects
- Shrinking capabilities for minimal failing examples
- Integration with Jest testing framework
- Support for async property testing

**Testing Configuration:**

- Minimum 100 iterations per property test to ensure statistical confidence
- Custom generators for domain-specific data (Thai names, locations, phone numbers)
- Seed-based reproducible test runs for debugging
- Performance benchmarking for time-critical properties

**Property Test Requirements:**

- Each property-based test must run minimum 100 iterations
- Each test must be tagged with format: **Feature: flood-victim-connection, Property {number}: {property_text}**
- Each correctness property must be implemented by a single property-based test
- Tests must use realistic data generators that reflect actual usage patterns

### Integration Testing Strategy

- **End-to-End Scenarios**: Complete user journeys from report submission to successful connection
- **LINE Integration Testing**: Mock LINE API responses and webhook handling
- **AI Model Testing**: Validate matching accuracy with known test datasets
- **Performance Testing**: Load testing for emergency surge scenarios
- **Security Testing**: Penetration testing and vulnerability assessments

### Test Data Management

- **Synthetic Data Generation**: Create realistic test datasets without using real personal information
- **Anonymized Historical Data**: Use properly anonymized data from previous emergency responses
- **Multi-language Test Cases**: Ensure proper handling of Thai and English inputs
- **Geographic Test Data**: Location-based test cases covering different regions of Thailand
