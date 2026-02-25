# GSD + Obsidian Vault Integration Recommendations

**For:** Michael McCarthy (michael.mccarthy@hearst.com)
**Vault:** Hearst (Google Drive)
**Date:** 2026-02-25

---

## Executive Summary

**Get Shit Done (GSD)** is a meta-prompting, context engineering, and spec-driven development system for AI-assisted coding with Claude Code, Codex, Gemini CLI, and OpenCode. Everything GSD produces is **pure Markdown** — which makes it a natural fit for Obsidian.

The `.planning/` directory GSD creates in every project is effectively a structured knowledge base: project vision, requirements, roadmaps, research, execution summaries, state tracking, and debug logs. All of these are markdown files with frontmatter, internal cross-references, and clear hierarchies — exactly the format Obsidian excels at organizing.

Below are concrete strategies for incorporating GSD into your Obsidian vault-Hearst on Google Drive.

---

## 1. Install GSD as a Skill Set

### What GSD Provides

GSD installs as **slash commands** and **specialized AI agents** for your coding workflow:

| Component | Count | Purpose |
|-----------|-------|---------|
| Commands | 30+ | `/gsd:new-project`, `/gsd:plan-phase`, `/gsd:execute-phase`, etc. |
| Agents | 11 | Planner, Executor, Researcher, Verifier, Debugger, etc. |
| Templates | 35+ | PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, etc. |
| Hooks | 3 | Status line, update checker, context monitor |

### Installation

```bash
# For Claude Code (recommended starting point)
npx get-shit-done-cc@latest --claude --global

# For Codex (uses skills/ directory pattern)
npx get-shit-done-cc@latest --codex --global

# For all runtimes at once
npx get-shit-done-cc@latest --all --global
```

The Codex installation is particularly interesting because it uses a **skills-first** pattern (`skills/gsd-*/SKILL.md`) — the same structure Obsidian can browse and reference.

---

## 2. Sync `.planning/` into Your Obsidian Vault

### The Core Idea

Every GSD project creates a `.planning/` directory with this structure:

```
.planning/
  PROJECT.md              # Project vision and context
  REQUIREMENTS.md         # Scoped v1/v2 requirements with IDs
  ROADMAP.md              # Phase breakdown with status tracking
  STATE.md                # Decisions, blockers, session memory
  config.json             # Workflow configuration
  research/               # Domain research (STACK, FEATURES, ARCHITECTURE, PITFALLS)
  phases/
    01-phase-name/
      01-01-PLAN.md       # Atomic execution plans
      01-01-SUMMARY.md    # Execution outcomes
      CONTEXT.md          # Implementation preferences
      RESEARCH.md         # Phase-specific research
      VERIFICATION.md     # Post-execution verification
  codebase/               # Brownfield codebase mapping
  todos/
    pending/              # Captured ideas
    done/                 # Completed todos
  debug/                  # Debug sessions
```

**All of these are markdown files.** They use headers, tables, checklists, and cross-references — all Obsidian-native.

### Option A: Symlink (Recommended for Active Projects)

Create symlinks from your project's `.planning/` directories into your vault:

```bash
# From your Google Drive Obsidian vault
VAULT_PATH="$HOME/Google Drive/vault-Hearst"

# Create a GSD projects folder in your vault
mkdir -p "$VAULT_PATH/GSD-Projects"

# Symlink a project's planning directory
ln -s /path/to/your-project/.planning "$VAULT_PATH/GSD-Projects/your-project"
```

**Advantages:**
- Real-time sync — edits in either location are reflected instantly
- No duplication of files
- Works with Google Drive sync

**Considerations:**
- Symlinks may not sync through Google Drive to other devices
- Works best on the machine where you're developing

### Option B: Rsync/Copy Script (Best for Google Drive Cross-Device)

Create a script that copies `.planning/` artifacts into your vault on a schedule:

```bash
#!/bin/bash
VAULT="$HOME/Google Drive/vault-Hearst/GSD-Projects"
PROJECTS_DIR="$HOME/projects"

for project in "$PROJECTS_DIR"/*/; do
  if [ -d "$project/.planning" ]; then
    project_name=$(basename "$project")
    mkdir -p "$VAULT/$project_name"
    rsync -av --delete "$project/.planning/" "$VAULT/$project_name/"
  fi
done
```

Run this via cron or a launchd agent to keep your vault updated.

### Option C: Git-Based Sync (Best for Teams)

If `planning.commit_docs` is `true` (the default), GSD commits `.planning/` files to git. You can use the Obsidian Git plugin to pull these into your vault:

1. Create a repo specifically for planning artifacts
2. Configure GSD projects to commit `.planning/` to this shared repo
3. Use the Obsidian Git plugin to auto-pull on a schedule

---

## 3. Obsidian Template Library from GSD

GSD's 35+ templates in `get-shit-done/templates/` are excellent Obsidian templates. Import them into your vault's template folder:

```bash
VAULT="$HOME/Google Drive/vault-Hearst"
TEMPLATE_DIR="$VAULT/Templates/GSD"

mkdir -p "$TEMPLATE_DIR"
cp /path/to/get-shit-done/get-shit-done/templates/*.md "$TEMPLATE_DIR/"
cp -r /path/to/get-shit-done/get-shit-done/templates/research-project "$TEMPLATE_DIR/"
cp -r /path/to/get-shit-done/get-shit-done/templates/codebase "$TEMPLATE_DIR/"
```

### Key Templates to Use in Obsidian

| Template | Use in Obsidian |
|----------|----------------|
| `project.md` | Start any new project note with structured vision/requirements |
| `requirements.md` | Track feature requirements with IDs and traceability |
| `roadmap.md` | Phase-based project planning with progress tables |
| `state.md` | Living project status document (100 lines max) |
| `research-project/STACK.md` | Document tech stack decisions |
| `research-project/ARCHITECTURE.md` | Architecture decision records |
| `research-project/PITFALLS.md` | Known risks and anti-patterns |
| `codebase/conventions.md` | Coding conventions and patterns |
| `DEBUG.md` | Structured debugging sessions |
| `UAT.md` | User acceptance testing checklists |

These templates enforce structured thinking even when you're not using GSD's AI agents.

---

## 4. Obsidian-Specific Enhancements

### 4a. Add Obsidian Frontmatter to GSD Outputs

GSD's markdown files don't include YAML frontmatter by default. You could add a post-processing step or modify the templates to include Obsidian-friendly metadata:

```yaml
---
tags: [gsd, project, phase-1]
project: your-project-name
type: plan
phase: 1
status: in-progress
created: 2026-02-25
---
```

This enables:
- **Dataview queries** across all your GSD projects
- **Tag-based navigation** in graph view
- **Status dashboards** using Dataview or Database Folder plugins

### 4b. Dataview Dashboard for GSD Projects

With frontmatter in place, create a dashboard note in your vault:

````markdown
# GSD Project Dashboard

## Active Projects

```dataview
TABLE status, phase, file.mtime as "Last Updated"
FROM "GSD-Projects"
WHERE type = "state"
SORT file.mtime DESC
```

## Recent Plans

```dataview
TABLE project, phase, status
FROM "GSD-Projects"
WHERE type = "plan"
SORT file.ctime DESC
LIMIT 10
```

## Open Requirements

```dataview
TABLE project, status
FROM "GSD-Projects"
WHERE type = "requirements" AND contains(status, "Pending")
```
````

### 4c. Graph View Integration

GSD files naturally cross-reference each other (PROJECT.md references REQUIREMENTS.md, ROADMAP.md references phases, etc.). Converting these to `[[wiki-links]]` would enable Obsidian's graph view to visualize project structure:

```
PROJECT.md → [[REQUIREMENTS]] → [[ROADMAP]]
                                    ↓
                              [[Phase 1 Plan]]
                                    ↓
                            [[Phase 1 Summary]]
```

### 4d. Canvas View for GSD Workflows

Use Obsidian Canvas to create visual workflow boards:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ discuss-phase│ →  │  plan-phase │ →  │execute-phase│
│   CONTEXT.md │    │  PLAN.md    │    │ SUMMARY.md  │
└─────────────┘    └─────────────┘    └─────────────┘
                                             ↓
                                      ┌─────────────┐
                                      │ verify-work │
                                      │VERIFICATION │
                                      └─────────────┘
```

Drag your actual `.planning/` files onto a canvas for each project.

---

## 5. Vault Folder Structure Recommendation

Here's a recommended structure for incorporating GSD into vault-Hearst:

```
vault-Hearst/
├── GSD-Projects/
│   ├── _Dashboard.md              # Dataview dashboard (see 4b above)
│   ├── _GSD-Workflow-Canvas.canvas # Visual workflow reference
│   ├── project-alpha/
│   │   ├── PROJECT.md
│   │   ├── REQUIREMENTS.md
│   │   ├── ROADMAP.md
│   │   ├── STATE.md
│   │   ├── research/
│   │   └── phases/
│   └── project-beta/
│       └── ...
├── GSD-Reference/
│   ├── Commands.md                # Quick reference of all /gsd: commands
│   ├── Agent-Reference.md         # What each agent does
│   ├── Model-Profiles.md          # Quality/balanced/budget comparison
│   └── Workflow-Guide.md          # Step-by-step usage guide
├── Templates/
│   └── GSD/
│       ├── project.md
│       ├── requirements.md
│       ├── roadmap.md
│       ├── state.md
│       └── ...
└── ... (rest of your vault)
```

---

## 6. Google Drive Considerations

Since your vault-Hearst is on Google Drive:

1. **Sync conflicts**: Google Drive can create conflict copies with markdown files. Use Obsidian's built-in file recovery and avoid editing the same file on multiple devices simultaneously.

2. **`.planning/` in `.gitignore`**: If you want planning artifacts to live only in Obsidian (not in git), set `planning.commit_docs: false` in GSD's config and sync `.planning/` to your vault instead.

3. **Offline access**: Mark your `GSD-Projects/` folder for offline access in Google Drive so you can reference project state without internet.

4. **Path format**: Google Drive paths typically follow:
   ```
   ~/Google Drive/My Drive/vault-Hearst/
   ```
   or if using Google Drive for Desktop:
   ```
   /Volumes/GoogleDrive/My Drive/vault-Hearst/   # macOS
   G:/My Drive/vault-Hearst/                      # Windows
   ```

---

## 7. Quick Start Checklist

- [ ] **Install GSD** — `npx get-shit-done-cc@latest` (choose Claude Code or your preferred runtime)
- [ ] **Create `GSD-Projects/` folder** in vault-Hearst
- [ ] **Create `GSD-Reference/` folder** with command cheat sheets
- [ ] **Import templates** from `get-shit-done/templates/` into `Templates/GSD/`
- [ ] **Set up sync method** (symlink, rsync, or git — see Section 2)
- [ ] **Try your first project** — run `/gsd:new-project` in a coding session
- [ ] **Review outputs in Obsidian** — browse the `.planning/` artifacts in your vault
- [ ] **Build a dashboard** — add Dataview queries for cross-project visibility
- [ ] **Optional**: Install Obsidian Git plugin for version-controlled planning artifacts
- [ ] **Optional**: Add YAML frontmatter to templates for Dataview integration

---

## 8. Skills You'll Build

By integrating GSD into your workflow, you develop these transferable skills:

| Skill | How GSD Builds It |
|-------|--------------------|
| **Context engineering** | Learn to structure information so AI produces better output |
| **Spec-driven development** | Requirements → Roadmap → Plans → Execution → Verification |
| **Multi-agent orchestration** | Understand how to coordinate specialized AI agents |
| **Goal-backward planning** | Start from desired outcomes, work backward to tasks |
| **Atomic commit discipline** | One task = one commit = clean git history |
| **Project state management** | Living documents that evolve with the project |
| **AI-assisted debugging** | Systematic, scientific approach to bug investigation |
| **Research synthesis** | Parallel research → synthesized findings → informed decisions |

These patterns work whether you're using AI tools or managing projects manually. The Obsidian vault becomes your **personal knowledge management system** for these practices.

---

## 9. Next Steps

1. **Fork customization**: This repo is your fork — you can modify templates, add Obsidian frontmatter directly to the template files, or create new commands tailored to your workflow.

2. **Custom agent**: Consider creating a `gsd-obsidian-sync` agent that automatically formats outputs with wiki-links and frontmatter.

3. **Hearst-specific templates**: Adapt the generic templates with Hearst-specific categories, naming conventions, and project structures.

4. **Obsidian plugin opportunity**: A community Obsidian plugin that renders GSD state/progress natively would be valuable — your fork could be the foundation.
