# HR/Employee Features Setup Guide

This guide will help you set up the new HR/Employee features for your Todo Pro web app. These features add role-based functionality for managers and employees, including team management, task assignment, and real-time collaboration.

## Features Overview

### 🎯 Core Features Added
1. **Role-based Authentication** - Users can sign up as either "manager" or "employee"
2. **Team Management** - Managers can create teams and invite employees
3. **Task Assignment** - Managers can assign tasks with deadlines to team members
4. **Real-time Updates** - Instant notifications and updates via Supabase Realtime
5. **Employee Dashboard** - View invitations, assigned tasks, and team progress
6. **Manager Dashboard** - Manage teams, assign tasks, track completion

### 📊 Manager Features
- Create and manage multiple teams
- Invite employees by email (even if they haven't signed up yet)
- Assign tasks with priorities and deadlines to team members
- Real-time tracking of task completion
- View team member progress and statistics

### 👥 Employee Features
- Receive and respond to team invitations
- View tasks assigned by managers (marked as "From Manager")
- Complete assigned tasks and earn XP
- See real-time updates when managers assign new tasks
- Maintain personal task list alongside assigned tasks

## Database Setup

### Step 1: Execute Schema Updates

Run the following SQL files in your Supabase SQL editor in this order:

1. First, run `hr_schema_extension.sql`:
```sql
-- This will:
-- - Rename 'users' table to 'profiles' and add 'role' column
-- - Create 'teams', 'team_members', and 'team_invitations' tables
-- - Modify 'tasks' table to support manager assignments
-- - Add all necessary indexes and constraints
```

2. Then, run `hr_rls_policies.sql`:
```sql
-- This will:
-- - Create Row Level Security policies for all new tables
-- - Update existing policies to work with the new schema
-- - Enable realtime subscriptions for real-time features
```

### Step 2: Verify Database Changes

After running the SQL files, verify the following tables exist:
- `profiles` (renamed from `users`, with added `role` column)
- `teams`
- `team_members` 
- `team_invitations`
- `tasks` (with new columns: `assigned_by`, `assigned_to`, `is_manager_task`, `deadline`)

## Frontend Setup

### Step 1: Update Your Codebase

The following files have been created/modified:

#### New Files Created:
- `src/components/ManagerDashboard.jsx` - Manager interface
- `src/components/EmployeeDashboard.jsx` - Employee interface
- `HR_FEATURES_SETUP.md` - This setup guide

#### Files Modified:
- `src/pages/Signup.jsx` - Added role selection during signup
- `src/pages/Dashboard.jsx` - Now shows role-based dashboards
- `src/context/AuthContext.jsx` - Updated to work with `profiles` table
- `src/hooks/useTasks.js` - Enhanced to handle assigned tasks

### Step 2: Test the Implementation

1. **Test Manager Signup:**
   - Go to signup page
   - Select "Manager" role
   - Create account and verify email
   - Should see Manager Dashboard with team creation options

2. **Test Employee Signup:**
   - Go to signup page  
   - Select "Employee" role
   - Create account and verify email
   - Should see Employee Dashboard with invitation section

3. **Test Team Management:**
   - As a manager, create a team
   - Invite an employee by email
   - As the employee, accept the invitation
   - Verify real-time updates work

4. **Test Task Assignment:**
   - As a manager, assign a task to the employee
   - As the employee, mark the task complete
   - Verify XP is awarded and streak is updated

## Key Implementation Details

### Database Schema Changes

#### Profiles Table (renamed from users)
```sql
-- Added role column with manager/employee options
ALTER TABLE public.profiles 
ADD COLUMN role TEXT DEFAULT 'employee' CHECK (role IN ('manager', 'employee'));
```

#### New Tables Structure
- **teams**: Store team information with manager relationships
- **team_members**: Track accepted team memberships  
- **team_invitations**: Handle invitation workflow (supports pre-registration invites)
- **tasks**: Extended to support manager assignment with `assigned_by`, `assigned_to`, `is_manager_task`, `deadline`

### Security & Access Control

All tables use Row Level Security (RLS) with policies that ensure:
- Managers can only access their own teams and assigned tasks
- Employees can only see invitations sent to them
- Users can only view/edit their own profiles
- Tasks are properly isolated between personal and assigned

### Real-time Features

The implementation uses Supabase Realtime for:
- Instant invitation notifications
- Real-time task completion updates
- Live team member status changes
- Automatic UI updates without page refresh

### Backward Compatibility

✅ **Existing features are preserved:**
- Personal task management still works
- XP, streaks, and analytics are maintained
- All existing components continue to function
- Database migration is handled automatically

The new features are additive and don't break existing functionality.

## Troubleshooting

### Common Issues

1. **"users table not found" error:**
   - Make sure you ran `hr_schema_extension.sql` first
   - The table is renamed from `users` to `profiles`

2. **Role selection not showing:**
   - Clear browser cache and reload signup page
   - Check that role field was added to profiles table

3. **Invitations not working:**
   - Verify RLS policies are applied correctly
   - Check email addresses match exactly
   - Ensure both manager and employee have verified accounts

4. **Real-time updates not working:**
   - Check Supabase Realtime is enabled in your project
   - Verify the realtime publication includes new tables
   - Check browser console for WebSocket connection errors

### Database Troubleshooting

Check current schema:
```sql
-- Verify profiles table structure
SELECT column_name, data_type, column_default 
FROM information_schema.columns 
WHERE table_name = 'profiles';

-- Check if realtime is enabled
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE tablename IN ('teams', 'team_members', 'team_invitations');
```

### Performance Considerations

- All tables have appropriate indexes for fast queries
- RLS policies are optimized to prevent full table scans  
- Real-time subscriptions are filtered to minimize bandwidth
- Optimistic updates provide instant UI feedback

## Next Steps & Enhancements

### Potential Future Features
1. **File Attachments** - Add file uploads to assigned tasks
2. **Comments System** - Allow communication on tasks
3. **Advanced Analytics** - Team productivity metrics
4. **Notification Preferences** - Customizable alert settings
5. **Bulk Operations** - Assign tasks to multiple employees
6. **Time Tracking** - Track time spent on assigned tasks
7. **Department Management** - Organize teams into departments
8. **Task Templates** - Create reusable task templates

### Scaling Considerations
- Consider pagination for large teams (100+ members)
- Implement caching for frequently accessed data
- Add database connection pooling for high traffic
- Consider moving to edge functions for complex operations

## Support

If you encounter issues:
1. Check the browser console for JavaScript errors
2. Verify Supabase logs for database errors
3. Ensure all SQL scripts executed successfully
4. Test with different user roles to isolate issues

The implementation follows Supabase and React best practices for maintainability and scalability.
