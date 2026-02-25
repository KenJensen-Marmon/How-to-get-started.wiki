# Thoughts on high-level Repo organization

* MFT NA Analytics
  * NA Fabric Analytics
    * WS-ETL-Dev
    * WS_BI_Ops_Dev
    * WS_BI_Fin_Dev
  * NA Power BI
    * MFT_Dashboard_Dev
    * ...
  * NA Azure Analytics
    * ADF
    * SQL MI databases
    * ...
  * Global Fabric Analytics (for the Global DW)
  * ...

# Ownership of Repo and Projects

Make sense this is Catherine as the overall owner of both repos and projects.

# Agile-Light Framework for Data Engineering Teams

## Overview

We're adopting a lightweight Agile framework focused on predictable delivery cycles and collaborative problem-solving. This approach borrows key concepts from SAFe but avoids heavy ceremony.

## Core Elements

**Planning Increments (PIs)** - 8-12 week time-boxed delivery cycles where we commit to completing a set of Features.

**Features** - Business-aligned capabilities written as brief specifications that define the "what" and "why", not exhaustive requirements.

**Backlog Refinement** - Break Features into implementable work items (architectural components, data pipelines, models) that developers can own end-to-end.

**Work Item Execution** - Developers take ownership of work items with autonomy on implementation approach.

**Frequent Technical Reviews** - Regular check-ins (2-3x per PI) with the architect to validate approach, course-correct, and surface cross-cutting concerns.

**Retrospectives** - End-of-PI review of what worked, what didn't, and process adjustments.

## What We're NOT Doing

- Detailed story point estimation
- Sprint ceremonies (dailies, planning, reviews per sprint)
- Release trains with cross-team dependencies
- Full PI Planning events with ceremony
- Heavy governance or documentation

---

# GitHub Project Setup Guide

## Table of Contents

1. [Create the Project](#step-1-create-the-project)
2. [Configure Project Views](#step-2-configure-project-views)
3. [Add Custom Fields](#step-3-add-custom-fields)
4. [Customize Kanban Board Columns](#step-4-customize-kanban-board-columns)
5. [Set Up Milestones](#step-5-set-up-milestones-for-pis)
6. [Create Your First Feature](#step-6-create-your-first-feature)
7. [Link Feature to Project](#step-7-link-feature-to-project-and-set-fields)
8. [Create Work Items](#step-8-create-work-items-under-features)
9. [Configure By PI View](#step-9-configure-by-pi-board-view)
10. [Set Up Automation](#step-10-set-up-basic-automation)
11. [Daily Workflow](#step-11-daily-workflow)
12. [Using Your Views](#step-12-using-your-views)

---

## Step 1: Create the Project

1. Go to your GitHub organization or repository
2. Click **Projects** tab
3. Click **New project**
4. Select **Board** template
5. Name it: `Data Engineering - [Year]`
6. Click **Create project**

## Step 2: Configure Project Views

1. Keep the default Board view - rename it to **"Kanban"**
2. Click **+ New view** → Create **Table** view → Name it **"All Work Items"**
3. Click **+ New view** → Create **Board** view → Name it **"By PI"**

## Step 3: Add Custom Fields

**Option A - From Table View:**
1. Switch to **Table** view
2. Scroll right to end of columns
3. Click **+** button at far right
4. Select **New field**

**Option B - From Settings:**
1. Click **gear icon** at top right of project
2. Select **Fields** from the menu
3. Click **New field**

**Create these fields:**

### 1. Work Item Type
- **Type**: Single select
- **Options**: `Feature`, `Story`, `Task`, `Bug`, `Spike`

### 2. PI (Program Increment)
- **Type**: Single select
- **Options**: `Backlog`, `PI 2025-Q1`, `PI 2025-Q2`, `PI 2025-Q3`, etc.

### 3. Feature Parent
- **Type**: Text

### 4. Architect Review
- **Type**: Single select
- **Options**: `Not Needed`, `Pending`, `In Review`, `Approved`, `Changes Requested`

### 5. Priority
- **Type**: Single select
- **Options**: `Critical`, `High`, `Medium`, `Low`

### 6. Effort (optional)
- **Type**: Single select
- **Options**: `XS`, `S`, `M`, `L`, `XL`

## Step 4: Customize Kanban Board Columns

On your main "Kanban" Board view:

1. Hover over column name (e.g., "Todo")
2. Click the column name itself or the small arrow/icon next to it
3. Select **Rename** from menu
4. Rename to **"Backlog"**

**Add new columns:**
1. Scroll to right end of board
2. Click **+ Add column**
3. Add: **"Architect Review"**
4. Add: **"Blocked"**

**Final column order (left to right):**
- Backlog
- In Progress
- Architect Review
- Blocked
- Done

## Step 5: Set Up Milestones (for PIs)

1. Go to your repository main page
2. Click **Issues** tab
3. Click **Milestones** (in sub-navigation below Issues tab)
4. Click **New milestone**
5. Create your first PI:
   - **Title**: `PI 2025-Q1`
   - **Due date**: End of your 8-12 week increment
   - **Description**: "Jan 1 - Mar 15, 2025 - Focus: [Key objectives]"
6. Click **Create milestone**
7. Repeat for future PIs

> **Note:** Do NOT create a "Backlog" milestone. Use your custom PI field with value "Backlog" for unscheduled work.

## Step 6: Create Your First Feature

1. Go to **Issues** in your repo
2. Click **New issue**
3. Title: `[FEATURE] Enable Shopify order analysis in Fabric lakehouse`
4. Use this description template:
```markdown
## Business Context
[Why we need this - business value]

## High-Level Requirements
- [ ] Requirement 1
- [ ] Requirement 2

## Success Criteria
[How we know it's done]

## Dependencies
[Any blockers or prerequisites]
```

5. Right sidebar:
   - **Assignees**: Assign the lead or architect
   - **Labels**: Add `feature` label (create if needed)
   - **Projects**: Select your project
   - **Milestone**: Select the target PI
6. Click **Submit new issue**

## Step 7: Link Feature to Project and Set Fields

The issue auto-appears in your Project (in Backlog column):

1. Open your Project
2. Find the issue in Board view
3. Click on it to open side panel
4. Set custom fields:
   - **Work Item Type**: `Feature`
   - **PI**: Select the appropriate PI
   - **Priority**: Set priority

**If issues don't appear in your project:**
1. Go back to the Issue in your repo
2. Look at right sidebar → **Projects** section
3. Click the dropdown and select your project
4. Issue will now appear in the project

## Step 8: Create Work Items Under Features

For each implementable piece:

1. Create new Issue in repo
2. Title: `[STORY] Build Shopify orders delta table in bronze layer`
3. Description: Technical details of the work
4. In description, reference parent: `Part of #123` (where 123 is Feature issue number)
5. Right sidebar:
   - **Assignee**: Developer who will do the work
   - **Labels**: Add `story` or `task`
   - **Projects**: Add to your project
   - **Milestone**: Same PI as parent Feature
6. In Project view, set custom fields:
   - **Work Item Type**: `Story` or `Task`
   - **Feature Parent**: `#123`
   - **PI**: Same as Feature
   - **Architect Review**: `Pending` or `Not Needed`

Repeat for all work items under the Feature.

## Step 9: Configure "By PI" Board View

1. Switch to your **"By PI"** view
2. Click the **gear icon** next to the view name
3. Click **Swimlanes**
4. Select **PI (Program Increment)**

This creates horizontal swim lanes for each PI value.

**Optional - Filter out Features from this view:**
1. In same gear menu, look for **Filter**
2. Add filter:
   - **Field**: Work Item Type
   - **Operator**: is not
   - **Value**: Feature
3. This shows only Stories/Tasks/Bugs, hiding Features

## Step 10: Set Up Basic Automation

1. Click **gear icon** (top right of project)
2. Select **Workflows**
3. Enable these workflows:
   - **Auto-add to project**: Auto-add new issues to project
   - **Item closed**: Auto-move items to Done when closed
   - **Pull request merged**: Auto-move to Done when PR merges
4. Click **Save** on each workflow

## Step 11: Daily Workflow

### Starting work
- Drag issue to `In Progress`
- Assign yourself if not already assigned

### Need architect review
- Drag to `Architect Review` column
- Set **Architect Review** field to `In Review`
- @mention architect in comment

### Blocked
- Drag to `Blocked`
- Comment with blocker details
- Update when unblocked, drag back to `In Progress`

### Complete
- Close the issue
- Auto-moves to Done column

### Feature tracking
- Feature issue stays open until ALL related work items are closed
- When all work items done, close the Feature issue

## Step 12: Using Your Views

### Kanban Board
Current work in progress across all developers

### By PI Board
Work organized by program increment swim lanes (without Features cluttering the view)

### Table View
Filter, sort, and group:
- Filter by PI to see all work in current increment
- Filter by Work Item Type = `Feature` to see only Features
- Filter by Assignee to see individual workload
- Group by Feature Parent to see work items rolled up under Features

---

# Quick Reference Card

## Create Feature
- New issue → Label as `feature` → Assign to PI milestone → Add to project

## Create Work Item
- New issue → Reference Feature with `Part of #XXX` → Assign to same PI → Add to project

## Move work
- Drag cards between columns as work progresses

## Need help
- Drag to Architect Review or Blocked → Add comment explaining

## Done
- Close the issue → Auto-moves to Done