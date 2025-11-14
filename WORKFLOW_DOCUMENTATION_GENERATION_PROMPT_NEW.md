### **Prompt for Claude Code Instance (For New Projects with Formal Input)**

(Copy and paste the entire content of the code block below into your Claude chat.)

```
Hello Claude. We are setting up a highly structured project management and context-compaction workflow for all new projects.

For a new project, we receive 5 initial context documents in the root directory:
1.  `objective.md`: The high-level project goal.
2.  `R&D.md`: Extensive R&D and discovery notes.
3.  `requirements.md`: Formal requirements (using "shall," "must" language).
4.  `architecture.md`: Technical design and decisions (no code).
5.  `implementation.md`: Low-level design, pseudocode, and implementation details.

Your immediate task is to halt any prior work, understand this input structure, and create all necessary workflow and planning documents based on the templates I previously established.

---

### **1. The Workflow Documents**

You must create the following 12 files in the project root. The content is provided below. Pay close attention to how the `IMPLEMENTATION_PLAN.md`, `PHASE_IMPLEMENTATION_PROMPT.md`, and `PRE_COMPACTION_CHECKLIST.md` are adapted to reference our new input documents.

---

### **2. Your First Task: Implement This Workflow & Synthesize Inputs**

**Step 1: Create All Static Workflow Documents**
Create the following 12 files with the **exact content provided in the next section**. This replaces any prior workflow files and establishes the new standard.

**Step 2: Create the Documentation Directory**
Create a directory named `docs/` in the project root.

**Step 3: Create the `IMPLEMENTATION_PLAN.md` (Based on Input Synthesis)**
Create the initial `IMPLEMENTATION_PLAN.md`.

*   **Phase 0 (Initial Phase)** must be dedicated to "Input Synthesis & Planning." The tasks in this phase must involve analyzing the 5 input documents (`objective.md`, `R&D.md`, `requirements.md`, `architecture.md`, `implementation.md`) and generating core project documents (like risk assessment, domain model, and a final consolidated plan) before actual coding begins in Phase 1.
*   The subsequent phases (Phase 1-9) should be logical implementation stages based on the content of the input documents.
*   All tasks in Phase 0 must be marked `[ ]` (not started).

**Step 4: Present the Plan for Approval**
Present the created `IMPLEMENTATION_PLAN.md` to me for review. Once approved, we will begin Phase 0.

---

### **3. Workflow File Content (Verbatim Creation)**

Create the following files with this exact content:

--- START OF FILE FILE_UPDATE_GUIDE.md ---

# File Update Guide

**Purpose**: Clarify which files get updated/rewritten vs. which stay static across phases

---

## 📌 Quick Summary

### Files That NEVER Change (Static)
✅ **Use as-is for all phases, no updates needed**

| File | Purpose | Action Needed |
|------|---------|---------------|
| `QUICKSTART_AFTER_COMPACTION.md` | Recovery guide | ❌ None - always the same |
| `PHASE_COMPLETION_TEMPLATE.md` | Template for completion reports | ❌ None - copy to create new reports |
| `PHASE_IMPLEMENTATION_PROMPT.md` | Prompt templates | ❌ None - copy/paste with phase number |
| `PRE_COMPACTION_CHECKLIST.md` | Verification checklist | ❌ None - check relevant sections |

### Files That Get Updated Each Phase
📝 **Update these as you progress**

| File | What to Update | When |
|------|----------------|------|
| `IMPLEMENTATION_PLAN.md` | Mark checkboxes [x], update dashboard | During work, at phase completion |
| `docs/PHASE_[N]_COMPLETION.md` | **NEW FILE** each phase | Create at end of each phase |

---

## 🔄 Detailed Breakdown

### QUICKSTART_AFTER_COMPACTION.md
**Status**: ✅ **Static - Never Update**

**Why**:
- Generic recovery process that works for all phases
- Points to "latest PHASE_[N]_COMPLETION.md" dynamically
- "Quick Reference by Phase" section describes all phases upfront

**What NOT to do**:
- ❌ Don't add phase-specific information here
- ❌ Don't update for each phase

---

### PHASE_COMPLETION_TEMPLATE.md
**Status**: ✅ **Static - Template Only**

**Why**:
- Master template that defines structure
- Copy this to create new completion reports
- Template itself doesn't change

**What to do each phase**:
- ✅ Copy to `docs/PHASE_[N]_COMPLETION.md`
- ✅ Fill in the copied version
- ❌ Don't modify the template itself

---

### PHASE_IMPLEMENTATION_PROMPT.md
**Status**: ✅ **Static - Prompt Collection**

**Why**:
- Collection of reusable prompts adapted to reference input documents
- Generic enough to work for any phase

**What to do each phase**:
- ✅ Copy relevant prompt section
- ✅ Fill in phase number
- ❌ Don't need to update the file itself

---

### PRE_COMPACTION_CHECKLIST.md
**Status**: ✅ **Static - Reusable Checklist**

**Why**:
- Generic verification process, adapted here to confirm initial plan files
- Check only the sections relevant to your current phase

**What to do each phase**:
- ✅ Read through and check relevant items
- ❌ Don't create a new version for each phase

---

### IMPLEMENTATION_PLAN.md
**Status**: 📝 **Living Document - Update Frequently**

**Why**:
- Tracks overall progress
- Needs to reflect current state

**When to update**:
- ✅ Mark checkboxes as you complete tasks
- ✅ Update dashboard section

---

### docs/PHASE_[N]_COMPLETION.md
**Status**: 📝 **NEW FILE Each Phase**

**Why**:
- Documents what was accomplished in that specific phase
- Serves as permanent record of that phase's work

**How to create**:
1. Copy `PHASE_COMPLETION_TEMPLATE.md`
2. Rename to `docs/PHASE_[N]_COMPLETION.md`
3. Fill in all sections based on what you built

---

## 🎯 Decision Tree: Should I Update This File?

```
Question: Should I update [FILENAME] for this phase?

↓
Is it IMPLEMENTATION_PLAN.md?
├─ YES → ✅ Update it (mark checkboxes, update dashboard)
└─ NO → Continue

↓
Am I creating a NEW PHASE_[N]_COMPLETION.md?
├─ YES → ✅ Create new file from template
└─ NO → Continue

↓
Is it QUICKSTART, TEMPLATE, PROMPT, or CHECKLIST?
├─ YES → ❌ Don't update (use as-is)
└─ NO → ❓ Ask if unsure
```

--- END OF FILE FILE_UPDATE_GUIDE.md ---

--- START OF FILE QUICKSTART_AFTER_COMPACTION.md ---

# Quick Start After Context Compaction

**Purpose**: Rapidly recover context and resume work on Kosmos implementation

---

## 🚀 30-Second Recovery

```bash
# 1. Check current status
cat IMPLEMENTATION_PLAN.md | head -30

# 2. Determine if phase was complete or in-progress
# Look for "Complete ✅" or "In Progress 🔄" and "Checkpoint:" reference

# 3a. If phase was COMPLETE: Find latest completion report
ls -lt docs/PHASE_*_COMPLETION.md | head -1

# 3b. If phase was IN PROGRESS: Find latest checkpoint
ls -lt docs/PHASE_*_CHECKPOINT*.md | head -1

# 4. Read the report/checkpoint
cat docs/PHASE_[N]_COMPLETION.md  # or CHECKPOINT file

# 5a. If complete: Continue from next phase
# 5b. If in-progress: Resume from "Next Immediate Steps" in checkpoint
```

---

## 📋 Step-by-Step Recovery Protocol

### Step 0: Determine Compaction Type (10 sec)
```bash
# Check if phase was complete or in-progress
head -30 IMPLEMENTATION_PLAN.md | grep -E "Current Phase|Checkpoint"
```

### Step 1: Identify Current Phase (30 sec)
```bash
# Check project status dashboard
head -30 IMPLEMENTATION_PLAN.md
```

### Step 2: Read Latest Completion Report (3 min)
```bash
# Find most recent completion report
ls -lt docs/PHASE_*_COMPLETION.md | head -1

# Read it
cat docs/PHASE_[N]_COMPLETION.md
```

### Step 3: Verify Completion (2 min)
Run the verification commands from the completion report (found in the latest `PHASE_[N]_COMPLETION.md`).

### Step 4: Review Key Documents (5 min)

**Always read**:
1. Latest `PHASE_[N]_COMPLETION.md`
2. `IMPLEMENTATION_PLAN.md` - sections for current phase

**Input Context (Reference Only)**:
*   `@objective.md`
*   `@R&D.md`
*   `@requirements.md`
*   `@architecture.md`
*   `@implementation.md`

### Step 5: Continue Work

**If Phase Was Complete**:
1. Open `IMPLEMENTATION_PLAN.md`
2. Find next phase section
3. Use prompt from `READY_TO_PASTE_PROMPTS.md` for next phase
4. Begin next phase

**If Phase Was In Progress** (see checkpoint):
1. Read checkpoint document's "Next Immediate Steps"
2. Resume from checkpoint's specified location

---

## 🔄 Special: Mid-Phase Recovery

**If you compacted mid-phase** (checkpoint exists):

### Quick Recovery (3 minutes):
```bash
# 1. Find latest checkpoint
ls -lt docs/PHASE_*_CHECKPOINT*.md | head -1

# 2. Read it
cat docs/PHASE_[N]_CHECKPOINT_[DATE].md

# 3. Look for these sections:
#    - "Current Task" - what was being worked on
#    - "Next Immediate Steps" - where to resume
```

### Resume Prompt:
```
I need to resume Phase [N] which was interrupted mid-phase.

Recovery Steps:
1. Read @QUICKSTART_AFTER_COMPACTION.md for general context
2. Read @docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md for exact state
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section

Current Status: [copy from checkpoint]
Resume from: [copy "Next Immediate Steps"]

Please confirm you've recovered context and continue from checkpoint.
```

--- END OF FILE QUICKSTART_AFTER_COMPACTION.md ---

--- START OF FILE PHASE_COMPLETION_TEMPLATE.md ---

# Phase [N] Completion Report

**Phase**: [Phase Name]
**Status**: ✅ **COMPLETE** | ⏳ **IN PROGRESS** | ⬜ **NOT STARTED**
**Completed**: [YYYY-MM-DD]
**Tasks Completed**: [X]/[Y] ([Z]%)
**Overall Project Progress**: [X]% ([X]/[Total Tasks] tasks)

---

## Executive Summary

[2-3 sentence summary of what was accomplished in this phase]

**Key Achievement**: [Main achievement or milestone reached]

---

## Deliverables ✅

### 1. [Deliverable Name]
**File/Directory**: `[path/to/file]`

**Contents**:
- [Key item 1]
- [Key item 2]

### 2. [Deliverable Name]
**File/Directory**: `[path/to/file]`

**Contents**:
- [Key item 1]
- [Key item 2]

[Repeat for all major deliverables]

---

## Implementation Details

### What Was Built

[Describe key components implemented]

**Code Structure**:
```
[Directory tree of new code]
```

**Key Classes/Functions**:
- `[ClassName]`: [Purpose]
- `[function_name]`: [Purpose]

### What Works

- [x] Feature 1
- [x] Feature 2

### What's Tested

- [x] Unit tests for [component]
- [ ] E2E tests (if applicable)

---

## Key Decisions Made

### 1. [Decision Title]
**Decision**: [What was decided]
**Rationale**: [Why this approach was chosen]

---

## Verification Checklist

Use this to verify Phase [N] completion after context compaction:

### Files Exist
- [ ] `[critical/file/path]` exists
- [ ] `[critical/file/path]` exists

### IMPLEMENTATION_PLAN.md Updated
- [ ] Phase [N] status shows "✅ Complete"
- [ ] All Phase [N] checkboxes are marked [x]
- [ ] Overall progress updated

### Quick Verification Commands
```bash
# Check deliverables
ls [path/to/key/files]

# Run tests
pytest tests/
```

--- END OF FILE PHASE_COMPLETION_TEMPLATE.md ---

--- START OF FILE PRE_COMPACTION_CHECKLIST.md ---

# Pre-Compaction Checklist

**Purpose**: Ensure all critical information is documented before compacting context

⚠️ **IMPORTANT**: Do NOT compact context until ALL items below are checked ✅

📌 **NOTE**: This checklist is reusable for all phases.

---

## ✅ Phase Completion Verification

### Documentation
- [ ] **Phase completion report exists**: `docs/PHASE_[N]_COMPLETION.md` is created
- [ ] **All sections filled**: Executive summary, deliverables, verification checklist, next steps
- [ ] **Key files documented**: All important files listed with descriptions
- [ ] **QUICKSTART unchanged**: No need to update QUICKSTART_AFTER_COMPACTION.md

### IMPLEMENTATION_PLAN.md Updates
- [ ] **All checkboxes marked**: All `[ ]` for current phase are now `[x]`
- [ ] **Phase status updated**: Current phase shows "✅ Complete"
- [ ] **Overall progress updated**: Percentage reflects completed tasks
- [ ] **Current phase indicator**: Shows next phase or "Phase N Complete"

### Code Quality
- [ ] **All tests pass**: `pytest tests/` runs without errors
- [ ] **No broken imports**: Can import main modules without errors
- [ ] **No critical TODOs**: All blocking TODOs addressed or documented

### TodoWrite
- [ ] **Todo list cleared**: No items remain in todo list (all completed)
- [ ] **Or documented**: If items remain, they're documented in completion report as known issues

---

## 🎯 Critical Files Checklist (Customized for Input Synthesis)

Verify these core files are in good state:

### Always Required
- [ ] `IMPLEMENTATION_PLAN.md` - Up to date with current progress
- [ ] `QUICKSTART_AFTER_COMPACTION.md` - Exists (no updates needed)
- [ ] `docs/PHASE_COMPLETION_TEMPLATE.md` - Template exists (no updates needed)
- [ ] `PHASE_IMPLEMENTATION_PROMPT.md` - Prompt template exists (no updates needed)
- [ ] `docs/PHASE_[N]_COMPLETION.md` - **NEW file created for current phase**

### Phase 0: Input Synthesis & Planning
- [ ] **Input documents exist**: `objective.md`, `R&D.md`, `requirements.md`, `architecture.md`, `implementation.md`
- [ ] **Initial Planning documents created**: `docs/risk_assessment.md`, `docs/domain_model.md`, `docs/final_plan.md`

### Phase 1+: Core Implementation
- [ ] Project structure and dependencies set up
- [ ] Core modules created per the `implementation.md` plan

---

## 🚨 Red Flags - DO NOT COMPACT IF:

- ❌ **Tests are failing**: Fix before compacting
- ❌ **No completion report**: Create PHASE_[N]_COMPLETION.md first
- ❌ **Code doesn't run**: Fix import errors or runtime issues
- ❌ **Checkboxes not updated**: Mark all completed tasks in IMPLEMENTATION_PLAN.md

---

## ✅ Final Checklist Before Compacting

```bash
# 1. All documentation complete
[ ] Phase completion report created and complete
[ ] IMPLEMENTATION_PLAN.md updated

# 2. Code is stable
[ ] Tests pass
[ ] No critical bugs
```

--- END OF FILE PRE_COMPACTION_CHECKLIST.md ---

--- START OF FILE READY_TO_PASTE_PROMPTS.md ---

# Ready-to-Paste Prompts for Each Phase

**Purpose**: Copy-paste these prompts exactly as written.

---

## Phase 0: Input Synthesis & Planning

```
Please execute Phase 0 from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Confirm the 5 input files exist in the root directory: @objective.md, @R&D.md, @requirements.md, @architecture.md, @implementation.md
2. Review @IMPLEMENTATION_PLAN.md Phase 0 section.

Planning:
3. Create comprehensive TodoWrite list for all Phase 0 tasks.
4. Present execution plan for approval showing how you will synthesize the 5 input files into the required planning documents.

Execution:
5. Execute tasks sequentially, marking complete in BOTH TodoWrite and IMPLEMENTATION_PLAN.md.
6. Use the input documents as the sole source of truth for all synthesis and planning tasks.

Phase Completion:
7. Create docs/PHASE_0_COMPLETION.md from @PHASE_COMPLETION_TEMPLATE.md.
8. Run verification checklist to ensure all planning documents were created correctly.
9. Update IMPLEMENTATION_PLAN.md (Mark Phase 0 complete, update progress).
10. Clear TodoWrite list.
11. Summarize accomplishments and preview Phase 1.
```

---

## Phase 1: [Phase Name from Plan]

```
Please implement Phase 1 from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context.
2. Run verification commands from @docs/PHASE_0_COMPLETION.md to confirm previous phase complete.
3. Review @IMPLEMENTATION_PLAN.md Phase 1 section.
4. Review key synthesized documents: @docs/final_plan.md and @architecture.md.

Planning:
5. Create comprehensive TodoWrite list for all Phase 1 tasks.
6. Present execution plan for approval.

Execution:
7. Execute tasks sequentially, marking complete in BOTH TodoWrite and IMPLEMENTATION_PLAN.md.
8. Write tests as you build components.

Phase Completion:
9. Create docs/PHASE_1_COMPLETION.md from @PHASE_COMPLETION_TEMPLATE.md.
10. Run verification checklist to ensure everything works.
11. Update IMPLEMENTATION_PLAN.md (Mark Phase 1 complete, update progress).
12. Clear TodoWrite list.
```

---

## Phase [N]: [Phase Name from Plan]

(Template for subsequent phases)

```
Please implement Phase [N] from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context.
2. Run verification commands from the latest @docs/PHASE_[N-1]_COMPLETION.md to confirm previous phase complete.
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section.
4. Reference @requirements.md and @implementation.md for technical details.

Planning:
5. Create comprehensive TodoWrite list for all Phase [N] tasks.
6. Present execution plan for approval.

Execution:
7. Execute tasks sequentially, marking complete in BOTH TodoWrite and IMPLEMENTATION_PLAN.md.
8. Write tests as you build components.

Phase Completion:
9. Create docs/PHASE_[N]_COMPLETION.md from @PHASE_COMPLETION_TEMPLATE.md.
10. Run verification checklist to ensure everything works.
11. Update IMPLEMENTATION_PLAN.md (Mark Phase [N] complete, update progress).
12. Clear TodoWrite list.
```

--- END OF FILE READY_TO_PASTE_PROMPTS.md ---

--- START OF FILE MID_PHASE_COMPACTION_PROCESS.md ---

# Mid-Phase Compaction Process

**Purpose**: How to safely compact context in the middle of a phase and resume exactly where you left off.

---

## 🚨 When to Use This

Use mid-phase compaction when:
- Context is running low but the phase isn't complete.
- An unexpected interruption occurs before phase completion.

**Do NOT use if**: The phase is complete (use normal PRE_COMPACTION_CHECKLIST.md instead).

---

## 📋 Step-by-Step Process

### Before Compacting

#### Step 1: Create Checkpoint Document
**You**: `"We need to compact mid-phase. Create a checkpoint using MID_PHASE_COMPACTION_GUIDE.md as a template. Save it as docs/PHASE_[N]_CHECKPOINT_[DATE].md"`

**Model**: Creates a detailed checkpoint file with the current state.

The checkpoint must include:
- Current task in progress
- What's complete vs. partial vs. not started
- Files modified and their status
- Exact next steps to resume
- A snapshot of the TodoWrite list

#### Step 2: Update IMPLEMENTATION_PLAN.md
**You**: `"Update IMPLEMENTATION_PLAN.md to reflect current progress..."`

Example update:
```markdown
## Phase 2: Core Module Implementation
**Status**: 🔄 In Progress | **Progress**: 15/32 tasks (47%)
**Checkpoint**: docs/PHASE_2_CHECKPOINT_2025-11-07.md
```

#### Step 3: Final Checkpoint Review
**You**: `"Read back the checkpoint. Can I resume exactly where we left off?"`

---

### Compacting

**You**: `/compact`

---

### After Compacting

#### Step 1: Recovery Prompt
```
I need to resume Phase [N] which was interrupted mid-phase.

Recovery Steps:
1. Read @QUICKSTART_AFTER_COMPACTION.md for general context.
2. Read @docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md for the exact current state.
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section.

Please confirm you have recovered the context and summarize:
- What was completed.
- What's partially done.
- What's next.

Then, continue from the "Next Immediate Steps" in the checkpoint.
```

--- END OF FILE MID_PHASE_COMPACTION_PROCESS.md ---

--- START OF FILE MID_PHASE_COMPACTION_GUIDE.md ---

# Phase [N] Checkpoint - [YYYY-MM-DD]

**Status**: 🔄 IN PROGRESS (Mid-Phase Compaction)
**Date**: [YYYY-MM-DD HH:MM]
**Phase**: [N] - [Phase Name]
**Completion**: [X]% ([Y]/[Z] tasks complete)

---

## Current Task

**Working On**: [Specific task/subsection currently in progress]

**What Was Being Done**:
- [Detailed description of what you were implementing]
- [Any code files being modified]

**Last Action Completed**:
- [What was the last thing that actually finished]

**Next Immediate Steps**:
1. [What needs to happen next]
2. [Then what]
3. [And then]

---

## Completed This Session

### Tasks Fully Complete ✅
- [x] Task 1 description
- [x] Task 2 description

### Tasks Partially Complete 🔄
- [ ] Task 3 description
  - ✅ Subtask 3a done
  - ❌ Subtask 3b NOT done yet - **START HERE**

---

## Files Modified This Session

| File | Status | Description |
|------|--------|-------------|
| `path/to/file1.py` | ✅ Complete | [What was implemented] |
| `path/to/file2.py` | 🔄 Partial | [What's done, what's left] |

---

## Code Changes Summary

### Partially Complete Code
```python
# File: path/to/file2.py
# What's done so far
# TODO: [What still needs to be added]
# ISSUE: [Any problems encountered]
```

---

## Issues Encountered

### Blocking Issues 🚨
1. **Issue**: [Description]
   - **Impact**: [What this blocks]

### Non-Blocking Issues ⚠️
1. **Issue**: [Description]
   - **Workaround**: [Current workaround]

---

## Open Questions

1. **Question**: [What needs clarification]
   - **Context**: [Why this matters]

---

## TodoWrite Snapshot

Current todos at time of compaction:
```json
[
  {"content": "Task 1", "status": "completed"},
  {"content": "Task 2", "status": "completed"},
  {"content": "Task 3", "status": "in_progress"}
]
```

---

## Recovery Instructions

### To Resume After Compaction:

1. **Read this checkpoint** document first.
2. **Review files modified** to see the current code state.
3. **Pick up at**: "Next Immediate Steps" section.

--- END OF FILE MID_PHASE_COMPACTION_GUIDE.md ---

--- START OF FILE COMPACTION_DECISION_TREE.md ---

# Compaction Decision Tree

**Purpose**: Simple flowchart - know exactly what to do in 10 seconds

---

```
┌──────────────────────────────────┐
│      Need to compact context?      │
└─────────────────┬──────────────────┘
                  │
                  ▼
         Is current phase 100% complete?
                  │
        ┌─────────┴─────────┐
        │                   │
       YES                 NO
        │                   │
        ▼                   ▼
┌──────────────────┐  ┌────────────────────┐
│ Phase Complete   │  │ Mid-Phase Compaction │
└────────┬─────────┘  └──────────┬─────────┘
         │                       │
         ▼                       ▼
┌───────────────────┐   ┌────────────────────┐
│ YOU SAY:          │   │ YOU SAY:           │
│ "Check PRE_       │   │ "Create checkpoint │
│ COMPACTION_       │   │ using GUIDE        │
│ CHECKLIST.md"     │   │ template. Save as: │
│                   │   │ docs/PHASE_2_      │
│ Model: ✅         │   │ CHECKPOINT_        │
│ YOU: /compact     │   │ 2025-11-08.md"     │
│                   │   │ (Use actuals)      │
│ ↓ New session     │   │                    │
│ ↓                 │   │ Model: Creates     │
│ Open: READY_TO_   │   │ YOU: /compact      │
│ PASTE_PROMPTS.md  │   │ ↓ New session      │
│                   │   │ ↓                  │
│ Copy next phase   │   │ "Resume Phase 2    │
│ prompt            │   │ from checkpoint"   │
└───────────────────┘   └────────────────────┘
```

---

## 📚 Document Roles

| Document | Type | Who Uses It | When |
|----------|------|-------------|------|
| **PRE_COMPACTION_CHECKLIST.md** | Checklist | YOU read | Phase complete |
| **READY_TO_PASTE_PROMPTS.md** | Prompts | YOU copy | After phase complete compact |
| **MID_PHASE_COMPACTION_PROCESS.md** | Process guide | YOU read | Learn mid-phase process |
| **MID_PHASE_COMPACTION_GUIDE.md** | Template | MODEL uses | Create checkpoint |

--- END OF FILE COMPACTION_DECISION_TREE.md ---

--- START OF FILE PHASE_IMPLEMENTATION_PROMPT.md ---

# Phase Implementation Prompt Template

Use this prompt to implement each phase of the project.

---

## Standard Prompt for Phase [N]

```
Please implement Phase [N] from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context.
2. Run verification commands from the latest @docs/PHASE_[N-1]_COMPLETION.md to confirm previous phase is complete.
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section.
4. **CRITICAL**: Reference the input documents for all details: @requirements.md, @architecture.md, and @implementation.md.

Planning:
5. Create a comprehensive todo list using TodoWrite for all Phase [N] tasks.
6. Present your execution plan for my approval, including:
   - High-level approach
   - Key deliverables
   - Potential challenges
   - Any clarifying questions

Execution:
7. Execute tasks sequentially, marking them complete in both:
   - TodoWrite (pending → in_progress → completed)
   - IMPLEMENTATION_PLAN.md ([ ] → [x])
8. Write tests as you go (don't batch at end).
9. If you encounter issues or need to deviate from the @requirements.md or @architecture.md, you MUST ask before proceeding.

Phase Completion:
10. When all tasks are complete, create phase completion report:
    - Copy @PHASE_COMPLETION_TEMPLATE.md to docs/PHASE_[N]_COMPLETION.md.
    - Fill in all sections based on work completed.
    - Include verification checklist with commands.
11. Run the verification checklist to ensure everything works.
12. Update IMPLEMENTATION_PLAN.md:
    - Mark Phase [N] status as "✅ Complete".
    - Update "Overall Progress" percentage.
    - Update "Current Phase" indicator.
13. Clear TodoWrite list.
14. Summarize what was accomplished and what's next.
```

--- END OF FILE PHASE_IMPLEMENTATION_PROMPT.md ---

--- START OF FILE COMPACTION_QUICK_REFERENCE.md ---

# Compaction Quick Reference

**Purpose**: One-page guide for both end-of-phase and mid-phase compaction

---

## 🎯 Which Process Do I Use?

```
Is the phase complete?
├─ YES → Use End-of-Phase Process
└─ NO → Use Mid-Phase Process
```

---

## ✅ End-of-Phase Compaction (Phase Complete)

### Before Compacting:
```
You: "Check PRE_COMPACTION_CHECKLIST.md"
Model: [Runs verification, confirms all ✅]
You: /compact
```

### After Compacting:
```
You: [Open READY_TO_PASTE_PROMPTS.md]
You: [Copy entire Phase N+1 prompt]
You: [Paste to Claude]
Model: [Recovers context, starts next phase]
```

**Documents**:
- Checklist: `PRE_COMPACTION_CHECKLIST.md`
- Prompts: `READY_TO_PASTE_PROMPTS.md`
- Created: `docs/PHASE_[N]_COMPLETION.md`

---

## 🔄 Mid-Phase Compaction (Phase Incomplete)

### Before Compacting:
```
You: "We need to compact mid-phase. Create checkpoint using
     MID_PHASE_COMPACTION_GUIDE.md as template.
     Save as docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md"

Model: [Creates detailed checkpoint]

You: "Update IMPLEMENTATION_PLAN.md:
     - Mark completed tasks [x]
     - Note in-progress tasks
     - Add checkpoint reference"

Model: [Updates plan]

You: /compact
```

### After Compacting:
```
You: "Resume Phase [N] from checkpoint.

     Read:
     1. @QUICKSTART_AFTER_COMPACTION.md
     2. @docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md
     3. @IMPLEMENTATION_PLAN.md Phase [N]

     Continue from 'Next Immediate Steps' in checkpoint."

Model: [Recovers context, resumes work]
```

**Documents**:
- Template: `MID_PHASE_COMPACTION_GUIDE.md`
- Process: `MID_PHASE_COMPACTION_PROCESS.md`
- Created: `docs/PHASE_[N]_CHECKPOINT_[DATE].md`

--- END OF FILE COMPACTION_QUICK_REFERENCE.md ---

--- START OF FILE MID_PHASE_QUICK_PROMPT.md ---

# Mid-Phase Compaction: Quick Prompt

**Use this when you need to compact before a phase is done**

---

## 🎯 What You Say (Copy This)

### Step 1: Create Checkpoint
```
We need to compact mid-phase. Please create a checkpoint document.

Instructions:
1. Use @MID_PHASE_COMPACTION_GUIDE.md as the template structure
2. Fill in all sections with current state:
   - Current task in progress
   - What's complete vs partial vs not started
   - Files modified and their status
   - Next immediate steps
   - Open questions and issues
   - TodoWrite snapshot
3. Save as: docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md

Replace [N] with current phase number (e.g., 1, 2, 3...)
Replace [YYYY-MM-DD] with today's date (e.g., 2025-11-07)

Example: docs/PHASE_1_CHECKPOINT_2025-11-07.md
```

### Step 2: Update IMPLEMENTATION_PLAN.md
```
Update IMPLEMENTATION_PLAN.md:

1. Mark completed tasks with [x]
2. Leave in-progress tasks as [ ] with a comment.
3. Update phase status line to:
   **Status**: 🔄 In Progress | **Progress**: [X]/[Y] tasks ([Z]%)
   **Checkpoint**: docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md
4. Update dashboard section to reference the checkpoint.
```

### Step 3: Ready to Compact
```
Once verified, tell me: "Checkpoint complete. Ready to compact."
```

---

## 🔄 After Compacting - Resume Prompt

**What you'd say after /compact**:

```
I need to resume Phase [N] which was interrupted mid-phase.

Recovery:
1. Read @QUICKSTART_AFTER_COMPACTION.md for general context
2. Read @docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md for exact state
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section

Please confirm you've recovered context from the checkpoint and tell me:
- What's been completed
- What's partially done
- What the next immediate steps are

Then continue from "Next Immediate Steps" in the checkpoint.
```

--- END OF FILE MID_PHASE_QUICK_PROMPT.md ---

```