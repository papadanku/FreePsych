---
name: psy-0-notification-message-parent-tap-meeting
description: Generates a compact, ASCII-divider-delimited Team Approach Process (TAP) meeting notification message for parents and guardians (suitable for messaging portals or copy-paste alerts). Use when drafting a non-email TAP scheduling message using `_firstname` placeholders after a parent evaluation request.
---

# Parent TAP Meeting Notification Message

Draft a compact, divider-separated notification message acknowledging a parent/guardian's evaluation request and outlining next steps for scheduling a Team Approach Process (TAP) meeting.

## When to Use

- Sending a brief portal/messaging notification (rather than a standard email) after a parent/guardian's formal evaluation request.
- Generating a reusable TAP follow-up message that retains ASCII divider (`---`) separators and `_firstname` placeholder formatting.

## Workflow

1. Replace `[Parent/Guardian Name]`, `[Date]`, `[Time]`, and `_firstname` with supplied student details (or leave placeholders intact when generating a reusable template).
2. Keep the concern-request sentence (removing the `[OPTIONAL]` label) if parent input has not yet been gathered; remove the entire line otherwise.
3. Preserve the `---` section separators for message-platform formatting.

## Template

```text
Good morning, [Parent/Guardian Name],
---
We received your Parent Request on [Date] at [Time]. The SPED team would like to schedule a Team Approach Process (TAP) meeting within 10 school days.
---
[OPTIONAL] Please share your current concerns about _firstname by replying to this email or by calling us so we can invite the appropriate staff to the meeting.
---
The following will happen:
- A SPED team member will contact you to confirm the date and time of the TAP meeting.
- We will send home a Parent Input form in your child's backpack, either in a red folder or an orange envelope.
---
Thank you.
```

## Gotchas

- Preserve the standalone `---` lines between sections; they are intentional delimiters for messaging platforms.
- If the `[OPTIONAL]` line is removed, remove its redundant trailing `---` line so two dividers do not appear back-to-back.
- Remove the literal `[OPTIONAL]` tag if keeping the sentence.

## Validation

- [ ] No back-to-back `---` separator lines remain.
- [ ] `[OPTIONAL]` prefix is removed or the entire line is dropped.
- [ ] All placeholders are either filled from user input or left cleanly intact.
