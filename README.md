# TodoPro - Advanced To-Do List App

A feature-rich, modern to-do list application built with React, Supabase, and TailwindCSS. Boost your productivity with streak counters, XP systems, and beautiful animations!

## ✨ Features

### 🎯 Core Features
- ✅ **Task Management**: Create, edit, delete, and complete tasks
- 🏷️ **Categories & Tags**: Organize tasks by categories (Work, Personal, Health, etc.)
- ⚡ **Priority Levels**: High, Medium, Low priority with color-coding
- 📅 **Due Dates**: Set deadlines with overdue highlighting
- 🔍 **Search & Filter**: Find tasks quickly by name, category, date, or priority

### 🎉 Engaging Features
- 🎊 **Celebration Animations**: Confetti when completing tasks
- 🔥 **Streak Counter**: Daily and longest streak tracking
- 📊 **Progress Bars**: Visual completion tracking (daily/overall)
- 🏆 **XP & Badges System**: Earn points and unlock achievements
- 📜 **Task History**: View completed and deleted tasks with restore options

### 🎨 Modern UI/UX
- 🌙☀️ **Dark/Light Mode**: Toggle between themes
- 📱 **Responsive Design**: Perfect on desktop and mobile
- 🎭 **Beautiful Animations**: Smooth transitions and micro-interactions
- ⚡ **Fast Performance**: Optimized loading and rendering

### 🔐 Authentication
- 👤 **Secure Login/Signup**: Supabase authentication
- 🔒 **Protected Routes**: User-specific data and security

## 🛠️ Tech Stack

- **Frontend**: React 18, Vite
- **Backend**: Supabase (Authentication + Database)
- **Styling**: TailwindCSS
- **Animations**: canvas-confetti
- **Charts**: Recharts
- **Calendar**: react-big-calendar
- **Date Utilities**: date-fns

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Supabase account (free)

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd todo-app
npm install
```

### 2. Supabase Setup

1. **Create a Supabase Project**:
   - Go to [supabase.com](https://supabase.com)
   - Create a new project
   - Wait for setup to complete

2. **Get Project Credentials**:
   - Go to Settings → API
   - Copy your `URL` and `anon public` key

3. **Set up Environment Variables**:
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` with your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run Database Schema**:
   - Go to your Supabase Dashboard
   - Navigate to SQL Editor
   - Copy and run the SQL from `database/schema.sql`

### 3. Start Development

```bash
npm run dev
```

Visit `http://localhost:5173` to see your app!

## 🎮 Usage Guide

### Getting Started
1. **Sign Up**: Create your account
2. **Add Your First Task**: Click "Add Task" and fill in details
3. **Complete Tasks**: Click the checkbox to mark complete (enjoy the confetti! 🎉)
4. **Build Your Streak**: Complete at least one task daily

### Task Management
- **Categories**: Organize tasks by Work, Personal, Health, Learning, etc.
- **Priorities**: Set High (red), Medium (yellow), or Low (green) priorities
- **Due Dates**: Add deadlines to stay on track
- **Search**: Use the search bar to find specific tasks

### Tracking Progress
- **Today's Progress**: See completion percentage for today
- **Overall Progress**: Track your total completion rate
- **Streak Counter**: Build daily habits and see your longest streak
- **XP Points**: Earn 10 XP per completed task

## 🏗️ Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
```

## 🐛 Troubleshooting

### Common Issues

1. **"Missing Supabase environment variables"**
   - Check your `.env` file
   - Ensure variables start with `VITE_`

2. **Authentication not working**
   - Verify Supabase URL and keys
   - Check RLS policies in Supabase

3. **Tasks not loading**
   - Run the database schema SQL
   - Check browser console for errors

---

**Happy Task Managing!** 🎉

Built with ❤️ using React, Supabase, and TailwindCSS.

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
