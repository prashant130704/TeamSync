# Supabase Setup Guide

## Environment Variables

Create a `.env` file in your project root with the following variables:

```env
# Supabase Configuration
VITE_SUPABASE_URL=https://wrvqzmbcxtwxztudsuiw.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6IndydnF6bWJjeHR3eHp0dWRzdWl3Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTc4Nzg1NzYsImV4cCI6MjA3MzQ1NDU3Nn0.bICLc6E7c63WTTo3Ai9hb05lwbEjB5OQEZR1AHQC8sM
```

## Database Schema Setup

### Step 1: Access Supabase Dashboard
1. Go to [https://supabase.com/dashboard](https://supabase.com/dashboard)
2. Select your project: `wrvqzmbcxtwxztudsuiw`
3. Navigate to the **SQL Editor** tab

### Step 2: Run the Schema
1. Copy the entire contents of `database/complete_todo_schema.sql`
2. Paste it into the SQL Editor
3. Click **Run** to execute the schema

### Step 3: Verify Tables Created
After running the schema, you should see these tables in the **Table Editor**:
- `profiles`
- `teams`
- `team_members`
- `team_invitations`
- `task_categories`
- `tasks`
- `task_comments`
- `task_attachments`
- `task_analytics`
- `team_analytics`
- `notifications`
- `activity_log`
- `user_preferences`

### Step 4: Test Authentication
1. Go to **Authentication** > **Users** in your Supabase dashboard
2. Create a test user or use the signup functionality in your app
3. Verify the user profile is created automatically

### Step 5: Test Row Level Security
1. Go to **Authentication** > **Policies** in your Supabase dashboard
2. Verify that RLS policies are enabled for all tables
3. Test that users can only access their own data

## Features Available After Setup

✅ **User Authentication & Profiles**
- Sign up/Sign in functionality
- User profiles with XP and streaks
- Role-based access (employee/manager/admin)

✅ **Task Management**
- Create, edit, complete, delete tasks
- Categories and priorities
- Due dates and recurring tasks

✅ **Team Management**
- Create teams (managers)
- Invite employees to teams
- Manage team members

✅ **Manager Features**
- Assign tasks to team members
- View team performance
- Manage team settings

✅ **Employee Features**
- View assigned tasks
- Respond to team invitations
- Track personal progress

✅ **Analytics & Reporting**
- Task completion trends
- Category breakdowns
- Team productivity metrics

✅ **Calendar Integration**
- Task scheduling
- Due date visualization

✅ **History & Recovery**
- Completed task history
- Soft delete with restore

## Troubleshooting

### Common Issues:

1. **RLS Policy Errors**: Make sure all policies are created correctly
2. **Foreign Key Errors**: Ensure all referenced tables exist
3. **Permission Errors**: Check that RLS is enabled and policies are correct

### Testing Queries:

```sql
-- Test user profile creation
SELECT * FROM profiles LIMIT 5;

-- Test task creation
SELECT * FROM tasks LIMIT 5;

-- Test team functionality
SELECT * FROM teams LIMIT 5;

-- Test RLS policies
SELECT * FROM tasks WHERE user_id = auth.uid();
```

## Next Steps

1. **Start your React app**: `npm run dev`
2. **Test user registration**: Create a new account
3. **Test task creation**: Add some sample tasks
4. **Test team features**: Create a team and invite members
5. **Test manager features**: Assign tasks to team members

## Support

If you encounter any issues:
1. Check the Supabase logs in the dashboard
2. Verify your environment variables are correct
3. Ensure all SQL commands executed successfully
4. Check that RLS policies are properly configured
