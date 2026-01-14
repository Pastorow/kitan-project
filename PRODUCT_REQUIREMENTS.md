# PathWeaver: Product Requirements Document

## Phase 1: Product Deconstruction

### Core Idea
PathWeaver is an AI-powered mentorship and career guidance application that provides personalized, continuous, and scalable mentorship experiences to students and young professionals. It combines conversational AI, goal tracking, scheduling, and gamification into a unified platform.

### User Personas

**Primary User: Students and Young Professionals**
- Age: 18-30 years
- Education: University students, recent graduates
- Needs: Career guidance, mentorship, goal setting, structured learning path
- Pain Points: Limited access to human mentors, lack of personalized guidance, unclear career paths, poor progress tracking

**Secondary Stakeholders: Educational Institutions**
- Needs: Scalable student support system
- Pain Points: High student-to-advisor ratios, resource constraints

### Problem Statement
Students face significant challenges in career planning and mentorship:
1. Limited access to continuous and personalized mentorship due to human resource constraints
2. Absence of scalable systems to support thousands of students simultaneously
3. Students making uninformed career decisions without structured guidance
4. Lack of effective progress-tracking tools connecting academic efforts with career goals

### Core Features

#### 1. AI-Powered Chatbot
- Real-time mentorship conversations
- Career guidance and advice
- Learning resource recommendations (courses, articles, workshops)
- Context-aware responses based on user profile, goals, and history
- Multi-provider AI support (Claude primary, Gemini/OpenAI backup)

#### 2. Goal Setting & Tracking
- Create and manage career goals
- Set milestones and deadlines
- Track progress toward goals
- Google Calendar API integration for deadline reminders
- Visual progress indicators

#### 3. Session Scheduling
- Book mentorship sessions
- Calendar integration
- Automated email reminders (SendGrid)
- Session history and notes

#### 4. Gamification
- Points system for completed activities
- Badges and achievements
- Rewards for goal completion
- Progress visualization
- Leaderboard (optional)

#### 5. User Authentication
- Secure registration and login
- JWT-based session management
- User profiles
- Login notifications for security

#### 6. Dashboard
- Central hub for all features
- Quick access to chat, goals, schedule, rewards
- Activity overview
- Upcoming sessions and deadlines

### User Workflows

#### Workflow 1: New User Onboarding
1. User visits PathWeaver
2. Creates account (email, password, full name)
3. Completes profile setup (interests, career goals)
4. Receives welcome notification
5. Lands on dashboard with tutorial prompts

#### Workflow 2: AI Mentorship Session
1. User clicks "Chat with AI Mentor"
2. Types question or career concern
3. AI analyzes user profile, goals, and history
4. Returns personalized guidance and resource recommendations
5. Conversation saved to database
6. User earns points for engagement

#### Workflow 3: Setting Career Goals
1. User navigates to "Goals" section
2. Clicks "Create New Goal"
3. Enters goal title, description, deadline
4. Optionally adds milestones
5. System saves goal to database
6. System syncs deadline with Google Calendar
7. User receives confirmation

#### Workflow 4: Scheduling Mentorship Session
1. User goes to "Schedule" section
2. Selects date, time, and topic
3. System validates availability
4. Session saved to database
5. SendGrid sends confirmation email
6. Automated reminders sent (24h and 1h before)

#### Workflow 5: Tracking Progress & Rewards
1. User completes activities (chat sessions, goals, tasks)
2. System automatically awards points
3. User checks "Rewards" dashboard
4. Views earned points, badges, achievements
5. Sees progress toward next reward tier

### Functional Requirements

#### FR1: User Management
- FR1.1: Users must be able to register with email and password
- FR1.2: Users must be able to log in securely
- FR1.3: Users must be able to update their profiles
- FR1.4: Users must receive login notifications via email

#### FR2: AI Chatbot
- FR2.1: Users must interact with AI chatbot in real-time
- FR2.2: Chatbot must provide career guidance
- FR2.3: Chatbot must recommend learning resources
- FR2.4: Chatbot must maintain conversation context
- FR2.5: System must support multiple AI providers with automatic fallback

#### FR3: Goal Management
- FR3.1: Users must be able to create career goals
- FR3.2: Users must be able to set deadlines
- FR3.3: Users must be able to add milestones
- FR3.4: Users must be able to track goal progress
- FR3.5: System must sync goals with Google Calendar
- FR3.6: Users must be able to mark goals as complete

#### FR4: Session Scheduling
- FR4.1: Users must be able to schedule mentorship sessions
- FR4.2: Users must receive email confirmations
- FR4.3: Users must receive automated reminders
- FR4.4: Users must view session history

#### FR5: Gamification
- FR5.1: System must award points for user activities
- FR5.2: System must grant badges for achievements
- FR5.3: Users must view their rewards dashboard
- FR5.4: System must calculate and display total points

#### FR6: Notifications
- FR6.1: System must send email notifications for logins
- FR6.2: System must send session reminders
- FR6.3: System must send goal deadline alerts

### Non-Functional Requirements

#### NFR1: Performance
- Response time < 2 seconds for chatbot queries
- Dashboard load time < 3 seconds
- Support 1000+ concurrent users

#### NFR2: Scalability
- Horizontal scaling capability
- Cloud-based infrastructure
- Database optimization for growth

#### NFR3: Security
- Password hashing (bcrypt)
- JWT token authentication
- HTTPS encryption
- Input validation and sanitization
- Protection against XSS, SQL injection, CSRF

#### NFR4: Usability
- Intuitive user interface
- Mobile-responsive design
- Accessibility standards (WCAG 2.1)
- Clear error messages

#### NFR5: Maintainability
- Modular codebase
- Comprehensive documentation
- Version control (Git)
- Code comments

#### NFR6: Availability
- 99% uptime target
- Automated backups
- Error logging and monitoring

#### NFR7: Compliance
- GDPR/data protection compliance
- Privacy policy
- Terms of service
- Secure data storage

### System Architecture

#### Architecture Style
Client-server architecture with clear separation:

**Frontend Layer**
- React.js application
- Deployed on Vercel
- Responsive UI components
- State management
- API integration

**Backend Layer**
- Node.js with Express.js
- Deployed on Render
- RESTful API endpoints
- Business logic processing
- Authentication middleware
- External API integration

**Database Layer**
- MongoDB (document-oriented)
- User profiles and credentials
- Chat histories
- Goals and milestones
- Schedules and sessions
- Rewards and achievements

**External Services**
- Anthropic Claude API (primary AI)
- Google Gemini API (backup AI)
- OpenAI API (secondary backup)
- Google Calendar API (goal deadlines)
- SendGrid API (email notifications)

### Data Models

#### User
- UserID (ObjectId)
- FullName (String)
- Email (String, unique)
- Password (String, hashed)
- Role (String)
- DateJoined (Date)
- Points (Number)

#### Goal
- GoalID (ObjectId)
- UserID (ObjectId, ref: User)
- GoalTitle (String)
- Description (String)
- Deadline (Date)
- Status (String: pending/in_progress/completed)
- Milestones (Array)
- CalendarEventID (String)

#### Schedule
- SessionID (ObjectId)
- UserID (ObjectId, ref: User)
- Topic (String)
- Date (Date)
- Time (String)
- ReminderSent (Boolean)

#### Chat
- ChatID (ObjectId)
- UserID (ObjectId, ref: User)
- Message (String)
- Role (String: user/assistant)
- Timestamp (Date)
- AIProvider (String)

#### Reward
- RewardID (ObjectId)
- UserID (ObjectId, ref: User)
- PointsEarned (Number)
- RewardType (String)
- DateEarned (Date)

#### Resource
- ResourceID (ObjectId)
- Title (String)
- Link (String)
- Category (String)
- RelatedGoals (Array of ObjectIds)

### Technology Stack

#### Frontend
- React.js 18+
- React Router (navigation)
- Axios (HTTP client)
- TailwindCSS or Material-UI (styling)
- React Query (state management)

#### Backend
- Node.js 18+
- Express.js 4+
- Mongoose (MongoDB ODM)
- JWT (authentication)
- bcrypt (password hashing)
- dotenv (environment variables)

#### Database
- MongoDB Atlas (cloud database)

#### External APIs
- Anthropic Claude API
- Google Gemini API
- OpenAI API
- Google Calendar API
- SendGrid Email API

#### Development Tools
- Git & GitHub (version control)
- VS Code (IDE)
- Postman (API testing)
- Figma (UI/UX design)

#### Deployment
- Vercel (frontend hosting)
- Render (backend hosting)
- MongoDB Atlas (database hosting)

### Success Metrics
1. User engagement: Daily active users
2. Chat sessions: Number of AI conversations per user
3. Goal completion rate: % of goals marked complete
4. Session attendance: % of scheduled sessions attended
5. User retention: 30-day and 90-day retention rates
6. Response time: Average AI response time
7. System uptime: % availability

### Future Enhancements (Post-MVP)
1. Mobile native apps (iOS, Android)
2. Advanced analytics dashboard
3. Human mentor marketplace
4. Video mentorship sessions
5. Group mentorship rooms
6. Career path templates
7. Resume builder integration
8. Job board integration
9. Peer networking features
10. Institutional admin panel

---

**Document Version:** 1.0
**Last Updated:** 2026-01-14
**Project:** PathWeaver - AI-Powered Mentorship & Career Guidance Agent
**Authors:** Based on specification by Emenike Chukwuka Chiemelie & Ogunyemi Olaoluwakitan Serita
