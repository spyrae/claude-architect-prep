# Claude Architect Prep

Interactive Claude Code skills for preparing for the **Claude Certified Architect — Foundations** certification exam.

Two skills that work together:
- `/cert-prep` — Interactive tutor that teaches all 5 exam domains
- `/cert-exam` — 77-question mock exam with scoring

## What's Inside

| File | Description |
|------|-------------|
| `cert-prep.md` | Interactive tutor skill — teaches concepts, highlights exam traps, quizzes you |
| `cert-exam.md` | Mock exam skill — 77 scenario-based questions with scaled scoring |
| `exam-questions.md` | Question bank (77 questions across 5 domains) |

## Exam Domains

| Domain | Weight | Task Statements |
|--------|--------|-----------------|
| D1: Agentic Architecture & Orchestration | 27% | 7 |
| D2: Tool Design & MCP Integration | 18% | 5 |
| D3: Claude Code Configuration & Workflows | 20% | 6 |
| D4: Prompt Engineering & Structured Output | 20% | 6 |
| D5: Context Management & Reliability | 15% | 6 |

## Installation

### Option 1: Global install (works from any project)

```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Copy skills
cp cert-prep.md ~/.claude/skills/cert-prep.md
cp cert-exam.md ~/.claude/skills/cert-exam.md

# Copy exam questions
mkdir -p ~/.claude/"Claude Certification"
cp exam-questions.md ~/.claude/"Claude Certification/Claude Certification Exam.md"
```

### Option 2: Project-level install

```bash
# Copy to your project
mkdir -p .claude/skills
cp cert-prep.md .claude/skills/cert-prep.md
cp cert-exam.md .claude/skills/cert-exam.md
cp exam-questions.md exam-questions.md
```

## Usage

### Study a domain

```
/cert-prep 1        # Domain 1: Agentic Architecture
/cert-prep 2        # Domain 2: Tool Design & MCP
/cert-prep 3        # Domain 3: Claude Code Config
/cert-prep 4        # Domain 4: Prompt Engineering
/cert-prep 5        # Domain 5: Context Management
/cert-prep all      # Full course, all domains
/cert-prep weak     # Focus on your weak areas
```

### Take the mock exam

```
/cert-exam           # 20 questions (default)
/cert-exam 10        # Quick 10-question practice
/cert-exam 40        # Extended practice
/cert-exam 77        # Full exam simulation
```

## How the Tutor Works

`/cert-prep` follows this flow for each domain:

1. **Exam Structure Briefing** — explains the 6 exam scenarios and how questions are framed
2. **Concept Teaching** — explains each task statement with production examples
3. **Exam Traps** — highlights specific anti-patterns and distractors
4. **Knowledge vs Skills** — separates conceptual understanding from practical application
5. **Check Questions** — interactive quiz after each concept
6. **Domain Practice Exam** — scored test at the end of each domain
7. **Gap Analysis** — identifies weak areas and revisits them

## How the Mock Exam Works

`/cert-exam` simulates the real exam:

- Questions presented one at a time via interactive selection
- Choose feedback mode: after each question or summary at end
- Filter by domain or take all domains
- Scaled scoring (100-1000, pass at 720)
- Domain breakdown showing strengths and weaknesses
- Recommends `/cert-prep` for weak domains

## Exam Scenarios

The exam presents questions within 6 realistic production scenarios (4 randomly selected per exam):

1. **Customer Support Resolution Agent** — Agent SDK + MCP tools
2. **Code Generation with Claude Code** — Team workflows, CLAUDE.md, plan mode
3. **Multi-Agent Research System** — Coordinator + subagents
4. **Developer Productivity Tools** — Built-in tools + MCP servers
5. **Claude Code for CI/CD** — Automated reviews, test generation
6. **Structured Data Extraction** — JSON schemas, validation loops

## Sources

Content aligned with:
- [Official Anthropic Certification Exam Guide](https://www.anthropic.com) (Confidential NTK)
- [Anthropic Academy courses](https://academy.anthropic.com) (Building with Claude API, Intro to MCP, Claude Code in Action)
- Community practice questions by [Olivier Legris](https://github.com/OlivierAlter/Claude-Certified-Architect-Foundations-Certification-Exam)

## Disclaimer

This is an **unofficial community resource**. It is not affiliated with or endorsed by Anthropic. The certification exam is currently available only to Claude partners.

However, the knowledge tested by this exam — Claude Code, Agent SDK, Claude API, and MCP — are practical skills you can use and monetize regardless of certification status.

## License

MIT
