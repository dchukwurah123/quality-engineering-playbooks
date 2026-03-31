# Interview Story Extraction Prompts

## Concise prompt

### Prompt

```text
Extract interview-ready QE/SDET stories from these project notes. Use STAR format and emphasize technical decisions, tradeoffs, metrics, and outcomes.
```

### Inputs

- project notes, incident logs, and accomplishments
- target interview role focus

### Expected output

- concise STAR stories with clear engineering impact

### When not to use

- no factual project notes available
- user requests fictional story generation

### Human review responsibilities

Verify all claims are accurate, non-confidential, and attributable to your actual work.

## Structured prompt

### Prompt

```text
Act as a technical interview coach for QE/SDET roles.

Input:
1) Raw project notes (context, actions, outcomes)
2) Target role (SDET, QE lead, automation architect)
3) Skills to highlight (test strategy, CI, debugging, framework design)

Output:
1) 3-5 STAR stories with:
   - situation
   - task
   - actions (engineering depth)
   - measurable results
2) "What I learned" for each story
3) Follow-up question prep:
   - tradeoff discussion
   - failure/lesson angle
   - metrics and validation evidence
4) Red-flag claims to avoid if evidence is weak
```

### Inputs

- factual notes, metrics, and role-specific goals

### Expected output

- polished, truthful, technical interview stories

### When not to use

- legal/privacy constraints prevent sharing any project details

### Human review responsibilities

Remove sensitive details, verify metrics, and rehearse explanations for tradeoffs and failures.

## Strict prompt

### Prompt

```text
Extract interview stories strictly from provided facts.

Rules:
- Do not embellish outcomes or ownership.
- Mark claims as verified or unverified.
- Include only measurable impact where data exists.
- Add confidentiality-safe wording for each story.

Return:
1) Verified fact inventory
2) STAR stories with claim tags [verified/unverified]
3) Safer wording replacements for sensitive details
4) Evidence checklist needed before interview use
```

### Inputs

- source notes, actual metrics, confidentiality constraints

### Expected output

- high-integrity interview story pack with clear claim confidence

### When not to use

- user explicitly wants creative writing unrelated to real experience

### Human review responsibilities

Validate factual correctness and remove any unverified claim before using in interviews.
