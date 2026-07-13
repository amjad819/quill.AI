# Database Schema and Security Architecture

This document details the database schema, data types, relationships, Row-Level Security (RLS) policies, and database triggers implemented on the Supabase (PostgreSQL) infrastructure for **Quill.Ai v2**.

---

## 1. Relational Database Schema (PostgreSQL)

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- Custom Enum Types
create type task_priority as enum ('low', 'medium', 'high');
create type task_status as enum ('todo', 'in_progress', 'completed');
create type session_type as enum ('focus', 'short_break', 'long_break');

-- =========================================================================
-- 1. USER PROFILES TABLE
-- =========================================================================
create table public.user_profiles (
    id uuid references auth.users on delete cascade primary key,
    email text not null unique,
    full_name text,
    avatar_url text,
    university text,
    major text,
    current_semester int default 1,
    daily_focus_goal_minutes int default 120,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- =========================================================================
-- 2. ACADEMIC TASKS TABLE
-- =========================================================================
create table public.tasks (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    title text not null check (char_length(title) >= 1),
    description text,
    course_name text,
    due_date timestamp with time zone,
    priority task_priority default 'medium'::task_priority not null,
    status task_status default 'todo'::task_status not null,
    estimated_pomodoros int default 1 not null,
    completed_pomodoros int default 0 not null,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- =========================================================================
-- 3. POMODORO SESSIONS TABLE
-- =========================================================================
create table public.pomodoro_sessions (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    task_id uuid references public.tasks(id) on delete set null,
    duration_minutes int not null check (duration_minutes > 0),
    type session_type default 'focus'::session_type not null,
    completed_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- =========================================================================
-- 4. MYSTRO MESSAGES (CHAT LOGS) TABLE
-- =========================================================================
create table public.mystro_messages (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    sender text not null check (sender in ('user', 'mystro')),
    content text not null check (char_length(content) >= 1),
    created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- =========================================================================
-- INDEXES FOR PERFORMANCE OPTIMIZATION
-- =========================================================================
create index idx_tasks_user_id on public.tasks(user_id);
create index idx_tasks_status on public.tasks(status);
create index idx_pomodoro_sessions_user_id on public.pomodoro_sessions(user_id);
create index idx_pomodoro_sessions_task_id on public.pomodoro_sessions(task_id);
create index idx_mystro_messages_user_id on public.mystro_messages(user_id);
create index idx_mystro_messages_created_at on public.mystro_messages(created_at);
```

---

## 2. Row-Level Security (RLS) Policies

To enforce multi-tenant isolation, Row-Level Security is enabled on all tables. Users are strictly prevented from reading, updating, or deleting records belonging to other users.

```sql
-- Enable Row Level Security (RLS)
alter table public.user_profiles enable row level security;
alter table public.tasks enable row level security;
alter table public.pomodoro_sessions enable row level security;
alter table public.mystro_messages enable row level security;

-- -------------------------------------------------------------------------
-- User Profiles Policies
-- -------------------------------------------------------------------------
create policy "Users can view their own profile"
on public.user_profiles for select
using (auth.uid() = id);

create policy "Users can update their own profile"
on public.user_profiles for update
using (auth.uid() = id);

-- -------------------------------------------------------------------------
-- Tasks Policies
-- -------------------------------------------------------------------------
create policy "Users can perform all operations on their own tasks"
on public.tasks for all
using (auth.uid() = user_id)
with check (auth.uid() = user_id);

-- -------------------------------------------------------------------------
-- Pomodoro Sessions Policies
-- -------------------------------------------------------------------------
create policy "Users can perform all operations on their own pomodoro sessions"
on public.pomodoro_sessions for all
using (auth.uid() = user_id)
with check (auth.uid() = user_id);

-- -------------------------------------------------------------------------
-- Mystro Messages Policies
-- -------------------------------------------------------------------------
create policy "Users can perform all operations on their own chat history"
on public.mystro_messages for all
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

---

## 3. Automation Triggers

### 3.1. Auto-Profile Generation on User Signup
This trigger automatically provisions a matching `user_profiles` record whenever a new user verifies their registration via Supabase Auth.

```sql
-- Create Profile Sync Function
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.user_profiles (id, email, full_name, avatar_url, university, major)
  values (
    new.id,
    new.email,
    coalesce(new.raw_user_meta_data->>'full_name', ''),
    coalesce(new.raw_user_meta_data->>'avatar_url', ''),
    coalesce(new.raw_user_meta_data->>'university', 'SupMTI Meknès'),
    coalesce(new.raw_user_meta_data->>'major', 'ISII')
  );
  return new;
end;
$$ language plpgsql security definer;

-- Bind Function to auth.users Signup Event
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

### 3.2. Automated `updated_at` Timestamp Tracking
Enforces metadata integrity by updating timestamps upon modification.

```sql
-- Function to update modified timestamp
create or replace function public.handle_update_timestamp()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

-- Apply to user_profiles and tasks
create trigger update_user_profiles_timestamp
  before update on public.user_profiles
  for each row execute procedure public.handle_update_timestamp();

create trigger update_tasks_timestamp
  before update on public.tasks
  for each row execute procedure public.handle_update_timestamp();
```

---

## 4. Storage Buckets & Policies

We utilize Supabase Storage to manage user-uploaded resources with clear privacy isolation.

| Bucket Name | Visibility | Purpose | Access Control |
|---|---|---|---|
| `avatars` | **Public** | Profile pictures for user headers | Public read. Auth owners can write/delete. |
| `documents` | **Private** | PDFs, Class slides, and AI-generated notes | Owners can read/write. No public access. |

### 4.1. Storage Policies configuration

```sql
-- avatars bucket (Public read, private write)
create policy "Allow public read access to avatars"
on storage.objects for select
using (bucket_id = 'avatars');

create policy "Allow owners to upload avatars"
on storage.objects for insert
with check (bucket_id = 'avatars' and auth.uid()::text = (storage.foldername(name))[1]);

-- documents bucket (Fully isolated private access)
create policy "Allow owners full control over their documents"
on storage.objects for all
using (bucket_id = 'documents' and auth.uid()::text = (storage.foldername(name))[1])
with check (bucket_id = 'documents' and auth.uid()::text = (storage.foldername(name))[1]);
```
