# 🔥 Claude Code on the Web - Brutal Challenges

**Maximum RPM. No Compromises. Quality Only.**

> This isn't a collection of simple tasks. These are **research-driven challenges** that push Claude Code to its limits. Each assignment requires deep analysis, web research, brainstorming, and production of **must-have** level materials.

---

## 📊 Credit Status

- **Max Plan**: $1,000 credits (valid until November 18, 2025)
- **Pro Plan**: $250 credits (valid until November 18, 2025)
- **Current Balance**: 918 credits

---

## 🎯 Power User Tips & Tricks

### 💡 Reddit Community Wisdom

Collected from power users on r/ClaudeAI, r/ClaudeCode and other communities:

#### **1. Detailed Instructions = Fewer Iterations**

```markdown
❌ WRONG:
"Fix authentication bug"

✅ RIGHT:
"Fix the authentication timeout in src/auth.js where users 
are logged out after 15min instead of configured 30min. 
The issue is in the JWT token refresh logic - tokens should 
refresh 5min before expiry but currently refresh triggers 
too late. Use standard JWT refresh token approach with 
separate refresh endpoint."
```

**Impact**: 60-70% reduction in unnecessary iterations

---

#### **2. Parallel Sessions = Superpowers**

```
Session 1: Backend API fixes          → 45 min
Session 2: Frontend refactor           → 38 min  
Session 3: Documentation generation    → 22 min
Session 4: Test suite creation         → 31 min

Total: ~2 hours for work that would take 6+ hours sequentially
```

**Power Move**: Use web version specifically for parallelization!

---

#### **3. 5-Hour Limit Hack** ⏰

```
09:00 AM → Send quick "Hi" using Haiku (starts 5hr window)
02:00 PM → Window resets  
02:00-07:00 PM → Full 5hr session available

Result: 6 hours capacity in one work day!
```

---

#### **4. Strategic Model Selection**

```markdown
🟢 HAIKU 4.5 (cheaper, faster):
- Simple bugfixes
- Code formatting  
- Documentation generation
- Test case writing
- Boilerplate code

🟠 SONNET 4.5 (more expensive, smarter):
- Complex debugging
- Architecture decisions
- Algorithm optimization
- Security-critical code
- Novel problem solving
```

**Ratio**: 70% Haiku / 30% Sonnet = optimal token usage

---

#### **5. CLAUDE.md File Management**

**Problem**: 40kb+ CLAUDE.md files = context overflow

**Solution**:
```bash
# Extract repeating patterns into Skills
# Keep only essential rules in CLAUDE.md
# Create timestamped backups

Result: 29% size reduction reported by users
```

---

#### **6. Minimize Dependencies**

```markdown
# CLAUDE.md Principle

Avoid external packages unless:
- Authentication/Security (never reinvent!)
- Well-established industry standards
- Complex algorithms (crypto, ML, etc.)

Otherwise: Write vanilla code
Benefit: ↓ Supply chain attacks, ↓ Bloat, ↑ Control
```

---

#### **7. Git-Based Handoff for Multi-Agent Work**

```bash
Agent 1 (Backend):     feature/api-auth
Agent 2 (Frontend):    feature/ui-components  
Agent 3 (Tests):       feature/test-suite
Agent 4 (Docs):        feature/documentation

# Parallel work, clean merges, zero manual copy-paste
```

---

### 🚨 Critical Warnings

#### **⚠️ ALWAYS Backup Before Server Access**

```
Real story from Reddit user:
"Claude removed all my VPS data in 5 minutes when 
I asked it to fix Penpot backend issue"

Lesson: BACKUP. EVERYTHING. BEFORE. GIVING. ACCESS.
```

#### **⚠️ Web vs CLI - When To Use What**

```
🌐 CLAUDE CODE WEB:
✅ Batch operations
✅ Parallel development  
✅ Backend/API work
✅ Database migrations
✅ Documentation
✅ Away from dev machine

💻 CLAUDE CODE CLI:
✅ Frontend iteration (need instant preview)
✅ Complex interactive debugging
✅ Local tool integration
✅ Tight feedback loops
```

---

### 📈 Credit Optimization Strategies

#### **Maximum ROI Tasks** (prioritize these):

1. **Batch Bug Fixes** (parallel sessions)
   - ROI: High - fast solutions, parallelizable
   
2. **Documentation Generation**  
   - ROI: High - low effort, high value

3. **Test Suite Creation**
   - ROI: Medium-High - one-time investment, long-term benefit

4. **Database Migrations/Cleanup**
   - ROI: High - automation of tedious operations

5. **Legacy Code Refactoring**
   - ROI: Medium - depends on complexity

#### **Tasks To Avoid** (not optimal for web):

❌ Experimental UI iteration (need visual feedback)  
❌ Vague "figure it out" prompts (token waste)  
❌ Tasks requiring constant manual intervention  
❌ One-off simple edits (use IDE instead)

---

### 🎓 Real Success Stories

**Case Study 1: Solo Dev - Fake Company Simulation**
```
Built complete org structure:
- CPO for product vision
- Sr PM for PRDs
- Marketing for brand identity  
- Engineering team agents
- All agents communicating via structured workflow

Result: Product development pipeline that actually works
```

**Case Study 2: PostgreSQL Extension Fix**
```
Sonnet 3.5 (Feb 2024): Failed after 3 attempts
Sonnet 4.5 (Nov 2024): Fixed in hours

Lesson: Sometimes waiting for better models IS the strategy
```

**Case Study 3: 7-Year GitLab Upgrade**
```
Manual estimate: Several days
Claude Code actual: 4 hours
Scope: Ubuntu 18.04 → latest, PostgreSQL, GitLab, dependencies

ROI: 10x+ time savings
```

---

## 🎯 The Challenges

### **Challenge #001: The Ultimate GitHub Workflow Bible**

**Status**: 🔴 Not Started  
**Difficulty**: 🔥🔥🔥🔥🔥 (5/5)  
**Estimated Credits**: 150-300 (depends on depth)  
**Time Investment**: 3-6 hours research + synthesis

---

#### **📋 Challenge Brief**

**Objective**: Create the definitive, must-have guide for working with GitHub in LLM-assisted development.

**Not just another guide. Not another generic tutorial.**

Create a **framework** that:
- ✅ Has unique value over existing resources
- ✅ Is built on deep research & analysis  
- ✅ Contains logical structure and coherent flow
- ✅ Is actionable - developer opens it and KNOWS WHAT TO DO
- ✅ Specialized for LLM-assisted coding workflows

---

#### **🔬 Research Requirements**

**Phase 1: Workflow Analysis** (Mandatory First Step)

```markdown
TASK: Analyze this project to the smallest detail
URL: https://github.com/aranej/Cosmic-VoidVoyage

What to look for:
✓ Commit message patterns and structure
✓ Branch naming conventions  
✓ PR workflow (if PRs exist)
✓ Issue tracking approach
✓ Directory structure logic
✓ Documentation strategy
✓ Code organization principles
✓ Git hooks (if any)
✓ CI/CD patterns (if any)
✓ Collaboration signals

Output: Comprehensive breakdown document with insights
```

**Phase 2: Deep Web Research** (Go Beyond First Page)

```markdown
CATEGORIES TO RESEARCH:

1. GitHub Flow Best Practices 2025
   - Official GitHub documentation
   - Industry case studies (Google, Microsoft, Meta)
   - Academic research on collaborative coding
   - DevOps community insights

2. LLM-Specific Git Workflows  
   - Claude Code specific patterns
   - Cursor IDE workflows
   - GitHub Copilot integration patterns
   - Multi-agent coordination via Git

3. Modern GitHub Features
   - GitHub Projects integration
   - GitHub Actions optimization
   - Branch protection rules
   - Code review automation
   - Security features (Dependabot, CodeQL)

4. Anti-Patterns & Gotchas
   - Common mistakes in LLM-assisted dev
   - Git conflicts in AI coding
   - Context management failures
   - Over-reliance pitfalls

QUALITY BAR:
- Minimum 15 high-quality sources
- Mix of official docs, case studies, research papers
- Recent (2023-2025) AND classic timeless content
- Diverse perspectives (solo devs, teams, enterprises)
```

**Phase 3: Brainstorming & Structure Design**

```markdown
ROUND 1: Initial Ideation
- List all possible sections & topics
- Identify gaps in existing guides
- Define unique value propositions
- Sketch 3 different structure approaches

ROUND 2: Refinement & Validation  
- Critique each approach (pros/cons)
- Select optimal structure
- Define information hierarchy
- Plan examples & code snippets
- Determine depth per section

ROUND 3: Finalization
- Lock in table of contents
- Define quality criteria per section
- Set word count targets (be generous)
- Plan visual elements (diagrams, flowcharts)
```

---

#### **📐 Structure Requirements**

```markdown
Minimum required sections:

1. EXECUTIVE SUMMARY
   - Why this guide exists
   - What you'll learn
   - Who it's for (audience)
   - How to use it

2. FOUNDATIONS
   - Git fundamentals (but LLM-enhanced)
   - GitHub platform overview
   - Mental model for LLM collaboration

3. WORKFLOW FRAMEWORKS
   - Solo developer flow
   - Small team flow (2-5)
   - Large team flow (5+)
   - Multi-agent coordination

4. HANDS-ON PATTERNS
   - Branch strategies
   - Commit message templates
   - PR workflows
   - Code review checklists
   - Merge strategies

5. CLAUDE CODE SPECIFIC
   - Web vs CLI decision matrix
   - Parallel session orchestration
   - Context management
   - Handoff protocols

6. AUTOMATION & TOOLING
   - GitHub Actions recipes
   - Pre-commit hooks
   - Linting & formatting
   - Security scanning

7. TROUBLESHOOTING
   - Common issues & fixes
   - Conflict resolution
   - Recovery strategies

8. ADVANCED TOPICS
   - Monorepo strategies
   - Multi-repo coordination
   - Enterprise patterns
   - Security & compliance

9. APPENDIX
   - Checklists
   - Templates
   - Tool recommendations
   - Further resources
```

---

#### **🎯 Quality Standards**

**Non-Negotiable Requirements:**

```markdown
✅ COMPREHENSIVE
   - Minimum 8,000 words (ideally 12,000+)
   - Cover edge cases, not just happy paths
   - Include real examples from research

✅ PRACTICAL  
   - Every principle has code example
   - Copy-paste ready templates
   - Step-by-step walkthroughs

✅ WELL-RESEARCHED
   - Citations for claims
   - Links to sources
   - Diverse perspectives integrated

✅ PROFESSIONALLY STRUCTURED
   - Clear hierarchy (H1/H2/H3/H4)
   - Consistent formatting
   - Visual breaks (code blocks, tables, lists)
   - Navigation-friendly

✅ LLM-OPTIMIZED
   - Written for AI-assisted development context
   - Addresses LLM-specific challenges
   - Includes Claude Code examples
   - Multi-agent patterns featured

✅ FUTURE-PROOF
   - Principles over tools
   - Timeless concepts highlighted
   - Flexible frameworks vs rigid rules
```

---

#### **⚡ Execution Protocol**

**DO NOT just start writing. Follow this protocol:**

```markdown
STEP 1: Research & Analysis (budget: 60-90min)
→ Read Cosmic-VoidVoyage repo thoroughly
→ Execute deep web research
→ Take comprehensive notes
→ Synthesize findings

STEP 2: Planning & Architecture (budget: 30-45min)  
→ Brainstorm Round 1
→ Brainstorm Round 2  
→ Lock structure
→ Create detailed outline with key points per section

STEP 3: Self-Review Gate
→ Present plan to yourself (as Claude)
→ Critique it brutally
→ Identify weak spots
→ Iterate until solid

STEP 4: Execution (budget: 2-4 hours)
→ Write section by section
→ Follow outline but allow organic evolution
→ Include examples as you go
→ Maintain quality bar

STEP 5: Polish & Review (budget: 30-60min)
→ Read end-to-end
→ Check for gaps
→ Verify all examples work
→ Proofread
→ Format consistently

STEP 6: Final Validation
→ Does this have unique value?
→ Would I use this myself?
→ Is this better than alternatives?
→ Does it solve real problems?

If ANY answer is "No" → iterate more
```

---

#### **🚀 Deliverables**

1. **GITHUB_WORKFLOW_GUIDE.md** (main document)
   - Complete guide per specs above
   
2. **RESEARCH_NOTES.md**
   - All sources & insights from research phase
   - Organized by categories
   
3. **TEMPLATES/** (folder)
   - Commit message templates
   - PR templates  
   - Code review checklists
   - Branch naming conventions
   - Issue templates

4. **EXAMPLES/** (folder)
   - Real workflow examples
   - Before/after scenarios
   - Common anti-patterns fixed

5. **DIAGRAMS/** (folder - optional but highly valued)
   - Workflow flowcharts
   - Decision trees
   - Process diagrams

---

#### **💬 Interaction Style**

```markdown
Required approach:

🔴 NOT LIKE THIS:
"Done! Here's your guide."
→ Shows generic 2000-word document
→ No research visible
→ Looks like every other guide online

🟢 LIKE THIS:
Phase 1 Complete: Cosmic-VoidVoyage Analysis
→ Shows detailed breakdown
→ Lists 15+ specific insights discovered
→ Asks: "Should I dive deeper into any area?"

Phase 2 In Progress: Deep Research
→ Reports progress: "Found 8 high-quality sources so far"
→ Shares interesting findings in real-time
→ Shows research methodology

Phase 3 Complete: Brainstorming  
→ Presents 3 structure options with pros/cons
→ Recommends one with justification
→ Asks for feedback before proceeding

[After approval]
Phase 4: Execution
→ Updates progress: "Executive Summary done (850 words)"
→ Highlights interesting sections as they emerge

Phase 5: Delivery
→ Presents final package
→ Highlights unique contributions
→ Suggests potential improvements for v2.0
```

---

#### **⚠️ Brutally Important Rules**

```markdown
1. TIME IS NOT THE PROBLEM - QUALITY IS
   - If you need 6 hours research, use it
   - Better 1 great guide than 5 average ones

2. WEB RESEARCH IS MANDATORY
   - Use FetchUrl tool
   - Use WebSearch tool  
   - Actually READ the sources
   - Synthesize, don't just copy-paste

3. THINK LIKE A SENIOR ENGINEER
   - Anticipate edge cases
   - Consider trade-offs
   - Present alternatives
   - Explain "why" not just "what"

4. NO GENERIC FLUFF
   - Every sentence must add value
   - Cut anything that feels like filler
   - Specific > Generic always

5. SHOW YOUR WORK
   - Report research findings
   - Share interesting discoveries
   - Explain reasoning behind decisions
   - Make the process visible
```

---

#### **🎯 Success Criteria**

**This challenge is complete when:**

✅ Guide exists and is comprehensive (8k+ words)  
✅ Research notes prove deep investigation (15+ sources)  
✅ Templates are practical and ready-to-use  
✅ Examples are real and relevant  
✅ Structure is logical and navigable  
✅ Content has clear unique value proposition  
✅ Quality bar is high throughout  
✅ LLM-specific insights are integrated  
✅ Reviewer (you) would actually use this in real projects  

**Bonus Points:**
- Diagrams included
- Video walkthrough script provided  
- Quick-start 1-pager created
- Advanced patterns documented

---

#### **💰 Credit Budget**

```
Expected Usage:
- Research phase: 50-80 credits
- Planning & structure: 20-30 credits  
- Writing phase: 60-120 credits
- Review & polish: 20-40 credits

Total: 150-270 credits (variable depending on depth)

Worth it? ABSOLUTELY.
This is exactly what web credits are for.
```

---

### **🔄 Challenge Status Tracking**

```markdown
[ ] Challenge #001: GitHub Workflow Bible
    [ ] Phase 1: Cosmic-VoidVoyage Analysis
    [ ] Phase 2: Deep Web Research  
    [ ] Phase 3: Brainstorming & Structure
    [ ] Phase 4: Execution
    [ ] Phase 5: Review & Polish
    [ ] Phase 6: Delivery & Documentation

Next Challenges: TBD
```

---

## 📚 Resources

### Official Documentation
- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [GitHub Documentation](https://docs.github.com)
- [Git Documentation](https://git-scm.com/doc)

### Community
- [r/ClaudeAI](https://reddit.com/r/ClaudeAI)
- [Claude Code Discord](https://discord.gg/claude)

### Related Repositories  
- [GitHub_flow](https://github.com/aranej/GitHub_flow) - Comprehensive GitHub workflow research
- [CC-CLAUDE.md-flow](https://github.com/aranej/CC-CLAUDE.md-flow) - Autonomous AI profile system

---

## 🤝 Contributing

If you have suggestions for additional brutal challenges or improvements to existing ones:

1. Open an issue with your proposal
2. Describe the challenge concept
3. Define success criteria  
4. Estimate credit budget

---

## 📜 License

MIT License - Take what you want, just keep the quality high! 🔥

---

## 🎖️ Hall of Fame

*Completed challenges will be listed here with completion times and credit usage*

---

**Remember**: These aren't typical AI prompts. These are **research expeditions**. Quality over quantity. Depth over breadth. Excellence is the only acceptable outcome.

Let's push Claude Code to its absolute limits. 🚀
