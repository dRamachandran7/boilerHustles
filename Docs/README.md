# CampusHustle - Campus Peer Services Marketplace

**Vision**: The go-to platform where college students discover and book services from their peers - from haircuts to tutoring - all in one campus-focused app.

## What Success Looks Like

### For Students (Service Seekers)
- Open the app and instantly see a map of their campus with service provider icons
- Click any provider to view detailed profiles with services, pricing, photos, and reviews
- Book appointments directly through the app with real-time availability
- Trust the platform through verified student accounts and peer reviews

### For Student Entrepreneurs (Service Providers)
- Register easily with their student credentials
- Create rich profiles showcasing their services with photos and pricing
- Manage their availability and bookings through an intuitive calendar
- Build their campus reputation through the review system
- Generate income from their skills and talents

### For the Platform
- Active daily users across multiple college campuses
- Thriving marketplace with high booking completion rates
- Strong user retention through quality service experiences
- Sustainable revenue model through booking fees or subscriptions

## Core Value Proposition

**"Find and book student services on your campus in under 60 seconds"**

Transform how college students access peer services by providing location-based discovery, transparent pricing, and seamless booking - all within their trusted campus community.

## Key Success Metrics
- Time from app open to service booking: < 2 minutes
- Service provider response rate: > 90%
- Booking completion rate: > 85%
- User retention (30-day): > 60%
- Average rating: > 4.2/5.0

## Technology Stack
- **Frontend**: Next.js with React (deployed on Vercel)
- **Backend**: Supabase (PostgreSQL + Auth + Real-time)
- **Authentication**: Google Auth via Supabase
- **Maps**: Google Maps API
- **Payments**: Stripe (future feature)
- **Push Notifications**: Supabase Real-time

## Getting Started

This app is built using the "Coding Backwards" methodology - we start small with working code and build progressively:

1. **Phase 1**: Basic user registration and profile creation
2. **Phase 2**: Service listings without map integration
3. **Phase 3**: Map integration and location-based discovery
4. **Phase 4**: Booking system with basic availability
5. **Phase 5**: Reviews and ratings system
6. **Phase 6**: Advanced booking features and notifications

Each phase delivers working functionality that users can interact with, allowing for real feedback and iterative improvement.

## Repository Structure
```
/
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/         # Next.js pages
│   ├── hooks/         # Custom React hooks
│   ├── utils/         # Utility functions
│   └── types/         # TypeScript definitions
├── supabase/
│   ├── migrations/    # Database schema changes
│   └── functions/     # Edge functions
├── docs/              # Project documentation
└── tests/             # Test files
```

## Development Philosophy

- **Always working code**: Every commit maintains a functional app
- **Progressive enhancement**: Build the smallest working feature first
- **Robust logging**: Comprehensive debugging information at every level
- **Test-driven development**: Write tests that guide feature implementation
- **User feedback driven**: Regular validation with actual students

---

*This README serves as our north star - it defines what we're building and why. All development decisions should align with this vision.*
