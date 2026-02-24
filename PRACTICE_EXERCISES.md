# Interview Practice Exercises — Regional Trucking Company

## Updated Interview Format (from their email)

> "We will present a prompt for you and would like to see you break it down,
> whiteboard/flowchart, and then code the proposed solution."

**The interview has 3 distinct phases:**
1. **Break it down** — Ask clarifying questions, define scope
2. **Whiteboard/flowchart** — Design the data model, API routes, and relationships visually before touching code
3. **Code it** — Build a working TypeScript + NestJS REST API

They care about your PROCESS as much as the final product.

---

## How to Practice

### Round 1 — Warm-up (Learning Mode)
- Cheat sheet is fair game
- Claude helps you through NestJS patterns
- Focus on learning the 3-phase workflow: break down → design → code
- Detailed feedback after

### Round 2 — Practice (Building Confidence)
- Less cheat sheet, Claude hints only when stuck
- Practice talking through your design out loud
- Graded but formative

### Round 3 — Trial Run (Full Interview Simulation)
- No help. Claude is only the interviewer.
- You must whiteboard/describe your design before coding
- Full grading rubric applied
- Timed: 60 minutes

---

## Grading Rubric

| Category | Weight | What's Evaluated |
|---|---|---|
| **Requirements Breakdown** | 15% | Clarifying questions, scoping, edge case awareness |
| **Design / Whiteboard** | 20% | Did you plan before coding? Data model diagram, API route map, relationship clarity |
| **Data Modeling** | 15% | Prisma schema — relationships, types, defaults, constraints, enums |
| **API Design** | 15% | RESTful conventions, HTTP methods, status codes, endpoint naming |
| **Implementation Quality** | 15% | Validation, error handling, service logic, TypeScript usage |
| **Working Product** | 20% | Does it run? Can you demo the full flow? |

**Grade Scale:** A (90-100), B (80-89), C (70-79), D (60-69), F (<60)

---

## Exercise 1: Driver Management API (Round 1 — Warm-up)

**The Prompt:**

> "We're a regional trucking company and we need to keep track of our drivers
> and their current status. Can you build a REST API for that?"

### Phase 1: Break It Down
Ask clarifying questions. Then define what you're going to build.

### Phase 2: Whiteboard
Before writing any code, describe or sketch:
- What entities/models do you need?
- What are the relationships?
- What fields does each model have?
- What are your API endpoints?
- Any business logic beyond simple CRUD?

Write this out (on paper, in a comment block, or just explain it out loud).

### Phase 3: Code It
Build it. Get it running. Demo with curl.

---

## Exercise 2: Fleet / Vehicle Management API (Round 2 — Practice)

**The Prompt:**

> "We need a system to manage our truck fleet. We want to track our vehicles
> and their maintenance schedules. Trucks break down and we need to stay on
> top of when things need servicing."

Same 3 phases. Break it down, design it, build it.

---

## Exercise 3: Shipment / Load Management API (Round 3 — Trial Run)

**The Prompt:**

> "We need to manage loads. Customers request shipments, we assign them to
> drivers and trucks, and need to track delivery status. Build the API."

Full simulation. 60 minute timer. No help.

---

## Between Rounds: Reset

```bash
git checkout main
git checkout -b round-N-<name>
npx prisma generate
npm run start:dev   # verify clean boot
```

---

## Tips for the Real Interview

### During the Breakdown Phase
- Ask 3-5 clarifying questions before anything else
- Restate the requirements back: "So if I understand correctly..."
- Explicitly call out what you're including and excluding from scope
- Mention future considerations verbally: "In production I'd also want X, but for today..."

### During the Whiteboard Phase
- Draw your entities as boxes with fields listed
- Draw arrows for relationships (label them: 1:1, 1:many)
- List your endpoints in a table: METHOD | ROUTE | DESCRIPTION
- Identify any business logic that goes beyond CRUD
- Get the interviewer to nod before you start coding

### During the Coding Phase
- Start with the data model (schema.prisma)
- Migrate, then scaffold with `nest g resource`
- Get the happy path working first (create + get)
- Then add validation, error handling, filtering
- Demo with curl as you go — don't wait until the end
- Talk through what you're doing and why

### General
- It's fine to look things up — the cheat sheet exists for a reason
- A working API that handles 80% of cases > a perfect API that doesn't compile
- If you get stuck, say "I'd normally look this up" and move on
- They said NestJS is preferred but Express/Next.js is fine — show you can adapt
