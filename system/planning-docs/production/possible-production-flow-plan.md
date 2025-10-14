# Production Flow Plan: Automated Episode Processing

**Status:** Proposal for Ridd's review
**Created:** 2025-10-07
**Updated:** 2025-10-07 (Revised for Claude Code reality)
**Goal:** Minimal user interaction from raw files to ready-to-review deliverables

---

## ⚠️ Important Clarification: How Claude Code Agents Actually Work

**Key Reality Check:**
- Custom sub-agents are **one-shot execution only** - no back-and-forth conversations
- **Main Claude Code** handles orchestration, file operations, and interactive refinement
- Sub-agents are for **standardized, repeatable tasks** with clear inputs/outputs
- The "episode-processor" described below is actually **main Claude Code doing orchestration**

**What this means:**
- ✅ Main Claude Code detects files, converts them, launches sub-agents, organizes outputs
- ✅ Sub-agents (`transcript-cleaner`, `ridd-deliverables-creator`) do specialized work and return results
- ✅ Ridd has conversations with **main Claude Code** for refinement, not with sub-agents
- ❌ No separate "episode-processor agent" - that's just main Claude Code's orchestration logic

---

## Executive Summary

Create a fully automated pipeline where user drops two files (`raw-transcript.txt` + `braindump.txt`) into a folder, runs one command, and gets back cleaned transcripts + voice-matched newsletter deliverables with zero manual intervention.

**Key Innovation:** Two new specialized sub-agents (`transcript-cleaner` + `ridd-deliverables-creator`) combined with main Claude Code orchestration ensure consistent quality and eliminate manual steps.

**Not Using:** Agent SDK (adds unnecessary complexity for this use case)

---

## User Experience Flow

### What the User Does (3 steps)

1. **Create episode folder:** `NEW-EPISODES/ep18-firstname-lastname/`
2. **Drop two files:**
   - `raw-transcript.txt` (includes guest name, title, company in content)
   - `braindump.txt` (Ridd's editorial reflections)
3. **Run one command:** `"Process ep18"`

### What the System Does (Fully Automated)

```
Episode Processing Pipeline
├─ Main Claude Code (Orchestration)
│  ├─ Detect NEW-EPISODES/ep18-firstname-lastname/
│  ├─ Extract episode number: 18
│  ├─ Extract guest name: Firstname Lastname (from folder)
│  ├─ Convert .txt → .md
│  └─ Rename: firstname-lastname-raw-transcript.md, firstname-lastname-braindump.md
│
├─ Launch: transcript-cleaner sub-agent
│  ├─ Apply 10-step cleaning process
│  ├─ Remove pre/post conversation fluff
│  ├─ Standardize speaker labels (Ridd vs Guest Name)
│  ├─ Clean filler words, preserve authentic voice
│  ├─ Add topic headers after --- sections
│  ├─ Extract metadata (name, title, company, topics)
│  └─ Return: cleaned transcript + metadata JSON
│
├─ Launch: ridd-deliverables-creator sub-agent
│  ├─ Read cleaned transcript
│  ├─ Read braindump for editorial context
│  ├─ Apply voice patterns from system/voice-patterns/
│  ├─ Generate: titles, hook, highlights, takeaways
│  └─ Return: deliverables-v1.md
│
└─ Main Claude Code (File Organization)
   ├─ Move all files to content-archive/episodes/ep18-firstname-lastname/
   ├─ Clean up NEW-EPISODES/ folder
   └─ Report completion with file paths
```

**Total user time:** ~30 seconds
**System time:** ~3-5 minutes (depending on transcript length)

---

## How Refinement/Iteration Actually Works

### Initial Generation
```
Ridd: "Process ep18"

Main Claude Code:
1. Converts files (.txt → .md, renames)
2. Launches transcript-cleaner sub-agent → gets cleaned transcript + metadata
3. Launches ridd-deliverables-creator sub-agent → gets deliverables-v1.md
4. Moves files to content-archive/
5. Reports: "Ready for review at [path]"
```

### Interactive Refinement (with Main Claude Code)
```
Ridd: "Make the hook more fear-based and shorten highlight #3"

Main Claude Code:
1. Reads deliverables-v1.md
2. Understands the feedback
3. Re-launches ridd-deliverables-creator sub-agent with:
   • Original cleaned transcript
   • Original braindump
   • Guest metadata from earlier
   • NEW directive: "Make hook more fear-based, shorten highlight #3"
4. Sub-agent returns deliverables-v2.md
5. Reports: "Updated version saved as v2"
```

**Key insight:** Ridd talks to **main Claude Code**, which re-invokes sub-agents with updated instructions. Sub-agents never have conversations - they just execute and return results.

---

## Directory Structure

### Before Processing
```
NEW-EPISODES/
└── ep18-firstname-lastname/
    ├── raw-transcript.txt        # User drops
    └── braindump.txt             # User drops
```

### After Processing
```
content-archive/episodes/ep18-firstname-lastname/
├── firstname-lastname-raw-transcript.md       # Converted original
├── firstname-lastname-cleaned-transcript.md   # Cleaning agent output
├── firstname-lastname-braindump.md            # Converted braindump
└── firstname-lastname-deliverables-v1.md      # Newsletter content

NEW-EPISODES/                                   # Cleaned up (empty)
```

### Naming Convention
- Episode folder: `ep[NUMBER]-[firstname-lastname]/`
- Files: `[firstname-lastname]-[type].md`
- Deliverables versions: `-v1.md`, `-v2.md`, `-v3.md` (auto-increment)

---

## Agent Architecture (Reality-Based)

### What Actually Exists:

**1. Main Claude Code Instance**
- **Role:** Orchestrator, file operations, user interaction
- **Does:**
  - Detects new episode folders
  - Converts and renames files
  - Launches sub-agents with proper inputs
  - Handles user questions and refinement requests
  - Organizes final outputs
  - Reports progress and errors

**2. `transcript-cleaner` Sub-Agent (NEW)**
- **Location:** `system/.claude/agents/transcript-cleaner.md`
- **Type:** Specialized one-shot agent
- **Does:**
  - Receives: raw transcript path
  - Applies 10-step cleaning process (baked into agent definition)
  - Adds topic headers
  - Extracts metadata (name, title, company, topics)
  - Returns: cleaned transcript file + metadata JSON
  - **Does NOT:** Have conversations, ask questions, iterate

**Why it's a sub-agent:**
- Cleaning instructions need to be consistent every episode
- Instructions are complex (10 steps + topic header generation)
- Better as permanent agent definition than manual prompting each time

**3. `ridd-deliverables-creator` Sub-Agent (IMPLEMENTED)**
- **Location:** `.claude/agents/ridd-deliverables-creator.md`
- **Type:** Specialized one-shot agent
- **Does:**
  - Receives: cleaned transcript, braindump, guest metadata, optional refinement directives
  - **Reads brain dump FIRST** to extract editorial priorities
  - Reads voice patterns from system/voice-patterns/
  - Generates newsletter deliverables (titles, hook, highlights, takeaways)
  - Returns: deliverables markdown file
  - **Does NOT:** Have conversations, explore alternatives interactively

**Why it's a sub-agent:**
- Voice pattern application is complex and needs consistency
- Instructions are detailed (voice matching, editorial preferences)
- Can be tested and refined independently

**Brain dump integration (Updated 2025-10-07):**
- Agent now checks for brain dump files matching `[firstname]-braindump.md` or `[firstname-lastname]-braindump.md`
- Extracts Ridd's editorial priorities from brain dump section order (first section = top priority)
- Uses Ridd's exact language and framing from brain dump in deliverables
- Orders takeaway options by brain dump priority for better editorial alignment
- Tested and validated on ep17-carl-rivera (v6 with brain dump vs v5 without)

---

## Complete Agent Directory Structure

```
system/.claude/agents/

Production Sub-Agents (one-shot specialists):
├── transcript-cleaner.md             # NEW: Cleaning specialist
└── ridd-deliverables-creator.md      # EXISTS: Newsletter content creator

Research Sub-Agents (for improving voice patterns):
├── voice-pattern-analyst.md          # Analyze writing samples
├── editorial-analyst.md              # Extract editorial preferences
├── voice-pattern-synthesizer.md      # Create actionable templates
└── qa-voice-pattern-reviewer.md      # Validate analysis quality

Note: "episode-processor" is NOT a separate agent - it's main Claude Code doing orchestration
```

---

## Workflow Example: Processing Episode 18

### User Action
```bash
# 1. Create folder and drop files
NEW-EPISODES/ep18-sarah-chen/
├── raw-transcript.txt
└── braindump.txt

# 2. Open Claude Code and run
"Process ep18"
```

### System Output
```
🎬 Episode Processing Started: ep18-sarah-chen

📁 Step 1: File Detection (Main Claude Code)
   ✅ Found: NEW-EPISODES/ep18-sarah-chen/
   ✅ Files detected: raw-transcript.txt, braindump.txt
   ✅ Episode: 18
   ✅ Guest: Sarah Chen (from folder name)

🔄 Step 2: File Conversion (Main Claude Code)
   ✅ Converted: raw-transcript.txt → sarah-chen-raw-transcript.md
   ✅ Converted: braindump.txt → sarah-chen-braindump.md

🧹 Step 3: Transcript Cleaning (transcript-cleaner sub-agent)
   ⏳ Launching transcript-cleaner agent...
   ⏳ Applying 10-step cleaning process...
   ✅ Removed pre/post conversation (2 min saved)
   ✅ Standardized speaker labels: Ridd, Sarah Chen
   ✅ Added 18 topic headers for AI navigation
   ✅ Extracted metadata:
      • Name: Sarah Chen
      • Title: VP of Design
      • Company: Figma
      • Topics: Design systems, AI tools, Career growth
   ✅ Output: sarah-chen-cleaned-transcript.md

📝 Step 4: Deliverables Creation (ridd-deliverables-creator sub-agent)
   ⏳ Launching deliverables-creator agent...
   ⏳ Reading cleaned transcript (18 topic sections)
   ⏳ Reading braindump for editorial context
   ⏳ Applying voice patterns from system/voice-patterns/
   ⏳ Generating titles, hook, highlights, takeaways...
   ✅ Voice authenticity checks passed
   ✅ Output: sarah-chen-deliverables-v1.md

📦 Step 5: File Organization (Main Claude Code)
   ✅ Created: content-archive/episodes/ep18-sarah-chen/
   ✅ Moved all files to archive
   ✅ Cleaned NEW-EPISODES/ folder

🎉 Episode 18 Processing Complete!

📂 Review deliverables at:
   content-archive/episodes/ep18-sarah-chen/sarah-chen-deliverables-v1.md

📊 Processing Stats:
   • Transcript length: 14,500 words
   • Topic sections: 18
   • Processing time: 4m 23s
   • Deliverables: 5 titles, 1 hook, 5 highlights, 5 takeaways
```

### Refinement Example
```
Ridd: "The hook feels too generic. Make it more fear-based like the Catt Small episode"

Main Claude Code:
   ✅ Read deliverables-v1.md and ep15-catt-small example
   ✅ Identified fear hook pattern: "What do you do when..."
   ⏳ Re-launching deliverables-creator with updated directive...
   ✅ Generated deliverables-v2.md with fear-based hook

📂 Updated deliverable:
   content-archive/episodes/ep18-sarah-chen/sarah-chen-deliverables-v2.md

Compare:
   v1 hook: "Designers face new challenges in the AI era..."
   v2 hook: "What happens when AI makes everyone a 7/10 designer overnight?"
```

---

## Brain Dump Usage Strategy

The brain dump serves **two critical functions** in this pipeline:

### 1. Production Mode (Immediate) ✅ IMPLEMENTED

**For deliverables-creator agent (as of 2025-10-07):**

The agent now **automatically reads and applies brain dump context** when generating deliverables:

- **Context for emphasis:** What moments did Ridd find most interesting?
- **Editorial angles:** Which topics should be highlighted in deliverables?
- **Quote selection:** Which guest quotes resonated with Ridd?
- **Value prioritization:** What tactical insights matter most?

**How it works:**
1. Agent checks for brain dump file (`[firstname]-braindump.md` or `[firstname-lastname]-braindump.md`)
2. Reads brain dump BEFORE analyzing transcript
3. **Section order = priority ranking** - First section in brain dump = Top priority in deliverables
4. Adopts Ridd's exact language from brain dump (e.g., "hot paths", "7/10 designer")
5. Orders takeaway options to match brain dump emphasis

**Example from Carl Rivera brain dump:**
```markdown
### 🎙️ Design Is Severely Undervalued—But It's the Key Differentiator
[First section in brain dump]
```

Result: Deliverables lead with "Design is severely undervalued" as Option 1 takeaway, matching Ridd's #1 priority.

**Quality impact:**
- Tested on ep17-carl-rivera: v6 (with brain dump) vs v5 (without)
- v6 correctly prioritized "design undervalued" and "hot paths" matching brain dump emphasis
- v5 led with "7/10 designer" which was brain dump priority #2
- Brain dump integration ensures deliverables reflect Ridd's editorial priorities, not just transcript content

### 2. Research Mode (Periodic)
**For voice pattern refinement:**
- Analyze brain dumps with `editorial-analyst` agent quarterly
- Extract patterns in what Ridd finds compelling
- Update voice patterns when systematic preferences emerge
- Feed insights back into deliverables-creator instructions

---

## Metadata Flow Between Components

```json
{
  "episode_number": 18,
  "guest": {
    "full_name": "Sarah Chen",
    "title": "VP of Design",
    "company": "Figma",
    "first_name": "Sarah",
    "last_name": "Chen"
  },
  "transcript": {
    "raw_path": "content-archive/episodes/ep18-sarah-chen/sarah-chen-raw-transcript.md",
    "cleaned_path": "content-archive/episodes/ep18-sarah-chen/sarah-chen-cleaned-transcript.md",
    "word_count": 14500,
    "topic_sections": 18
  },
  "topics": [
    "Design systems at scale",
    "AI-assisted design workflows",
    "Career growth from IC to leadership",
    "Cross-functional influence"
  ],
  "key_quotes": [
    "The best design systems are invisible",
    "AI tools should amplify taste, not replace it"
  ],
  "processing": {
    "started": "2025-10-07T14:32:00Z",
    "completed": "2025-10-07T14:36:23Z",
    "duration_seconds": 263
  }
}
```

This metadata is:
1. Generated by `transcript-cleaner` sub-agent
2. Passed to main Claude Code
3. Provided to `ridd-deliverables-creator` sub-agent
4. Used to populate deliverables header
5. Stored for Obsidian linking (future)

---

## Version Control & Iterations

### Initial Deliverables
```
sarah-chen-deliverables-v1.md    # Auto-generated by system
```

### After Ridd's Feedback
User says: `"Update ep18 deliverables with these changes: [feedback]"`

Main Claude Code:
1. Reads existing v1 deliverables
2. Understands Ridd's feedback
3. Re-launches deliverables-creator sub-agent with:
   - Original inputs (transcript, braindump, metadata)
   - New directive (Ridd's feedback)
4. Sub-agent returns deliverables-v2.md
5. Reports completion

### Version History
```
ep18-sarah-chen/
├── sarah-chen-deliverables-v1.md    # Initial
├── sarah-chen-deliverables-v2.md    # After title feedback
├── sarah-chen-deliverables-v3.md    # After hook refinement
└── sarah-chen-deliverables-v4.md    # Final approved
```

**Versioning Rules:**
- Auto-increment on each regeneration (main Claude Code handles this)
- Keep all versions (for A/B comparison)
- User can specify: `"Use v2 as base for v5"` (skip intermediate)

---

## Quality Assurance Checkpoints

### Transcript Cleaner Output Validation
- [ ] All speaker labels standardized
- [ ] Topic headers present (minimum 10 for typical episode)
- [ ] Headers follow format: `### [Brief descriptive sentence]`
- [ ] Timestamps preserved
- [ ] Key quotes intact
- [ ] Metadata extracted (name, title, company)

### Deliverables Creator Output Validation
- [ ] 5 title options provided
- [ ] YouTube titles under 45 characters
- [ ] Hook paragraph 40-50 words
- [ ] 5 highlights, single-line each
- [ ] No parentheticals in highlights
- [ ] Ends with "a *lot* more"
- [ ] 5-6 key takeaways in bullet format (phase 1)
- [ ] Voice authenticity: 7+/10 target

### File Organization Validation
- [ ] All files in correct archive location
- [ ] Naming convention followed
- [ ] NEW-EPISODES folder cleaned
- [ ] No orphaned files

---

## Error Handling & Edge Cases

### Missing Guest Metadata
**Problem:** Transcript doesn't clearly state guest title/company
**Solution:** transcript-cleaner returns partial metadata, main Claude Code prompts user: `"Could not extract [title/company]. Please provide: [input]"`

### Malformed Transcript
**Problem:** Speaker labels inconsistent, timestamps missing
**Solution:** transcript-cleaner flags issues in return message, attempts best-effort cleaning, main Claude Code asks user for review

### Brain Dump Missing
**Problem:** User only provides transcript
**Solution:** Main Claude Code warns but continues, launches deliverables-creator without editorial context

### Duplicate Episode Numbers
**Problem:** ep18 folder already exists in archive
**Solution:** Main Claude Code prompts user: `"ep18 already exists. Overwrite or use ep18b?"`

### Sub-Agent Failures
**Problem:** Cleaner or creator sub-agent encounters error
**Solution:**
1. Sub-agent reports error in return message
2. Main Claude Code preserves original files
3. Main Claude Code reports specific error to user
4. Offers to retry with manual intervention

---

## Advantages of This System

### For User (Ridd/Kyle)
- **Minimal effort:** Drop files, run one command
- **Fast turnaround:** 3-5 minutes to deliverables draft
- **Consistent quality:** Same cleaning standards every time
- **Easy iteration:** Conversational refinement with main Claude Code
- **No context switching:** Stay in Claude Code + Obsidian
- **No complex setup:** Built-in agent system, no Agent SDK needed

### For System Quality
- **Repeatable process:** Same steps every episode
- **Version-controlled instructions:** Agent definitions in git
- **Testable:** Run on old episodes to validate improvements
- **Improvable:** Update agent definitions, measure quality change
- **Simple architecture:** Main orchestrator + 2 sub-agents
- **Metadata-rich:** Structured data for future features

### For Voice Matching
- **Consistent analysis:** Every transcript cleaned the same way
- **Editorial context preserved:** Brain dumps inform deliverables
- **Pattern application:** Voice patterns applied systematically
- **Feedback loop:** Ridd's edits inform pattern updates

### For Scalability
- **Batch operations possible:** "Process all episodes in NEW-EPISODES/"
- **Delegation-ready:** System clear enough for others to use
- **Archive-friendly:** All episodes in searchable, linkable format
- **Future-proof:** Can add Agent SDK later if needs emerge

---

## Implementation Phases

### Phase 1: Core Pipeline (Priority)
**Goal:** Get automated processing working end-to-end

1. **Create `transcript-cleaner` sub-agent**
   - Port cleaning instructions from prompt templates into agent definition
   - Add metadata extraction logic
   - Add topic header generation rules
   - Test on 3 past episodes (ep13, ep14, ep15)

2. **Update main Claude Code workflow**
   - Document "Process ep[XX]" command pattern
   - File detection and conversion logic (already works via built-in tools)
   - Sub-agent invocation sequence
   - File organization procedures
   - Error handling

3. **Enhance `ridd-deliverables-creator` sub-agent**
   - Accept metadata JSON input
   - Use brain dump for context prioritization
   - Add pre-output quality checklist
   - Maintain voice pattern adherence

4. **Test full pipeline**
   - Process ep16, ep17 from scratch
   - Compare output quality to existing v5-sonnet deliverables
   - Refine based on results

**Success Criteria:**
- User runs one command, gets deliverables in <5 minutes
- Quality matches manual process (7+/10 voice authenticity)
- No manual intervention needed for standard episodes
- Refinement workflow is intuitive and fast

### Phase 2: Quality Refinement
**Goal:** Improve output quality and consistency

5. **Analyze deliverables from Phase 1**
   - Compare new outputs to earlier v5-sonnet versions
   - Identify systematic quality gaps
   - Update voice pattern instructions

6. **Add validation checkpoints**
   - Build quality checks into sub-agent definitions
   - Report potential issues in agent output
   - Suggest improvements

7. **Implement feedback capture**
   - Track what Ridd changes between versions
   - Document edit patterns
   - Feed back into voice patterns

**Success Criteria:**
- 90%+ of deliverables need only minor edits
- Voice authenticity consistently 7+/10
- Processing errors <5% of episodes

### Phase 3: Advanced Features
**Goal:** Enhance workflow and enable research mode

8. **Obsidian integration**
   - Auto-generate topic indexes
   - Create episode cross-links
   - Build pattern library with examples

9. **Batch processing**
   - "Process all episodes in NEW-EPISODES/"
   - Progress reporting for multiple episodes

10. **Research mode enhancements**
    - Periodic voice pattern analysis workflow
    - Editorial preference extraction from feedback
    - Pattern synthesis updates

**Success Criteria:**
- Obsidian vault fully searchable and linked
- Can process 5+ episodes in one session
- Voice patterns updated quarterly based on feedback

---

## Why We're NOT Using Agent SDK

**Agent SDK would offer:**
- Custom tools/capabilities
- Persistent state between sessions
- Local service integrations
- More control over agent behavior

**Why we don't need it (yet):**
1. ✅ Built-in Claude Code agent system handles our use case
2. ✅ Workflow is standardized (process transcript → deliverables)
3. ✅ No need for complex custom tools
4. ✅ No need for persistent cross-session state
5. ✅ Simpler for Ridd to maintain
6. ✅ Less infrastructure on Ridd's machine

**When we MIGHT need it (future):**
- Automatic processing when files appear (watch folder)
- Integration with podcast hosting platform API
- Custom voice authenticity scoring tool
- Persistent cross-session memory of all episodes
- Background batch processing

**Decision:** Start simple. Can always add Agent SDK later if limitations emerge.

---

## Questions for Ridd

Before implementing this system, we need Ridd's input on:

### 1. Automation Level
- **Fully automated cleaning OK?** Or want manual review before deliverables?
- **Auto-increment versions OK?** Or prefer manual version naming?
- **Brain dump required?** Or optional (system warns but continues)?

### 2. Quality Standards
- **Current deliverables quality acceptable?** (v5-sonnet outputs from ep13, ep14)
- **Topic header quantity preference?** (How many sections per episode?)
- **Voice authenticity target?** (Still 7+/10 or higher bar?)

### 3. Workflow Preferences
- **Folder naming convention OK?** (`ep18-firstname-lastname`)
- **File naming convention OK?** (`firstname-lastname-type.md`)
- **NEW-EPISODES intake folder location OK?** (project root or elsewhere?)

### 4. Iteration Process
- **How does Ridd give feedback?** (Edit files directly, conversational requests, written notes?)
- **How many iteration rounds typical?** (Plan for v1→v2→v3→done?)
- **Should system track edit patterns?** (Learn from Ridd's changes over time?)

### 5. Future Vision
- **Obsidian integration important?** (Cross-linking, topic indexes, pattern library)
- **Batch processing needed?** (Process multiple episodes at once)
- **Delegation goal?** (Should others be able to run this pipeline?)

### 6. Research Mode Priority
- **How often refine voice patterns?** (After each episode, quarterly, annually?)
- **Brain dump analysis frequency?** (Ongoing or periodic review?)
- **Pattern synthesis updates?** (Continuous or milestone-based?)

---

## Next Steps

### Before Implementation
1. **Ridd reviews this document**
2. **Answer questions above**
3. **Approve/modify workflow**
4. **Prioritize phases** (all at once or incremental?)

### Implementation Sequence
1. Create `transcript-cleaner` sub-agent definition
2. Enhance `ridd-deliverables-creator` sub-agent
3. Document main Claude Code orchestration workflow
4. Test on ep13-andy-zhang (existing episode, has v5-sonnet output)
5. Compare output to existing deliverables
6. Refine based on quality comparison
7. Test on net-new episode (ep18+)
8. Validate full workflow including refinement
9. Document in QUICKSTART.md
10. Roll out for production use

### Success Metrics
- **User time:** <1 minute per episode (vs ~30+ minutes manual)
- **System time:** 3-5 minutes to deliverables
- **Quality:** 90%+ of deliverables need only minor edits
- **Consistency:** Same cleaning standards across all episodes
- **Satisfaction:** Ridd prefers this workflow to manual process
- **Refinement speed:** <2 minutes for iterative improvements

---

## Conclusion

This automated pipeline transforms episode processing from a multi-step manual workflow into a single-command operation. By using two specialized sub-agents (`transcript-cleaner` and `ridd-deliverables-creator`) orchestrated by main Claude Code, we ensure consistent quality while minimizing user effort.

**The key insight:** Claude Code's built-in agent system is sufficient for standardized tasks. We don't need the complexity of Agent SDK for this use case. Main Claude Code handles orchestration and user interaction; sub-agents handle specialized, repeatable tasks.

**The result:** Ridd drops two files, runs one command, and gets voice-matched newsletter deliverables in minutes—with easy conversational refinement afterward.

**The architecture:**
- **Main Claude Code:** Orchestration, file ops, user interaction, refinement conversations
- **transcript-cleaner sub-agent:** Consistent cleaning with baked-in instructions
- **ridd-deliverables-creator sub-agent:** Voice-matched content generation
- **Simple, maintainable, no unnecessary infrastructure**

---

**Document Status:** Awaiting Ridd's review and approval
**Last Updated:** 2025-10-07 (Revised for Claude Code reality)
**Author:** Claude Code (Sonnet 4.5) in collaboration with Kyle
