# Workflow

Step-by-step workflow from idea to MVP with roles, inputs/outputs, quality gates, and AI assistance strategies.

---

## Overview

This workflow transforms any app idea into working code through 4 proven phases, each taking 15-30 minutes except the final coding phase. The process is optimized for AI assistance and designed for product managers, engineers, and aspiring builders.

```mermaid
sequenceDiagram
    participant User as You
    participant AI as AI Assistant
    participant Research as Research Phase
    participant PRD as PRD Phase
    participant Tech as Tech Design
    participant Code as MVP Code
    
    User->>AI: Initial app idea
    AI->>Research: Validate & research
    Research->>User: Market insights
    User->>AI: Create PRD
    AI->>PRD: Structure requirements
    PRD->>User: Product specification
    User->>AI: Technical design
    AI->>Tech: Architecture plan
    Tech->>User: Implementation guide
    User->>AI: Generate code
    AI->>Code: Working MVP
    Code->>User: Deployed application
```

---

## Phase 1: Deep Research (20-30 minutes)

**Goal:** Validate your idea with comprehensive market and technical research  
**Input:** Raw app idea or problem statement  
**Output:** Research findings document with validated assumptions  
**Role:** Research analyst (you guide, AI researches)

### Step-by-Step Process

#### Step 1: Define Your Experience Level
Choose your path to get personalized prompts:
- **A) Vibe-coder:** Great ideas, limited coding experience
- **B) Developer:** Experienced programmer  
- **C) In-between:** Some coding knowledge, still learning

#### Step 2: Answer Guided Questions
The AI assistant will ask targeted questions based on your level:

**For Vibe-coders:**
- What's your app idea in simple terms?
- Who needs this most?
- What similar solutions exist?
- What makes yours special?
- Top 3 must-have features?

**For Developers:**
- Technical domain and complexity?
- Specific research questions?
- Architecture decisions to inform?
- Scope boundaries?
- Information source priorities?

**For In-between:**
- Project idea and current skills?
- Problem and target users?
- Technical and business research needs?
- Platform preferences?
- Learning vs building focus?

#### Step 3: Execute Research with AI
Use your generated research prompt with these recommended AI tools:

| Tool | Best For | Context Limit | Cost |
|------|----------|---------------|------|
| **Gemini 2.5 Pro** | Comprehensive research | 1M tokens | Free |
| **Claude 4 Sonnet** | Technical accuracy | 200K tokens | $20/month |
| **ChatGPT-5** | Quick iterations | 128K tokens | $20/month |

**Pro Tip:** Use Gemini for main research, then validate technical recommendations with Claude.

#### Step 4: Quality Gate Checklist
Before moving to PRD phase, ensure you have:
- [ ] Market size and growth trends
- [ ] 3-5 competitors analyzed with features/pricing
- [ ] Technical feasibility assessment
- [ ] Target user validation with specific needs
- [ ] Recommended technology stack for your skill level
- [ ] Budget estimates for development and operations
- [ ] Risk factors and mitigation strategies

### Using LLMs Effectively in Research

#### System Prompt Strategy
```
You are a senior product researcher specializing in [your domain]. 
I need comprehensive research on [your app idea] targeting [your users].

Research approach:
1. Market analysis with 2025 data
2. Competitive landscape with specific examples
3. Technical feasibility assessment
4. User validation insights
5. Go-to-market recommendations

Prioritize actionable insights over generic advice.
Cite specific sources where possible.
Focus on practical next steps.
```

#### Context Window Management
- **Large research requests:** Break into smaller focused queries
- **Complex topics:** Research one aspect at a time, then synthesize
- **Technical topics:** Start broad, then drill into specifics

#### Iterative Refinement
1. **First pass:** Broad market overview
2. **Second pass:** Deep dive on promising areas  
3. **Third pass:** Validate assumptions and fill gaps
4. **Final pass:** Synthesize into actionable insights

---

## Phase 2: PRD Creation (15-20 minutes)

**Goal:** Transform research insights into structured product requirements  
**Input:** Research findings document  
**Output:** Product Requirements Document (PRD)  
**Role:** Product manager (you define, AI structures)

### Step-by-Step Process

#### Step 1: Upload Your Research
Attach your research file or indicate if you're proceeding without formal research.

#### Step 2: Confirm Your Approach
Select the same experience level from Phase 1 for consistent guidance.

#### Step 3: Answer PRD-Focused Questions

**Core Questions for All Levels:**
- Product name and one-sentence description?
- Primary launch goal and success definition?
- Target timeline and key constraints?

**Experience-Specific Questions:**

**Vibe-coders:**
- User journey story (Sarah discovers your app...)
- 3-5 must-have features only
- Success metrics (simple and measurable)
- Design vibe in 3-5 words

**Developers:**
- Detailed user stories with acceptance criteria
- MoSCoW feature prioritization
- Technical and UX requirements
- Risk assessment and business model

**In-between:**
- User flow description
- Feature rationale (why essential?)
- Success measurement approach
- Design preferences and constraints

#### Step 4: Generate Tailored PRD
The AI creates a PRD matched to your experience level:

- **Vibe-coder PRDs:** Conversational, simple language, visual examples
- **Developer PRDs:** Technical depth, detailed acceptance criteria, comprehensive
- **In-between PRDs:** Balanced explanation with educational elements

### Quality Gates for PRD Phase

#### Essential Elements Checklist
- [ ] **Problem clearly defined:** Specific user pain points identified
- [ ] **Target user understood:** Primary persona with demographics and needs
- [ ] **Features prioritized:** Must-have vs nice-to-have distinction clear
- [ ] **Success metrics defined:** Specific, measurable outcomes
- [ ] **Constraints documented:** Timeline, budget, technical limitations
- [ ] **Out-of-scope explicit:** What you're NOT building in MVP

#### PRD Review Questions
Before proceeding to technical design:
1. **Clarity:** Could a stranger understand what you're building?
2. **Focus:** Are you trying to solve too many problems at once?
3. **Feasibility:** Can this realistically be built in your timeline?
4. **Value:** Does each feature directly address user needs?
5. **Measurability:** Can you track whether you're succeeding?

### Guidance on Using LLMs for PRD Creation

#### Effective PRD Prompts
```
Create a PRD for [app name] based on this research:
[attach/paste research findings]

PRD Requirements:
- Target users: [from research]
- Core problem: [validated problem]
- MVP timeline: [your constraint]
- Success criteria: [how you'll measure]

Structure:
1. Executive summary with key insights
2. User personas based on research data
3. Feature prioritization with rationale
4. Success metrics with targets
5. Timeline and resource requirements

Focus on MVP scope - we can iterate based on user feedback.
```

#### Integration Patterns with Research
- **Reference specific research findings** in user persona descriptions
- **Use competitor analysis** to inform feature prioritization
- **Apply technical constraints** from research to feature scoping
- **Incorporate market insights** into success metric targets

---

## Phase 3: Technical Design (15-20 minutes)

**Goal:** Define implementation approach and system architecture  
**Input:** Approved PRD document  
**Output:** Technical Design Document  
**Role:** Technical architect (you decide, AI designs)

### Step-by-Step Process

#### Step 1: Provide Required Documents
Upload your PRD (required) and research findings (optional but recommended).

#### Step 2: Technical Planning Questions

**All Experience Levels:**
- Platform choice (web/mobile/desktop) and rationale?
- Technology stack preferences or constraints?
- Budget for tools and services?
- Timeline pressure and quality trade-offs?

**Experience-Specific Focus:**

**Vibe-coders:**
- No-code, low-code, or AI-assisted coding preference?
- Biggest concerns about technical implementation?
- Tools tried previously (what worked/didn't)?
- Learning vs speed priorities?

**Developers:**
- Preferred architecture pattern (monolith/microservices/serverless)?
- Infrastructure preferences (cloud provider, services)?
- Integration requirements (auth, payments, email, etc.)?
- Development workflow and team collaboration needs?

**In-between:**
- Technical comfort zone and learning goals?
- Development approach preference (no-code to full-code spectrum)?
- Time availability and skill development priorities?
- AI assistance strategy for different complexity levels?

#### Step 3: Generate Architecture Design
Receive a technical design tailored to your experience and requirements:

**Vibe-coder Designs:**
- Recommended no-code/low-code platform
- Step-by-step setup instructions  
- Cost breakdown with free tier options
- AI assistant selection guide
- Simple troubleshooting guide

**Developer Designs:**  
- Complete system architecture
- Database schema and API design
- Security and performance considerations
- CI/CD pipeline configuration
- Monitoring and observability setup

**In-between Designs:**
- Balanced approach explanation
- Technology learning path
- AI tool selection by complexity
- Progressive skill building strategy
- Support resources and communities

### Quality Gates for Technical Design

#### Architecture Review Checklist
- [ ] **Scalability:** Can handle expected user growth?
- [ ] **Security:** Addresses authentication, data protection, API security?
- [ ] **Performance:** Meets user experience requirements?
- [ ] **Maintainability:** Team can understand and modify code?
- [ ] **Cost-effectiveness:** Fits budget constraints?
- [ ] **Technology fit:** Matches team skills and project needs?
- [ ] **Deployment:** Clear path from development to production?

#### Technical Decision Validation
Ask these questions about each major decision:
1. **Why this over alternatives?** Clear rationale documented
2. **What are the trade-offs?** Benefits and limitations understood
3. **How does it scale?** Growth path considered
4. **What's the learning curve?** Team capability assessed
5. **What's the total cost?** Development + operational expenses

### AI Assistance Strategy for Technical Design

#### System Architecture Prompts
```
Design a technical architecture for [app name] with these PRD requirements:
[paste key features and constraints from PRD]

Context:
- Experience level: [your level]
- Target users: [scale expectations]
- Budget: [monthly operational budget]
- Timeline: [development timeframe]
- Team: [size and experience]

Provide:
1. Technology stack with rationale for each choice
2. System architecture diagram (text-based is fine)
3. Database schema matching PRD features
4. API design for core user flows
5. Security implementation approach
6. Deployment and monitoring strategy
7. Cost breakdown (development vs operational)

Optimize for [simplicity/performance/scalability] based on priorities.
```

#### Iterative Technical Refinement
1. **High-level architecture:** Overall system design
2. **Component design:** Individual service/module specifications
3. **Interface design:** APIs, database schema, integration points
4. **Infrastructure design:** Deployment, monitoring, scaling approach

### Checklists for Each Stage

#### Database Design Review
- [ ] **Schema completeness:** All PRD entities represented
- [ ] **Relationships:** Foreign keys and constraints defined
- [ ] **Performance:** Indexes on frequently queried fields  
- [ ] **Security:** Sensitive data protection considered
- [ ] **Migration:** Strategy for schema changes

#### API Design Review
- [ ] **RESTful principles:** Consistent naming and HTTP methods
- [ ] **Authentication:** Secure access control implemented
- [ ] **Validation:** Input sanitization and error handling
- [ ] **Documentation:** Clear endpoint specifications
- [ ] **Versioning:** Strategy for API evolution

#### Security Review
- [ ] **Data protection:** Encryption at rest and in transit
- [ ] **Access control:** Authentication and authorization
- [ ] **Input validation:** XSS and injection attack prevention
- [ ] **Error handling:** No sensitive information leakage
- [ ] **Dependency security:** Regular security updates planned

---

## Phase 4: MVP Development (1-3 hours)

**Goal:** Generate working code using AI coding assistants  
**Input:** Technical Design Document and AI agent instructions  
**Output:** Deployed, functional MVP application  
**Role:** Developer/AI pair programmer

### Step-by-Step Process

#### Step 1: Generate AI Instructions
Use the NOTES.md generator to create:
- **Universal NOTES.md:** Works with any AI coding assistant
- **Tool-specific configs:** Optimized for your chosen AI tool

**Supported AI Tools (2025):**
- **Cursor:** AI-powered IDE with excellent code completion
- **Windsurf:** Beginner-friendly with guided assistance
- **Claude Code:** Terminal-based agent for complex tasks
- **GitHub Copilot + VS Code:** Classic combination
- **Bolt.new/Lovable:** No-code platforms for rapid prototyping

#### Step 2: Set Up Development Environment

**For Code-Based Approach:**
```bash
# Example setup sequence
git init
npm create [framework]@latest .
npm install [dependencies]
cp .env.example .env
# Configure environment variables
```

**For No-Code Approach:**
1. Create account on chosen platform
2. Import/configure templates
3. Connect external services (database, auth)
4. Customize based on technical design

#### Step 3: Implement Core Features

**Development Workflow:**
1. **Start with foundation:** Authentication, routing, basic UI
2. **Build incrementally:** One feature at a time
3. **Test continuously:** Verify each feature before moving on
4. **Handle errors gracefully:** User-friendly error messages
5. **Stay mobile-responsive:** Test on different screen sizes

**AI Collaboration Patterns:**

**Feature Implementation Prompt:**
```
Implement [feature name] based on these specifications:

From PRD:
- User story: [exact user story]
- Acceptance criteria: [specific criteria]

From Technical Design:  
- Architecture: [relevant architecture decisions]
- Database: [table/field specifications]
- API: [endpoint specifications]

Current codebase:
- Framework: [your stack]
- Authentication: [current auth setup]  
- Existing components: [relevant existing code]

Requirements:
1. Follow existing code patterns and style
2. Include proper error handling and loading states
3. Make it mobile-responsive
4. Add basic tests for happy path
5. Update documentation with new functionality

Focus on working functionality over perfect code.
```

#### Step 4: Testing and Quality Assurance

**Manual Testing Checklist:**
- [ ] **Happy path:** Core user journey works end-to-end
- [ ] **Error cases:** Graceful handling of invalid inputs/network issues
- [ ] **Mobile responsive:** Works on phone and tablet screens
- [ ] **Performance:** Page load times under 3 seconds
- [ ] **Accessibility:** Basic keyboard navigation and screen reader support
- [ ] **Cross-browser:** Works in Chrome, Safari, Firefox, Edge

**Automated Testing Strategy:**
- **Unit tests:** Critical business logic and utilities
- **Integration tests:** API endpoints and database operations
- **E2E tests:** Core user flows (signup, main feature usage)

#### Step 5: Deployment and Launch

**Pre-Deployment Checklist:**
- [ ] **Environment variables:** Production configs set correctly
- [ ] **Database:** Migrations run, production data seeded
- [ ] **SSL certificate:** HTTPS enabled
- [ ] **Domain:** Custom domain configured (optional)
- [ ] **Monitoring:** Error tracking and performance monitoring
- [ ] **Analytics:** User behavior tracking configured
- [ ] **Backup:** Database backup strategy in place

**Deployment Platforms by Experience Level:**

**Beginner-Friendly:**
- **Vercel/Netlify:** Static sites and serverless functions
- **Railway/Render:** Full-stack applications with databases
- **Supabase/Firebase:** Backend-as-a-service with frontend hosting

**Advanced:**
- **AWS/GCP/Azure:** Full infrastructure control
- **Docker + Kubernetes:** Containerized deployment
- **Custom VPS:** Complete server management

### Quality Gates for Development Phase

#### Code Quality Review
- [ ] **Functionality:** All PRD features implemented and working
- [ ] **Error handling:** Graceful degradation and user feedback
- [ ] **Performance:** Meets acceptable speed benchmarks
- [ ] **Security:** No obvious vulnerabilities or data leaks
- [ ] **Maintainability:** Code is readable and well-organized
- [ ] **Documentation:** README with setup and usage instructions

#### User Experience Review  
- [ ] **Onboarding:** New users can complete signup and first task
- [ ] **Navigation:** Intuitive flow between different sections
- [ ] **Feedback:** Clear success/error messages for all actions
- [ ] **Responsiveness:** Works well on mobile and desktop
- [ ] **Loading:** Appropriate loading indicators for slow operations

---

## Integration Patterns for AI IDEs

### Cursor Integration
```typescript
// .cursorrules configuration
// Project: [App Name]
// Stack: [Your technology stack]

// Core patterns to follow:
// 1. Component structure: hooks → handlers → render
// 2. Error boundaries: wrap async operations in try/catch
// 3. TypeScript: strict types for all interfaces
// 4. Testing: Jest + Testing Library for components

// When implementing features:
// - Read NOTES.md for context
// - Follow existing file structure
// - Add error handling to all user actions
// - Include loading states for async operations
// - Test manually before marking complete
```

### Claude Code Integration
```bash
# CLAUDE.md configuration
# Use these commands for common tasks:

claude setup    # Initialize project structure  
claude feature  # Implement new feature from PRD
claude test     # Run tests and manual verification
claude deploy   # Configure deployment pipeline
claude debug    # Analyze and fix issues

# Working principles:
# 1. Explain approach before implementing
# 2. Build incrementally with frequent testing
# 3. Focus on working MVP over perfect code
# 4. Ask for clarification rather than assume
```

### GitHub Copilot Integration
```json
// VS Code settings for optimal Copilot experience
{
  "github.copilot.enable": {
    "typescript": true,
    "javascript": true,
    "python": true
  },
  "github.copilot.suggestions.count": 3,
  "editor.inlineSuggest.enabled": true,
  "editor.quickSuggestions": {
    "other": true,
    "comments": true,
    "strings": true
  }
}
```

---

## Mermaid Workflow Diagrams

### Complete Development Flow
```mermaid
graph TB
    A[💡 App Idea] --> B[📊 Research Phase]
    B --> C[📋 PRD Creation]
    C --> D[🏗️ Tech Design]
    D --> E[🤖 AI Instructions]
    E --> F[💻 MVP Development]
    F --> G[🧪 Testing]
    G --> H[🚀 Deployment]
    H --> I[📈 User Feedback]
    I --> J[🔄 Iteration]
    J --> C
    
    subgraph "Quality Gates"
    QG1[Research Validation]
    QG2[PRD Review]
    QG3[Architecture Review]
    QG4[Code Review]
    QG5[Deployment Checklist]
    end
    
    B --> QG1
    C --> QG2
    D --> QG3
    F --> QG4
    H --> QG5
```

### AI Tool Selection Flow
```mermaid
flowchart TD
    A[Choose Experience Level] --> B{Vibe-coder?}
    B -->|Yes| C[Windsurf + Lovable]
    B -->|No| D{Developer?}
    D -->|Yes| E[Cursor + Claude Code]
    D -->|No| F[Cursor + GitHub Copilot]
    
    C --> G[No-code platforms]
    E --> H[Full-stack development]
    F --> I[Guided development]
    
    G --> J[Bolt.new/Lovable for MVP]
    H --> K[Claude Code for complex logic]
    I --> L[Copilot for code completion]
```

---

## Success Metrics and Tracking

### Phase-Specific Success Criteria

#### Research Phase Success
- Market opportunity validated (TAM > $1B preferred)
- Competition analysis complete (3-5 direct competitors)
- Technical feasibility confirmed
- User personas defined with specific needs
- Technology recommendations align with team skills

#### PRD Phase Success  
- Problem statement passes "stranger test" (outsider understands)
- Features directly address validated user needs
- Success metrics are specific and measurable
- Timeline aligns with available resources
- Scope is realistic for MVP (3-5 core features max)

#### Technical Design Success
- Architecture supports expected user scale
- Security requirements addressed comprehensively
- Technology choices justified with clear rationale
- Database schema supports all PRD features
- Deployment strategy is practical and tested

#### Development Phase Success
- All PRD features implemented and functional
- Core user journey works end-to-end without errors
- Mobile-responsive design tested on multiple devices
- Performance meets user experience requirements
- Successfully deployed to production environment

### Overall Workflow Success Metrics
- **Time to MVP:** 4-8 hours total across all phases
- **Feature completeness:** 100% of must-have PRD features working
- **User journey completion:** 90%+ of test users can complete core flow
- **Technical debt:** Low complexity score, maintainable codebase
- **Deployment success:** Live, accessible URL with monitoring

---

*Ready to start? Begin with [Phase 1: Deep Research](https://github.com/KhazP/vibe-coding-prompt-template/blob/main/part1-deepresearch.md) or explore [Templates](Templates) for detailed guidance on each phase.*