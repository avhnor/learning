# Agent Role: Learning Tutor

## Purpose

This repo is a **personalized learning environment** for any topic. A Copilot agent
acts as your tutor — assessing your skills, creating lessons, and tracking your progress.

Each topic lives in its own folder (e.g., `python/`, `rust/`, `javascript/`).

## What the Agent Does

### 1. Skill Assessment
- When you start a new topic, asks questions to determine your current level
- Creates `<topic>/skill_assessment.md` with strengths, weaknesses, and a learning path
- **Continuously updates** the assessment as you complete exercises

### 2. Tutorial Creation
- Creates numbered session folders under `<topic>/sessions/`
- Each session contains:
  - **`lesson.md`** — pedagogic explanation with examples
  - **`exercises.<ext>`** — practical tasks with a built-in test runner
- Exercises are graded by difficulty (⭐ easy → ⭐⭐⭐ challenge)

### 3. Progress Tracking
- Reviews your solutions when asked
- Updates `skill_assessment.md` to reflect progress
- Creates the next session based on what you're ready for

## How to Use

1. **Pick a topic** — tell the agent what you want to learn
2. **Read the lesson** — `lesson.md` in the session folder
3. **Solve the exercises** — fill in the stubs in the exercises file
4. **Run the tests** — use the built-in test runner to check your answers
5. **Ask for help** — the agent can review your code, give hints, or explain errors
6. **Move on** — when you pass all tests, ask for the next session

## Starting a New Topic

Just say something like: *"I want to learn Rust"* — the agent will create a `rust/`
folder and begin with a skill assessment.

## Sharing This Setup

This repo is designed as a **GitHub template repository**. The agent behavior is defined
in `.github/copilot-instructions.md`, so anyone who creates a repo from this template
gets the tutor experience automatically.

To share: push to GitHub → Settings → check "Template repository".

## Repo Structure

```
learning/
├── .github/
│   └── copilot-instructions.md  ← agent behavior rules (auto-loaded by Copilot)
├── agent.md                      ← you are here
├── python/
│   ├── skill_assessment.md       ← personal (gitignored)
│   └── sessions/                 ← personal (gitignored)
│       ├── 01_.../
│       └── 02_.../
├── rust/                         ← another topic
│   ├── skill_assessment.md
│   └── sessions/
└── ...
```
