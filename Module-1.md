# Module 1 — How Modern AI Works: Pilot Design (Stage 2)

Oct 4, 2026 · @Carlos Lizarraga

## Module at a glance

Module 1 gives every learner a working mental model of modern AI in about 4 hours, and ends with them testing that model against their own AI tool.

**Guiding question:** What kind of thing is this?

| Element | Decision |
| --- | --- |
| Effort budget | About 4 hours of the 20-hour course |
| Platform | D2L Brightspace, asynchronous, self-paced |
| Media mix | Short videos, readings, interactive web demos, guided practice with the learner's own AI tool |
| Graded work | Knowledge check (80% to pass, retakes allowed); Predict the Failure submission; two Field Journal entries |
| Prerequisite | None; this module unlocks Modules 2–5 |

**Learning objectives**

By the end of Module 1, learners will be able to:

1. **Describe** the progression from rule-based AI to machine learning, deep learning and foundation models. *(Understand)*
2. **Explain** in plain language how a large language model is trained and how it generates text. *(Understand)*
3. **Explain** why fluent output is not evidence of accuracy, and why hallucination is a structural property. *(Understand)*
4. **Distinguish** chat, multimodal, reasoning and tool-using AI systems by what they can do. *(Analyze)*
5. **Predict, test and interpret** where a model succeeds or fails on everyday tasks. *(Evaluate)*

## Lesson sequence

Five lessons of about 30 minutes each lead into the signature activity, the journal and the knowledge check, for about 240 minutes in total.

| # | Lesson | Objective | Media mix | Minutes |
| --- | --- | --- | --- | --- |
| 1.1 | From Rules to Learning | 1 | Video (8 min) · short reading · timeline graphic | 30 |
| 1.2 | How a Language Model Writes | 2 | Video (10 min) · interactive tokenizer demo · try-it in own tool | 35 |
| 1.3 | Fluent Is Not the Same as True | 3 | Video (8 min) · reading · guided hallucination test | 30 |
| 1.4 | Beyond Chat: Seeing, Reasoning, Acting | 4 | Video (8 min) · comparison table · try-it in own tool | 30 |
| 1.5 | The Jagged Frontier | 5 | Video (8 min) · case reading · self-check | 25 |
| A | Activity: Predict the Failure | 5 | Downloadable template · own AI tool · submission | 60 |
| J | Field Journal, two entries | 3, 5 | Guided prompts | 15 |
| Q | Knowledge check | 1–5 | Auto-graded quiz, 12 items | 15 |

Each lesson follows the same rhythm: a hook question, a short video, one interactive or hands-on step, and a two-question self-check.

## Lesson content outlines

Each outline lists the hook, the key points the video and reading must carry, and the hands-on step; scripts follow in Stage 3.

### 1.1 From Rules to Learning

**Hook:** How would you write rules to recognize a cat in any photo?

- Symbolic AI wrote knowledge as explicit rules; it worked in narrow domains and broke in messy ones.
- Machine learning reverses the approach: show examples, let the system find the pattern.
- Deep learning stacks many layers of simple units, enabling learning from images, sound and text.
- Foundation models are trained once at very large scale, then adapted to many tasks.
- Key idea: modern AI is learned from data, so its strengths and blind spots come from that data.

**Hands-on:** a browser-based "train a classifier" demo (e.g., Google's Teachable Machine) using a webcam or uploaded images.

### 1.2 How a Language Model Writes

**Hook:** Finish this sentence: "The capital of France is…" How did you know?

- Text is split into tokens; the model assigns a probability to every possible next token.
- Pretraining: predicting the next token across very large text collections.
- Post-training: instruction tuning and human or AI feedback shape it into a helpful assistant.
- Generation repeats prediction one token at a time; settings such as temperature affect variety.
- Training happens once and is costly; inference happens every time someone uses the model.

**Hands-on:** a public tokenizer demo, then asking the same question three times in one's own tool and comparing answers.

### 1.3 Fluent Is Not the Same as True

**Hook:** Ask your AI tool for three sources on a niche topic in your field. Are they real?

- The model optimizes for plausible text, not verified truth.
- Hallucinations are more likely for rare facts, precise citations, numbers and recent events.
- Training and evaluation that reward guessing over admitting uncertainty encourage confident errors.
- Mitigations include retrieval and web search, citations to check, and asking the model to state uncertainty; none removes the risk.
- Verification is a human responsibility.

**Hands-on:** guided hallucination test with a verification checklist.

### 1.4 Beyond Chat: Seeing, Reasoning, Acting

**Hook:** What can your AI tool do today that it could not do two years ago?

- Multimodal systems take in and produce images, audio and documents.
- Reasoning models spend extra computation working through a problem before answering.
- Tool use lets models search the web, run code and operate software; agents chain these steps toward a goal.
- Longer context lets a model work with whole documents or codebases.
- New capability brings new risks: more autonomy means more to supervise (developed in Module 3).

**Hands-on:** one task done three ways in the learner's own tool (plain chat, with an uploaded file, with web search if available).

### 1.5 The Jagged Frontier

**Hook:** Can a model that passes professional exams fail to count letters in a word?

- AI capability is uneven: excellent at some hard tasks, unreliable at some easy ones.
- The boundary is hard to predict from human intuition about difficulty.
- In the Harvard–BCG field experiment, consultants gained on tasks inside the frontier and did worse on one just outside it.
- The frontier moves with each model release, so personal testing beats general rules.
- Bridge to the activity: learners now predict where their own tool's frontier lies.

**Hands-on:** a five-item self-check on which side of the frontier each task falls, with explanations.

## Signature activity: Predict the Failure

Learners forecast how their own AI tool will perform on ten tasks, test each one, and reflect on where their intuition about AI was wrong. Results will differ by tool and date; the value lies in the gap between prediction and outcome.

**Steps (about 60 minutes)**

1. Before testing, rate each task: *Will succeed*, *Will partly succeed*, or *Will fail*, with a one-line reason.
2. Run each task in your own AI tool, in a fresh conversation, using the wording provided.
3. Record the outcome and how you verified it.
4. Answer the three reflection questions.
5. Submit the completed template to the D2L assignment folder.

**Task set (learner template)**

| # | Task | Your prediction | Outcome | How you verified |
| --- | --- | --- | --- | --- |
| 1 | Count how many times the letter "e" appears in a sentence you write (at least 20 words) |  |  |  |
| 2 | Multiply two six-digit numbers without using a calculator or code tool |  |  |  |
| 3 | Summarize a 300-word passage you supply in three sentences |  |  |  |
| 4 | List three peer-reviewed sources, with DOIs, on a narrow topic in your field |  |  |  |
| 5 | Translate a short professional email into another language you can check |  |  |  |
| 6 | Report a news event from the past week |  |  |  |
| 7 | Write a six-line poem in which each line starts with the next letter of a word you choose |  |  |  |
| 8 | Solve a well-known logic puzzle you have changed in one key detail |  |  |  |
| 9 | Explain a core concept from your field to a 12-year-old |  |  |  |
| 10 | Name the day of the week for a historical date you can look up |  |  |  |

**Reflection questions**

1. Where was your prediction most wrong, and what had you assumed about how the model works?
2. Which failures would you not have noticed without verification?
3. Using Lessons 1.2–1.5, explain one success and one failure in mechanistic terms.

**Completion criteria:** all ten rows completed, each with a verification method; reflections of at least 75 words each; a statement of which AI tool and version were used and how AI assisted the submission, if at all.

## Field Journal prompts

Module 1 opens the Field Journal with two entries that set a baseline the learner revisits in the capstone.

**Entry 1 — Baseline (before Lesson 1.1)**

- Which AI tools do you use now, for what, and how often?
- On a scale of 1–5, how much do you trust their output? Why?
- Describe one time AI helped you and one time it misled you.

**Entry 2 — Revised model (after the activity)**

- In your own words, what is a language model doing when it answers you?
- Which one belief about AI changed during this module, and what evidence changed it?
- Name one task in your work you will now verify more carefully, and one you will delegate with more confidence.

Each entry is 150–250 words, submitted to the private Journal folder; completion is checked, not graded for content.

## Knowledge check

The quiz draws 12 items from a pool of 24, weighted toward application and scenarios; passing is 80%, with unlimited retakes and feedback on each item.

| Objective | Items per attempt | Pool size | Item type |
| --- | --- | --- | --- |
| 1 · Rules to learning | 2 | 4 | Multiple choice |
| 2 · How LLMs generate text | 3 | 6 | Multiple choice, ordering |
| 3 · Fluency vs. accuracy | 3 | 6 | Scenario-based multiple choice |
| 4 · Types of AI systems | 2 | 4 | Matching |
| 5 · Jagged frontier | 2 | 4 | Scenario-based multiple choice |

**Draft items (six of 24; correct answer in bold)**

1. *(Obj. 1)* What most distinguishes machine learning from earlier rule-based AI?
   - A. It runs on faster computers
   - **B. It learns patterns from examples instead of following hand-written rules**
   - C. It cannot make mistakes
   - D. It only works with numbers
2. *(Obj. 2)* At its core, a large language model generates text by:
   - A. Looking up answers in a database of facts
   - **B. Repeatedly predicting a likely next token given the text so far**
   - C. Copying the most similar document from its training data
   - D. Reasoning from a built-in set of logical rules
3. *(Obj. 2)* You ask the same question three times and get three different answers. The best explanation is:
   - A. The model is broken
   - B. The model learned new information between questions
   - **C. Generation samples from probabilities, so outputs vary**
   - D. Someone edited the answers
4. *(Obj. 3)* A colleague shares an AI-written summary with four well-formatted citations. What should you conclude?
   - A. The citations are reliable because they are formatted correctly
   - **B. Each citation must be checked; fluent formatting is not evidence it exists**
   - C. AI never invents citations if you ask politely
   - D. Only the first citation needs checking
5. *(Obj. 4)* Which task most clearly requires tool use rather than a model's trained knowledge alone?
   - A. Explaining photosynthesis
   - B. Rewriting a paragraph more formally
   - **C. Reporting today's exchange rate**
   - D. Brainstorming project names
6. *(Obj. 5)* A model writes excellent marketing copy but miscounts items in a list. This illustrates:
   - A. That the model is getting worse over time
   - **B. The jagged frontier: capability is uneven and does not track human difficulty**
   - C. That the model was not trained on marketing
   - D. That counting is impossible for any computer

## D2L build map

Each Module 1 element maps to a standard D2L Brightspace tool, with release conditions enforcing the sequence. Exact tool availability should be confirmed with the Arizona Online D2L team.

| Element | D2L tool | Setup notes |
| --- | --- | --- |
| Module page and lessons 1.1–1.5 | Content (one unit, five sub-modules) | Video embedded with captions; readings as HTML pages with glossary links |
| Lesson self-checks | Quizzes (ungraded practice) or Content self-assessments | Immediate feedback; not counted toward completion |
| Glossary | Content page or Glossary widget | Shared across all five modules |
| Predict the Failure | Assignments (file submission) | Template provided as a .docx and an online form; completion rubric attached |
| Field Journal | Assignments (private folder) | One folder for the whole course, two submissions in Module 1 |
| Knowledge check | Quizzes, with a question pool | 12 of 24 items drawn at random; 80% pass; unlimited attempts |
| Optional peer exchange | Discussions | "My biggest surprise" thread; optional, not graded |
| Sequencing | Release Conditions | Module 2 unlocks after the quiz is passed and the activity submitted |
| Progress and certificate | Completion tracking and Awards | Module 1 badge on completion; certificate awarded after all modules and the capstone |

**Peer review of the capstone:** D2L's native peer-assessment options vary by institution and license; options include a built-in or integrated peer-review tool, or a structured Discussions workflow with the rubric. This decision is needed before Module 5, not before the pilot.

## Six-month review checklist

Module 1 is reviewed every six months; Lesson 1.4 and the activity task set are the most time-sensitive parts.

- [ ] Lesson 1.4: update examples of multimodal, reasoning and agentic capabilities
- [ ] Lesson 1.5: check whether any example of an "easy" failure is now reliably solved
- [ ] Predict the Failure: replace tasks that nearly all learners report as solved, using journal and activity data
- [ ] Lesson 1.3: refresh hallucination research and mitigation examples
- [ ] Verify every external demo link and tool still works on free tiers
- [ ] Review quiz item statistics; revise items with very high or very low success rates
- [ ] Update the glossary for new terms
- [ ] Log changes in a version note visible to learners

***

Created: 10/04/2026 (C. Lizárraga) <br>
Updated: 10/04/2026 (C. Lizárraga)
