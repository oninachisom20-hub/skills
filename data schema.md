# System Overview
This document defines the database structure for LUNA.
- The database must support:
- user authentication
- profile and biological cycle configuration
- menstrual cycle tracking
- period logging
- symptom tracking
- mood tracking
- ovulation prediction
- fertility window prediction
- AI-generated health insights
- notification scheduling
- educational content delivery
- analytics reporting
- privacy consent tracking
- secure health data storage
## This schema is designed for:
PostgreSQL
Prisma ORM
Next.js full-stack architecture
The schema must prioritize:
relational clarity
privacy protection
health data integrity
prediction accuracy
analytics reliability
production readiness
## General Database Principles
Primary database
PostgreSQL
ORM
### Required principles
all important relations must be explicit
- all health data must be securely owned by a user
- biological cycle data must be historically preserved
- all predictions must store model versions
- insights must be traceable to data sources
- timestamps must exist on all major entities
- sensitive data must be encrypted where necessary
- analytics data must not expose identifiable health informationPrisma

### Core Entities Overview
users
sessions
user_profiles
cycles
period_logs
symptoms
mood_logs
predictions
insights
notifications
education_articles
user_consents
analytics_events

## Enum Definitions
UserStatus
ACTIVE
SUSPENDED
## FlowLevel
LIGHT
MEDIUM
HEAVY
## SymptomType
CRAMPS
HEADACHE
FATIGUE
BLOATING
BREAST_TENDERNESS
ACNE
NAUSEA
BACK_PAIN
## MoodType
HAPPY
SAD
ANGRY
STRESSED
ENERGETIC
TIRED
IRRITABLE
CALM
## InsightType
- CYCLE_PATTERN
- MOOD_TREND
- SYMPTOM_CORRELATION
- HORMONAL_PHASE_EXPLANATION
### NotificationType
- PERIOD_REMINDER
- OVULATION_REMINDER
- DAILY_CHECKIN
- HEALTH_TIP
### ConsentType
- HEALTH_DATA_PROCESSING
- ANALYTICS_TRACKING
- PUSH_NOTIFICATIONS
# user_consents- 
Represents privacy and data consent.
- Fields
- id
- user_id
- consent_type
- granted
- granted_at
### Relations
belongs to users
Example Events
APP_OPEN
PERIOD_LOGGED
SYMPTOM_ADDED
INSIGHT_VIEWED
CYCLE_VIEWED

## Final Build Rules

The final database design must ensure:

one user owns their complete health dataset

one user may have many cycles

each cycle contains many period logs

daily symptom and mood data can be logged

predictions can evolve with new data

insights can be generated dynamically

analytics must remain privacy-safe

health data must never leak across users

