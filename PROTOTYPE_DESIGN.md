# PathWeaver: High-Fidelity Prototype Design

## Phase 2: Clickable Prototype Specification

### Screen Flow Architecture

```
Landing Page
    ↓
Login/Register
    ↓
Dashboard (Main Hub)
    ├── AI Chatbot
    ├── Goals Management
    ├── Session Scheduling
    ├── Progress & Rewards
    └── Profile Settings
```

---

## Screen Specifications

### 1. Landing Page

**Purpose:** First impression, value proposition, call-to-action

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [PathWeaver Logo]              [Login] [Get Started]    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│         AI-Powered Mentorship & Career Guidance         │
│                                                          │
│    Your Personal Mentor, Available 24/7                 │
│                                                          │
│             [Get Started Free →]                        │
│                                                          │
├─────────────────────────────────────────────────────────┤
│  Features:                                              │
│                                                          │
│  [💬 Icon] AI Mentorship    [🎯 Icon] Goal Tracking    │
│  Real-time career          Set and achieve              │
│  guidance                  milestones                   │
│                                                          │
│  [📅 Icon] Scheduling      [🏆 Icon] Gamification      │
│  Book sessions &           Earn rewards for             │
│  reminders                 progress                     │
│                                                          │
├─────────────────────────────────────────────────────────┤
│  How It Works:                                          │
│  1. Sign up and create your profile                     │
│  2. Chat with your AI mentor                            │
│  3. Set your career goals                               │
│  4. Track progress and earn rewards                     │
│                                                          │
├─────────────────────────────────────────────────────────┤
│  Footer: About | Privacy | Terms | Contact             │
└─────────────────────────────────────────────────────────┘
```

**Elements:**
- Navigation bar with logo and CTA buttons
- Hero section with headline and primary CTA
- Feature cards with icons
- How it works section
- Footer links

**Interactions:**
- "Get Started" → Navigate to Register page
- "Login" → Navigate to Login page
- Scroll to reveal sections

---

### 2. Registration Page

**Purpose:** Create new user account

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [← Back]                    PathWeaver                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│               Create Your Account                        │
│                                                          │
│  Full Name: [_____________________________]             │
│                                                          │
│  Email: [__________________________________]             │
│                                                          │
│  Password: [_______________________________]             │
│  (min 8 characters)                                      │
│                                                          │
│  Confirm Password: [_______________________]             │
│                                                          │
│  [ ] I agree to Terms of Service and Privacy Policy     │
│                                                          │
│            [Create Account]                             │
│                                                          │
│  Already have an account? [Login]                       │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**Validation:**
- Email format validation
- Password strength indicator
- Password match confirmation
- Terms acceptance required

**Interactions:**
- Create Account → Validate → Create user → Send welcome email → Navigate to Dashboard
- Login link → Navigate to Login page
- Back button → Navigate to Landing page

---

### 3. Login Page

**Purpose:** Authenticate existing users

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [← Back]                    PathWeaver                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│               Welcome Back!                              │
│                                                          │
│  Email: [__________________________________]             │
│                                                          │
│  Password: [_______________________________]             │
│                                                          │
│  [ ] Remember me           [Forgot Password?]           │
│                                                          │
│            [Login]                                      │
│                                                          │
│  Don't have an account? [Sign Up]                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**Validation:**
- Email and password required
- Error messages for invalid credentials

**Interactions:**
- Login → Authenticate → Send login notification email → Navigate to Dashboard
- Sign Up link → Navigate to Register page
- Forgot Password → Navigate to Password Reset flow

---

### 4. Dashboard (Main Hub)

**Purpose:** Central navigation and activity overview

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  Welcome, [User Name]! 👋                   │
│ MENU     │                                              │
│          │  Your Progress Today                         │
│ 💬 Chat  │  ┌──────────┬──────────┬──────────┐        │
│          │  │ Goals    │ Sessions │ Points   │        │
│ 🎯 Goals │  │ 3/5      │ 2        │ 450      │        │
│          │  └──────────┴──────────┴──────────┘        │
│ 📅 Sched │                                              │
│   ule    │  Upcoming Sessions                          │
│          │  ┌──────────────────────────────────┐      │
│ 🏆 Rewar │  │ Career Planning Session          │      │
│   ds     │  │ Today at 2:00 PM                 │      │
│          │  │ [Join]                           │      │
│ ⚙️ Setti │  └──────────────────────────────────┘      │
│   ngs    │                                              │
│          │  Active Goals                               │
│          │  ┌──────────────────────────────────┐      │
│          │  │ ⚫ Complete Python Certification  │      │
│          │  │   Due: Nov 30  [70% ████████░░]  │      │
│          │  └──────────────────────────────────┘      │
│          │  ┌──────────────────────────────────┐      │
│          │  │ ⚫ Build Portfolio Website        │      │
│          │  │   Due: Dec 15  [40% ████░░░░░░]  │      │
│          │  └──────────────────────────────────┘      │
│          │                                              │
│          │  Quick Actions                              │
│          │  [Chat with AI] [New Goal] [Schedule]      │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Elements:**
- Left sidebar navigation
- Top navigation bar with user menu
- Stats cards (Goals, Sessions, Points)
- Upcoming sessions widget
- Active goals list with progress bars
- Quick action buttons

**Interactions:**
- Menu items → Navigate to respective pages
- Profile dropdown → Profile Settings, Logout
- Quick action buttons → Navigate to Chat/Goals/Schedule
- Goal cards → Navigate to Goal detail view

---

### 5. AI Chatbot Page

**Purpose:** Real-time mentorship conversations

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  AI Mentor Chat 💬                          │
│ MENU     │  ┌────────────────────────────────────────┐ │
│          │  │                                        │ │
│ 💬 Chat  │  │ AI: Hello! I'm your career mentor.    │ │
│          │  │ How can I help you today?             │ │
│ 🎯 Goals │  │                           [2:30 PM]   │ │
│          │  │                                        │ │
│ 📅 Sched │  │ You: I want to become a backend       │ │
│   ule    │  │ developer. Where should I start?      │ │
│          │  │ [2:31 PM]                             │ │
│ 🏆 Rewar │  │                                        │ │
│   ds     │  │ AI: Great choice! Here's a structured │ │
│          │  │ path for backend development:         │ │
│ ⚙️ Setti │  │                                        │ │
│   ngs    │  │ 1. Learn a programming language       │ │
│          │  │ 2. Master databases (SQL/NoSQL)       │ │
│          │  │ 3. Study APIs and frameworks          │ │
│          │  │                                        │ │
│          │  │ Recommended Resources:                │ │
│          │  │ • Node.js Fundamentals Course         │ │
│          │  │ • MongoDB University                  │ │
│          │  │                           [2:31 PM]   │ │
│          │  │                                        │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  [Type your message...]              [Send] │
│          │                                              │
│          │  Suggested Questions:                       │
│          │  • How to prepare for interviews?           │
│          │  • What skills are in demand?               │
│          │  • Career path recommendations              │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Elements:**
- Chat message area (scrollable)
- Message input field
- Send button
- Suggested questions chips
- Timestamp for each message
- AI provider indicator (subtle)

**Interactions:**
- Type message → Send → AI processes → Response appears
- Click suggested question → Auto-populate input
- Scroll to view history
- Links in AI responses → Open in new tab
- Earn 5 points per meaningful conversation

---

### 6. Goals Management Page

**Purpose:** Create, track, and manage career goals

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  My Career Goals 🎯      [+ New Goal]       │
│ MENU     │                                              │
│          │  Filter: [All ▼] [Active] [Completed]       │
│ 💬 Chat  │                                              │
│          │  ┌────────────────────────────────────────┐ │
│ 🎯 Goals │  │ Complete Python Certification           │ │
│          │  │ Status: In Progress                     │ │
│ 📅 Sched │  │ Deadline: Nov 30, 2026                  │ │
│   ule    │  │ Progress: 70% ████████░░                │ │
│          │  │                                         │ │
│ 🏆 Rewar │  │ Milestones:                             │ │
│   ds     │  │ ✓ Complete basics module                │ │
│          │  │ ✓ Build 3 practice projects             │ │
│ ⚙️ Setti │  │ ⚪ Take certification exam               │ │
│   ngs    │  │                                         │ │
│          │  │ [View Details] [Edit] [Mark Complete]  │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ Build Portfolio Website                 │ │
│          │  │ Status: In Progress                     │ │
│          │  │ Deadline: Dec 15, 2026                  │ │
│          │  │ Progress: 40% ████░░░░░░                │ │
│          │  │                                         │ │
│          │  │ [View Details] [Edit] [Mark Complete]  │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ ✓ Learn Git Version Control             │ │
│          │  │ Completed: Nov 5, 2026                  │ │
│          │  │ [View Details]                          │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Interactions:**
- New Goal button → Open goal creation modal
- View Details → Navigate to goal detail page
- Edit → Open edit modal
- Mark Complete → Confirmation → Award points → Update status
- Filter buttons → Show/hide goals by status

**Goal Creation Modal:**
```
┌─────────────────────────────────────────────┐
│  Create New Goal                      [×]   │
├─────────────────────────────────────────────┤
│  Goal Title:                                │
│  [_____________________________________]    │
│                                             │
│  Description:                               │
│  [_____________________________________]    │
│  [_____________________________________]    │
│  [_____________________________________]    │
│                                             │
│  Deadline:                                  │
│  [___/___/______] [📅]                     │
│                                             │
│  Priority:                                  │
│  ⚪ Low  ⚪ Medium  ⚪ High                 │
│                                             │
│  Milestones (optional):                     │
│  [_____________________________________]    │
│  [+ Add Milestone]                          │
│                                             │
│  [ ] Sync with Google Calendar              │
│                                             │
│         [Cancel]  [Create Goal]            │
└─────────────────────────────────────────────┘
```

---

### 7. Session Scheduling Page

**Purpose:** Book and manage mentorship sessions

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  Mentorship Sessions 📅  [+ Schedule Session]│
│ MENU     │                                              │
│          │  ┌─ Calendar View ─┬─ List View ─┐          │
│ 💬 Chat  │                                              │
│          │     November 2026                            │
│ 🎯 Goals │  Su Mo Tu We Th Fr Sa                       │
│          │              1  2  3  4  5  6  7            │
│ 📅 Sched │   8  9 10 11 12 13 [14]                     │
│   ule    │  15 16 17 18 19 20 21                       │
│          │  22 23 24 25 26 27 28                       │
│ 🏆 Rewar │  29 30                                       │
│   ds     │                                              │
│          │  Upcoming Sessions                           │
│ ⚙️ Setti │  ┌────────────────────────────────────────┐ │
│   ngs    │  │ Career Planning Strategy                │ │
│          │  │ Today, Nov 14 at 2:00 PM                │ │
│          │  │ Topic: Backend development roadmap      │ │
│          │  │ [Join Session] [Reschedule] [Cancel]    │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ Resume Review Session                   │ │
│          │  │ Nov 18 at 10:00 AM                      │ │
│          │  │ Topic: Resume optimization tips         │ │
│          │  │ [Reschedule] [Cancel]                   │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  Past Sessions (3)                          │
│          │  [View History]                             │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Schedule Session Modal:**
```
┌─────────────────────────────────────────────┐
│  Schedule Mentorship Session          [×]   │
├─────────────────────────────────────────────┤
│  Session Topic:                             │
│  [_____________________________________]    │
│                                             │
│  Preferred Date:                            │
│  [___/___/______] [📅]                     │
│                                             │
│  Preferred Time:                            │
│  [__:__ __] [AM/PM ▼]                      │
│                                             │
│  Focus Area:                                │
│  ☐ Career Planning                          │
│  ☐ Skill Development                        │
│  ☐ Interview Preparation                    │
│  ☐ Goal Setting                             │
│  ☐ Other                                    │
│                                             │
│  Notes (optional):                          │
│  [_____________________________________]    │
│  [_____________________________________]    │
│                                             │
│  Email Reminders:                           │
│  ☑ 24 hours before                          │
│  ☑ 1 hour before                            │
│                                             │
│         [Cancel]  [Schedule]               │
└─────────────────────────────────────────────┘
```

**Interactions:**
- Schedule Session → Open modal → Fill form → Schedule → Send confirmation email
- Join Session → Navigate to session interface (chat-based)
- Reschedule → Open edit modal
- Cancel → Confirmation → Cancel session → Send notification
- View History → Show completed sessions

---

### 8. Progress & Rewards Page

**Purpose:** Gamification dashboard with achievements

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  Rewards & Achievements 🏆                   │
│ MENU     │                                              │
│          │  Your Total Points: 450                      │
│ 💬 Chat  │  Current Level: Rising Star (Level 3)        │
│          │  Next Level: 550 points                      │
│ 🎯 Goals │  [████████░░] 82%                           │
│          │                                              │
│ 📅 Sched │  Recent Achievements                         │
│   ule    │  ┌────────────────────────────────────────┐ │
│          │  │ 🎯 Goal Setter Badge                    │ │
│ 🏆 Rewar │  │ Created 5 career goals                  │ │
│   ds     │  │ Earned: Nov 10, 2026                    │ │
│          │  │ +50 points                              │ │
│ ⚙️ Setti │  └────────────────────────────────────────┘ │
│   ngs    │                                              │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ 💬 Conversation Champion                │ │
│          │  │ Completed 10 AI chat sessions           │ │
│          │  │ Earned: Nov 8, 2026                     │ │
│          │  │ +30 points                              │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  Available Badges (Locked)                  │
│          │  ┌──────┬──────┬──────┬──────┐            │
│          │  │ 🔒   │ 🔒   │ 🔒   │ 🔒   │            │
│          │  │Expert│Early │Team  │Career│            │
│          │  │ 1000 │ Bird │Player│Master│            │
│          │  │points│10 AM │Share │  50  │            │
│          │  │      │ Sess │Goal  │Goals │            │
│          │  └──────┴──────┴──────┴──────┘            │
│          │                                              │
│          │  Points Breakdown                           │
│          │  • Goals Completed: 200 pts                 │
│          │  • Chat Sessions: 150 pts                   │
│          │  • Sessions Attended: 100 pts               │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Elements:**
- Total points display
- Level indicator with progress bar
- Achievement cards (earned)
- Locked badges with unlock criteria
- Points breakdown by activity

**Interactions:**
- Badge cards → Show detail modal with description
- Points history → Expand to show transaction log

---

### 9. Profile Settings Page

**Purpose:** Manage account settings and preferences

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ PathWeaver  [Dashboard] [Profile ▼] [Logout]           │
├──────────┬──────────────────────────────────────────────┤
│          │  Profile Settings ⚙️                        │
│ MENU     │                                              │
│          │  Personal Information                        │
│ 💬 Chat  │  ┌────────────────────────────────────────┐ │
│          │  │ Full Name:                              │ │
│ 🎯 Goals │  │ [John Doe___________________________]   │ │
│          │  │                                         │ │
│ 📅 Sched │  │ Email:                                  │ │
│   ule    │  │ [john.doe@email.com________________]    │ │
│          │  │                                         │ │
│ 🏆 Rewar │  │ Bio:                                    │ │
│   ds     │  │ [____________________________________]  │ │
│          │  │ [____________________________________]  │ │
│ ⚙️ Setti │  │                                         │ │
│   ngs    │  │ [Update Profile]                        │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  Password                                    │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ Current Password: [________________]    │ │
│          │  │ New Password: [____________________]    │ │
│          │  │ Confirm Password: [________________]    │ │
│          │  │                                         │ │
│          │  │ [Change Password]                       │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  Notification Preferences                   │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ ☑ Email notifications                   │ │
│          │  │ ☑ Login alerts                          │ │
│          │  │ ☑ Session reminders                     │ │
│          │  │ ☑ Goal deadline alerts                  │ │
│          │  │                                         │ │
│          │  │ [Save Preferences]                      │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  Connected Services                         │
│          │  ┌────────────────────────────────────────┐ │
│          │  │ ✓ Google Calendar (Connected)           │ │
│          │  │   [Disconnect]                          │ │
│          │  │                                         │ │
│          │  │ ⚪ Google Calendar (Not Connected)       │ │
│          │  │   [Connect]                             │ │
│          │  └────────────────────────────────────────┘ │
│          │                                              │
│          │  [Delete Account]                           │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Interactions:**
- Update Profile → Validate → Save to database
- Change Password → Validate → Hash → Update → Send confirmation email
- Save Preferences → Update user settings
- Connect Google Calendar → OAuth flow → Store token
- Delete Account → Confirmation modal → Soft delete user

---

## User Journey Maps

### Journey 1: First-Time User Experience

**Persona:** Sarah, 22, Computer Science student

**Steps:**
1. Lands on homepage
2. Reads value proposition
3. Clicks "Get Started"
4. Fills registration form
5. Receives welcome email
6. Arrives at dashboard
7. Sees tutorial tooltips
8. Clicks "Chat with AI"
9. Asks first career question
10. Receives personalized guidance
11. Creates first career goal
12. Earns first achievement badge
13. Explores other features

**Touchpoints:**
- Landing page
- Registration
- Email confirmation
- Dashboard
- AI Chat
- Goals page
- Rewards notification

**Emotions:**
- Curious → Interested → Confident → Engaged → Accomplished

---

### Journey 2: Returning User - Goal Management

**Persona:** Michael, 25, recent graduate

**Steps:**
1. Logs in
2. Sees dashboard with active goals
3. Notices goal progress (70%)
4. Clicks on goal detail
5. Marks milestone as complete
6. Earns 20 points
7. Receives congratulations notification
8. Checks rewards dashboard
9. Sees new badge unlocked
10. Shares achievement (future feature)

**Touchpoints:**
- Login page
- Dashboard
- Goals page
- Rewards page
- Email notification

**Emotions:**
- Motivated → Productive → Accomplished → Proud

---

### Journey 3: Scheduling and Attending Session

**Persona:** Emma, 24, career switcher

**Steps:**
1. Opens dashboard
2. Clicks "Schedule" from quick actions
3. Opens scheduling modal
4. Selects date, time, topic
5. Confirms booking
6. Receives confirmation email
7. 24 hours before: receives reminder email
8. 1 hour before: receives reminder email
9. Clicks "Join Session" from email or dashboard
10. Has conversation with AI mentor
11. Takes notes during session
12. Session ends, earns 25 points
13. Receives session summary email

**Touchpoints:**
- Dashboard
- Schedule modal
- Confirmation email
- Reminder emails
- Session interface
- Summary email
- Rewards update

**Emotions:**
- Proactive → Organized → Prepared → Focused → Satisfied

---

## Responsive Design Considerations

### Mobile Layout (< 768px)

**Dashboard:**
```
┌─────────────────────────┐
│ ☰  PathWeaver    [👤]  │
├─────────────────────────┤
│ Welcome, Sarah! 👋      │
│                         │
│ ┌─────┬─────┬─────┐    │
│ │Goals│Sess │Pts  │    │
│ │ 3/5 │ 2   │ 450 │    │
│ └─────┴─────┴─────┘    │
│                         │
│ Upcoming Sessions       │
│ ┌───────────────────┐  │
│ │ Career Planning   │  │
│ │ Today 2:00 PM     │  │
│ │ [Join]            │  │
│ └───────────────────┘  │
│                         │
│ Quick Actions           │
│ [💬] [🎯] [📅] [🏆]  │
│                         │
└─────────────────────────┘
```

**Chat (Mobile):**
```
┌─────────────────────────┐
│ [←] AI Mentor      [⋮]  │
├─────────────────────────┤
│                         │
│ AI: Hello! How can     │
│ I help you today?      │
│                         │
│         You: I want to │
│         become a back  │
│         end developer  │
│                         │
│ AI: Great choice!      │
│ Here's a path...       │
│                         │
│                         │
├─────────────────────────┤
│ [Type message...] [↑]  │
└─────────────────────────┘
```

### Tablet Layout (768px - 1024px)

- Collapsible sidebar
- Maintained navigation
- Adjusted grid layouts
- Touch-optimized buttons

---

## Interaction States

### Button States
- Default: Primary color
- Hover: Darker shade
- Active: Pressed effect
- Disabled: Gray with reduced opacity
- Loading: Spinner animation

### Form States
- Empty: Placeholder text
- Focus: Blue border
- Valid: Green checkmark
- Invalid: Red border + error message
- Disabled: Gray background

### Card States
- Default: White background, subtle shadow
- Hover: Elevated shadow, scale 1.02
- Selected: Blue border
- Completed: Green accent
- Disabled: Reduced opacity

---

## Color Palette

**Primary Colors:**
- Primary Blue: #3B82F6
- Primary Dark: #1E40AF
- Primary Light: #DBEAFE

**Secondary Colors:**
- Success Green: #10B981
- Warning Yellow: #F59E0B
- Error Red: #EF4444
- Info Purple: #8B5CF6

**Neutral Colors:**
- Gray 900: #111827 (text)
- Gray 600: #4B5563 (secondary text)
- Gray 300: #D1D5DB (borders)
- Gray 100: #F3F4F6 (backgrounds)
- White: #FFFFFF

**Accent Colors:**
- Chat: #3B82F6
- Goals: #10B981
- Schedule: #F59E0B
- Rewards: #8B5CF6

---

## Typography

**Font Family:**
- Primary: Inter, -apple-system, sans-serif
- Monospace: 'Fira Code', monospace (for code snippets)

**Font Sizes:**
- h1: 2.5rem (40px) - Page titles
- h2: 2rem (32px) - Section headers
- h3: 1.5rem (24px) - Card titles
- Body: 1rem (16px) - Regular text
- Small: 0.875rem (14px) - Captions
- Tiny: 0.75rem (12px) - Labels

**Font Weights:**
- Light: 300
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

---

## Iconography

**Icon Library:** Heroicons / Font Awesome

**Key Icons:**
- Chat: 💬 (ChatBubbleLeftRightIcon)
- Goals: 🎯 (TargetIcon)
- Schedule: 📅 (CalendarIcon)
- Rewards: 🏆 (TrophyIcon)
- Settings: ⚙️ (CogIcon)
- Profile: 👤 (UserIcon)
- Logout: → (ArrowRightOnRectangleIcon)
- Add: + (PlusIcon)
- Edit: ✏️ (PencilIcon)
- Delete: 🗑️ (TrashIcon)
- Check: ✓ (CheckIcon)
- Close: × (XMarkIcon)

---

## Animations & Transitions

**Page Transitions:**
- Fade in: 300ms ease
- Slide in: 400ms cubic-bezier

**Micro-interactions:**
- Button hover: 150ms ease
- Modal open/close: 250ms ease
- Card expand: 300ms ease-out
- Progress bar fill: 500ms ease-in-out

**Loading States:**
- Spinner: Rotate 360° in 1s linear infinite
- Skeleton screens: Shimmer effect 1.5s
- Progress indicators: Indeterminate animation

---

## Accessibility (WCAG 2.1 AA)

**Requirements:**
- Minimum contrast ratio 4.5:1 for text
- Keyboard navigation support
- ARIA labels for screen readers
- Focus indicators visible
- Alt text for images
- Form labels and error messages
- Semantic HTML structure

**Keyboard Shortcuts:**
- Tab: Navigate forward
- Shift+Tab: Navigate backward
- Enter: Activate button/link
- Esc: Close modal/dropdown
- Arrow keys: Navigate lists

---

## Prototype Navigation Flow

```
START → Landing Page
         ↓
    [Get Started]
         ↓
    Register Page
         ↓
    [Create Account]
         ↓
    Dashboard ←────────────────┐
         ├─[Chat]→ AI Chatbot  │
         ├─[Goals]→ Goals Page │
         ├─[Schedule]→ Schedule Page
         ├─[Rewards]→ Rewards Page
         └─[Settings]→ Settings Page
                 ↓
           [Logout]→ Landing Page

LOGIN PATH:
Landing → [Login] → Login Page → [Submit] → Dashboard
```

---

## Prototype Tools & Delivery

**Recommended Tool:** Figma (for high-fidelity clickable prototype)

**Deliverables:**
1. Figma file with all screens
2. Interactive prototype link
3. Design specifications document
4. Asset exports (icons, images)
5. Color palette and typography guide

**Prototype Features:**
- Clickable buttons and navigation
- Simulated form inputs
- Modal interactions
- Dropdown menus
- Hover states
- Mobile/tablet/desktop views

---

**Document Version:** 1.0
**Last Updated:** 2026-01-14
**Project:** PathWeaver - High-Fidelity Prototype Design
