# STARE WALL — Research, Reference Analysis & Claude Master Prompt

**Version:** 0.1 — Research brief / pre-production  
**Date:** 23 December 2026  
**Working language:** Arabic discussion, English production prompts  
**Status:** Draft for research and prototype planning. This is not a final GDD and does not lock the engine.

---

## 0. What this document is for

This document turns the current STARE WALL discussions into one repeatable workflow:

1. Preserve the game's own identity before studying references.
2. Analyze *Eyes: The Horror Game* through actual screenshots, gameplay clips, and audio—not just its name or a vague description.
3. Put each reference in the correct research category: visual perception, horror psychology, sound design, lighting, environment design, creature design, interaction, or level design.
4. Separate what is directly observable from what is an interpretation or a scientific hypothesis.
5. Convert useful observations into original STARE WALL mechanics and testable requirements.
6. Use Claude Projects / Claude 101 principles to keep the context organized across research, design, and implementation.
7. Give Claude precise instructions: identify the problem, state the target behavior, define constraints, and specify acceptance tests. Do not use empty requests such as “make it better.”

**Important:** Do not begin by asking an AI to build the entire game. First produce a research-backed design and a small playable prototype that tests the central gaze-and-wall-change mechanic.

---

# PART I — PROJECT CANON

## 1. STARE WALL: current known concept

The following points come from the creator's current description. They are the working project canon until the creator changes them.

- **Working title:** STARE WALL.
- **Core image:** The player must keep looking at a wall.
- **Core rule:** When the player turns away and gives the wall their back, the wall or the surrounding environment changes.
- **Atmosphere:** An unfamiliar, uncomfortable house; background noise; a space that feels subtly wrong.
- **Psychological direction:** The player is uneasy about what may have changed while it was outside their attention. The act of looking becomes a defensive action, not just a way to see the environment.
- **Reference:** *Eyes: The Horror Game* is a reference for studying selected horror-game techniques—not a blueprint to copy.

### 1.1 What is not decided yet

Do not invent answers to these questions and present them as settled facts:

- Is the wall itself the antagonist, a portal, a witness, or merely the place where changes become visible?
- Does the player have to stare continuously, or are there tasks that force them to look away?
- Does the wall change only after the player turns away, or can it also change while being watched in rare controlled events?
- Is the player trapped in one room, moving through a house, or progressing through several spaces?
- Is there a visible monster, an implied presence, or both?
- What is the main objective and what ends a session?
- Which engine will be used? Unity, Unreal, Godot, or another option has not been selected in this brief.

Treat these as design questions to investigate and prototype—not gaps to fill with random assumptions.

## 2. Creative boundary: learn from the reference, do not reproduce it

Use *Eyes* to identify transferable techniques such as:

- how a threat is introduced and communicated;
- how the environment guides or misleads the player;
- how sounds warn the player or make them uncertain;
- how darkness, visibility, and readable escape routes are balanced;
- how the game uses notes, objects, and details to imply a larger story;
- how different entities can create different kinds of pressure.

Do **not** copy:

- creature models, names, lore, voices, textures, maps, room layouts, UI, icons, or distinctive compositions;
- a recognizable sequence of events or a level that reproduces the same layout;
- extracted game assets or audio as assets for STARE WALL.

The desired outcome is an original game that has learned from the design problem solved by a reference, not a clone of its expression.

---

# PART II — REFERENCE RESEARCH: EYES: THE HORROR GAME

## 3. Establish the exact reference version before analyzing it

There are platform/version differences and the title has appeared on mobile and PC. The Steam listing identifies a Fearless Games release dated **20 May 2024**. The Google Play listing describes a version with multiple monsters, hiding/running, maps, Eye runes, notes, flickering lights, and unsettling sounds.

Before detailed analysis, record:

| Field | Record this |
|---|---|
| Platform | Android / iOS / PC / other |
| Store / build | Store page, version number, build date if visible |
| Mode | Single-player / co-op / versus / other |
| Level | Mansion / hospital / school / other |
| Entity | Exact monster/entity visible in the clip |
| Clip source | URL and creator/channel |
| Timestamp | Start and end timestamp for the exact moment |
| Capture date | Date the reference was inspected |
| Confidence | Official footage / gameplay capture / fan recording / uncertain |

Do not merge footage from different builds or platforms without noting it. If the creator is using a different *Eyes* version, repeat the audit with that version.

## 4. First official reference images

These are screenshots linked from the game's Google Play listing. They are starting points for analysis, not proof of what every platform/build looks like. Image ownership remains with the relevant rights holders.

### 4.1 Creature / threat silhouette — not automatically “uncanny valley”

![Eyes screenshot: skeletal creature at the end of a corridor with a RUN warning](https://play-lh.googleusercontent.com/DgUB8CZQi6OB946RyLED1Rputvq0hnscpdFiQ6pDeK1oNArI1kbhJv6Dq8iFoXCgwTFX1odUqPPYlEko7gVcTQ%3Dw526-h296)

**Initial classification:** creature silhouette, threat readability, framing, distance, corridor composition, warning UI.  
**Do not classify it as uncanny valley by appearance alone.** A skeletal/non-human creature may be frightening because of threat cues, grotesque anatomy, contrast, or surprise rather than because it sits in the uncanny valley.

Questions to answer from the full clip:

- At what distance does the player first recognize the entity?
- Is the silhouette readable before facial details are visible?
- Does the entity move continuously, teleport, or appear at a threshold?
- Does the sound precede, accompany, or follow the visual reveal?
- Does the warning UI help the player understand danger, or does it simply intensify urgency?

### 4.2 Human-like face / perceptual mismatch hypothesis

![Eyes screenshot: pale human-like face appearing in a tiled corridor](https://play-lh.googleusercontent.com/pYqXELqPngD60JZvS7849Z-zDizJgTvH7n18gz9boGJk5fwHpjg4xHXSkg9zJpwNoyV1QinFmxIp84bINZYy%3Dw526-h296)

**Initial classification:** human-like facial cues, figure/background contrast, distance, face visibility, and possible mismatch between a familiar human face and an abnormal body/presence.

This is a candidate for an uncanny-valley investigation—not a scientific conclusion. Analyze facial realism, eyes, expression, skin, proportions, motion, and audiovisual synchronization separately. The face may be disturbing for several reasons at once.

### 4.3 Hiding / environment / spatial pressure

![Eyes screenshot: cluttered kitchen with HIDE warning](https://play-lh.googleusercontent.com/p3HVv-LnOkuTYdTGl_I2u23xH0vYL7bWmHEsoPVROjF9vK6uYLWbaspziRl3wdIlQ9CHlJHwlERbIkzzmfve%3Dw526-h296)

**Initial classification:** clutter, concealment, room readability, object placement, safe/unsafe affordances, and the relationship between the environment and the player's immediate decision.

### 4.4 What the official game description confirms

The official store descriptions say that the player searches dark rooms, collects items, and is hunted; they also describe listening for danger, learning routes, hiding or running, using maps, reading notes, and responding to flickering lights and unsettling sounds. These are **product-description facts**, not independent proof that each individual technique causes fear.

- [Eyes: The Horror Game — Steam store page](https://store.steampowered.com/app/2633640/Eyes_The_Horror_Game/)
- [Eyes: The Horror Game — Google Play listing](https://play.google.com/store/apps/details?id=com.eyesthegame.eyes)

A short phrase worth preserving as a reference quote is the Google Play description's instruction: **“Listen for danger, learn the routes”**. Treat it as a statement of the game's intended player loop, not a scientific finding.

## 5. Reference capture protocol

For each useful moment, capture:

- one screenshot before the event;
- one screenshot during the event;
- one screenshot after the event;
- a short video clip preserving the approach, event, and aftermath;
- the audio track or a separate sound note;
- the exact timestamp and the game/version details.

Use the following record for every reference:

| Field | Required content |
|---|---|
| Reference ID | `EYES-VIS-001`, `EYES-AUD-001`, etc. |
| Source | URL + source type |
| Timestamp | `mm:ss–mm:ss` |
| Observable facts | Only what is directly visible/audible |
| Design function | What the feature seems to do for play |
| Candidate discipline | Psychology / audio / lighting / environment / animation / AI / UI |
| Research concept | Exact concept, not a broad label |
| Evidence | Paper / official description / observed example / hypothesis |
| STARE WALL opportunity | An original way to use the underlying principle |
| Copying risk | What must not be reproduced |
| Confidence | High / medium / low, with reason |

### 5.1 Evidence labels — use these in all research outputs

- **OBSERVED:** directly visible or audible in the captured reference.
- **OFFICIAL CLAIM:** stated by the developer/publisher/store page.
- **RESEARCH FINDING:** reported in a research article or experiment.
- **INTERPRETATION:** a reasoned explanation of what the feature may be doing.
- **DESIGN HYPOTHESIS:** a proposed STARE WALL mechanic that still needs testing.
- **UNVERIFIED:** not enough information to make a confident claim.

Never convert an interpretation into a fact by repeating it confidently.

---

# PART III — RESEARCH MAP: PUT EACH REFERENCE IN THE RIGHT PLACE

## 6. Visual perception: change blindness and attention

**Why this is central to STARE WALL:** The signature mechanic depends on the player looking away and later discovering that the wall changed. The most directly relevant concept is not uncanny valley. It is **change blindness**: people can fail to notice changes in a scene when attention is diverted or the visual signal is disrupted.

Rensink, O'Regan, and Clark's research on scene changes argues that focused attention is important for consciously noticing changes. Simons and Ambinder's review explains that even large changes can go unnoticed when they occur during a visual disruption or when attention is drawn elsewhere.

Useful sources:

- Rensink, O'Regan & Clark (1997), *To See or Not to See: The Need for Attention to Perceive Changes in Scenes*: https://www2.psych.ubc.ca/~rensink/publications/download/PsychSci97-RR.pdf
- Simons & Ambinder (2005), *Change Blindness: Theory and Consequences*: https://doi.org/10.1111/j.0963-7214.2005.00332.x
- Rensink's research demonstration: https://www2.psych.ubc.ca/~rensink/flicker/

**Design translation for STARE WALL:**

1. Let the player build a mental model of a stable wall: picture, crack, stains, switch, shadow, wallpaper seam, baseboard, and nearby object positions.
2. While the player is looking away, change one or more selected elements.
3. When the player looks back, do not automatically highlight the difference. Let the player search and compare.
4. Use both obvious changes and subtle changes, but tune them separately. An extremely subtle change may create satisfying uncertainty; too many invisible changes may feel unfair.
5. Provide occasional anchors that reward careful observation: a frame that is now crooked, a crack that branches differently, or an object that has moved by a measurable amount.

**Important nuance:** Change blindness is not a guarantee that players will miss a change. Whether they notice depends on attention, salience, expectations, how the change is introduced, and whether they have a reason to inspect that region. Test with actual players.

## 7. Creature design: uncanny valley versus other kinds of horror

The original uncanny-valley hypothesis, introduced by Masahiro Mori, concerns the unsettling response that can occur when an artificial figure is close to human but not convincingly human.

However, a 2015 review of empirical studies found that evidence for a simple “more human-like always becomes creepier near realism” rule was inconsistent. The review found stronger support for **perceptual mismatch** in specific conditions—for example, inconsistencies between realistic and artificial features or atypical features on an otherwise human-like face.

Sources:

- Mori's original essay, authorized English translation: https://spectrum.ieee.org/the-uncanny-valley
- Kätsyri et al. (2015), *A review of empirical evidence on different uncanny valley hypotheses*: https://pmc.ncbi.nlm.nih.gov/articles/PMC4392592/
- Tinwell, Grimshaw & Williams (2010), *Uncanny behaviour in survival horror games*: https://doi.org/10.1386/jgvw.2.1.3_1

Tinwell and colleagues' survival-horror study (100 participants) found relationships between perceived strangeness and features such as human-like voice, facial expression, and synchronization between sound and lip movement. Treat this as a useful research lead—not a universal rule for every monster.

### 7.1 How to classify a creature reference

Do not write “the monster is uncanny” without analysis. Fill in:

- **Human-likeness:** Which parts look human—face, eyes, skin, hands, gait, voice?
- **Mismatch:** Are some parts realistic while others are stylized, damaged, inhuman, or inconsistent?
- **Expression:** Does the face communicate a recognizable emotion, or does it remain strangely neutral?
- **Motion:** Does motion match the apparent anatomy and mass?
- **Timing:** Are sounds synchronized with visible mouth/face movement?
- **Context:** Is the creature seen clearly, partly hidden, reflected, distant, or only heard?
- **Alternative explanation:** Could fear instead come from threat, surprise, body horror, pursuit, darkness, or the player's lack of control?

**STARE WALL opportunity:** The wall itself may become uncanny without using a monster: a familiar domestic surface develops a mismatch that the player can detect but cannot explain. For example, a familiar portrait becomes subtly wrong, a shadow does not match the room, or a wall feature changes position while the rest of the room remains stable.

## 8. Sound psychology and horror soundscape

Sound in a horror game has at least two jobs:

1. **Information:** warn that something happened, suggest a source or direction, communicate proximity, or signal a change in game state.
2. **Emotion:** create tension, dread, anticipation, discomfort, uncertainty, or a sudden startle.

Roux-Girard's chapter *Listening to Fear* explains how horror-game sound can guide progression while creating fear. It discusses ambiguity between sounds that seem to belong to the game world (diegetic) and sounds generated by the game system or soundtrack (extra-diegetic). Unclear sound origins can keep a player uncertain about what is nearby or what caused a cue.

Garner, Grimshaw, and Abdel Nabi (2010) tested sound parameters in a survival-horror context and reported that manipulating audio parameters can influence fear intensity. Tinwell et al. also provide a lead on the relationship between voice, facial expression, and audiovisual synchronization.

Sources:

- Roux-Girard (2011), *Listening to Fear: A Study of Sound in Horror Computer Games*, chapter in *Game Sound Technology and Player Interaction*: https://www.ludov.ca/wp-content/uploads/2024/05/roux-girard_chap_grimshaw_book.pdf
- Garner, Grimshaw & Abdel Nabi (2010), *A preliminary experiment to assess the fear value of preselected sound parameters in a survival horror game*: https://ub-ir.bolton.ac.uk/esploro/outputs/conferencePaper/A-preliminary-experiment-to-assess-the/999417908841
- Tinwell et al. (2010): https://doi.org/10.1386/jgvw.2.1.3_1

### 8.1 Sound-reference categories

When examining a sound from *Eyes*, label it as one or more of the following:

- **Diegetic / on-screen:** a visible source makes the sound.
- **Diegetic / off-screen:** the sound belongs to the environment, but the source is outside the player's view.
- **System cue:** the game communicates state or danger through a sound without a clear physical source.
- **Ambient bed:** continuous or looping environmental texture—wind, electrical hum, distant machinery, house creak, room tone.
- **Stinger / transient:** a brief accent, impact, or sudden event.
- **Silence / reduction:** a deliberate removal of expected audio layers.
- **Voice / creature vocalization:** breathing, whisper, groan, distorted speech, or another vocal cue.

Record for each sound: onset, duration, loudness relative to ambience, pitch/timbre, apparent direction, repetition pattern, source certainty, what happened visually, and whether the sound actually helps the player make a decision.

### 8.2 STARE WALL audio hypothesis

The house should not simply play random scary noises. Establish a stable baseline first, then make deviations meaningful:

- a constant low-level electrical hum or room tone establishes normality;
- when the player turns away, one layer may subtly disappear, shift position, or become phase/motion-distorted;
- an off-screen sound may seem to come from the wall, but its source should remain uncertain until the player investigates;
- silence can be more informative than another loud sting;
- repeated cues should have a pattern the player can gradually learn, then a carefully designed exception.

Do not use random volume spikes as the primary horror system. They are fatiguing and can mask the meaningful audio information.

## 9. Environment, lighting, and environmental storytelling

Steinhaeusser et al. (2022), in *Joyful Adventures and Frightening Places*, derive design guidelines for emotion-inducing virtual environments from literature and examine them in two user studies. Their negative-environment guidelines discuss confinement, evidence of past harm, unexpected movement/change, dark and desaturated environments, material/texture choices, and lighting. They also explicitly discuss small environmental changes—such as wall pictures changing while the player looks away—as a way to confuse players and induce anxiety, citing *Devotion* as an example.

This is especially relevant to STARE WALL.

Source: https://doi.org/10.3389/frvir.2022.919163 (open access full text: https://www.frontiersin.org/journals/virtual-reality/articles/10.3389/frvir.2022.919163/full)

### 9.1 Translate research into visual/environmental questions

- **Confinement:** Does the room feel enclosed? Can the player see exits? Is the boundary intentional, or just frustrating?
- **Evidence of prior events:** What do objects, marks, stains, repairs, or displaced furniture imply happened before the player arrived?
- **Unexpected motion:** What can change when the player is not looking? Which changes are subtle, and which are unmistakable?
- **Lighting:** What is visible enough to play, and what is withheld to sustain uncertainty?
- **Color and material:** Do wallpaper, plaster, wood, dampness, dust, paint, and metal have a consistent visual logic?
- **Environmental storytelling:** Can the room tell a story without a long exposition dump?
- **Visual contrast:** Does a new object or anomaly stand out too much? If every surface is highly disturbing, no one detail feels special.

**Playable darkness is not the same as unreadable darkness.** Keep controls, navigation, and interaction understandable even when the atmosphere is low-key.

---

# PART IV — APPLY THE RESEARCH TO STARE WALL

## 10. The core mechanic as a testable system

The following is a **proposed implementation specification**, not a confirmed final design. Use it to make a prototype and test whether the mechanic is frightening, understandable, and fair.

### 10.1 Player-facing rule

> The wall appears stable while the player watches it. When the player turns away for long enough, something about the wall or the room changes. When the player looks back, they must work out what is different—and whether the change is harmless, a clue, or a warning.

### 10.2 Suggested states

1. **BASELINE:** The wall and room are in a stable known state. Teach the player to notice a few important details.
2. **WATCHING:** The player is directly observing the designated wall. No hidden transformation should visibly pop in front of them.
3. **LOOKING_AWAY:** The player's view no longer meaningfully observes the wall. A configurable grace period begins.
4. **HIDDEN_TRANSFORMATION:** If the player remains away for the required duration, select an eligible change and apply it outside the visible view.
5. **RETURN:** The player looks back. The new state is revealed naturally; do not automatically flash an arrow or tell the player what changed.
6. **OBSERVATION / INVESTIGATION:** The player inspects the wall and nearby room, tests a hypothesis, or notices a clue.
7. **ESCALATION:** Later changes can become more consequential, but escalation should be paced and legible.

### 10.3 Gaze detection — specify what “turning away” means

Avoid the vague requirement “when the player gives the wall his back.” Define a measurable rule:

- The wall is a known target surface with an identifier.
- A camera ray/line-of-sight check determines whether the target wall is currently visible and unobstructed.
- A view-angle threshold may be used, but angle alone is insufficient if an object blocks the view.
- When the wall is no longer visible, start a configurable `lookAwayTimer`.
- If the player returns before the grace period completes, cancel or pause the timer according to the chosen design.
- If the player remains away beyond `lookAwayThreshold`, the system may schedule one eligible transformation.
- The transformation must finish before the wall becomes visible again, unless a specific designed event intentionally violates this rule.

All timing values must be exposed as tunable variables and tested. Do not hard-code arbitrary values before playtesting.

### 10.4 Transformation library — initial candidates

Use these as original STARE WALL candidates, not copied *Eyes* content:

| Tier | Candidate change | Player experience being tested |
|---|---|---|
| 1 — subtle | Picture frame tilts by a few degrees | Does the player notice small state changes? |
| 1 — subtle | A thin crack branches in a new direction | Does the player learn to inspect a familiar anchor? |
| 1 — subtle | A stain or wallpaper seam changes shape | Does a texture-level anomaly feel eerie or merely look like a visual bug? |
| 2 — structural | A small object disappears or appears on a shelf | Does absence create more unease than a jump scare? |
| 2 — spatial | A door frame or corner shifts slightly | Can players detect impossible geometry without losing orientation? |
| 2 — narrative | A message, drawing, or photograph changes | Does the alteration create curiosity and story inference? |
| 3 — perceptual | A shadow no longer matches the visible objects | Does a visual contradiction make the room feel untrustworthy? |
| 3 — threat | A presence appears only in a reflection or peripheral view | Does uncertainty motivate careful checking? |
| 4 — major | The wall contains an opening or impossible depth | Does the mechanic have a meaningful escalation payoff? |

### 10.5 Fairness rules

- Do not change every detail at once in the first prototype.
- Do not make critical clues so subtle that normal displays or compression hide them.
- Do not let a transformation happen in the player's visible field unless the event is intentionally designed and communicated.
- Preserve a few unchanged anchors so that the player can compare old and new states.
- Avoid making the player stare indefinitely with no decision, feedback, or progression.
- Make the rule learnable: player actions should have consistent consequences, even if the content is unpredictable.
- Track what changed, when, and why; this is required for debugging and playtest analysis.

## 11. Prototype acceptance tests

A first prototype should test **one wall in one room**, not the complete game.

| Test ID | Scenario | Pass condition |
|---|---|---|
| GAZE-01 | Player looks directly at the wall | System identifies the target wall as observed. |
| GAZE-02 | Player looks slightly away, then returns quickly | No transformation occurs if the grace period has not completed. |
| GAZE-03 | Player remains turned away beyond the threshold | One eligible transformation is scheduled. |
| GAZE-04 | Player turns back during a transformation | No visible pop-in or half-applied object state. |
| GAZE-05 | A prop blocks the wall | The system treats the wall as not visible if that is the selected rule. |
| VIS-01 | Player returns after one subtle change | The changed item is visible and not accidentally occluded. |
| VIS-02 | Player returns after one major change | The new state is spatially coherent and does not break navigation. |
| AUDIO-01 | A sound cue plays during a hidden change | It is audible, appropriately spatialized, and does not reveal too much by accident. |
| LOOP-01 | Player repeats the watch/turn/return sequence | The action remains understandable and creates tension rather than confusion. |

A pass is not “the code compiled.” A pass means the intended behavior was observed in the running prototype and the acceptance condition was met.

## 12. Playtest questions

Ask participants after a short test:

- Did you understand what makes the wall change?
- Did you notice the changes? Which ones, and how long did it take?
- Did you feel compelled to keep watching the wall? Why?
- Did the sounds help you understand what happened, or make you unsure of the source?
- Which moment felt tense? Which felt unfair or confusing?
- Did you suspect that the room was changing even when you could not prove it?
- Did you feel there was a meaningful choice, or were you only waiting?

Record observations, not just “it was scary.” If possible, log gaze state, transformation ID, time-to-detection, player movement, and whether the player looked at the changed object.

---

# PART V — CLAUDE 101 WORKFLOW

## 13. Use Claude as a structured collaborator, not as a one-shot prompt box

The official **Claude 101** course is a free introductory course. The current Academy page lists 9 lessons and approximately 1.5 hours. It covers effective prompting, creating artifacts, Projects, Skills, getting better results, and using Claude in different work contexts.

- [Claude 101 — Claude Academy](https://academy.claude.com/courses/claude-101)

Apply the course ideas to this project as follows:

### 13.1 Project = persistent workspace

Create a Claude Project named `STARE WALL — Research & Development`.

Add the following files to Project Knowledge:

- `STARE_WALL_Research_and_Prompt.md` — this brief.
- `REFERENCE_LOG.md` — screenshot/video/audio index.
- `RESEARCH_LEDGER.md` — academic and technical evidence.
- `DESIGN_DECISIONS.md` — decisions, rejected ideas, and open questions.
- `GDD.md` — the evolving game design document once research is mature.
- `TEST_PLAN.md` — acceptance tests and playtest results.

Set Project Instructions using the first prompt below. Claude's Project Knowledge is shared across chats in the same project; do not assume that context from a separate chat is automatically available unless it has been added to the project knowledge base.

Official instructions: [Create and manage Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)

### 13.2 Artifacts = visible working documents

Ask Claude to create or update a GDD, reference ledger, research matrix, storyboard, or flow diagram as an Artifact when that makes review easier. Do not treat the Artifact as evidence that the research is correct; verify its citations and claims.

### 13.3 Skills = repeatable working method

If Skills are available in the user's Claude plan/interface, create or use a research skill with a repeatable sequence:

`Capture evidence → classify → research → map to design → define tests → review.`

If Skills are not available, keep the procedure in Project Instructions and the project files.

### 13.4 Research and connected tools

Use Claude's research/web capabilities or connected tools to find sources, but require every factual claim to have a traceable source. A search result title alone is not enough. Open the source, identify its type/date/method, and record the DOI or stable URL where possible.

### 13.5 Claude Code comes later

Claude 101 introduces Claude Code, but a research/design task should not be confused with a coding task. Start with Claude Chat/Projects for research and design. Use Claude Code when there is an actual repository and a defined implementation task. The engine is not chosen in this brief, so do not generate engine-specific production code yet.

## 13.6 Which AI skills matter for this project?

The project does not require the creator to become an AI researcher. Learn the skills that help direct, inspect, and verify AI-assisted work; learn deeper engineering topics only when the project creates a real need for them.

| Skill area | Priority for STARE WALL | How it is used |
|---|---|---|
| Prompt Engineering | Core | Write explicit tasks, constraints, examples, and acceptance criteria. |
| Context Engineering | Core | Keep the concept, decisions, reference log, GDD, and test plan available to the model. |
| Reference-based Development | Core | Convert gameplay, screenshots, audio, and research into traceable design requirements. |
| AI Coding Agents | Core during implementation | Let Claude Code or another agent inspect and modify a real repository within a limited scope. |
| Workflow Orchestration | Core | Split research, design, implementation, and review into ordered tasks with handoffs. |
| Advanced Prompt Engineering | High | Handle long research prompts, multimodal references, and structured implementation requests. |
| LLM Evaluation | High | Check citations, factual claims, code behavior, completeness, and whether outputs meet acceptance criteria. |
| RAG & Embeddings | Later / optional | Useful if the reference and research library becomes too large to manage manually. Not needed for the first prototype. |
| AI API Integration | Optional | Needed if building custom research tools, pipelines, or in-game AI features—not required just to use Claude Projects or Claude Code. |
| Agent Architecture | Awareness first | Understand how agents use tools, state, memory, and handoffs; study deeply only if designing your own agent workflow. |
| Model Selection & Optimization | Practical awareness | Choose a suitable model for research, coding, image/audio analysis, and cost/latency constraints. |
| Fine-tuning | Not a current priority | It will not fix unclear game design or unreliable implementation. Consider only if a specific repeated task cannot be solved with prompting, context, retrieval, or tools. |
| Machine Learning, Deep Learning, Transformers, Neural Networks, Model Training, Reinforcement Learning | Not prerequisites | These matter if you intend to build or train AI models, not simply to build STARE WALL with existing AI tools. |

### 13.7 The creator's job versus the AI's job

The creator does not need expert-level mastery of psychology, sound engineering, 3D art, animation, level design, and software engineering before starting. The creator does need enough understanding to:

- **Choose direction:** decide what STARE WALL is and what it is not.
- **Decompose:** turn a large goal into testable modules.
- **Judge quality:** recognize when an output is generic, inaccurate, unreadable, or inconsistent with the game.
- **Verify:** run the prototype, inspect evidence, and reject untested claims.

AI can research, draft, generate options, write code, and help test. The human remains responsible for the creative direction, selection, and verification. Avoid the trap of trying to finish every course before building anything; learn the next concept when the prototype exposes a concrete need.

### 13.8 Optional multi-model workflow

Do not create four separate learning tracks just because several AI tools are available. Give each tool a defined responsibility and keep one set of project files as the source of truth. For example:

- **Claude / Claude Code:** primary project workspace and repository implementation when the project is ready for code.
- **ChatGPT:** independent research synthesis, design critique, requirement review, and second-opinion checks.
- **Manus or another autonomous agent:** bounded web research or multi-step collection tasks where its execution environment helps.
- **GLM or another alternate model:** optional independent review of a prompt, design, or bug hypothesis.

These are suggested roles, not claims that one product always outperforms another. Avoid asking multiple models to make simultaneous untracked edits to the same project. Record accepted decisions in `DESIGN_DECISIONS.md`.

---

# PART VI — PROMPT DESIGN RULES

## 14. Rules for strong instructions

Anthropic's current prompting guidance recommends clear, direct instructions; explaining context and motivation; using examples; and organizing mixed context and instructions with descriptive XML tags. It also recommends putting long source material before the final task/question when handling large context.

Official guide: [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

Use this instruction structure:

**Problem → Target behavior → Constraints → Acceptance criteria → Evidence to return.**

### 14.1 Replace vague feedback with specific feedback

| Avoid | Use instead |
|---|---|
| “Make it better.” | “The wall currently changes while it is visible. Change the trigger so the transformation can only complete after the wall has remained outside the camera's line of sight for the configured threshold.” |
| “Make the wall scary.” | “The wall currently has no readable baseline. Add three stable anchor details—a framed picture, a vertical crack, and a light switch—so the player can compare the wall after looking away.” |
| “Improve the sound.” | “The ambience currently has no stable baseline and the change cue is indistinguishable from random noise. Keep a quiet electrical hum constant; when a hidden transformation occurs, shift one localized sound layer toward the wall, then restore the baseline after the player returns.” |
| “Make the monster creepy.” | “The current creature reads as a generic monster. Identify which feature is intended to cause unease—human-like face, inconsistent expression, unnatural motion, or sound/face mismatch—and revise only that feature. Do not label the result uncanny valley unless the design rationale supports it.” |
| “Fix the lighting.” | “The wall's key details are unreadable at normal gameplay distance. Keep the low-key atmosphere, but raise the minimum illumination on the three observation anchors without brightening the whole room.” |
| “Make the game more immersive.” | “The room contains props that do not communicate a history. Add three connected environmental clues that imply a previous occupant watched the wall for a long time. Do not add explanatory dialogue.” |

### 14.2 Every implementation request must include

- **Current behavior:** what happens now.
- **Problem:** exactly what is wrong.
- **Target behavior:** what should happen instead.
- **Scope:** which object/system may change.
- **Do not change:** protected behaviors or assets.
- **Acceptance criteria:** observable pass/fail conditions.
- **Verification:** how the result will be tested in the running project.

---

# PART VII — CLAUDE PROJECT INSTRUCTIONS AND MASTER PROMPT

## 15. Prompt A — Project Instructions (persistent)

Copy this into Claude Project Instructions. It defines the working agreement for all future project chats.

```text
You are the research, game-design, and implementation-planning partner for an original psychological horror game called STARE WALL.

PROJECT IDENTITY
The core concept is that the player must keep looking at a wall. When the player turns away and gives the wall their back, the wall or surrounding environment changes. The setting is an unfamiliar, uncomfortable house with unsettling background noise. The psychological tension comes from uncertainty about what changed while the player was not watching.

REFERENCE POLICY
Eyes: The Horror Game is a reference for studying selected design techniques, not a template to copy. Analyze its footage, screenshots, and audio as evidence. Never reproduce its creatures, names, lore, maps, UI, distinctive assets, or recognizable sequences. Extract principles and redesign them in an original way for STARE WALL.

EVIDENCE POLICY
Always distinguish OBSERVED facts, OFFICIAL CLAIMS, RESEARCH FINDINGS, INTERPRETATIONS, DESIGN HYPOTHESES, and UNVERIFIED claims. Do not invent gameplay details, clip timestamps, research citations, engine features, or test results. If a source cannot be opened or verified, say so. Prefer peer-reviewed research, official developer/store documentation, and primary gameplay recordings. Record authors, year, title, DOI/stable URL, research method, and limitations.

RESEARCH DISCIPLINE
Map every reference to the correct discipline. Do not label every disturbing image as uncanny valley. Distinguish uncanny valley from grotesque design, threat perception, surprise, change blindness, attentional capture, environmental storytelling, lighting, and soundscape ambiguity. Explain why a source supports a design decision and where the analogy may fail.

DESIGN DISCIPLINE
Preserve STARE WALL's original identity. Do not let the reference game overwrite the core concept. Do not choose an engine before the requirements and prototype needs have been compared. Do not expand the project into a large game before the central gaze-and-wall-change mechanic works in a small test room.

IMPLEMENTATION DISCIPLINE
Do not write code when the requested phase is research or design. When implementation is requested, first inspect the existing project and repository. Do not assume the engine, file structure, APIs, or current behavior. Change only the requested scope. Avoid unrelated rewrites. For each feature, state the expected behavior, dependencies, edge cases, and acceptance tests.

FEEDBACK FORMAT
Never respond to “make it better” with vague cosmetic changes. Convert every issue into:
1. Current behavior.
2. Specific problem.
3. Target behavior.
4. Scope and constraints.
5. Acceptance criteria.
6. Verification result.

WORKFLOW
Use this cycle: Explore → Research → Plan → Specify → Prototype → Test → Review → Integrate. Do not move to the next major feature while the current acceptance tests are failing. When a test has not been run, say NOT TESTED; never claim that code or behavior works merely because it looks plausible.

COMMUNICATION
Be direct and explicit. State assumptions. Ask a question only when the answer blocks a materially different design choice; otherwise label a temporary assumption and continue. Use tables for evidence matrices and numbered steps for processes. Keep source links next to the claims they support.
```

## 16. Prompt B — Master Research Prompt (first project chat)

Use this as the first substantial message after adding the project files and Project Instructions. It is deliberately a **research and design task**, not a request to build the game.

```text
<role>
Act as a small interdisciplinary pre-production team consisting of:
- a horror-game design researcher;
- a cognitive psychology researcher focused on visual attention and perception;
- a horror sound-design researcher;
- an environment / lighting / level designer;
- a technical game-design analyst who converts findings into testable requirements.
You are not being asked to pretend to be a licensed psychologist or to diagnose players. Use published research carefully and explain its limits.
</role>

<project_context>
The project is STARE WALL. Its current core idea is simple but specific: the player must keep looking at a wall. When the player turns away and gives the wall their back, the wall or the surrounding environment changes. The setting is an unfamiliar, uncomfortable house with unsettling background noise. The intended tension is the player's uncertainty about what changed while it was not being watched.

Eyes: The Horror Game is a reference source to investigate, not a design to copy. The creator wants to map its images, audio, encounters, environmental details, and mechanics to the correct research disciplines—for example, a human-like monster face may be studied as a possible uncanny-valley/perceptual-mismatch case, while sound cues should be analyzed through auditory attention, soundscape, warning, ambiguity, and fear research.

The engine has not been selected. Do not assume Unity, Unreal, Godot, or a browser engine.
</project_context>

<source_pack>
Use the project files and the source links already included in STARE_WALL_Research_and_Prompt.md. Open and verify sources before relying on them. Also inspect any screenshots, gameplay clips, or audio files I upload. For every video, identify the exact timestamp. For every image, identify the visible evidence. For every audio file, identify the time range and audible features.
</source_pack>

<research_objectives>
1. Establish the exact Eyes: The Horror Game version/platform represented by each source. Do not merge versions silently.
2. Build a reference inventory. Assign each item a stable ID such as EYES-VIS-001, EYES-AUD-001, EYES-GAME-001.
3. For every item, separate observed facts from interpretation and design hypothesis.
4. Map each visual reference to the correct area: uncanny valley/perceptual mismatch, creature silhouette, threat readability, lighting, composition, environmental storytelling, change blindness, visual attention, level design, animation, or UI.
5. Map each sound reference to the correct area: diegetic/on-screen, diegetic/off-screen, system cue, ambience, stinger, silence, spatial direction, auditory warning, source ambiguity, or creature vocalization.
6. Research the psychology and design concepts using peer-reviewed papers, books from academic publishers, or primary research sources. Prefer original or review papers and record methodological limitations.
7. Connect each valid finding to an original STARE WALL opportunity. Do not merely repeat the source game's implementation.
8. Prioritize the gaze-and-wall-change mechanic. Identify what must be proven in a small playable prototype before designing the full game.
</research_objectives>

<research_method>
For every scientific claim, record:
- exact concept;
- author(s), publication year, title, journal/book/conference;
- DOI or stable URL;
- research type and sample/method if available;
- what the evidence supports;
- what it does NOT prove;
- a concrete design implication for STARE WALL;
- confidence rating and reason.

Use these evidence tags consistently: OBSERVED, OFFICIAL CLAIM, RESEARCH FINDING, INTERPRETATION, DESIGN HYPOTHESIS, UNVERIFIED.

Do not invent citations or attribute a design feature to Eyes unless it appears in a captured source or an official description. If evidence is insufficient, write UNKNOWN and state what footage or test would resolve it.
</research_method>

<required_deliverables>
Create or update the following Markdown artifacts:

A. REFERENCE_LOG.md
A table of all references with IDs, URLs, timestamps, platform/build, observed facts, design purpose, discipline, evidence label, STARE WALL opportunity, copying risk, and confidence.

B. RESEARCH_LEDGER.md
A structured literature review grouped by: visual attention/change blindness; uncanny valley/perceptual mismatch; fear, suspense, and uncertainty; horror audio/soundscape; environment and lighting; environmental storytelling. Include complete citations, short summaries, limitations, and design consequences.

C. REFERENCE_TO_DESIGN_MATRIX.md
A traceable table that connects each reference ID → observation → research concept → design opportunity → proposed STARE WALL feature → acceptance test.

D. STARE_WALL_GDD_DRAFT.md
A concise first GDD containing: original premise, player fantasy, core loop, main mechanic, atmosphere pillars, proposed room structure, threats/anomalies, progression hypotheses, audio/visual direction, accessibility/readability constraints, and unresolved decisions. Clearly mark provisional ideas.

E. PROTOTYPE_SPEC.md
Specify a one-room prototype of the gaze-and-wall-change mechanic. Include gaze detection logic, visibility/occlusion rules, look-away grace period, transformation scheduling, wall state persistence, audio response, state transitions, edge cases, test cases, and acceptance criteria. Keep engine-independent until the engine is selected.

F. OPEN_QUESTIONS_AND_RISKS.md
List unresolved questions in priority order. Separate blocking questions from choices that can be tested in a prototype.
</required_deliverables>

<design_constraints>
- The first prototype must focus on one room and one wall.
- Start with a stable baseline and a small number of measurable anchor details.
- Transformations must occur outside the player's visible view unless a deliberately designed exception is being tested.
- Make the rule understandable and fair; do not rely only on random jump scares.
- Keep environmental darkness playable: critical details and interaction points must remain readable.
- Do not assume every player will detect every change. Design playtests to measure detection and confusion.
- Do not copy Eyes' distinctive art, creature designs, UI, maps, lore, or audio.
- Do not choose a game engine without comparing the actual requirements of the prototype.
</design_constraints>

<quality_bar>
A deliverable is not complete just because it is long or visually polished. It must be source-traceable, internally consistent, useful for implementation, and explicit about uncertainty. No generic advice such as “make the game scarier.” Every recommendation must identify the feature, the intended player response, the mechanism, the supporting evidence, and how to test it.
</quality_bar>

<first_action>
Do not write the GDD immediately. First return a research plan, a source audit, and a list of evidence that is still missing. Then perform the research in the order above. If a source requires footage or audio that I have not provided, mark it as a required capture rather than guessing what happens in it.
</first_action>
</master_prompt>
```

## 17. Prompt C — Implementation request template

Use this only after the relevant design and prototype specification are approved and a project/repository exists.

```text
<task>
Implement the following specific behavior in the existing STARE WALL project:
[FEATURE NAME]
</task>

<current_behavior>
[Describe exactly what currently happens, including the relevant object, script, state, and reproduction steps.]
</current_behavior>

<problem>
[Describe the specific defect or missing behavior. Avoid subjective labels such as “bad” or “not scary.”]
</problem>

<target_behavior>
When [precise player action / game condition] occurs, the system must [observable result].
The result must remain true when [edge case 1], [edge case 2], and [edge case 3].
</target_behavior>

<constraints>
- Change only: [named system/files/objects].
- Do not change: [protected mechanics, art, input, camera, scene layout, etc.].
- Preserve the existing architecture unless a specific reason to change it is explained first.
- Do not introduce new packages or dependencies without explaining why they are necessary.
- Do not claim the feature is tested unless you actually run the project or tests.
</constraints>

<acceptance_criteria>
1. [Observable pass/fail condition]
2. [Observable pass/fail condition]
3. [Observable pass/fail condition]
</acceptance_criteria>

<workflow>
1. Inspect the existing project and identify the relevant files/components.
2. Explain the proposed change in a short plan before editing.
3. Implement only the requested scope.
4. Run the available tests or the project and report the exact result.
5. Report changed files, tests run, tests not run, and remaining risks.
</workflow>
```

## 18. Example: exact wall behavior request

This is an example of the specificity expected. The values below are placeholders to be tuned through playtesting.

```text
<problem>
The wall currently changes immediately when the camera moves away, so brief mouse movement causes accidental transformations. It also sometimes updates while part of the wall is still visible, creating a visible pop-in.
</problem>

<target_behavior>
When the player stops observing the designated wall, start a configurable look-away timer. A transformation may begin only after the wall has remained outside the camera's line of sight for the full configured threshold. If the player looks back before the threshold expires, cancel the pending transformation. If the threshold expires, apply exactly one eligible transformation while the wall is not visible. The transformation must be complete before the wall becomes visible again.
</target_behavior>

<constraints>
- Use a camera line-of-sight/raycast check; do not rely on view angle alone.
- Treat occlusion according to the wall-visibility rule defined in PROTOTYPE_SPEC.md.
- Expose the threshold and grace period as tunable values.
- Do not add a monster, a jump scare, or a UI notification in this task.
- Do not alter the room layout or player movement.
</constraints>

<acceptance_criteria>
1. Looking away briefly and returning does not change the wall.
2. Looking away beyond the threshold causes one transformation.
3. No transformation is visible while it is being applied.
4. Looking back reveals a stable, fully applied wall state.
5. The system logs the transformation ID and timestamp for playtest analysis.
</acceptance_criteria>
```

## 19. Example: specific audio request

```text
<problem>
The current room ambience is a collection of unrelated scary sounds. There is no stable baseline, and the player cannot tell whether an audible event is environmental, a game-system warning, or a threat.
</problem>

<target_behavior>
Establish a quiet, continuous room-tone layer as the acoustic baseline. When a hidden wall transformation occurs, introduce one subtle spatialized cue near the wall. Keep the source ambiguous at first, but ensure the cue does not mask footsteps, interaction sounds, or other critical information. Return to the baseline after the reveal.
</target_behavior>

<constraints>
- Do not add random loud stingers.
- Do not reuse ripped audio from Eyes.
- Keep separate controls for ambience, transformation cues, and critical gameplay cues.
- The cue must have a documented gameplay purpose.
</constraints>

<acceptance_criteria>
1. The ambient layer is stable when no event occurs.
2. A hidden transformation produces one identifiable but not overly explicit cue.
3. The cue's direction and timing can be tested independently.
4. Critical gameplay sounds remain audible.
</acceptance_criteria>
```

---

# PART VIII — WORKFLOW, MODULES, AND PROJECT FILES

## 20. The production loop

Use this loop for every system:

**Explore → Plan → Specify → Implement → Test → Review → Integrate.**

Do not ask an AI to build several unrelated systems at once. Each module should have a clear input, output, dependency list, and acceptance tests.

### 20.1 Suggested first modules

| Module | Purpose | Depends on | Completion evidence |
|---|---|---|---|
| M01 — Room baseline | One readable room and one designated wall | Engine choice, basic scene | Player can navigate and identify wall anchors |
| M02 — Gaze detection | Determine whether the wall is observed | Camera/player controller, wall collider | GAZE tests pass |
| M03 — Wall state system | Store baseline and transformed states | M02 | Transformations persist and do not pop in |
| M04 — Transformation library | Apply a small set of changes | M03 | Each change has ID, visual result, and test |
| M05 — Audio baseline | Stable room tone and one event cue | Audio setup | Audio tests pass |
| M06 — Return/reveal loop | Support inspection and detection | M03, M04, M05 | Player understands and reacts to changes |
| M07 — Playtest instrumentation | Log gaze, changes, detection timing | Core prototype | Logs can answer playtest questions |

This is a suggested sequence, not a commitment to a specific engine or architecture.

## 21. Repository/document organization

```text
STARE_WALL/
├── README.md
├── PROJECT_INSTRUCTIONS.md
├── docs/
│   ├── STARE_WALL_Research_and_Prompt.md
│   ├── REFERENCE_LOG.md
│   ├── RESEARCH_LEDGER.md
│   ├── REFERENCE_TO_DESIGN_MATRIX.md
│   ├── DESIGN_DECISIONS.md
│   ├── GDD.md
│   ├── PROTOTYPE_SPEC.md
│   ├── TEST_PLAN.md
│   └── OPEN_QUESTIONS_AND_RISKS.md
├── references/
│   ├── eyes/
│   │   ├── screenshots/
│   │   ├── gameplay_clips/
│   │   └── audio_notes/
│   └── research/
└── prototype/
    └── [engine project after selection]
```

Keep copyrighted reference captures in a private research/reference folder. Do not put extracted game media into a public release build or redistribute it as STARE WALL assets.

---

# PART IX — FIRST RESEARCH QUESTIONS TO ANSWER

## 22. Priority list

### P0 — Must resolve before the first prototype

1. Which exact *Eyes* platform/build will be the primary reference?
2. What does “turn away” mean technically: camera line of sight, head direction, player body direction, or a combination?
3. Does the game reward continuous observation, or does it force the player to look away through objectives and interruptions?
4. What is the smallest set of wall details that can establish a recognizable baseline?
5. What is the first transformation that is noticeable but not a jump scare?
6. How does the player know that something changed without being told directly?

### P1 — Resolve during prototype iteration

1. How long should a player be away before a transformation becomes eligible?
2. Should transformation timing depend on player behavior, game progression, or a controlled sequence?
3. Can sound reveal a transformation before the player sees it, or should the sound remain ambiguous?
4. How often should the game produce a false alarm or a sound with no visible change?
5. How much darkness can the wall tolerate while remaining readable?

### P2 — Resolve after the central mechanic works

1. Whether STARE WALL needs a creature at all.
2. Whether the house expands beyond one room.
3. The narrative reason for the wall's behavior.
4. Long-term progression, endings, puzzles, and replayability.
5. Final engine, asset pipeline, optimization, and deployment target.

---

# PART X — SOURCE LIBRARY

The following references are the starting research library used to create this brief. Re-check the source and its method before using it to justify a production decision.

## Game / primary product sources

1. **Steam — Eyes: The Horror Game.** Fearless Games; PC release listing dated 20 May 2024. Includes the store description, core loop, named entities, levels, and features.  
   https://store.steampowered.com/app/2633640/Eyes_The_Horror_Game/
2. **Google Play — Eyes: The Horror Game.** Official app listing. Describes searching dark rooms, monster hunting, listening for danger, hiding/running, map use, notes, flickering lights, unsettling sounds, and Eye runes.  
   https://play.google.com/store/apps/details?id=com.eyesthegame.eyes

## Visual attention / change blindness

3. Rensink, R. A., O'Regan, J. K., & Clark, J. J. (1997). **To See or Not to See: The Need for Attention to Perceive Changes in Scenes.** *Psychological Science*.  
   https://www2.psych.ubc.ca/~rensink/publications/download/PsychSci97-RR.pdf
4. Simons, D. J., & Ambinder, M. S. (2005). **Change Blindness: Theory and Consequences.** *Current Directions in Psychological Science*.  
   https://doi.org/10.1111/j.0963-7214.2005.00332.x
5. Rensink, R. A. **The Need for Attention to See Change** — research demonstrations and explanations.  
   https://www2.psych.ubc.ca/~rensink/flicker/

## Uncanny valley / character perception

6. Mori, M. (1970; authorized English translation published later). **The Uncanny Valley.**  
   https://spectrum.ieee.org/the-uncanny-valley
7. Kätsyri, J., Förger, K., Mäkäräinen, M., & Takala, T. (2015). **A review of empirical evidence on different uncanny valley hypotheses: support for perceptual mismatch as one road to the valley of eeriness.** *Frontiers in Psychology*.  
   https://doi.org/10.3389/fpsyg.2015.00390
8. Tinwell, A., Grimshaw, M., & Williams, A. (2010). **Uncanny behaviour in survival horror games.** *Journal of Gaming and Virtual Worlds*, 2(1), 3–25.  
   https://doi.org/10.1386/jgvw.2.1.3_1

## Horror sound / soundscape

9. Roux-Girard, G. (2011). **Listening to Fear: A Study of Sound in Horror Computer Games.** In *Game Sound Technology and Player Interaction: Concepts and Developments*.  
   https://www.ludov.ca/wp-content/uploads/2024/05/roux-girard_chap_grimshaw_book.pdf
10. Garner, T., Grimshaw, M., & Abdel Nabi, D. (2010). **A preliminary experiment to assess the fear value of preselected sound parameters in a survival horror game.** Audio Mostly / ACM.  
    https://ub-ir.bolton.ac.uk/esploro/outputs/conferencePaper/A-preliminary-experiment-to-assess-the/999417908841
11. Grimshaw, M. N. (2009). **The audio Uncanny Valley: Sound, fear and the horror game.** Audio Mostly conference paper.  
    https://ub-ir.bolton.ac.uk/esploro/outputs/conferencePaper/The-audio-Uncanny-Valley-Sound-fear/999314308841

## Environment / lighting / environmental storytelling

12. Steinhaeusser, S. C., Oberdörfer, S., von Mammen, S., Latoschik, M. E., & Lugrin, B. (2022). **Joyful Adventures and Frightening Places—Designing Emotion-Inducing Virtual Environments.** *Frontiers in Virtual Reality*, 3:919163.  
    https://doi.org/10.3389/frvir.2022.919163
    Full text: https://www.frontiersin.org/journals/virtual-reality/articles/10.3389/frvir.2022.919163/full

## Claude workflow / prompting

13. **Claude 101 — Claude Academy.** Free introductory course; current page lists 9 lessons and approximately 1.5 hours. Covers prompting, Projects, Artifacts, Skills, and connected tools.  
    https://academy.claude.com/courses/claude-101
14. **Anthropic — Claude prompting best practices.** Guidance on direct instructions, context, examples, XML tags, and long-context organization.  
    https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
15. **Claude Help Center — How to create and manage Projects.** Project Knowledge and persistent Project Instructions.  
    https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects

---

# FINAL OPERATING PRINCIPLE

**Do not ask the AI to “make a horror game.” Ask it to solve one observable design problem at a time.**

For STARE WALL, the first proof is not a beautiful monster or a large house. It is a small room where the player learns the wall's baseline, looks away, returns, notices that something is wrong, and feels a reason to keep watching—even though watching may not be enough.
