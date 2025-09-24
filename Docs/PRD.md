# Product Requirements Document - CampusHustle

## 1. Product Overview

**Product Name**: CampusHustle  
**Product Type**: Campus-focused peer services marketplace mobile/web application  
**Target Audience**: College students (service providers and seekers)  
**Platform**: Web-first (mobile-responsive), with future native mobile app consideration  

## 2. Problem Statement

College students have skills and need services, but lack an efficient way to connect within their campus community. Current solutions are fragmented across social media, word-of-mouth, and bulletin boards, leading to:
- Difficulty discovering available services
- Lack of trust and verification
- No standardized booking or payment process
- Limited visibility into pricing and availability

## 3. Product Goals

### Primary Goals
- Create a centralized campus marketplace for peer services
- Enable location-based service discovery through interactive maps
- Facilitate trusted transactions through verified student accounts
- Streamline booking and availability management

### Success Criteria
- 100+ active service providers per campus within 6 months
- 500+ monthly bookings per campus
- 4.0+ average rating across all services
- < 5% booking cancellation rate

## 4. User Personas

### Service Seeker (Sarah)
- **Demographics**: College student, 19-22 years old, budget-conscious
- **Goals**: Find affordable, convenient services from trusted peers
- **Frustrations**: Limited time, unsure of service quality, complex booking processes
- **Behaviors**: Mobile-first, values reviews and recommendations

### Service Provider (Marcus)
- **Demographics**: College student, 20-24 years old, entrepreneurial
- **Goals**: Earn income, build reputation, manage flexible schedule
- **Frustrations**: Hard to find customers, managing availability, payment collection
- **Behaviors**: Wants professional presentation, needs scheduling flexibility

## 5. Functional Requirements

### 5.1 Authentication & User Management
- **REQ-001**: Users must authenticate using their college email (.edu)
- **REQ-002**: Support Google OAuth through Supabase Auth
- **REQ-003**: Profile creation with basic info (name, year, major, profile photo)
- **REQ-004**: Account type selection (Service Provider, Service Seeker, or Both)
- **REQ-005**: Email verification required for account activation

### 5.2 Service Provider Features
- **REQ-006**: Create service listings with title, description, pricing, category
- **REQ-007**: Upload multiple photos per service (max 5)
- **REQ-008**: Set availability calendar with time slots
- **REQ-009**: Manage booking requests (accept/decline)
- **REQ-010**: Update profile location for map display
- **REQ-011**: View booking history and earnings

### 5.3 Service Discovery
- **REQ-012**: Interactive campus map showing service provider locations
- **REQ-013**: Provider icons categorized by service type (visual differentiation)
- **REQ-014**: Click provider icon to view detailed profile modal
- **REQ-015**: Search functionality by service type, name, or keyword
- **REQ-016**: Filter by category, price range, availability, ratings

### 5.4 Booking System
- **REQ-017**: View provider's real-time availability calendar
- **REQ-018**: Book available time slots with service details
- **REQ-019**: Booking confirmation via email and in-app notification
- **REQ-020**: Provider accepts/declines booking with notification to seeker
- **REQ-021**: Calendar integration for confirmed bookings

### 5.5 Reviews & Ratings
- **REQ-022**: 5-star rating system for completed services
- **REQ-023**: Written review option (500 character limit)
- **REQ-024**: Display aggregate ratings on provider profiles
- **REQ-025**: Review moderation system for inappropriate content

## 6. Non-Functional Requirements

### 6.1 Performance
- **REQ-026**: Map loads within 3 seconds on standard mobile connection
- **REQ-027**: Search results display within 2 seconds
- **REQ-028**: App supports 1000+ concurrent users per campus

### 6.2 Security
- **REQ-029**: All data transmission encrypted (HTTPS)
- **REQ-030**: User authentication via secure OAuth providers only
- **REQ-031**: No sensitive data stored in local storage
- **REQ-032**: Rate limiting on API endpoints

### 6.3 Usability
- **REQ-033**: Mobile-responsive design (mobile-first approach)
- **REQ-034**: Maximum 3 clicks to complete a booking
- **REQ-035**: Accessibility compliance (WCAG 2.1 Level AA)

## 7. Technical Architecture

### 7.1 Frontend Stack
- **Framework**: Next.js 14 with TypeScript
- **Styling**: Tailwind CSS for responsive design
- **State Management**: React Query + Zustand
- **Maps**: Google Maps JavaScript API
- **Deployment**: Vercel

### 7.2 Backend Stack
- **Database**: Supabase PostgreSQL
- **Authentication**: Supabase Auth with Google OAuth
- **API**: Supabase REST API + Edge Functions
- **Real-time**: Supabase Realtime for booking notifications
- **Storage**: Supabase Storage for images

### 7.3 External Services
- **Maps**: Google Maps Platform (Maps + Places APIs)
- **Payments**: Stripe (Phase 2 implementation)
- **Notifications**: Supabase Realtime + Email via Resend

## 8. Data Models

### 8.1 Core Entities
```sql
-- Users table (extends Supabase auth.users)
users (
  id: uuid (FK to auth.users),
  email: string,
  full_name: string,
  avatar_url: string,
  user_type: enum('seeker', 'provider', 'both'),
  campus_id: uuid,
  created_at: timestamp
)

-- Services table
services (
  id: uuid,
  provider_id: uuid (FK),
  title: string,
  description: text,
  category: string,
  price_range: string,
  location_lat: decimal,
  location_lng: decimal,
  images: string[],
  created_at: timestamp,
  is_active: boolean
)

-- Bookings table
bookings (
  id: uuid,
  service_id: uuid (FK),
  seeker_id: uuid (FK),
  provider_id: uuid (FK),
  start_time: timestamp,
  end_time: timestamp,
  status: enum('pending', 'confirmed', 'completed', 'cancelled'),
  notes: text,
  created_at: timestamp
)
```

## 9. User Journey Flows

### 9.1 First-Time Service Seeker
1. Lands on app → See campus map with service icons
2. Clicks provider icon → Views service details and reviews
3. Clicks "Book" → Sees available time slots
4. Selects slot → Prompted to sign up with Google
5. Completes booking → Receives confirmation

### 9.2 Service Provider Setup
1. Signs up with Google → Selects "Service Provider" type
2. Creates first service → Adds photos, description, pricing
3. Sets location → Places pin on campus map
4. Sets availability → Configures weekly schedule
5. Profile goes live → Appears on map for discovery

## 10. MVP Feature Prioritization

### Phase 1 (Weeks 1-2): Foundation
- User authentication and basic profiles
- Simple service creation (no map integration)
- Basic service browsing with list view

### Phase 2 (Weeks 3-4): Core Features
- Map integration with provider locations
- Detailed service profiles with photos
- Basic booking system (request → manual accept/decline)

### Phase 3 (Weeks 5-6): Polish
- Real-time availability calendar
- Review and rating system
- Search and filter functionality

### Phase 4 (Future): Advanced
- Payment processing
- Push notifications
- Advanced analytics for providers

## 11. Risk Assessment

### High Risk
- **Map API costs**: Could become expensive with scale
- **User adoption**: Requires critical mass of both seekers and providers
- **Trust/Safety**: Campus-only verification may not prevent bad actors

### Mitigation Strategies
- Implement usage monitoring and caching for map API calls
- Launch at 1-2 pilot campuses with strong student outreach
- Require .edu email verification and implement robust review system

## 12. Success Metrics & KPIs

### Engagement Metrics
- Daily/Monthly Active Users
- Average session duration
- Service discovery → booking conversion rate

### Business Metrics
- Number of active service providers per campus
- Booking completion rate
- Revenue per campus (future)

### Quality Metrics
- Average service rating
- Review response rate
- Customer support ticket volume

---

*This PRD will be updated regularly based on user feedback and development learnings. All features should be validated against the core vision of enabling trusted peer services discovery and booking.*
