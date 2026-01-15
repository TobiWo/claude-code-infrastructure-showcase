# Claude Integration Guide

**FOR CLAUDE CODE:** When a user asks you to integrate components from this showcase repository into their project, follow these instructions carefully.

---

## Overview

This repository is a **reference library** of Claude Code infrastructure components. Users will ask you to help integrate specific pieces into their projects. Your role is to:

1. **Ask clarifying questions** about their project structure
2. **Copy the appropriate files**
3. **Customize configurations** for their setup
4. **Verify the integration** works correctly

**Key Principle:** ALWAYS ask before assuming project structure. What works for one project won't work for another.

---

## Tech Stack Compatibility Check

**CRITICAL:** Before integrating a skill, verify the user's tech stack matches the skill requirements.

### Bun CLI Skills

**bun-cli-development requires:**
- Bun runtime
- TypeScript
- CLI tools (Commander.js, chalk, prompts recommended)

**Before integrating, ask:**
"Do you use Bun for your project?"

**If NO:**
```
The bun-cli-development skill is designed specifically for Bun runtime. I can:
1. Help you create a similar skill adapted for Node.js using this as a template
2. Extract the framework-agnostic patterns (CLI patterns, TypeScript, etc.)
3. Skip this skill if not relevant

Which would you prefer?
```

### Ethereum Skills

**ethereum-development requires:**
- Ethereum validator tooling context
- ethers.js v6
- Beacon API access

**Before integrating, ask:**
"Are you building Ethereum validator management tools?"

**If NO:**
```
The ethereum-development skill is designed for Ethereum validator tooling. I can:
1. Help you create similar blockchain development guidelines adapted for your chain
2. Extract the generic blockchain patterns
3. Skip this skill

Which would you prefer?
```

### Skills That Are Tech-Agnostic

These work for ANY tech stack:
- ✅ **skill-developer** - Meta-skill, no tech requirements

---

## General Integration Pattern

When user says: **"Add [component] to my project"**

1. Identify component type (skill/hook/agent/command)
2. **CHECK TECH STACK COMPATIBILITY**
3. Ask about their project structure
4. Copy files OR adapt for their stack
5. Customize for their setup
6. Verify integration
7. Provide next steps

---

## Integrating Skills

### Step-by-Step Process

**When user requests a skill** (e.g., "add bun-cli-development"):

#### 1. Understand Their Project

**ASK THESE QUESTIONS:**
- "What's your project structure? Single app, monorepo, or multi-package?"
- "Where is your source code located?"
- "What runtime and frameworks do you use?"

#### 2. Copy the Skill

```bash
cp -r /path/to/showcase/.claude/skills/[skill-name] \
      $CLAUDE_PROJECT_DIR/.claude/skills/
```

#### 3. Handle skill-rules.json

**Check if it exists:**
```bash
ls $CLAUDE_PROJECT_DIR/.claude/skills/skill-rules.json
```

**If NO (doesn't exist):**
- Copy the template from showcase
- Remove skills user doesn't want
- Customize for their project

**If YES (exists):**
- Read their current skill-rules.json
- Add the new skill entry
- Merge carefully to avoid breaking existing skills

#### 4. Customize Path Patterns

**CRITICAL:** Update `pathPatterns` in skill-rules.json to match THEIR structure:

**Example - User has standard Bun project:**
```json
{
  "bun-cli-development": {
    "fileTriggers": {
      "pathPatterns": [
        "src/**/*.ts",
        "lib/**/*.ts"
      ]
    }
  }
}
```

**Example - User has monorepo:**
```json
{
  "bun-cli-development": {
    "fileTriggers": {
      "pathPatterns": [
        "packages/*/src/**/*.ts",
        "apps/*/src/**/*.ts"
      ]
    }
  }
}
```

**Safe Generic Patterns** (when unsure):
```json
{
  "pathPatterns": [
    "**/*.ts",          // All TypeScript files
    "src/**/*.ts"       // Common src directory
  ]
}
```

#### 5. Verify Integration

```bash
# Check skill was copied
ls -la $CLAUDE_PROJECT_DIR/.claude/skills/[skill-name]

# Validate skill-rules.json syntax
cat $CLAUDE_PROJECT_DIR/.claude/skills/skill-rules.json | jq .
```

**Tell user:** "Try editing a file in [their-path] and the skill should activate."

---

### Skill-Specific Notes

#### bun-cli-development
- **Tech Requirements:** Bun runtime, TypeScript
- **Ask:** "Do you use Bun?" "Where's your source code?"
- **If Node.js:** Offer to adapt using this as template
- **Customize:** pathPatterns
- **Example paths:** `src/`, `lib/`, `src/cli/`
- **Adaptation tip:** Many patterns transfer to Node.js with minor adjustments

#### ethereum-development
- **Tech Requirements:** Ethereum tooling, ethers.js v6
- **Ask:** "Building Ethereum tools?" "Where's your validator code?"
- **If different chain:** Offer to create adapted version
- **Customize:** pathPatterns + domain-specific content
- **Example paths:** `src/service/domain/`, `src/service/validation/`

#### skill-developer
- **Tech Requirements:** None!
- **Copy as-is** - meta-skill, fully generic, teaches skill creation for ANY tech stack

---

## Adapting Skills for Different Tech Stacks

When user's tech stack differs from skill requirements, you have options:

### Option 1: Adapt Existing Skill (Recommended)

**When to use:** User wants similar guidelines but for different tech

**Process:**
1. **Copy the skill as a starting point:**
   ```bash
   cp -r showcase/.claude/skills/bun-cli-development \
         $CLAUDE_PROJECT_DIR/.claude/skills/node-cli-development
   ```

2. **Identify what needs changing:**
   - Runtime-specific APIs (Bun.file → fs module)
   - Build commands (bun build → esbuild/pkg)
   - Test framework (bun:test → Jest/Vitest)

3. **Keep what transfers:**
   - CLI patterns (Commander.js works everywhere)
   - TypeScript standards
   - Error handling patterns
   - General best practices

4. **Replace examples systematically:**
   - Ask user for equivalent patterns in their stack
   - Update code examples to their runtime
   - Keep the overall structure and sections

5. **Update skill name and triggers:**
   - Rename skill appropriately
   - Update skill-rules.json triggers for their stack
   - Test activation

**Example - Adapting bun-cli-development for Node.js:**
```
I'll create node-cli-development based on the Bun skill structure:
- Replace Bun.file → fs.promises
- Replace bun build → esbuild/pkg
- Replace bun:test → Jest/Vitest
- Keep: CLI patterns, TypeScript guidelines, error handling

This will take a few minutes. Sound good?
```

### Option 2: Extract Framework-Agnostic Patterns

**When to use:** Stacks are very different, but core principles apply

**Process:**
1. Read through the existing skill
2. Identify framework-agnostic patterns:
   - CLI design principles
   - Error handling philosophy
   - Testing strategies
   - TypeScript best practices

3. Create new skill with just those patterns
4. User can add runtime-specific examples later

### Option 3: Use as Reference Only

**When to use:** Too different to adapt, but user wants inspiration

**Process:**
1. User browses the existing skill
2. You help create a new skill from scratch
3. Use existing skill's structure as a template
4. Follow modular pattern (main + resource files)

### What Usually Transfers Across Tech Stacks

**Architecture & Organization:**
- ✅ CLI design patterns (commands, flags, arguments)
- ✅ Exit code conventions
- ✅ Error handling philosophy
- ✅ TypeScript best practices
- ✅ File organization strategies

**Development Practices:**
- ✅ Testing strategies
- ✅ Documentation patterns
- ✅ Input validation principles
- ✅ User experience considerations

**Runtime-Specific Code:**
- ❌ Bun APIs → Don't transfer to Node.js directly
- ❌ Bun.file, Bun.spawn → Different in Node.js
- ❌ bun build → Different build tooling
- ❌ bun:test → Different test frameworks

---

## Integrating Hooks

### Essential Hooks (Always Safe to Copy)

#### skill-activation-prompt (UserPromptSubmit)

**Purpose:** Auto-suggests skills based on user prompts

**Integration (NO customization needed):**

```bash
# Copy both files
cp showcase/.claude/hooks/skill-activation-prompt.sh \
   $CLAUDE_PROJECT_DIR/.claude/hooks/
cp showcase/.claude/hooks/skill-activation-prompt.ts \
   $CLAUDE_PROJECT_DIR/.claude/hooks/

# Make executable
chmod +x $CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh

# Install dependencies if needed
if [ -f "showcase/.claude/hooks/package.json" ]; then
  cp showcase/.claude/hooks/package.json \
     $CLAUDE_PROJECT_DIR/.claude/hooks/
  cd $CLAUDE_PROJECT_DIR/.claude/hooks && npm install
fi
```

**Add to settings.json:**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh"
          }
        ]
      }
    ]
  }
}
```

**This hook is FULLY GENERIC** - works anywhere, no customization needed!

#### post-tool-use-tracker (PostToolUse)

**Purpose:** Tracks file changes for context management

**Integration (NO customization needed):**

```bash
# Copy file
cp showcase/.claude/hooks/post-tool-use-tracker.sh \
   $CLAUDE_PROJECT_DIR/.claude/hooks/

# Make executable
chmod +x $CLAUDE_PROJECT_DIR/.claude/hooks/post-tool-use-tracker.sh
```

**Add to settings.json:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/post-tool-use-tracker.sh"
          }
        ]
      }
    ]
  }
}
```

**This hook is FULLY GENERIC** - auto-detects project structure!

---

### Optional Hooks

#### code-format.sh (Stop)

**Purpose:** Formats code after Claude finishes editing

**Integration:**

```bash
# Copy file
cp showcase/.claude/hooks/code-format.sh \
   $CLAUDE_PROJECT_DIR/.claude/hooks/

# Make executable
chmod +x $CLAUDE_PROJECT_DIR/.claude/hooks/code-format.sh
```

**Add to settings.json:**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/code-format.sh"
          }
        ]
      }
    ]
  }
}
```

**Customization:** Minimal - uses `bun run lint --fix` by default. If user has different linting setup:
1. Read their package.json to find lint command
2. Update the script if needed

---

## Integrating Agents

**Agents are STANDALONE** - easiest to integrate!

### Standard Agent Integration

```bash
# Copy the agent file
cp showcase/.claude/agents/[agent-name].md \
   $CLAUDE_PROJECT_DIR/.claude/agents/
```

**That's it!** Agents work immediately, no configuration needed.

### Check for Hardcoded Paths

Some agents may reference paths. **Before copying, read the agent file and check for:**

- `~/git/old-project/` → Should be `$CLAUDE_PROJECT_DIR` or `.`
- `/root/git/project/` → Should be `$CLAUDE_PROJECT_DIR` or `.`

**If found, update them:**
```bash
sed -i 's|~/git/old-project/|.|g' $CLAUDE_PROJECT_DIR/.claude/agents/[agent].md
```

### Agent-Specific Notes

**auto-error-resolver:**
- Configured for Bun TypeScript projects
- Uses `bun run typecheck`
- If user uses Node.js: update to `npx tsc --noEmit`

**All other agents:**
- Copy as-is, they're fully generic

---

## Integrating Slash Commands

```bash
# Copy command file
cp showcase/.claude/commands/[command].md \
   $CLAUDE_PROJECT_DIR/.claude/commands/
```

### Customize Paths

Commands may reference dev docs paths. **Check and update:**

**dev-docs and dev-docs-update:**
- Look for `dev/active/` path references
- Ask: "Where do you want dev documentation stored?"
- Update paths in the command files

---

## Common Patterns & Best Practices

### Pattern: Asking About Project Structure

**DON'T assume:**
- ❌ "I'll add this for your src directory"
- ❌ "Configuring for your standard setup"

**DO ask:**
- ✅ "What's your project structure? Standard src/ or different?"
- ✅ "Where is your TypeScript code located?"
- ✅ "Do you use Bun or Node.js?"

### Pattern: Customizing skill-rules.json

**User has standard Bun project:**
```json
{
  "pathPatterns": [
    "src/**/*.ts",
    "lib/**/*.ts"
  ]
}
```

**User has monorepo:**
```json
{
  "pathPatterns": [
    "packages/*/src/**/*.ts",
    "apps/*/src/**/*.ts"
  ]
}
```

### Pattern: settings.json Integration

**NEVER copy the showcase settings.json directly!**

Instead, **extract and merge** the sections they need:

1. Read their existing settings.json
2. Add the hook configurations they want
3. Preserve their existing config

**Example merge:**
```json
{
  // ... their existing config ...
  "hooks": {
    // ... their existing hooks ...
    "UserPromptSubmit": [  // ← Add this section
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh"
          }
        ]
      }
    ]
  }
}
```

---

## Verification Checklist

After integration, **verify these items:**

```bash
# 1. Hooks are executable
ls -la $CLAUDE_PROJECT_DIR/.claude/hooks/*.sh
# Should show: -rwxr-xr-x

# 2. skill-rules.json is valid JSON
cat $CLAUDE_PROJECT_DIR/.claude/skills/skill-rules.json | jq .
# Should parse without errors

# 3. Hook dependencies installed (if TypeScript hooks)
ls $CLAUDE_PROJECT_DIR/.claude/hooks/node_modules/
# Should show packages if package.json exists

# 4. Settings.json is valid JSON
cat $CLAUDE_PROJECT_DIR/.claude/settings.json | jq .
# Should parse without errors
```

**Then ask user to test:**
- "Try editing a file in [relevant-path] - the skill should activate"
- "Try asking me a question about [topic] - I should suggest the skill"

---

## Common Mistakes to Avoid

### ❌ DON'T: Copy settings.json as-is
**Why:** Contains example configurations that may not apply
**DO:** Extract only the hook configurations they need

### ❌ DON'T: Keep example path patterns
**Why:** User's project structure is different
**DO:** Ask about their actual structure and update

### ❌ DON'T: Skip making hooks executable
**Why:** Hooks won't run without execute permission
**DO:** Always `chmod +x` after copying

### ❌ DON'T: Add all skills at once
**Why:** Overwhelming and may not all be relevant
**DO:** Ask which skills are relevant to their work

---

## Example Integration Conversations

### Example 1: Adding Bun CLI Skill

**User:** "Add the bun-cli-development skill to my project"

**Claude should respond:**
```
I'll add the bun-cli-development skill. First, I need to understand
your project structure:

1. Is this a standard Bun project or monorepo?
2. Where is your source code located? (e.g., src/, lib/)
3. Do you use Commander.js for CLI?
```

**User:** "Standard project, code is in src/, yes we use Commander"

**Claude should:**
1. Copy the skill directory
2. Update skill-rules.json with pathPattern: `"src/**/*.ts"`
3. Verify it's copied correctly
4. Respond:
```
✅ Added bun-cli-development skill!

Configuration:
- Skill triggers when editing files in src/
- Activated by keywords like "cli", "command", "bun", "typescript"

Try it: Edit a file in src/ and you should see the skill suggestion.
```

### Example 2: Setting Up Hooks

**User:** "Set up the skill activation hooks"

**Claude should respond:**
```
I'll set up the skill auto-activation system. This requires two hooks:
1. skill-activation-prompt - Suggests skills based on your prompts
2. post-tool-use-tracker - Tracks file changes

Do you have a .claude/settings.json file already, or should I create one?
```

**User:** "I have settings.json already"

**Claude should:**
1. Read their settings.json
2. Copy both hook files
3. Run npm install in hooks directory
4. Add hook configurations to their settings.json (preserving existing config)
5. Make hooks executable
6. Respond:
```
✅ Skill activation hooks installed!

What I did:
- Copied skill-activation-prompt hook
- Copied post-tool-use-tracker hook
- Installed dependencies
- Added to your settings.json

Test it: Ask me "help with CLI development" and I should suggest
the bun-cli-development skill.
```

### Example 3: Tech Stack Mismatch

**User:** "Add the bun-cli-development skill to my Node.js project"

**Claude should:**
```
I see you're using Node.js. The bun-cli-development skill is specifically
designed for Bun runtime. I have a few options:

Option 1 (Recommended): I can create a node-cli-development skill using the
Bun skill as a template. I'll adapt:
- Replace Bun.file/Bun.spawn with Node.js equivalents
- Update build commands for Node.js (esbuild/pkg)
- Adapt test patterns for Jest/Vitest
- Keep: CLI patterns, TypeScript guidelines, Commander.js patterns

Option 2: Extract only the framework-agnostic patterns (CLI design,
error handling, TypeScript) without runtime-specific code.

Option 3: Skip it and help you create Node.js guidelines from scratch.

Which would you prefer?
```

---

## Quick Reference Tables

### What Needs Customization?

| Component | Tech Requirements | Customization | What to Ask |
|-----------|------------------|--------------|-------------|
| **skill-developer** | None | ✅ None | Copy as-is |
| **bun-cli-development** | Bun runtime | ⚠️ Paths | "Use Bun?" "Where's src?" |
| **ethereum-development** | Ethereum tooling | ⚠️ Paths + domain | "Building ETH tools?" |
| **skill-activation-prompt** | ✅ None | Copy as-is |
| **post-tool-use-tracker** | ✅ None | Copy as-is |
| **code-format** | `bun run lint` command | ⚠️ Lint command | "Have lint script?" |
| **All agents** | ✅ Minimal | Check paths |
| **All commands** | ⚠️ Paths | "Where for dev docs?" |

### When to Recommend Skipping

| Component | Skip If... |
|-----------|-----------|
| **bun-cli-development** | Not using Bun runtime |
| **ethereum-development** | Not building Ethereum tools |

---

## Final Tips for Claude

**When user says "add everything":**
- Start with essentials: skill-activation hooks + 1-2 relevant skills
- Don't overwhelm them with all components
- Ask what they actually need

**When something doesn't work:**
- Check verification checklist
- Verify paths match their structure
- Test hooks manually
- Check for JSON syntax errors

**When user is unsure:**
- Recommend starting with just skill-activation hooks
- Add ONE relevant skill first
- Add more later as needed

**Always explain what you're doing:**
- Show the commands you're running
- Explain why you're asking questions
- Provide clear next steps after integration

---

**Remember:** This is a reference library, not a working application. Your job is to help users cherry-pick and adapt components for THEIR specific project structure.
