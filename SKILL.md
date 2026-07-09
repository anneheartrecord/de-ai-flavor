---
name: de-ai-flavor
description: Rewrite Markdown / tweets / long-form posts to strip AI tone. Classifies the text first (opinion writing vs technical retelling) and applies the matching track — opinion pieces get rewritten toward a human voice, technical retellings toward precise formal prose. The two directions are opposite; never mix them. Use when the user says "remove AI feel", "polish this", "make it sound more human", "this reads too AI", or any variant. Works on Chinese and English text.
version: 0.2.0
---

# de-ai-flavor

Strip AI tone out of a piece of writing and rewrite it so it sounds like the author actually wrote it.

This skill **does not invent voice**. It needs a personal style profile to rewrite against. The profile lives in a Markdown file the user maintains. The skill reads the profile, then applies a fixed checklist.

## When to use

- User hands over a draft and asks to remove AI tone
- User says: "polish this", "less AI please", "make it sound like me", "rewrite this in my voice"
- After generating any public-facing post / tweet / blog Markdown — run it automatically before finalizing (technical retellings included, via Track B)

## When NOT to use

- README files, technical docs, code comments — these can stay formal
- Drafts that don't have full logic yet (write first, de-AI later)
- Code itself

## Setup: the style profile

Before first use, the user must create a personal style profile. Default expected location:

```
~/.claude/writing-style.md   (or any path the user designates)
```

If the profile doesn't exist, offer to build one: ask the user for 3-5 pieces they wrote themselves and are proud of, extract the patterns (see `examples/style-profile-example.md` for the structure), and save the profile. Do not proceed with rewriting until a profile exists — rewriting against no profile just produces different-flavored AI text.

## Step 0: read the profile, then classify the text (critical fork)

Read the style profile. Then decide which track the draft belongs to:

| Genre | Signals | Track | What "AI flavor" means here |
|---|---|---|---|
| Opinion writing | tweets, essays, personal takes, reviews | **A** | Too symmetric, too abstract, no human imperfections → rewrite toward a **colloquial human voice** |
| Technical retelling | translated interviews/papers, tech-blog summaries, podcast digests | **B** | Translationese, Europeanized syntax, sloppy colloquial metaphors, terminology drift → rewrite toward **precise formal prose** |

**The two tracks move in opposite directions. Never mix them.** Adding hesitation and broken symmetry to a technical retelling ruins it; adding jargon-dense lists to a personal essay ruins that. When in doubt, ask the user which track applies.

---

## Track A: opinion writing

### Step A1: diagnose first, don't rush to rewrite

Read the draft once and list every instance of these 6 problem types **for the user to see**:

1. **Transition-word glue**: however / therefore / moreover / more importantly / it's worth noting
2. **Antithesis triads**: "not A, but B" appearing repeatedly; "X, Y, Z" parallel triples
3. **Aphorism endings**: every paragraph closing on a polished takeaway
4. **Uniform abstraction level**: the whole piece stays at "judgment" / "cognition" altitude, never dropping into concrete detail
5. **Structuralism obsession**: neat 1-2-3-4 splits, summary tables, symmetric headings
6. **Over-dense paragraphs**: every sentence delivers value; no redundancy, hedging, self-correction, or hesitation

Diagnosis output format:

```
[AI-flavor diagnosis]
1. Paragraph X: [problem type] - "quoted fragment"
2. ...

N spots to fix.
```

### Step A2: rewrite with 5 mandatory moves

**A. Recall a concrete scene before writing** → check the opening: does it start from a specific event / number / feeling? If not, fix it.

**B. Ban all symmetric structure** → find antithesis, parallelism, triads; break at least one element so the text is slightly "imperfect".

**C. Add the author's cracks to every paragraph** → after rewriting, ask per paragraph: is there hesitation, self-mockery, contradiction, or correction? If none, add one.

**D. Don't end on an aphorism** → if the ending is a climactic summary, flatten it into a quiet close.

**E. Delete transition words** → grep the full text for glue words; delete them or replace with a paragraph break.

### Step A3: abstract-concrete alternation check

Label each paragraph "abstract" or "concrete".
- All-abstract paragraph → drop in one detail (number, scene, dialogue fragment, action)
- All-concrete paragraph → add one sentence that lifts the feeling into a judgment (but don't aphorize it)

Ideal rhythm: abstract-concrete-abstract-concrete, alternating.

---

## Track B: technical retelling

> Track B's enemy is **translationese and sloppy colloquialism**, not neatness. Lists, tables, terminology, and bold emphasis are all assets in this genre.

### Step B1: diagnose (list all 8 problem types for the user)

1. **Europeanized syntax**: patient-as-subject constructions ("weight-level continual learning cannot be participated in"), inverted-then-recovered word order, literal relative-clause translations
2. **Sloppy colloquial metaphors**: "crashes down", "can't carry the decision", "bloodbath" — in technical prose, replace with precise formal verbs
3. **Dangling pronouns**: he / they / this / that thing with unclear referents forcing re-reads
4. **Terminology drift**: the same concept randomly switching between synonyms with no fixed anchor
5. **Spelled-out numbers**: "ninety-three percent", "fifty to one" instead of 93%, 50:1
6. **Points buried in prose**: three parallel points crammed into one paragraph with no framing sentence + list
7. **Vague judgments**: negation-shaped statements ("no single layer is enough") instead of direct characterization ("the layers are interdependent")
8. **Intro without a value statement**: the lead only cites the source, never tells the reader what the piece delivers

### Step B2: rewrite with 12 elements

1. **Value-first intro**: the lead states what the piece delivers before the body starts
2. **Framing sentence + lists**: parallel information gets a framing sentence, then a "**bold label**: explanation" list
3. **Concrete subjects**: replace pronouns with named entities (people / companies / systems); complete the subjects in headings too
4. **Natural Chinese word order** (for Chinese text): rewrite Europeanized patient-first constructions into agent-verb-object sentences
5. **Unified, domain-correct terminology**: pick one expression per key concept and reuse it throughout; use the proper term at first mention and add a one-clause mechanism explanation
6. **Precise formal wording**: colloquial phrases → accurate verbs ("can't carry the decision" → "cannot serve as a complete basis for the decision")
7. **Arabic numerals**: 1%, 93%, 50:1, 1998 - 2026
8. **Parenthetical annotations** (signature move): term explanation `402 (Payment Required)`, concept classification `large publishers (high-traffic sites)`, author asides `(I wasn't familiar with it either)`
9. **Bold the peak sentence**: one full key-conclusion sentence bolded per section; "not only A, but B" escalation works as a section close
10. **Explicit causality**: add the conclusion sentence; leave no inference gaps
11. **Short noun-phrase headings that state the conclusion**: "The limits of existing benchmarks"
12. **Restrained endings**: close on a plain conclusion, no rousing aphorism

### Step B3: final check

- Search the full text for pronouns; confirm every referent is unambiguous
- Search for spelled-out numbers and repeated "not A but B" constructions; fix each
- Spot-check 3 section headings: do they state a conclusion around a core term?
- Verify terminology anchors: one concept, one spelling, throughout

---

## Output (both tracks)

### Produce a before/after comparison

**Do not overwrite the original file directly.** Give the user a comparison first:

```
## What changed
(one paragraph: what was done, the key fixes, why)

## Key diffs

### Change 1: opening
Before: xxx
After: xxx
Why: xxx

## Full rewrite
(complete rewritten version)
```

### Wait for confirmation before writing files

Until the user explicitly says "OK, overwrite", **output the comparison only**. After confirmation, use Edit / Write to update the original file.

## Anti-examples and positive examples

### Track A anti-example (opinion-piece AI flavor)

```
However, content creation in the AI era is undergoing a paradigm shift.
It is not merely a tool change, but a reshaping of the underlying logic.
We need to rethink:
1. What is the essence of content
2. What is the value of the creator
In summary, the future belongs to creators who understand both AI and humanity.
```

Every problem at once: however / not-A-but-B / filler list / in-summary / aphorism ending / wall-to-wall abstraction.

### Track B anti-example (technical-retelling AI flavor = translationese + sloppy colloquialism)

```
Two things are crashing down at once. One, traffic grows 1000x and costs explode. Two, bots don't click ads.
A single score can't carry the whole decision; it can't tell you what users care about.
No single layer taken alone is enough. How do they use AI internally, anyway?
```

### Track B positive rewrite

```
Two forces are upending the status quo:
1. Total internet traffic grows 1000x: server, CPU, and bandwidth costs explode, and someone has to pay.
2. **Bots don't click ads**: the business model financed by human ad views simply stops working against agents.

A single score cannot serve as a complete basis for the decision; it cannot reflect which features users care about.
The layers of the system are interdependent. How Cloudflare uses AI internally.
```

## Notes

- In Track B, lists, tables, bold text, and English terminology are **not** AI flavor — they are the genre's assets
- Don't chase "human feel" into rambling; the goal is authenticity, not verbosity
- Deleting beats adding (Track A); Track B may add length for mechanism explanations — better slightly long than leaving a comprehension gap
- Keep the style profile as the single source of truth; this skill is the process, the profile is the rules
