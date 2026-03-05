# Manager-Employee Features Fix Guide

## 🚨 Problem Identified

The manager-employee task assignment features are not working because:

1. **Field Name Mismatches**: React components expect `deadline` field but schema uses `due_date`
2. **Missing Foreign Key Relationships**: Some relationships aren't properly set up
3. **RLS Policy Issues**: Row Level Security policies may be blocking access
4. **Missing Indexes**: Performance issues with queries

## 🔧 Solution Steps

### Step 1: Run the Migration Script

1. Go to your Supabase Dashboard → SQL Editor
2. Copy and paste the contents of `database/migration_fix.sql`
3. Click **Run** to execute the migration

### Step 2: Verify the Fix

Run this test query in Supabase SQL Editor:

```sql
-- Test manager task assignment
SELECT 
    t.id,
    t.title,
    t.assigned_by,
    t.assigned_to,
    t.is_manager_task,
    assigned_by_profile.email as manager_email,
    assigned_to_profile.email as employee_email
FROM tasks t
LEFT JOIN profiles assigned_by_profile ON t.assigned_by = assigned_by_profile.id
LEFT JOIN profiles assigned_to_profile ON t.assigned_to = assigned_to_profile.id
WHERE t.is_manager_task = true
LIMIT 5;
```

### Step 3: Test the React App

1. **Create a Manager Account**:
   - Sign up with role "manager"
   - Verify the role is saved in the database

2. **Create an Employee Account**:
   - Sign up with role "employee"
   - Verify the role is saved in the database

3. **Test Manager Features**:
   - Login as manager
   - Create a team
   - Invite the employee to the team
   - Assign a task to the employee

4. **Test Employee Features**:
   - Login as employee
   - Accept the team invitation
   - View assigned tasks
   - Complete assigned tasks

## 🔍 Debugging Steps

### Check User Roles

```sql
SELECT id, email, role, created_at 
FROM profiles 
ORDER BY created_at DESC;
```

### Check Teams

```sql
SELECT t.id, t.name, t.manager_id, p.email as manager_email
FROM teams t
LEFT JOIN profiles p ON t.manager_id = p.id;
```

### Check Team Members

```sql
SELECT tm.id, tm.team_id, tm.employee_id, tm.status, 
       t.name as team_name, p.email as employee_email
FROM team_members tm
LEFT JOIN teams t ON tm.team_id = t.id
LEFT JOIN profiles p ON tm.employee_id = p.id;
```

### Check Task Assignments

```sql
SELECT t.id, t.title, t.assigned_by, t.assigned_to, t.is_manager_task,
       manager.email as manager_email,
       employee.email as employee_email
FROM tasks t
LEFT JOIN profiles manager ON t.assigned_by = manager.id
LEFT JOIN profiles employee ON t.assigned_to = employee.id
WHERE t.is_manager_task = true;
```

## 🐛 Common Issues and Fixes

### Issue 1: "No teams found" for Manager

**Cause**: Manager role not properly set or RLS blocking access

**Fix**:
```sql
-- Check if user has manager role
SELECT id, email, role FROM profiles WHERE id = 'your-user-id';

-- If role is wrong, update it
UPDATE profiles SET role = 'manager' WHERE id = 'your-user-id';
```

### Issue 2: "No team members found"

**Cause**: Team invitation not accepted or RLS blocking access

**Fix**:
```sql
-- Check team invitations
SELECT * FROM team_invitations WHERE team_id = 'your-team-id';

-- Check team members
SELECT * FROM team_members WHERE team_id = 'your-team-id';
```

### Issue 3: "No assigned tasks" for Employee

**Cause**: Task not properly assigned or RLS blocking access

**Fix**:
```sql
-- Check if task was assigned
SELECT * FROM tasks WHERE assigned_to = 'employee-user-id' AND is_manager_task = true;

-- Check RLS policies
SELECT * FROM pg_policies WHERE tablename = 'tasks';
```

### Issue 4: Field Name Errors

**Cause**: React components expecting different field names

**Fix**: The migration script adds the `deadline` field and syncs it with `due_date`

## 🧪 Test Scenarios

### Scenario 1: Complete Manager-Employee Workflow

1. **Manager creates team**:
   ```sql
   INSERT INTO teams (name, description, manager_id) 
   VALUES ('Test Team', 'A test team', 'manager-user-id');
   ```

2. **Manager invites employee**:
   ```sql
   INSERT INTO team_invitations (team_id, manager_id, employee_email, message)
   VALUES ('team-id', 'manager-user-id', 'employee@example.com', 'Join our team!');
   ```

3. **Employee accepts invitation**:
   ```sql
   UPDATE team_invitations 
   SET status = 'accepted', employee_id = 'employee-user-id', responded_at = NOW()
   WHERE id = 'invitation-id';
   
   INSERT INTO team_members (team_id, employee_id, status, joined_at)
   VALUES ('team-id', 'employee-user-id', 'accepted', NOW());
   ```

4. **Manager assigns task**:
   ```sql
   INSERT INTO tasks (title, description, priority, deadline, assigned_by, assigned_to, is_manager_task, status, user_id)
   VALUES ('Test Task', 'A test task from manager', 'high', NOW() + INTERVAL '7 days', 'manager-user-id', 'employee-user-id', true, 'active', 'manager-user-id');
   ```

5. **Employee completes task**:
   ```sql
   UPDATE tasks 
   SET status = 'completed', completed_at = NOW()
   WHERE id = 'task-id' AND assigned_to = 'employee-user-id';
   ```

## 📊 Verification Queries

Run these queries to verify everything is working:

```sql
-- 1. Check all users and their roles
SELECT id, email, role, xp, streak FROM profiles;

-- 2. Check all teams
SELECT t.id, t.name, p.email as manager_email, t.created_at
FROM teams t
LEFT JOIN profiles p ON t.manager_id = p.id;

-- 3. Check team memberships
SELECT tm.id, t.name as team_name, p.email as employee_email, tm.status
FROM team_members tm
LEFT JOIN teams t ON tm.team_id = t.id
LEFT JOIN profiles p ON tm.employee_id = p.id;

-- 4. Check task assignments
SELECT t.id, t.title, t.is_manager_task, 
       manager.email as assigned_by,
       employee.email as assigned_to,
       t.status
FROM tasks t
LEFT JOIN profiles manager ON t.assigned_by = manager.id
LEFT JOIN profiles employee ON t.assigned_to = employee.id
WHERE t.is_manager_task = true;

-- 5. Check RLS policies
SELECT schemaname, tablename, policyname, permissive, roles, cmd
FROM pg_policies 
WHERE schemaname = 'public' AND tablename IN ('tasks', 'teams', 'team_members', 'team_invitations')
ORDER BY tablename, policyname;
```

## 🚀 Next Steps

After running the migration:

1. **Test the React app** - Try the manager-employee workflow
2. **Check browser console** - Look for any JavaScript errors
3. **Check Supabase logs** - Look for any database errors
4. **Verify data** - Use the verification queries above

If you still have issues, check:
- Browser network tab for failed API calls
- Supabase dashboard logs
- Database RLS policies
- User authentication status

## 📞 Support

If the issue persists:
1. Share the results of the verification queries
2. Check browser console for errors
3. Verify your environment variables are correct
4. Ensure you're running the latest version of the migration script
