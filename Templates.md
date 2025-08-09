# Templates

Detailed guidance for all templates with field-by-field instructions, examples, and copy-pasteable blocks.

---

## Overview

This repository provides three interconnected templates that guide you from idea to working MVP:

1. **[PRD Template](#prd-template)** → Define WHAT to build (product requirements)
2. **[Tech Design Template](#tech-design-template)** → Define HOW to build it (technical approach) 
3. **[MVP Code Template](#mvp-code-template)** → Generate actual working code

Each template is designed to work with AI assistants and includes proven prompts for different experience levels.

---

## PRD Template

**File:** `part2-prd-mvp.md` | **Intended Audience:** Product managers, stakeholders, vibe-coders | **When to Use:** After completing initial research, before technical design

### Purpose and Structure

The PRD template transforms your research and ideas into a structured product specification that guides development decisions. It answers these key questions:
- **What problem** are we solving?
- **Who** has this problem?
- **What features** must we build?
- **How** will we measure success?

### Field-by-Field Guidance

#### Section 1: Product Overview
```markdown
## 🎯 Product Overview

**App Name:** [Clear, memorable name]
**Tagline:** [One-sentence value proposition]
**Launch Goal:** [Specific, measurable objective]
**Target Launch:** [Realistic timeline]
```

**Do's:**
- Keep the tagline under 12 words
- Make launch goals specific and measurable
- Set realistic timelines based on complexity

**Don'ts:**
- Use generic names that are hard to remember
- Set vague goals like "get users"
- Promise unrealistic delivery dates

#### Section 2: Target Users
```markdown
## 👥 Who It's For

### Primary User: [Persona Name]
[Detailed user description with demographics, behaviors, pain points]

**Their Current Pain:**
- [Specific problem 1]
- [Specific problem 2]

**What They Need:**
- [Specific need 1]
- [Specific need 2]
```

**Do's:**
- Base personas on real research, not assumptions
- Include specific demographics and behavioral patterns
- Focus on one primary persona for MVP

**Don'ts:**
- Create too many personas (confuses focus)
- Use generic descriptions like "busy professionals"
- Ignore the emotional aspects of user needs

#### Section 3: Core Features
```markdown
## ✨ MVP Features

### 🔴 Must Have for Launch
#### 1. [Feature Name]
- **What:** [Clear description]
- **User Story:** As a [user], I want to [action] so that [benefit]
- **Success Criteria:** [Measurable outcomes]
- **Priority:** P0 (Critical)
```

**Do's:**
- Limit must-have features to 3-5 items
- Write testable success criteria
- Connect each feature to user value

**Don'ts:**
- Include nice-to-have features as must-haves
- Write vague acceptance criteria
- Forget to prioritize features

### Example PRD Prompts

#### For Greenfield Products (New Idea)
```
Create a PRD for my new app idea: [describe your concept in 2-3 sentences]

Target users: [describe your intended users]
Core problem: [what problem does this solve]
Inspiration: [any apps you like or want to improve upon]

Structure the PRD with:
1. Clear problem statement and user personas
2. 3-5 must-have features for MVP
3. Success metrics we can actually measure
4. Simple user journey from discovery to value

Keep it focused on MVP scope - we can add features later.
```

#### For Feature Iteration (Adding to Existing Product)
```
Help me create a PRD for a new feature: [describe the feature]

Context:
- Existing product: [brief description]
- Current users: [who uses it now]
- Why this feature: [user feedback, data, or business need]
- Success definition: [how we'll know it works]

Create a focused PRD that includes:
1. How this fits our existing user journey
2. Specific feature requirements and edge cases
3. Impact on current functionality
4. Rollout strategy (gradual vs full launch)

Focus on user value and minimize development complexity.
```

### Copy-Pasteable PRD Template Block

```markdown
# Product Requirements Document: [App Name] MVP

## 🎯 Product Overview
**App Name:** [Name]
**Tagline:** [One-sentence value proposition]
**Launch Goal:** [Specific measurable objective]
**Target Launch:** [Date]

## 👥 Who It's For

### Primary User: [Persona Name]
[User description with demographics, behaviors, motivations]

**Current Pain Points:**
- [Pain point 1]
- [Pain point 2]

**What Success Looks Like for Them:**
- [Outcome 1]
- [Outcome 2]

## 🎬 User Journey
1. **Discovery:** [How they find you]
2. **First Use:** [Onboarding experience]
3. **Core Value:** [Main user action]
4. **Success:** [Value delivered]

## ✨ MVP Features

### 🔴 Must Have for Launch
#### 1. [Feature Name]
- **What:** [Description]
- **User Story:** As a [user], I want [action] so that [benefit]
- **Success Criteria:** [Measurable outcomes]
- **Priority:** P0 (Critical)

### 🟡 Nice to Have (Future Versions)
- [Feature]: [Brief description and rationale for waiting]

## 📊 Success Metrics
| Metric | Target | Timeline | How to Measure |
|--------|--------|----------|----------------|
| [Metric 1] | [Number] | [Timeframe] | [Tool/Method] |
| [Metric 2] | [Number] | [Timeframe] | [Tool/Method] |

## 🚫 Out of Scope (Not in MVP)
- [Feature]: [Why it's excluded]

## ✅ Definition of Done
MVP is ready when:
- [ ] All P0 features are functional
- [ ] Core user journey works end-to-end
- [ ] Success metrics are being tracked
- [ ] [Additional criteria specific to your project]
```

---

## Tech Design Template

**File:** `part3-tech-design-mvp.md` | **Intended Audience:** Software engineers, tech leads | **When to Use:** After PRD approval, before development

### Purpose and Structure

The Tech Design template converts PRD requirements into a technical implementation plan. It defines:
- **Architecture** and technology choices
- **Database** schema and API design
- **Security** and performance considerations
- **Deployment** strategy and monitoring

### Key Sections Breakdown

#### Technology Stack Selection
```markdown
## 🛠 Technology Stack

### Frontend: [Framework Choice]
**Why:** [Rationale based on requirements]
**Alternatives Considered:** [Other options and why rejected]
**Trade-offs:** [Benefits and limitations]

### Backend: [Service/Framework Choice]
**Why:** [Rationale]
**Scalability:** [How it handles growth]
**Cost:** [Development and operational costs]
```

**Do's:**
- Justify technology choices with specific reasons
- Consider long-term maintenance and team skills
- Document trade-offs honestly

**Don'ts:**
- Choose tech just because it's new or trendy
- Ignore team experience and learning curve
- Skip cost considerations

#### Database Design
```markdown
## 📊 Database Schema

### Core Entities
```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- [Your main entity]
CREATE TABLE [entity_name] (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  [fields based on PRD requirements],
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Example Tech Design Prompts

#### For Web Applications
```
Design a technical architecture for my web app based on this PRD:
[paste your PRD content]

Requirements:
- Target: [number] concurrent users initially, [number] within 6 months
- Budget: $[amount]/month for infrastructure
- Team: [experience level] developers
- Timeline: [weeks] to MVP launch

Provide:
1. Complete technology stack with rationale
2. Database schema matching PRD features
3. API design for core user flows
4. Deployment strategy (dev/staging/prod)
5. Security implementation plan
6. Monitoring and error handling approach

Focus on simplicity, proven technologies, and 2025 best practices.
```

#### For Mobile Applications
```
Create a technical design for a mobile app with these PRD requirements:
[paste key features and user stories]

Platform considerations:
- Target: [iOS/Android/both]
- Offline capability: [required/nice-to-have/not needed]
- Real-time features: [list any real-time requirements]
- Integration needs: [APIs, services, hardware features]

Design approach:
- Native vs Cross-platform recommendation
- Backend-as-a-service vs custom backend
- State management strategy
- Performance optimization plan
- App store submission considerations

Optimize for development speed and maintainability.
```

### Copy-Pasteable Tech Design Template Block

```markdown
# Technical Design Document: [App Name] MVP

## 🏗 Architecture Overview

### Technology Stack
**Frontend:** [Framework] - [Rationale]
**Backend:** [Service/Framework] - [Rationale]  
**Database:** [Database choice] - [Rationale]
**Hosting:** [Platform] - [Rationale]

### System Architecture
```mermaid
graph TB
    A[Client] --> B[Load Balancer]
    B --> C[Application Server]
    C --> D[Database]
    C --> E[External APIs]
```

## 📊 Database Design

### Core Schema
```sql
-- Add your table definitions here
-- Include indexes, constraints, and relationships
```

## 🔌 API Design

### Core Endpoints
| Method | Endpoint | Purpose | Request | Response |
|--------|----------|---------|---------|----------|
| GET | /api/[resource] | [Purpose] | [Body] | [Response format] |
| POST | /api/[resource] | [Purpose] | [Body] | [Response format] |

## 🔐 Security Implementation
- Authentication: [Method and rationale]
- Authorization: [RBAC/permissions approach]
- Data Protection: [Encryption, validation]
- API Security: [Rate limiting, CORS, etc.]

## 📈 Performance & Scalability
- **Current Target:** [Users/requests per day]
- **Caching Strategy:** [Approach and tools]
- **Database Optimization:** [Indexes, query patterns]
- **Scaling Plan:** [How to handle growth]

## 🚀 Deployment Strategy
- **Environments:** Dev → Staging → Production
- **CI/CD:** [Pipeline description]
- **Infrastructure:** [Cloud provider, services]
- **Monitoring:** [Tools and key metrics]

## 🧪 Testing Approach
- Unit Tests: [Coverage target and tools]
- Integration Tests: [Key scenarios]
- E2E Tests: [Critical user journeys]
- Performance Tests: [Load testing strategy]

## 💰 Cost Estimation
| Service | Development | Monthly (MVP) | Monthly (1K users) |
|---------|-------------|---------------|-------------------|
| [Service 1] | $[cost] | $[cost] | $[cost] |
| **Total** | **$[total]** | **$[total]** | **$[total]** |

## ⚠️ Risk Assessment
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| [Risk] | [H/M/L] | [H/M/L] | [Strategy] |

## ✅ Technical Acceptance Criteria
- [ ] All PRD features implemented
- [ ] Performance meets requirements ([specific metrics])
- [ ] Security measures in place
- [ ] Monitoring and logging configured
- [ ] Deployment pipeline working
- [ ] Documentation complete
```

---

## MVP Code Template  

**File:** `part4-notes-for-agent.md` | **Intended Audience:** AI coding assistants, developers | **When to Use:** After tech design approval, during development

### Purpose and Structure

The MVP Code template creates instructions that AI coding assistants can follow to generate working code. It includes:
- **NOTES.md** - Universal instructions for any AI tool
- **Tool-specific configs** - Optimized for Cursor, Claude Code, Windsurf, etc.
- **Code patterns** - Consistent structure and best practices
- **Testing guidance** - How to validate generated code

### Code Pattern Examples

#### Component Structure Pattern
```javascript
// Standard React component pattern
import { useState, useEffect } from 'react'
import styles from './ComponentName.module.css'

export default function ComponentName({ prop1, prop2 }) {
  // State declarations
  const [state, setState] = useState(null)
  
  // Effects
  useEffect(() => {
    // Side effects here
  }, [dependencies])
  
  // Event handlers
  const handleAction = async (event) => {
    try {
      // Handler logic with error handling
    } catch (error) {
      console.error('Action failed:', error)
      // User-friendly error handling
    }
  }
  
  // Render
  return (
    <div className={styles.container}>
      {/* Component JSX */}
    </div>
  )
}
```

#### API Route Pattern
```javascript
// Standard API route pattern
export default async function handler(req, res) {
  try {
    // Method validation
    if (req.method !== 'GET') {
      return res.status(405).json({ error: 'Method not allowed' })
    }
    
    // Input validation
    const { param } = req.query
    if (!param) {
      return res.status(400).json({ error: 'Missing required parameter' })
    }
    
    // Business logic
    const result = await processData(param)
    
    // Success response
    res.status(200).json({ data: result })
    
  } catch (error) {
    console.error('API Error:', error)
    res.status(500).json({ error: 'Internal server error' })
  }
}
```

### Example Code Generation Prompts

#### For Initial Setup
```
Set up a new [framework] project for [App Name] based on this technical design:

[paste relevant sections from your tech design]

Project requirements:
- Initialize with standard folder structure
- Configure environment variables for [list services]
- Set up basic authentication using [auth method]
- Create initial database schema
- Add error handling and logging
- Include basic testing setup

Generate:
1. Package.json with all necessary dependencies
2. Environment configuration files
3. Basic project structure with placeholder files
4. Initial database migration/schema
5. README with setup instructions

Follow 2025 best practices and include comments explaining key decisions.
```

#### For Feature Implementation
```
Implement the [feature name] feature based on these requirements:

**From PRD:**
[paste relevant user story and acceptance criteria]

**From Tech Design:**  
[paste technical specifications, API design, database schema]

**Current Project Context:**
- Framework: [your tech stack]
- Authentication: [current auth setup]
- Database: [current schema]
- Existing components: [list relevant existing code]

Create:
1. Frontend components with proper error states
2. API endpoints with validation and error handling  
3. Database operations with proper error handling
4. Tests for happy path and error cases
5. Update documentation

Follow existing code patterns and maintain consistency.
```

### Copy-Pasteable NOTES.md Template

```markdown
# NOTES.md - AI Agent Instructions for [App Name]

## 🎯 Project Overview
You're building **[App Name]** - [description from PRD]

**Tech Stack:** [stack from Tech Design]
**User Level:** [their experience level]
**Approach:** [development approach]

## 📚 What We're Building
**Purpose:** [problem being solved]
**Core Features:** [list from PRD]
**Success Criteria:** [key metrics]

## 🛠 Setup Instructions
```bash
# Project initialization
[exact commands from tech design]
```

## 🚀 Implementation Phases

### Phase 1: Foundation (Day 1-2)
**Goal:** Basic project setup and structure

Tasks:
- [ ] Initialize project with [framework]
- [ ] Configure [database/backend service]
- [ ] Set up authentication
- [ ] Create basic routing
- [ ] Test foundation works

### Phase 2: Core Features (Day 3-7)  
**Goal:** Implement main functionality

#### Feature 1: [Feature Name]
- **What:** [description from PRD]
- **Files to create:** [specific file paths]
- **Key components:** [list components needed]
- **Test criteria:** [how to verify it works]

### Phase 3: Polish & Deploy (Day 8-10)
**Goal:** Production-ready application

Tasks:
- [ ] Add error handling throughout
- [ ] Implement responsive design
- [ ] Add loading states
- [ ] Configure deployment
- [ ] Test end-to-end user flow

## 📝 Code Patterns to Follow
[Include standard patterns for components, API routes, database operations, error handling]

## 🧪 Testing Checklist
- [ ] All features work as described in PRD
- [ ] Error cases handled gracefully
- [ ] Mobile/responsive design tested
- [ ] Performance acceptable
- [ ] Security best practices followed

## 🚀 Deployment Checklist
- [ ] Environment variables configured
- [ ] Database migrations run
- [ ] Static assets optimized
- [ ] Monitoring/logging enabled
- [ ] Domain/SSL configured

## ✅ Definition of Done
Your MVP is complete when:
- All PRD features are functional
- Core user journey works end-to-end
- No critical bugs in main flows
- Deployed and accessible via URL
- You can demonstrate value to users
```

---

## Tool-Specific Configuration Examples

### For Cursor (.cursorrules)
```markdown
# Cursor Rules for [App Name]

You are building [App Name] - [description]

## Code Standards
- Use [framework] with [version]
- Follow [style guide] conventions
- Include error handling in all async operations
- Add loading states for user actions
- Make components responsive by default

## File Structure
[project structure from tech design]

## When implementing features:
1. Read NOTES.md for context
2. Follow existing patterns
3. Add proper error handling
4. Test manually before marking complete
5. Update documentation if needed

## Priority Order
1. Core functionality over perfect code
2. User experience over code elegance  
3. Working features over comprehensive tests
4. Ship fast, iterate based on feedback
```

### For Claude Code (CLAUDE.md)
```markdown
# Claude Code Configuration for [App Name]

## Project Context
**Building:** [App Name] - [description]
**Stack:** [tech stack]
**Stage:** MVP Development

## Working Mode
1. Always read NOTES.md first for complete context
2. Explain approach before implementing
3. Build incrementally, test frequently
4. Focus on MVP scope, avoid over-engineering

## Command Shortcuts
- `setup` - Initialize project structure
- `feature [name]` - Implement feature from PRD
- `test` - Run tests and verify functionality
- `deploy` - Configure deployment pipeline

## Error Handling Protocol
When errors occur:
1. Identify root cause
2. Explain issue in simple terms
3. Provide step-by-step fix
4. Verify solution works
5. Update documentation if needed

## Quality Standards
- All code includes error handling
- User-facing errors are friendly
- Loading states for async operations
- Mobile-responsive design
- Basic accessibility (WCAG AA)
```

---

## Template Integration Flow

The templates are designed to flow seamlessly from one to the next:

```mermaid
graph TD
    A[Research Results] --> B[PRD Template]
    B --> C[Tech Design Template]  
    C --> D[Code Templates & AI Instructions]
    D --> E[Working MVP]
    
    B --> F[User Stories]
    B --> G[Feature Requirements]
    
    C --> H[Architecture Decisions]
    C --> I[Database Schema]
    
    D --> J[NOTES.md]
    D --> K[Tool Configs]
    
    E --> L[User Testing]
    L --> M[Iteration]
    M --> B
```

**Key Integration Points:**
1. **PRD → Tech Design:** User stories become technical requirements
2. **Tech Design → Code:** Architecture becomes implementation instructions  
3. **Code → Testing:** Implementation becomes validation criteria
4. **Testing → Iteration:** Feedback improves all previous templates

This interconnected approach ensures consistency across the entire development process and enables rapid iteration based on user feedback.

---

*For more detailed examples and advanced techniques, see [Examples & Case Studies](Examples-&-Case-Studies) and [Best Practices](Best-Practices).*