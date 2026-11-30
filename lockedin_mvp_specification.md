# LockedIn (Social Goal-Stake App) - MVP Specification & Technical Roadmap

---

## 1. Product Overview & Vision

### 1.1 Core Value Proposition
**LockedIn** solves the lack of long-term goal motivation by combining social accountability with financial incentives (loss aversion & financial reward). 

Instead of relying solely on willpower, users stake a chosen amount of money into a shared pool within a group of friends or public challenges. The user(s) who successfully achieve their predefined goals - fitness, coding, study, or any measurable habit - win the pot (or split it among all successful completers).

### 1.2 Target Audience
*   **Primary:** Groups of friends (ages 18–35) looking for casual, competitive motivation for fitness, coding, study, or any shared goal.
*   **Secondary:** Goal-driven individuals - coders, students, fitness enthusiasts - who respond well to Gamification and Financial Stakes.

### 1.3 Key User Outcomes
*   Increased goal consistency due to financial commitment.
*   Friendly competition through real-time leaderboards and activity verification.
*   Direct payout distribution upon challenge completion.

---

## 2. Technical Architecture & Tech Stack

To ensure rapid MVP development while maintaining long-term scalability, we select **Supabase** over Firebase due to its relational Postgres structure, built-in Auth, Row-Level Security (RLS), and native support for complex financial transactions/queries.

```
+-------------------------------------------------------------------+
|                           FRONTEND                                |
|           Next.js 14+ (React / App Router / Tailwind CSS)        |
+-------------------------------------------------------------------+
                                 |
                        REST / WebSockets
                                 |
                                 v
+-------------------------------------------------------------------+
|                      BACKEND / SERVICES                           |
|  - Next.js API Routes (BFF - Backend for Frontend)                |
|  - Stripe API (Escrow & Payments)                                 |
|  - Verification APIs (HealthKit / Strava / Google Fit / GitHub)   |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
|                 DATABASE & AUTH (Supabase)                        |
|  - Supabase Auth (Email / Google / Apple)                         |
|  - PostgreSQL Database + Row-Level Security (RLS)                |
|  - Supabase Edge Functions (Automated payout triggers / crons)    |
|  - Supabase Storage (User Avatars / Proof Uploads)               |
+-------------------------------------------------------------------+
```

### Tech Stack Breakdown
*   **Frontend Framework:** Next.js (React, JavaScript/TypeScript, HTML5, CSS/Tailwind)
*   **Backend Logic:** Next.js API Routes + Supabase Edge Functions
*   **Database & Auth:** Supabase (PostgreSQL, Realtime Subscriptions, Authentication)
*   **Payment Gateway:** Stripe API (Stripe Connect for escrow holding and automated payouts)
*   **Integrations:** Strava API / Google Fit API / Apple HealthKit / GitHub API (for automated goal verification - steps, workouts, coding activity)
*   **Deployment & Hosting:** Vercel (Frontend & Serverless Functions) + Supabase Cloud

---

## 3. Core Features for Minimum Viable Product (MVP)

### 3.1 Authentication & Profile Management
*   **User Sign-up / Login:** Email/Password, Google OAuth.
*   **Profile:** Display name, avatar, bank/payout account link status, total won/lost metrics.

### 3.2 Challenge Creation & Joining
*   **Group Creation:** Users can create private pools and generate invite links/codes for friends.
*   **Challenge Parameters:**
    *   **Stake Amount:** e.g., €5, €10, €20 per person.
    *   **Goal Metric:** Daily Step Count (e.g., 10,000 steps/day for 7 days), Coding Hours / Commits, Study Hours, Weekly Workout Count, or Running Distance.
    *   **Duration:** 3 Days, 7 Days, 14 Days, or 30 Days.
*   **Stake Lock-in:** Integration with Stripe to authorize/hold the stake amount prior to challenge start.

### 3.3 Goal Tracking & Verification
*   **Manual Upload (MVP v1.0):** Users submit screenshot/photo/link proof of their goal (workout, steps, code, study log), subject to peer verification (approve/reject by group members).
*   **Automated Sync (MVP v1.1):** Integrations (Strava, Google Fit / HealthKit, GitHub) pull verified daily metrics automatically where APIs exist.

### 3.4 Real-time Progress & Leaderboards
*   Visual progress bars for each member in the challenge.
*   Daily status (Goal Achieved vs. Pending).
*   Live chat or activity feed inside the challenge group.

### 3.5 Automated Settlement & Payout Engine
*   **Settlement Engine:** Evaluates results when the challenge time window closes.
*   **Winner-Takes-All Model:** If 1 out of 3 reaches the goal, they take 100% of the pot.
*   **Split Pool Model (Default):** If 2 out of 3 reach the goal, the total pot (€30) is split equally between the 2 winners (€15 each).
*   **Draw / Refund:** If everyone reaches the goal, everyone gets their original stake back.

---

## 4. Database Schema Design (Supabase / Postgres)

```sql
-- Users Table (Extended profile linked to auth.users)
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Challenges Table
CREATE TABLE public.challenges (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  creator_id UUID REFERENCES public.profiles(id),
  title VARCHAR(100) NOT NULL,
  stake_amount DECIMAL(10,2) NOT NULL,
  goal_type VARCHAR(50) NOT NULL, -- e.g., 'STEPS', 'WORKOUT_COUNT', 'CODING_HOURS', 'STUDY_HOURS'
  target_value INT NOT NULL,       -- e.g., 10000 steps
  start_date TIMESTAMP WITH TIME ZONE NOT NULL,
  end_date TIMESTAMP WITH TIME ZONE NOT NULL,
  status VARCHAR(20) DEFAULT 'UPCOMING', -- 'UPCOMING', 'ACTIVE', 'COMPLETED', 'CANCELLED'
  invite_code VARCHAR(10) UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Participants Table
CREATE TABLE public.challenge_participants (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  challenge_id UUID REFERENCES public.challenges(id) ON DELETE CASCADE,
  user_id UUID REFERENCES public.profiles(id),
  payment_status VARCHAR(20) DEFAULT 'PENDING', -- 'PENDING', 'PAID', 'REFUNDED'
  goal_status VARCHAR(20) DEFAULT 'IN_PROGRESS', -- 'IN_PROGRESS', 'SUCCESS', 'FAILED'
  joined_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(challenge_id, user_id)
);

-- Activity Logs / Daily Metrics
CREATE TABLE public.activity_logs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  participant_id UUID REFERENCES public.challenge_participants(id) ON DELETE CASCADE,
  log_date DATE NOT NULL,
  metric_value INT NOT NULL, -- e.g., 10500 steps
  proof_url TEXT,            -- URL to proof image (if manual)
  verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Payout Transactions
CREATE TABLE public.payouts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  challenge_id UUID REFERENCES public.challenges(id),
  user_id UUID REFERENCES public.profiles(id),
  amount DECIMAL(10,2) NOT NULL,
  stripe_payout_id TEXT,
  status VARCHAR(20) DEFAULT 'PENDING', -- 'PENDING', 'COMPLETED', 'FAILED'
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 5. Step-by-Step Implementation Plan

### Phase 1: Planning & Setup (Weeks 1–2)
1. Initialize Next.js repository with Tailwind CSS.
2. Set up Supabase Project (Database schema, Auth providers, Storage buckets).
3. Configure Stripe Developer Account for handling stakes and transfers.

### Phase 2: MVP Development (Weeks 3–6)
1. **Auth & Profile:** Build Sign-in, Sign-up, and Dashboard pages.
2. **Challenge Creation:** Build form to create challenges and generate invite codes.
3. **Payments Integration:** Attach Stripe checkout/payment intents for staking money.
4. **Data Input & Tracking:** Implement manual proof submission plus basic auto-sync (Strava / GitHub).
5. **Leaderboard:** Build real-time challenge status UI using Supabase Realtime capabilities.

### Phase 3: Testing & Settlement Automation (Weeks 7–8)
1. Build Supabase Edge Function scheduled via Cron to finalize challenges when `end_date` passes.
2. Automate pot division logic and payout disbursement via Stripe.
3. Closed Beta testing with 3–5 groups of friends (real money testing with small stakes like €1–€5).

---

## 6. Long-Term Roadmap & Scale Strategy

```
  [ MVP Phase ]          [ Growth Phase ]            [ Expansion Phase ]
Goal Pools & Stakes ---> Public Sponsored Pools ---> Auto-Tracking Integrations
Manual/API Proof    ---> Corporate Wellness    ---> Anti-Cheat AI Verification
```

### Phase 1: MVP (Months 1–3)
*   Focus purely on private group challenges among friends.
*   Simple metrics (Steps, Workouts, Coding Hours).
*   Payment stakes via credit card or digital wallets.

### Phase 2: Engagement & Social Features (Months 4–6)
*   **Public Open Challenges:** Join larger community pools (e.g., 100 people stake €10 each into a €1,000 pot).
*   **Anti-Cheat System:** AI verification for proof uploads + cross-referencing wearable data and coding activity.
*   **Platform Monetization:** LockedIn takes a small service fee (e.g., 5% to 8%) on total pot settlements.

### Phase 3: Ecosystem & B2B Expansion (Months 7–12)
*   **Corporate Wellness:** Companies fund health pools for employees (e.g., Company matches €10 for every €10 an employee stakes).
*   **Brand Sponsorships:** Lifestyle & tech brands (MyProtein, Nike, GitHub) sponsor public challenges with free products alongside cash prizes.
*   **Native Mobile Apps:** Build React Native or Flutter apps for background step sync via Apple Health and Google Connect.