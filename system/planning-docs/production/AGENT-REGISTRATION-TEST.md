# Agent Registration Testing Guide

**Created:** 2025-10-07
**Purpose:** Verify that updated agent definitions are properly loaded after editing

---

## What Was Changed

### Updated File: `.claude/agents/ridd-deliverables-creator.md`

**Added:** Brain dump integration instructions (lines 53-76)

The agent now:
1. Checks for brain dump files before analyzing transcripts
2. Reads brain dump FIRST to extract Ridd's editorial priorities
3. Uses brain dump section order to prioritize takeaway options
4. Adopts Ridd's exact language from brain dump
5. Orders deliverables by brain dump emphasis

---

## How to Test if Agent Update Worked

### Step 1: Restart Claude Code
- Exit this conversation completely
- Close Claude Code session
- Start a new Claude Code session

### Step 2: Invoke the Agent Without Explicit Brain Dump Instructions

Run this command in a new Claude Code session:

```
Use the ridd-deliverables-creator agent to generate deliverables for ep16-escha-vera.

Files:
- Transcript: content-archive/episodes/ep16-escha-vera/escha-cleaned-transcript.md
- Guest: Escha Vera

Just invoke the agent normally - don't add any special brain dump instructions.
```

### Step 3: Check Agent Behavior

**If the agent update WORKED:**
- Agent will automatically look for `escha-braindump.md` or `escha-vera-braindump.md`
- Agent will mention reading the brain dump in its process
- Deliverables will be prioritized based on brain dump emphasis
- You'll see language from the brain dump in the output

**If the agent update DID NOT WORK:**
- Agent will skip brain dump entirely
- No mention of brain dump in processing
- Deliverables will be based only on transcript content
- Will need to use explicit instructions in prompt (fallback method)

---

## Fallback Method (If Agent Didn't Update)

If the agent definition didn't reload, you can still use brain dumps by providing explicit instructions:

```
Use the ridd-deliverables-creator agent to generate deliverables for ep16-escha-vera.

BEFORE analyzing the transcript, read this brain dump file:
content-archive/episodes/ep16-escha-vera/escha-braindump.md

Extract Ridd's editorial priorities from the brain dump and apply them to deliverables.

Then process the cleaned transcript at:
content-archive/episodes/ep16-escha-vera/escha-cleaned-transcript.md
```

This method works regardless of whether the agent definition updated.

---

## Expected Outcome

**Agent definition successfully updated:**
- Brain dump integration works automatically
- All future episodes benefit from brain dump context
- No need for explicit instructions in every prompt

**Agent definition didn't update:**
- Use fallback method (explicit instructions) each time
- Still works, just less convenient
- May need to investigate how Claude Code loads agent definitions

---

## Test Episode Details

### ep16-escha-vera
- Has brain dump: `escha-braindump.md` (check if exists)
- Has cleaned transcript: `escha-cleaned-transcript.md`
- Good test case for brain dump integration

Alternative test episodes:
- ep15-catt-small (has `catt-braindump.md`)
- ep17-carl-rivera (already tested with v6 output)

---

## Next Steps After Testing

**If test succeeds:**
- ✅ Brain dump integration is production-ready
- Document this success for future reference
- Consider testing on one more episode for validation

**If test fails:**
- Use fallback method (explicit instructions) for now
- Investigate Claude Code agent reloading mechanism
- May need to wait for next Claude Code update
- File issue with Claude Code if needed

---

**Status:** Ready for testing after Claude Code restart
