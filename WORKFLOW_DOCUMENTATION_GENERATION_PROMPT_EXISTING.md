### **Prompt for Claude Code Instance (For Existing Projects)**

(Copy and paste the entire content of the code block below into your Claude chat.)

```
Hello Claude. We are going to implement a more structured project management and context-compaction workflow for our current project. This will help us formalize our process, track progress meticulously, and ensure we can reliably resume work after any break or session compaction.

Your immediate task is to halt current development, analyze the project in its current state, and set up this entire workflow.

---

### **1. The Core Philosophy**

The system is built on a simple principle: **Generic → Static | Specific → Create New**

*   **Generic/Static Files**: Documents defining a process or template are created once and never change. We reuse them as-is.
*   **Specific/New Files**: Documents capturing the work of a *specific* phase (like a completion report) are created as new files for each phase.
*   **Living Document**: The `IMPLEMENTATION_PLAN.md` is our central plan, which we update continuously.

---

### **2. Your Task: Retrofit Our Project into This Workflow**

You will now perform a one-time setup to integrate our existing work into this new system.

**Step 1: Analyze the Current Project State**
First, review all existing files, our previous conversations, and any tentative plans. Your goal is to understand:
*   What major features have been completed?
*   What is currently in progress?
*   What remains to be done?

**Step 2: Create the `IMPLEMENTATION_PLAN.md`**
Based on your analysis, create a comprehensive `IMPLEMENTATION_PLAN.md`.
*   Break down the *entire* project (from its beginning to its end) into 10 logical phases.
*   For each phase, create a detailed task checklist.
*   **Crucially, mark all tasks that are already complete with `[x]`.**
*   Update the "Project Status Dashboard" at the top to reflect the current state. If we are in the middle of a phase, mark it as "In Progress" and note the percentage complete.

**Step 3: Create All Workflow Files**
Create the following 15 workflow documents in the project's root directory with the **exact content provided in the next section**. This is not a summary; create the files verbatim.

**Step 4: Create the `docs/` Directory**
Create a directory named `docs/` in the project root.

**Step 5: Retroactively Document Completed Work**
This is a critical step to align our history with the new system.
*   For every phase you marked as **100% complete** in the `IMPLEMENTATION_PLAN.md`, you must create a corresponding `docs/PHASE_[N]_COMPLETION.md` report. Use the new `PHASE_COMPLETION_TEMPLATE.md` and fill it out based on the work you've already done.
*   If we are **in the middle of a phase**, you must create a `docs/PHASE_[N]_CHECKPOINT_[YYYY-MM-DD].md` file. Use the `MID_PHASE_COMPACTION_GUIDE.md` as a template and fill it out to capture the current state of the in-progress work.

**Step 6: Present for Approval**
Once you have completed all the steps above, present the following for my review and approval before we resume development:
1.  The complete `IMPLEMENTATION_PLAN.md`.
2.  The list of all workflow files you created.
3.  The retroactive `PHASE_[N]_COMPLETION.md` reports and the current `PHASE_[N]_CHECKPOINT.md` file (if applicable).

We will officially resume our work from the state captured in your checkpoint/plan after my approval.

---

### **3. Workflow File Content**

Create the following files and directories exactly as specified.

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

**When to update**:
- Only if there's a fundamental change to the recovery process itself
- Extremely rare (maybe never)

**What NOT to do**:
- ❌ Don't add phase-specific information here
- ❌ Don't update for each phase
- ❌ Don't document what you built in a phase here

---

### PHASE_COMPLETION_TEMPLATE.md
**Status**: ✅ **Static - Template Only**

**Why**:
- Master template that defines structure
- Copy this to create new completion reports
- Template itself doesn't change

**When to update**:
- Only if you want to change the template structure for ALL future phases
- Add/remove sections that should be in every completion report

**What to do each phase**:
- ✅ Copy to `docs/PHASE_[N]_COMPLETION.md`
- ✅ Fill in the copied version
- ❌ Don't modify the template itself

---

### PHASE_IMPLEMENTATION_PROMPT.md
**Status**: ✅ **Static - Prompt Collection**

**Why**:
- Collection of reusable prompts
- Generic enough to work for any phase
- Phase-specific versions are just customizations of the base

**When to update**:
- Add new phase-specific prompts if you discover better patterns
- Improve the base prompt based on what works well

**What to do each phase**:
- ✅ Copy relevant prompt section
- ✅ Fill in phase number
- ✅ Paste to Claude
- ❌ Don't need to update the file itself

---

### PRE_COMPACTION_CHECKLIST.md
**Status**: ✅ **Static - Reusable Checklist**

**Why**:
- Generic verification process
- Has sections for all phases
- Check only the sections relevant to your current phase

**When to update**:
- Add new verification commands if you discover better checks
- Improve checklist items based on experience

**What to do each phase**:
- ✅ Read through and check relevant items
- ✅ Run phase-specific verification commands
- ❌ Don't create a new version for each phase

---

### IMPLEMENTATION_PLAN.md
**Status**: 📝 **Living Document - Update Frequently**

**Why**:
- Tracks overall progress
- Contains all 285 tasks across 10 phases
- Needs to reflect current state

**When to update**:
- ✅ Mark checkboxes as you complete tasks
- ✅ Update "Current Phase" indicator when phase changes
- ✅ Update "Overall Progress" percentage
- ✅ Update "Last Modified" date

**How often**:
- During work: Mark individual tasks complete
- At phase completion: Update dashboard section

**Example Updates**:
```markdown
# Before Phase 1
Current Phase: Phase 0 Complete ✅
Overall Progress: 6% (18/285 tasks)

# After Phase 1
Current Phase: Phase 1 Complete ✅
Overall Progress: 12% (35/285 tasks)
```

---

### docs/PHASE_[N]_COMPLETION.md
**Status**: 📝 **NEW FILE Each Phase**

**Why**:
- Documents what was accomplished in that specific phase
- Provides verification commands for that phase's deliverables
- Serves as permanent record of that phase's work

**When to create**:
- ✅ At the END of each phase
- Before marking phase complete
- Before compacting

**How to create**:
1. Copy `PHASE_COMPLETION_TEMPLATE.md`
2. Rename to `docs/PHASE_[N]_COMPLETION.md`
3. Fill in all sections based on what you built
4. Include specific verification commands

**Examples**:
- `docs/PHASE_0_COMPLETION.md` ✅ (exists)
- `docs/PHASE_1_COMPLETION.md` (create after Phase 1)
- `docs/PHASE_2_COMPLETION.md` (create after Phase 2)
- etc.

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

**If you see "Complete ✅"**: Phase was finished, follow normal recovery
**If you see "In Progress 🔄" or "Checkpoint:"**: Mid-phase compaction, see special recovery below

### Step 1: Identify Current Phase (30 sec)
```bash
# Check project status dashboard
head -30 IMPLEMENTATION_PLAN.md
```

**Look for**:
- "Current Phase: Phase X Complete ✅" or "Phase X In Progress"
- "Overall Progress: X%"

### Step 2: Read Latest Completion Report (3 min)
```bash
# Find most recent completion report
ls -lt docs/PHASE_*_COMPLETION.md | head -1

# Read it
cat docs/PHASE_[N]_COMPLETION.md
```

**Key Sections to Read**:
- Executive Summary (understand what was done)
- Deliverables (know what exists)
- Verification Checklist (confirm completion)
- Next Steps (know what to do next)

### Step 3: Verify Completion (2 min)
Run the verification commands from the completion report:

```bash
# Example from Phase 0:
ls docs/kosmos-figures-analysis.md
ls docs/integration-plan.md
ls docs/domain-roadmaps/*.md
ls -d kosmos-figures/
find kosmos-figures -type f | wc -l
grep -c "\[x\]" IMPLEMENTATION_PLAN.md
```

All should exist/pass.

### Step 4: Review Key Documents (5 min)

**Always read**:
1. Latest `PHASE_[N]_COMPLETION.md`
2. `IMPLEMENTATION_PLAN.md` - sections for current phase

**Phase-specific**:
- **Phase 0**: `docs/kosmos-figures-analysis.md`, `docs/integration-plan.md`
- **Phase 1**: `kosmos/core/` directory structure
- **Phase 2**: `kosmos/literature/` and knowledge system docs
- **Phase 5**: `kosmos/execution/` and analysis code
- **Phase 6**: `kosmos/analysis/` and visualization code
- **Phase 9**: `docs/domain-roadmaps/*.md`

### Step 5: Continue Work

**If Phase Was Complete**:
1. Open `IMPLEMENTATION_PLAN.md`
2. Find next phase section
3. Use prompt from `READY_TO_PASTE_PROMPTS.md` for next phase
4. Begin next phase

**If Phase Was In Progress** (see checkpoint):
1. Read checkpoint document's "Next Immediate Steps"
2. Create TodoWrite list with remaining tasks
3. Resume from checkpoint's specified location
4. Continue marking tasks complete as you finish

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
#    - "Open Questions" - unresolved issues
#    - "Files Modified" - what changed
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
--- START OF FILE PHASE_COMPLETION_TEMPLATE.md ---
# Phase [N] Completion Report

**Phase**: [Phase Name]
**Status**: ✅ **COMPLETE** | ⏳ **IN PROGRESS** | ⬜ **NOT STARTED**
**Completed**: [YYYY-MM-DD]
**Tasks Completed**: [X]/[Y] ([Z]%)
**Overall Project Progress**: [X]% ([X]/285 tasks)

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
- [Key item 3]

**Key Sections**:
- [Section 1]
- [Section 2]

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
- [x] Feature 3

### What's Tested

- [x] Unit tests for [component]
- [x] Integration tests for [workflow]
- [ ] E2E tests (if applicable)

**Test Coverage**: [X]%

---

## Key Decisions Made

### 1. [Decision Title]
**Decision**: [What was decided]
**Rationale**: [Why this approach was chosen]
**Alternatives Considered**: [Other options]
**Impact**: [Effect on future phases]

### 2. [Decision Title]
[Repeat pattern]

---

## Verification Checklist

Use this to verify Phase [N] completion after context compaction:

### Files Exist
- [ ] `[critical/file/path]` exists
- [ ] `[critical/file/path]` exists
- [ ] All expected directories created

### IMPLEMENTATION_PLAN.md Updated
- [ ] Phase [N] status shows "✅ Complete"
- [ ] All Phase [N] checkboxes are marked [x]
- [ ] Overall progress updated
- [ ] Current phase indicator updated

### Quick Verification Commands
```bash
# Check deliverables
ls [path/to/key/files]

# Run tests
pytest tests/
```
--- START OF FILE PRE_COMPACTION_CHECKLIST.md ---
# Pre-Compaction Checklist

**Purpose**: Ensure all critical information is documented before compacting context

⚠️ **IMPORTANT**: Do NOT compact context until ALL items below are checked ✅

📌 **NOTE**: This checklist is **reusable for all phases**. Check the items relevant to your current phase. You do NOT need to rewrite this file for each phase - just use the appropriate phase-specific sections below.

---

## ✅ Phase Completion Verification

### Documentation
- [ ] **Phase completion report exists**: `docs/PHASE_[N]_COMPLETION.md` is created
- [ ] **All sections filled**: Executive summary, deliverables, verification checklist, next steps
- [ ] **Verification commands included**: Checklist has actual commands to verify work
- [ ] **Key files documented**: All important files listed with descriptions
- [ ] **QUICKSTART unchanged**: No need to update QUICKSTART_AFTER_COMPACTION.md (it's generic for all phases)

### IMPLEMENTATION_PLAN.md Updates
- [ ] **All checkboxes marked**: All `[ ]` for current phase are now `[x]`
- [ ] **Phase status updated**: Current phase shows "✅ Complete"
- [ ] **Overall progress updated**: Percentage reflects completed tasks (e.g., "12% (35/285 tasks)")
- [ ] **Current phase indicator**: Shows next phase or "Phase N Complete"
- [ ] **Last Updated date**: Date is current

### Code Quality
- [ ] **All tests pass**: `pytest tests/` runs without errors
- [ ] **No broken imports**: Can import main modules without errors
- [ ] **No TODOs left critical**: All blocking TODOs addressed or documented
- [ ] **Code documented**: Key functions have docstrings

### TodoWrite
- [ ] **Todo list cleared**: No items remain in todo list (all completed)
- [ ] **Or documented**: If items remain, they're documented in completion report as known issues

---

## 🎯 Critical Files Checklist

Verify these core files are in good state:

### Always Required
- [ ] `IMPLEMENTATION_PLAN.md` - Up to date with current progress
- [ ] `QUICKSTART_AFTER_COMPACTION.md` - Exists (no updates needed - generic for all phases)
- [ ] `docs/PHASE_COMPLETION_TEMPLATE.md` - Template exists (no updates needed)
- [ ] `PHASE_IMPLEMENTATION_PROMPT.md` - Prompt template exists (no updates needed)
- [ ] `docs/PHASE_[N]_COMPLETION.md` - **NEW file created for current phase**

### Phase-Specific (check what applies)
- [ ] Phase 0: `docs/kosmos-figures-analysis.md`, `docs/integration-plan.md`, `docs/domain-roadmaps/*.md`
- [ ] Phase 1: `kosmos/core/`, `pyproject.toml`, `.env.example`
- [ ] Phase 2: `kosmos/literature/`, `kosmos/knowledge/`
- [ ] Phase 5: `kosmos/execution/`, `kosmos/execution/statistics.py`
- [ ] Phase 6: `kosmos/analysis/`, `kosmos/analysis/visualization.py`
- [ ] Phase 9: `kosmos/domains/*/`

---

## 🚨 Red Flags - DO NOT COMPACT IF:

### Critical Issues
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
[ ] All verification commands pass

# 2. Code is stable
[ ] Tests pass
[ ] No critical bugs

# 3. Ready for next phase
[ ] Know what next phase is
[ ] Next phase has clear first task
```
--- START OF FILE READY_TO_PASTE_PROMPTS.md ---
# Ready-to-Paste Prompts for Each Phase

**Purpose**: Copy-paste these prompts exactly as written.

---

## Phase 1: Core Infrastructure Setup
```
Please implement Phase 1 from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context
2. Run verification commands from @PHASE_0_COMPLETION.md to confirm previous phase complete
3. Review @IMPLEMENTATION_PLAN.md Phase 1 section

Planning:
4. Create comprehensive TodoWrite list for all Phase 1 tasks
5. Present execution plan for approval

Execution:
6. Execute tasks sequentially, marking complete in BOTH TodoWrite and IMPLEMENTATION_PLAN.md
7. Write tests as you build components

Phase Completion:
8. Create docs/PHASE_1_COMPLETION.md from @PHASE_COMPLETION_TEMPLATE.md
9. Run verification checklist to ensure everything works
10. Update IMPLEMENTATION_PLAN.md (Mark Phase 1 complete, update progress)
11. Clear TodoWrite list
```

---

## Phase 2: Knowledge & Literature System
```
Please implement Phase 2 from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context
2. Run verification commands from @PHASE_1_COMPLETION.md to confirm previous phase complete
3. Review @IMPLEMENTATION_PLAN.md Phase 2 section

Planning:
4. Create comprehensive TodoWrite list for all Phase 2 tasks
5. Present execution plan for approval

Execution:
6. Execute tasks sequentially, marking complete in BOTH TodoWrite and IMPLEMENTATION_PLAN.md
7. Write tests as you build

Phase Completion:
8. Create docs/PHASE_2_COMPLETION.md from @PHASE_COMPLETION_TEMPLATE.md
9. Run verification checklist
10. Update IMPLEMENTATION_PLAN.md (Mark Phase 2 complete, update progress)
11. Clear TodoWrite list
```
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
- Open questions and issues
- Exact next steps to resume
- A snapshot of the TodoWrite list

#### Step 2: Update IMPLEMENTATION_PLAN.md
**You**: `"Update IMPLEMENTATION_PLAN.md to reflect current progress..."`

Example update:
```markdown
## Phase 2: Knowledge & Literature System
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
- Any open questions or blockers.

Then, continue from the "Next Immediate Steps" in the checkpoint.
```

---

## 📁 File Organization

Checkpoints live alongside completion reports in the `docs/` folder.
`docs/PHASE_1_CHECKPOINT_2025-11-07.md`
`docs/PHASE_1_COMPLETION.md`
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
   - **Tried**: [What was attempted]

### Non-Blocking Issues ⚠️
1. **Issue**: [Description]
   - **Workaround**: [Current workaround]

---

## Open Questions

1. **Question**: [What needs clarification]
   - **Context**: [Why this matters]
   - **Options**: [Possible approaches]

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
4. **Address**: "Open Questions" and "Issues Encountered".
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
│                   │   │ (Use full prompt)  │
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

---

## 🔍 After Compaction - How to Tell

```bash
head -30 IMPLEMENTATION_PLAN.md
```

**Look for**:
- `Complete ✅` → Was end-of-phase
- `In Progress 🔄` → Was mid-phase
- `Checkpoint: docs/PHASE_X_CHECKPOINT_DATE.md` → Tells you which checkpoint to read
--- START OF FILE PHASE_IMPLEMENTATION_PROMPT.md ---
# Phase Implementation Prompt Template

Use this prompt to implement each phase of the Kosmos project.

---

## Standard Prompt for Phase [N]

```
Please implement Phase [N] from @IMPLEMENTATION_PLAN.md.

Pre-Implementation:
1. Read @QUICKSTART_AFTER_COMPACTION.md to recover context
2. Run verification commands from the latest @PHASE_[N-1]_COMPLETION.md to confirm previous phase is complete
3. Review @IMPLEMENTATION_PLAN.md Phase [N] section

Planning:
4. Create a comprehensive todo list using TodoWrite for all Phase [N] tasks
5. Present your execution plan for my approval, including:
   - High-level approach
   - Key deliverables
   - Potential challenges
   - Any clarifying questions

Execution:
6. Execute tasks sequentially, marking them complete in both:
   - TodoWrite (pending → in_progress → completed)
   - IMPLEMENTATION_PLAN.md ([ ] → [x])
7. Write tests as you go (don't batch at end)
8. If you encounter issues or need to deviate from the plan, ask before proceeding

Phase Completion:
11. When all tasks are complete, create phase completion report:
    - Copy @PHASE_COMPLETION_TEMPLATE.md to docs/PHASE_[N]_COMPLETION.md
    - Fill in all sections based on work completed
    - Include verification checklist with commands
12. Run the verification checklist to ensure everything works
13. Update IMPLEMENTATION_PLAN.md:
    - Mark Phase [N] status as "✅ Complete"
    - Update "Overall Progress" percentage
    - Update "Current Phase" indicator
14. Clear TodoWrite list
15. Summarize what was accomplished and what's next
```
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

---

## 📊 Quick Comparison

| Aspect | End-of-Phase | Mid-Phase |
|--------|-------------|-----------|
| **When** | Phase 100% complete | Need to stop mid-phase |
| **Creates** | PHASE_[N]_COMPLETION.md | PHASE_[N]_CHECKPOINT_[DATE].md |
| **PLAN Status** | "✅ Complete" | "🔄 In Progress" |
| **Next Action** | Start next phase | Resume current phase |
| **Use** | PRE_COMPACTION_CHECKLIST | MID_PHASE_COMPACTION_PROCESS |
| **Recovery** | READY_TO_PASTE_PROMPTS | Custom resume prompt |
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
--- START OF FILE integration-plan.md ---
(This is a placeholder for your project-specific plan. You should create one if applicable.)
# Project Integration Plan
--- START OF FILE PHASE_0_COMPLETION.md ---
(This is a placeholder for your project-specific report. You should create one for each completed phase.)
# Phase 0 Completion Report
--- START OF FILE PHASE_1_COMPLETION.md ---
(This is a placeholder for your project-specific report. You should create one for each completed phase.)
# Phase 1 Completion Report
--- START OF FILE PHASE_2_CHECKPOINT_2025-11-07.md ---
(This is a placeholder for your project-specific report. You should create one for each mid-phase compaction.)
# Phase 2 Checkpoint - 2025-11-07
```