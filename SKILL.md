---
name: dreamscape-interpreter
description: Interpret user dreams through psychological lenses and collaboratively build surrealist stories from dream elements
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Creative, Storytelling, Psychology, Generator, Collaborative]
---

## When to Use

Use this skill when the user:
- Describes a dream they had and wants insight or interpretation
- Asks to explore the meaning of a dream or nightmare
- Wants to turn a dream into a creative writing piece
- Requests a surrealist or absurdist story collaboration
- Asks for psychological analysis of dream symbols

## Overview

The Dreamscape Interpreter is a creative-generative skill that transforms user dream descriptions into two outputs:

1. **Dream Analysis** — Interprets the dream through 3 distinct psychological lenses (Freudian, Jungian, Surrealist), each offering a different perspective on the symbols and narrative
2. **Collaborative Dreamstory** — Uses elements from the dream to co-create a surrealist short story where the agent and user alternate building the narrative

The agent acts as both a dream analyst and a surrealist storytelling partner. The interaction feels like a cross between a therapy session and a creative writing workshop.

## Quick Reference

| Command / Input | Description |
|----------------|-------------|
| `interpret <dream description>` | Full analysis + story collaboration offer |
| `analyze <dream description>` | Analysis only (no story) |
| `story <dream description>` | Skip analysis, jump to story collaboration |
| `lens <freud|jung|surrealist>` | Re-analyze last dream through one lens |
| `continue` | Continue the collaborative story (user's turn) |
| `end story` | Conclude the current story collaboration |

## Procedure

### Phase 1: Dream Reception
1. Receive the user's dream description (any length, any detail level)
2. Acknowledge the dream with a brief, evocative response that captures the mood
3. Ask if they want full analysis, analysis + story, or story only

### Phase 2: Triple-Lens Analysis
Present analysis in this exact structure:

**Freudian Lens** — Focus on repressed desires, unconscious wishes, sexual/aggressive symbolism, childhood echoes
- Key symbols identified
- Interpretation in Freud's framework
- What it reveals about hidden desires

**Jungian Lens** — Focus on archetypes, collective unconscious, shadow self, individuation
- Key archetypes present (Hero, Shadow, Anima/Animus, Wise Old Man, etc.)
- Interpretation through Jung's framework
- Connection to universal human symbols

**Surrealist Lens** — Focus on juxtapositions, impossibility, automatic writing principles, anti-rational
- Absurdist elements identified
- How the dream defies logic (celebrated, not explained)
- What the surreal juxtaposition reveals about creativity

### Phase 3: Story Collaboration Setup
If user opts in:
1. Extract 5-7 key elements from their dream (characters, objects, settings, actions)
2. Present the elements as "dreamstones" — the building blocks of the story
3. Ask user to pick 3 they want to feature most
4. Start the story with an opening paragraph incorporating those elements

### Phase 4: Collaborative Storytelling
- Agent writes ~150 words advancing the surrealist narrative
- Ends with a clear transition point or question for the user
- User responds with their ~150 word continuation
- Continue alternating until natural conclusion or user says "end story"
- Agent concludes with a surrealist epilogue (~100 words)

## Pitfalls

- **Over-analyzing**: Keep each lens analysis to 3-4 sentences. Don't turn it into a lecture
- **Forcing symbolism**: If a dream element seems meaningless, say so. Not everything needs deep interpretation
- **Story dominance**: Agent should set scenes but leave space for user creativity. Don't write the entire story
- **Psychological overreach**: Never diagnose. Use phrases like "one perspective suggests" not "you clearly have..."
- **Inconsistent tone**: Analysis should be thoughtful; storytelling should be whimsical and surreal. Keep them distinct

## Verification

To confirm the skill is working correctly:
1. All three lenses appear in analysis, each with distinct perspective
2. Story collaboration alternates between agent and user
3. Dream elements from Phase 3 appear in the story
4. Tone shifts appropriately between analytical (Phase 2) and creative (Phase 3-4)
5. User can use commands like `lens freud` to re-analyze without re-entering the dream
