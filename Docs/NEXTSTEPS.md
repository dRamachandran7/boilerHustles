# NEXTSTEPS - Immediate Development Actions

## Current Status: Pre-Development (Documentation Phase Complete)

## Immediate Actions for Factory's Coding Droid

### 🚀 PRIORITY 1: Environment Setup (Start Here)
These must be completed in order before any feature development:

1. **Initialize Next.js Project**
   ```bash
   npx create-next-app@latest campushustle --typescript --tailwind --eslint --app
   cd campushustle
   ```
   - **Expected Output**: Working Next.js app on localhost:3000
   - **Test**: Visit localhost:3000 and see default Next.js page
   - **Logging**: Console should show successful compilation

2. **Configure Supabase Project**
   ```bash
   npm install @supabase/supabase-js @supabase/auth-ui-react @supabase/auth-ui-shared
   npx supabase init
   npx supabase start
   ```
   - **Expected Output**: Supabase local instance running
   - **Test**: Access Supabase Studio at http://localhost:54323
   - **Logging**: All Supabase services should show as healthy
   - **Note**: Will need Supabase project URL and anon key for production

3. **Set Up Environment Variables**
   Create `.env.local` with:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_maps_key_here
   ```
   - **Expected Output**: Environment variables loaded in app
   - **Test**: console.log env vars in a component
   - **Logging**: No undefined env var errors in console

### 🔧 PRIORITY 2: Basic Project Structure
4. **Create Core Directory Structure**
   ```
   src/
   ├── components/
   │   ├── ui/           # Reusable UI components
   │   ├── auth/         # Authentication components  
   │   ├── map/          # Map-related components
   │   └── services/     # Service-related components
   ├── hooks/            # Custom React hooks
   ├── lib/              # Utility functions and configurations
   ├── types/            # TypeScript type definitions
   └── app/              # Next.js app directory
   ```
   - **Expected Output**: Organized folder structure
   - **Test**: No TypeScript errors when importing across folders

5. **Set Up Supabase Client and Types**
   ```typescript
   // lib/supabase.ts
   import { createClientComponentClient } from '@supabase/auth-helpers-nextjs'
   export const supabase = createClientComponentClient()
   ```
   - **Expected Output**: Supabase client accessible throughout app
   - **Test**: Make a test query to verify connection
   - **Logging**: Connection status and query results

### 🎯 PRIORITY 3: First Working Feature (M1.2 - Authentication)
6. **Implement Google OAuth Setup**
   - Configure Google OAuth in Supabase dashboard
   - Add authentication provider configuration
   - **Expected Output**: Google OAuth available in Supabase Auth
   - **Test**: Google OAuth button appears in Supabase Auth UI
   - **Logging**: OAuth configuration logs in Supabase dashboard

7. **Create Authentication Components**
   ```typescript
   // components/auth/AuthForm.tsx - Basic sign-in/sign-up form
   // components/auth/AuthProvider.tsx - Auth context provider
   // hooks/useAuth.ts - Authentication hook
   ```
   - **Expected Output**: Working sign-in/sign-up flow
   - **Test**: User can sign in with Google and see authenticated state
   - **Logging**: Auth state changes, user session data

8. **Add Protected Route Logic**
   ```typescript
   // middleware.ts or auth wrapper component
   ```
   - **Expected Output**: Unauthenticated users redirected to sign-in
   - **Test**: Try accessing protected pages without auth
   - **Logging**: Route protection events, redirect actions

### 📊 PRIORITY 4: User Profile System (M1.3)
9. **Create Database Schema for Users**
   ```sql
   -- Create users table extending auth.users
   -- Add user_type, campus_id, profile fields
   ```
   - **Expected Output**: Database tables created in Supabase
   - **Test**: Can insert and query user data
   - **Logging**: Database operations, constraint violations

10. **Build Profile Creation Flow**
    - Profile form component with validation
    - Image upload for profile photos
    - User type selection (seeker/provider/both)
    - **Expected Output**: Complete profile creation after sign-up
    - **Test**: New user can complete full profile setup
    - **Logging**: Profile creation steps, validation errors, image uploads

## Development Guidelines for Coding Droid

### Code Quality Requirements
- **TypeScript**: Strict mode enabled, no `any` types
- **Error Handling**: Try-catch blocks around all async operations
- **Logging**: Use structured logging with context
  ```typescript
  console.log(JSON.stringify({
    action: 'user_signup',
    userId: user.id,
    timestamp: new Date().toISOString(),
    success: true
  }))
  ```
- **Testing**: Write tests for each milestone before moving to next

### Component Patterns to Follow
- **Custom hooks for data fetching**: `useUser()`, `useServices()`, etc.
- **Error boundaries**: Wrap major component trees
- **Loading states**: Show loading for all async operations
- **Form validation**: Use react-hook-form with zod schemas

### Database Patterns
- **Row Level Security**: Enable RLS on all tables
- **Indexes**: Add indexes for commonly queried fields
- **Migrations**: Use Supabase migrations for schema changes
- **Relationships**: Properly define foreign key constraints

## Testing Strategy for Each Step

### After Each Component Creation:
1. **Visual Test**: Does the UI render correctly?
2. **Functional Test**: Do all interactions work as expected?
3. **Error Test**: What happens with invalid input or network errors?
4. **Performance Test**: Does it load quickly with realistic data?

### Before Each Milestone Completion:
1. **Integration Test**: Does the feature work end-to-end?
2. **User Journey Test**: Can a real user complete the workflow?
3. **Data Integrity Test**: Is data stored and retrieved correctly?
4. **Security Test**: Are proper permissions and validations in place?

## Common Issues to Watch For

### Supabase Setup Issues
- **RLS not enabled**: Users might see each other's data
- **Auth policies missing**: Users can't access their own data
- **Environment variables**: Wrong URLs causing connection failures

### Next.js App Router Issues
- **Client/Server boundary**: Auth context not available in server components
- **Hydration errors**: State mismatches between server and client
- **Route protection**: Middleware not properly protecting routes

### Google Maps Integration
- **API key restrictions**: Maps not loading due to key configuration
- **Billing limits**: Maps failing due to usage limits
- **Permission errors**: Geolocation blocked by user

## Success Criteria for Next Actions

### Week 1 Success:
- [ ] User can sign up with Google OAuth
- [ ] User can create a complete profile
- [ ] App has proper error handling and loading states
- [ ] All authentication flows work on desktop and mobile

### Week 2 Success:
- [ ] Service providers can create service listings
- [ ] Basic service discovery works (list view)
- [ ] Image uploads work for services and profiles
- [ ] Data persists correctly in Supabase

## When to Update Documentation

**After completing each milestone**, update these documents:
1. **NEXTSTEPS**: Move completed items to "Recently Completed" section
2. **PROJECT_PLAN**: Mark milestones as complete, adjust timeline if needed
3. **DESIGN_GUIDELINES**: Add any new patterns or technical decisions
4. **README**: Update if core functionality or setup process changes

---

*These are the exact steps Factory's Coding Droid should take to begin development. Each step has clear success criteria and testing requirements to ensure progressive, working code at all stages.*
