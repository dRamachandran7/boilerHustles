# DESIGN_GUIDELINES - CampusHustle Development Standards

## Design Philosophy

**User-Centric Design**: Every design decision should prioritize the college student user experience - fast, intuitive, mobile-first, and trustworthy.

**Progressive Enhancement**: Start with core functionality working perfectly, then add enhancements. Always maintain a working baseline.

---

## Infrastructure Preferences

### Core Stack (Non-Negotiable)
- **Frontend**: Next.js 14+ with TypeScript and App Router
- **Backend**: Supabase (PostgreSQL + Auth + Real-time + Storage)
- **Authentication**: Google OAuth via Supabase Auth
- **Deployment**: Vercel for frontend, Supabase for backend
- **Styling**: Tailwind CSS for consistent, responsive design
- **Maps**: Google Maps Platform (Maps JavaScript API + Places API)

### Development Tools
- **Package Manager**: npm (consistent with Next.js defaults)
- **Code Quality**: ESLint + Prettier with strict TypeScript
- **Testing**: Vitest for unit tests, Playwright for E2E testing
- **State Management**: React Query for server state, Zustand for client state
- **Forms**: react-hook-form with Zod validation schemas

---

## Code Architecture Standards

### File Organization
```
src/
├── app/                 # Next.js App Router pages
│   ├── (auth)/         # Auth-related routes
│   ├── (dashboard)/    # User dashboard routes
│   └── globals.css     # Global styles
├── components/
│   ├── ui/             # Reusable UI components (buttons, modals, etc.)
│   ├── auth/           # Authentication-specific components
│   ├── map/            # Map-related components
│   ├── services/       # Service management components
│   └── providers/      # Context providers
├── hooks/              # Custom React hooks
├── lib/                # Utility functions and configurations
├── types/              # TypeScript type definitions
└── utils/              # Helper functions
```

### Component Patterns

#### Custom Hooks Pattern
All data fetching should use custom hooks:
```typescript
// hooks/useServices.ts
export function useServices(filters?: ServiceFilters) {
  return useQuery({
    queryKey: ['services', filters],
    queryFn: () => fetchServices(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
  })
}
```

#### Component Structure
```typescript
// components/services/ServiceCard.tsx
interface ServiceCardProps {
  service: Service
  onBook?: (service: Service) => void
}

export function ServiceCard({ service, onBook }: ServiceCardProps) {
  // Component implementation
}
```

#### Error Handling Pattern
```typescript
// All async operations must have error handling
try {
  const result = await apiCall()
  // Success logging
  console.log(JSON.stringify({
    action: 'api_success',
    operation: 'service_create',
    timestamp: new Date().toISOString(),
    userId: user?.id
  }))
} catch (error) {
  // Error logging
  console.error(JSON.stringify({
    action: 'api_error',
    operation: 'service_create',
    error: error.message,
    timestamp: new Date().toISOString(),
    userId: user?.id
  }))
  // User-friendly error handling
}
```

---

## Database Design Principles

### Supabase Schema Standards

#### Table Naming
- Use singular nouns: `user`, `service`, `booking`
- Use snake_case: `created_at`, `user_id`
- Primary keys always named `id` (UUID)

#### Row Level Security (RLS)
Every table must have RLS enabled with proper policies:
```sql
-- Enable RLS
ALTER TABLE services ENABLE ROW LEVEL SECURITY;

-- Users can view all services
CREATE POLICY "Services are viewable by everyone" 
ON services FOR SELECT 
TO authenticated 
USING (true);

-- Users can only modify their own services
CREATE POLICY "Users can update own services" 
ON services FOR UPDATE 
TO authenticated 
USING (auth.uid() = provider_id);
```

#### Relationships and Constraints
```sql
-- Always use proper foreign keys
ALTER TABLE services 
ADD CONSTRAINT fk_services_provider 
FOREIGN KEY (provider_id) REFERENCES auth.users(id) 
ON DELETE CASCADE;

-- Add indexes for commonly queried fields
CREATE INDEX idx_services_provider_id ON services(provider_id);
CREATE INDEX idx_services_category ON services(category);
```

---

## UI/UX Design Standards

### Design System

#### Colors (Tailwind Classes)
- **Primary**: `blue-600` - Main action buttons, links
- **Secondary**: `gray-600` - Secondary text, borders
- **Success**: `green-600` - Success states, confirmations  
- **Warning**: `yellow-600` - Warning states, pending actions
- **Error**: `red-600` - Error states, dangerous actions
- **Background**: `gray-50` - Page backgrounds
- **Surface**: `white` - Card backgrounds, modals

#### Typography
- **Headings**: `font-bold` with `text-gray-900`
- **Body**: `text-gray-700` with `leading-relaxed`
- **Small Text**: `text-sm text-gray-500`
- **Interactive Text**: `text-blue-600 hover:text-blue-800`

#### Spacing
- **Component spacing**: `space-y-4` for vertical stacks
- **Section spacing**: `my-8` between major sections
- **Container padding**: `px-4 sm:px-6 lg:px-8`

### Mobile-First Responsive Design

#### Breakpoint Strategy
- **Mobile**: Default styles (< 640px)
- **Tablet**: `sm:` prefix (640px+)
- **Desktop**: `lg:` prefix (1024px+)
- **Wide Desktop**: `xl:` prefix (1280px+)

#### Component Responsiveness
```typescript
// Always design mobile-first, then enhance for larger screens
<div className="p-4 sm:p-6 lg:p-8">
  <h1 className="text-2xl sm:text-3xl lg:text-4xl font-bold">
    Campus Services
  </h1>
</div>
```

---

## User Experience Guidelines

### Loading States
Every async operation must show loading states:
- **Data Loading**: Skeleton components matching final content
- **Form Submission**: Disable buttons with loading spinner
- **Page Transitions**: Loading indicators for route changes

### Error States
User-friendly error messages:
- **Network Errors**: "Unable to connect. Please check your internet."
- **Validation Errors**: Specific field-level feedback
- **Permission Errors**: "You don't have permission to perform this action."

### Success Feedback
Clear confirmation of successful actions:
- **Form Submission**: Success toast notification
- **Data Updates**: Optimistic updates with rollback on error
- **Bookings**: Email confirmation + in-app notification

---

## Security Guidelines

### Authentication Security
- **No sensitive data in localStorage**: Use httpOnly cookies via Supabase
- **Protected routes**: All authenticated pages check auth status
- **Session management**: Automatic token refresh handling

### Data Security
- **Input validation**: Client-side + server-side validation
- **SQL injection prevention**: Use Supabase parameterized queries
- **XSS prevention**: Sanitize all user-generated content

### Privacy Protection
- **Email verification**: Required for all accounts
- **Campus-only access**: Verify .edu email domains
- **Data minimization**: Only collect necessary user information

---

## Performance Guidelines

### Image Optimization
- **Next.js Image component**: Always use for photos
- **Image compression**: Automatic via Supabase Storage
- **Lazy loading**: Default behavior for images below the fold

### Database Performance
- **Query optimization**: Use select only needed fields
- **Caching**: React Query for client-side caching
- **Pagination**: Implement for large data sets (20 items per page)

### Bundle Optimization
- **Code splitting**: Dynamic imports for heavy components
- **Tree shaking**: Import only used functions from libraries
- **Bundle analysis**: Regular checks with @next/bundle-analyzer

---

## Testing Standards

### Unit Testing
Test all business logic functions:
```typescript
// __tests__/utils/availability.test.ts
import { calculateAvailableSlots } from '../utils/availability'

describe('calculateAvailableSlots', () => {
  it('should return correct available slots', () => {
    // Test implementation
  })
})
```

### Integration Testing
Test database operations and API routes:
```typescript
// __tests__/api/services.test.ts
describe('/api/services', () => {
  it('should create service with valid data', async () => {
    // Test API endpoint
  })
})
```

### E2E Testing (Playwright)
Test critical user journeys:
```typescript
// e2e/booking-flow.spec.ts
test('user can complete booking flow', async ({ page }) => {
  // Test complete user workflow
})
```

---

## Logging and Monitoring Standards

### Structured Logging
All logs should be JSON formatted:
```typescript
const log = {
  level: 'info',
  action: 'user_action',
  userId: user?.id,
  timestamp: new Date().toISOString(),
  metadata: { /* relevant data */ }
}
console.log(JSON.stringify(log))
```

### Error Tracking
- **Client errors**: Catch and log with context
- **API errors**: Log with request details
- **Database errors**: Log with query context

### Performance Monitoring
- **Core Web Vitals**: Monitor LCP, FID, CLS
- **API response times**: Track slow queries
- **User interactions**: Track conversion funnels

---

## Accessibility Standards

### WCAG 2.1 Level AA Compliance
- **Keyboard navigation**: All interactive elements accessible via keyboard
- **Screen reader support**: Proper ARIA labels and semantic HTML
- **Color contrast**: Minimum 4.5:1 ratio for text
- **Focus management**: Visible focus indicators

### Implementation
```typescript
// Proper button accessibility
<button 
  className="px-4 py-2 bg-blue-600 text-white rounded focus:ring-2 focus:ring-blue-500"
  aria-label="Book this service"
  disabled={isLoading}
>
  {isLoading ? 'Booking...' : 'Book Now'}
</button>
```

---

## Git and Deployment Standards

### Commit Message Format
```
type(scope): description

feat(auth): add Google OAuth integration
fix(map): resolve marker clustering issue
docs(readme): update setup instructions
```

### Branch Strategy
- **main**: Production-ready code
- **develop**: Integration branch for features
- **feature/**: Individual feature branches
- **hotfix/**: Critical production fixes

### Deployment Pipeline
1. **Development**: Auto-deploy feature branches to Vercel previews
2. **Staging**: Manual deployment of `develop` branch
3. **Production**: Manual deployment of `main` branch with approval

---

## Notes for Future Updates

**Design Evolution**: These guidelines will be updated based on:
- User feedback and usability testing
- Performance monitoring insights
- New technology adoption decisions
- Accessibility audit findings

**Coding Droid Instructions**: When updating these guidelines:
1. Always preserve the core infrastructure choices (Supabase, Vercel, etc.)
2. Update PROJECT_PLAN and NEXTSTEPS if guidelines affect development approach
3. Ensure all code examples remain current and functional
4. Test any new patterns before documenting them

---

*These guidelines ensure consistent, maintainable, and user-friendly code throughout the development process. Factory's Coding Droid should refer to these standards for all implementation decisions.*
