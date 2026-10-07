# Module 1 — How Modern AI Works 

<img src="https://github.com/UA-AI2S/AI-Fundamentals/blob/main/images/How_Modern_AI_Works_Infographic.png" width=1000>

***


## Module at a glance

Module 1 gives every learner a working mental model of modern AI in about 4 hours, and ends with them testing that model against their own AI tool.

**Guiding question:** What kind of thing is this?

| Element | Decision |
| --- | --- |
| Effort budget | About 4 hours of the 20-hour course |
| Platform | D2L Brightspace, asynchronous, self-paced |
| Media mix | One 3-minute module introduction video; curated readings and YouTube videos per chapter; interactive web demos; hands-on practice with the learner's own AI tool |
| Graded work | Knowledge check (80% to pass, retakes allowed); Predict the Failure submission; two Field Journal entries |
| Prerequisite | None. Module 2 unlocks once the quiz is passed and the activity and Journal Entries 1–2 are submitted |

**Learning objectives**

By the end of Module 1, learners will be able to:

1. **Describe** the progression from rule-based AI to machine learning, deep learning and foundation models. *(Understand)*
2. **Explain** in plain language how a large language model is trained and how it generates text. *(Understand)*
3. **Explain** why fluent output is not evidence of accuracy, and why hallucination is a structural property. *(Understand)*
4. **Distinguish** chat, multimodal, reasoning and tool-using AI systems by what they can do. *(Analyze)*
5. **Predict, test and interpret** where a model succeeds or fails on everyday tasks. *(Evaluate)*

6) **Use** the SEATS check (Source, Evidence, Alternatives, Test, Stakes) to decide whether to trust an AI output. *(Apply)*

## Module structure

Module 1 opens with one 3-minute introduction video, then five self-paced chapters built on curated, freely available readings and YouTube videos, for about 240 minutes in total.

| # | Component | Objective | What learners do | Minutes |
| --- | --- | --- | --- | --- |
| 0 | Module introduction video (instructor-recorded with slides, \~3 min) | All | Watch; download the SEATS reference card; write Field Journal Entry 1 | 15 |
| 1.1 | Chapter: From Rules to Learning | 1 | Course page; one core reading; browser demo | 25 |
| 1.2 | Chapter: How a Language Model Writes | 2 | Course page; one core video; two sections of one core reading; interactive demo | 35 |
| 1.3 | Chapter: Fluent Is Not the Same as True | 3, 6 | Course page; one core video; one core reading; guided hallucination test | 30 |
| 1.4 | Chapter: Beyond Chat | 4 | Course page; one core video; one core reading; optional try-it | 25 |
| 1.5 | Chapter: The Jagged Frontier | 5 | Course page; one core reading; self-check; practical cautions | 25 |
| A | Activity: Predict the Failure | 5, 6 | Template; own AI tool; submission | 60 |
| J | Field Journal Entry 2 | 3, 5 | Guided prompts | 10 |
| Q | Knowledge check | 1–6 | Auto-graded quiz, 12 items | 15 |
|  | **Total** |  |  | **240** |

**Introduction video (script outline, \~3 minutes)**

1. *Hook (0:00–0:30):* the same question asked of an AI tool twice, producing two confident, different answers. Which one do you trust, and why? Introduce critical thinking and the SEATS check as the course's core skill.
2. *The guiding question (0:30–1:15):* What kind of thing is this? Why a mental model matters more than tool tips.
3. *The route (1:15–2:30):* five chapters, from how AI learns to where it fails.
4. *The challenge (2:30–3:00):* the Predict the Failure activity, and an invitation to start the Field Journal.

**Chapter rhythm:** each chapter has a short course-written page (hook, key points, glossary links), one **core** video or reading that every learner completes, **optional** deeper sources, one hands-on step, and a two-question self-check. Core items keep the chapter within its time budget; optional items serve learners who want more depth.

**Source selection criteria:** freely accessible without a paid subscription; authored by researchers, universities or established educators; highly cited or widely adopted in teaching; stable URL; captions available for videos. Every source carries its year so learners can judge currency.

## Critical thinking: the SEATS check

Critical thinking is the core skill of this course, because a fluent AI answer is not evidence that it is correct. You will use one short routine, the SEATS check, in every module.

| Step | Question to ask about an AI output | Module 1 example |
| --- | --- | --- |
| **S**ource | Where does this come from? What was the model trained on, and could it know this? | Asking about last week's news (Predict the Failure, task 6) |
| **E**vidence | What supports this answer? Are citations real and relevant? | Checking AI-generated references (Chapter 1.3) |
| **A**lternatives | Could this be a confident guess, a pattern match or a hallucination? | Three different answers to the same question (Chapter 1.2) |
| **T**est | Can I check it myself: another source, a calculation, my own knowledge? | Verifying the letter count or multiplication (Predict the Failure) |
| **S**takes | What happens if it is wrong, and how much checking does that justify? | A fun fact vs. a figure in a work report |

**How you will use it:** SEATS is summarized on a one-page reference card in D2L. Chapter 1.3 models it on a hallucinated citation, the activity asks you to apply it, and Journal Entry 1 records your starting point, which you revisit at the end of the course.

## Chapter 1.1 — From Rules to Learning

**Hook:** How would you write rules to recognize a cat in any photo?

**Key points:** Early AI followed hand-written rules and broke down in messy, real-world situations. Machine learning reverses the approach: systems learn patterns from examples. Deep learning stacks many layers of simple units, and foundation models are trained once at scale, then adapted to many tasks. Because modern AI learns from data, its strengths and blind spots come from that data.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Elements of AI, Chapter 1: What is AI?](https://course.elementsofai.com/) — University of Helsinki and MinnaLearn | Free online course text · ongoing | Clear, non-technical definitions; adopted by universities and governments across Europe |
| Optional | [But what is a neural network? Deep learning, chapter 1](https://www.youtube.com/watch?v=aircAruvnKk) — 3Blue1Brown | YouTube video, \~19 min · 2017 | The best-known visual introduction to neural networks |
| Optional | LeCun, Bengio & Hinton, "Deep learning," *Nature* 521, 436–444 ([doi:10.1038/nature14539](https://doi.org/10.1038/nature14539)) | Peer-reviewed review · 2015 | Foundational, highly cited overview by three Turing Award recipients |
| Optional | Bommasani et al., [On the Opportunities and Risks of Foundation Models](https://arxiv.org/abs/2108.07258) — Stanford CRFM | Report (preprint) · 2021 | Coined the term "foundation model"; read the introduction only |

**Hands-on:** Train an image classifier in your browser with [Teachable Machine](https://teachablemachine.withgoogle.com/), then test it on an image it has never seen.

## Chapter 1.2 — How a Language Model Writes

**Hook:** Finish this sentence: "The capital of France is…" How did you know?

**Key points:** A language model splits text into tokens and assigns a probability to every possible next token. Pretraining teaches this prediction on vast text collections; post-training, through instruction tuning and human feedback, turns the base model into an assistant. Because answers are generated one token at a time from probabilities, they vary. Training happens once; inference happens every time you use the model.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) — 3Blue1Brown | YouTube video, \~8 min · 2024 | Made for a general-audience exhibit at the Computer History Museum |
| Core | Lee & Trott, [Large language models, explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-explained-with) — Understanding AI | Long-form explainer · 2023 | Co-written by a journalist and a UC San Diego cognitive scientist; widely assigned in courses. Core: the word-vector and training sections only |
| Optional | [Intro to Large Language Models (1-hour talk)](https://www.youtube.com/watch?v=zjkBMFhNj_g) — Andrej Karpathy | YouTube talk, \~60 min · 2023 | Founding OpenAI member; covers training, fine-tuning, tool use and security; predates reasoning models |
| Optional | [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) — Andrej Karpathy | YouTube video, \~3.5 h · 2025 | Full training stack for a general audience; assign by chapter markers |
| Optional | Ouyang et al., [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) | Peer-reviewed (NeurIPS) · 2022 | The InstructGPT paper behind modern chat assistants; read the abstract and Figure 2 |

**Hands-on:** Type a sentence into [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) and watch the next-token probabilities change. Then ask your own AI tool the same question three times and compare the answers.

## Chapter 1.3 — Fluent Is Not the Same as True

**Hook:** Ask your AI tool for three sources on a niche topic in your field. Are they real?

**Key points:** Language models produce plausible text, not verified truth. Their errors, called hallucinations, are most likely with rare facts, citations, numbers and recent events, partly because training and evaluation reward confident guessing over admitting uncertainty. Web search and citations reduce the risk but do not remove it; verification remains your responsibility.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Why Large Language Models Hallucinate](https://www.youtube.com/watch?v=cfqtFvWOfg0) — IBM Technology | YouTube video, \~10 min · 2023 | Clear taxonomy of hallucination types and practical mitigations; widely listed in library AI guides |
| Core | Kalai, Nachum, Vempala & Zhang, [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664) — OpenAI and Georgia Tech | Preprint · 2025 | Argues hallucination follows from training and evaluation that reward guessing; core reading is the abstract and introduction |
| Optional | Ji et al., "Survey of Hallucination in Natural Language Generation," *ACM Computing Surveys* 55(12) ([doi:10.1145/3571730](https://doi.org/10.1145/3571730)) | Peer-reviewed survey · 2023 | The most cited survey on the topic; for learners who want the research landscape |
| Optional | Bender, Gebru, McMillan-Major & Shmitchell, "On the Dangers of Stochastic Parrots," FAccT ([doi:10.1145/3442188.3445922](https://doi.org/10.1145/3442188.3445922)) | Peer-reviewed · 2021 | Influential critique of fluency without grounding; frames the debate learners will meet in the media |

**Hands-on:** Repeat the hook in your own tool, then check each source in Google Scholar or a library database. Does it exist? Are the authors, year and journal correct? Does it support the claim?

## Chapter 1.4 — Beyond Chat: Seeing, Reasoning, Acting

**Hook:** What can your AI tool do today that it could not do two years ago?

**Key points:** Today's systems go well beyond chat. Multimodal models work with images, audio and documents; reasoning models spend extra computation on a problem before answering; and agents use tools such as search, code and software to complete multi-step tasks. More autonomy means more to supervise, a theme Module 3 develops.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) — IBM Technology (Maya Murad) | YouTube video, \~12 min · 2024 | Explains the shift from single models to systems that use tools, memory and planning |
| Core | [Inside the AI Index: 12 Takeaways from the 2026 Report](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report) — Stanford HAI | Institutional report summary · 2026 | Independent, data-based snapshot of current capabilities and their limits; replace with each new edition |
| Optional | [The 2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report), Technical Performance chapter — Stanford HAI | Institutional report · 2026 | Benchmark trends for reasoning, multimodal and agentic systems |
| Optional | Wei et al., [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | Peer-reviewed (NeurIPS) · 2022 | Highly cited origin of step-by-step reasoning in language models |
| Optional | Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Peer-reviewed (ICLR) · 2023 | Highly cited foundation of tool-using agents |

**Optional hands-on:** Try one task three ways in your tool (plain chat, with an uploaded file, with web search) and note what changes.

## Chapter 1.5 — The Jagged Frontier

**Hook:** Can a model that passes professional exams fail to count letters in a word?

**Key points:** AI capability is uneven: excellent at some hard tasks, unreliable at some easy ones, and the boundary rarely matches human intuition. In a study of 758 consultants, AI improved speed and quality on tasks inside this "jagged frontier" but cut correct answers by 19 percentage points on a task just outside it. Because the frontier shifts with each release, testing AI on your own tasks beats general rules.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | Mollick, [Centaurs and Cyborgs on the Jagged Frontier](https://www.oneusefulthing.org/p/centaurs-and-cyborgs-on-the-jagged) — One Useful Thing | Essay by a study co-author · 2023 | Accessible account of the experiment and the two ways people worked with AI; widely cited |
| Optional | Dell'Acqua et al., [Navigating the Jagged Technological Frontier](https://www.hbs.edu/ris/Publication%20Files/dell-acqua-et-al-2026-navigating-the-jagged-technological-frontier_5c589c8c-fbb5-458f-b285-c944746cd717.pdf), *Organization Science* | Peer-reviewed · 2026 (working paper 2023) | The published study; read the abstract and the figures |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report · 2026 | Summarizes productivity gains across studies, and why gains shrink on deeper reasoning tasks |

**Hands-on:** A five-item self-check: is each everyday task inside or outside the frontier? This leads directly into the activity.

No curated video is assigned in this chapter; the core essay carries the concept, and the activity makes it concrete.

## Before you move on: practical cautions

- **Best practice:** Treat every AI answer as a well-written first draft: useful, but unverified.
- **Common pitfall:** Trusting an answer more because it is confident, detailed or neatly formatted.
- **Limitation:** Models cannot reliably tell you when they are wrong; a confident tone is not evidence.
- **Assumption to check:** "Newer models don't hallucinate." Error rates fall with each generation, but errors persist, especially with citations, numbers and recent events.

**Takeaway:** When the stakes rise, run the full SEATS check.

## Signature activity: Predict the Failure

Predict how your AI tool will handle ten tasks, test each one, and reflect on where your expectations were wrong. Results vary by tool; what matters is the gap between prediction and outcome.

**Steps (about 60 minutes)**

1. Before testing, predict each result (succeed, partly succeed or fail) with a one-line reason.
2. Run each task in a fresh conversation.
3. Record the outcome and how you verified it.
4. Answer the reflection questions and submit in D2L.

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

1. Where was your prediction most wrong, and what had you assumed?
2. Which failures would you have missed without checking?
3. Using Chapters 1.2–1.5, explain one success and one failure. Then apply the SEATS check to one answer you would otherwise have accepted.

**Completion criteria:** all ten rows completed, each with a verification method; reflections of at least 75 words each; a statement of which AI tool and version were used and how AI assisted the submission, if at all.

## Field Journal prompts

Module 1 opens the Field Journal with two entries that set a baseline the learner revisits in the capstone.

**Entry 1 — Baseline (after the introduction video)**

- Which AI tools do you use, for what, and how often? How much do you trust them (1–5), and why?
- Describe one time AI helped you and one time it misled you.
- Rate yourself from 1 (never) to 5 (always) on each SEATS step: how often do you check source, evidence, alternatives, test and stakes before trusting an AI answer? You will re-rate yourself in Entry 10.

**Entry 2 — Revised model (after the activity)**

- In your own words, what is a language model doing when it answers you?
- Which belief about AI changed during this module, and what evidence changed it?
- Name one task you will now verify more carefully and one you will delegate more confidently.

Each entry is 150–250 words, submitted to the private Journal folder; completion is checked, not graded for content.

## Knowledge check

The quiz draws 12 items from a pool of 24, weighted toward application and scenarios, with at least two items per attempt asking learners to apply a SEATS step to a short AI output (Objective 6, drawn from the scenario rows below); passing is 80%, with unlimited retakes and feedback on each item.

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
| Introduction video and Chapters 1.1–1.5 | Content (one unit, five sub-modules) | Instructor-recorded intro video with slide deck and captions; one HTML page per chapter with external links to curated readings, YouTube videos and demos (opening in a new tab), plus glossary links |
| Chapter self-checks | Quizzes (ungraded practice) or Content self-assessments | Immediate feedback; not counted toward completion |
| Glossary | Content page or Glossary widget | Shared across all five modules |
| Predict the Failure | Assignments (file submission) | Template provided as a .docx and an online form; completion rubric attached |
| Field Journal | Assignments (private folder) | One folder for the whole course, two submissions in Module 1 |
| Knowledge check | Quizzes, with a question pool | 12 of 24 items drawn at random; 80% pass; unlimited attempts |
| Optional peer exchange | Discussions | "My biggest surprise" thread; optional, not graded |
| Sequencing | Release Conditions | Module 2 unlocks after the quiz is passed and the activity and Journal Entries 1–2 are submitted |
| Progress and certificate | Completion tracking and Awards | Module 1 badge on completion; certificate awarded after all modules and the capstone |

**Peer review of the capstone:** D2L's native peer-assessment options vary by institution and license; options include a built-in or integrated peer-review tool, or a structured Discussions workflow with the rubric. This decision is needed before Module 5, not before the pilot.

## Six-month review checklist

Module 1 is reviewed every six months; Chapter 1.4, the curated source lists and the activity task set are the most time-sensitive parts.

- [ ] Chapter 1.4: update examples of multimodal, reasoning and agentic capabilities
- [ ] Chapter 1.5: check whether any example of an "easy" failure is now reliably solved
- [ ] Predict the Failure: replace tasks that nearly all learners report as solved, using journal and activity data
- [ ] Chapter 1.3: refresh hallucination research and mitigation examples
- [ ] Verify every curated reading, YouTube video and demo still works and is free to access; replace superseded editions, such as the annual AI Index
- [ ] Review quiz item statistics; revise items with very high or very low success rates
- [ ] Update the glossary for new terms
- [ ] Review the "practical cautions" section for accuracy; log changes in a version note visible to learners


***

Created: 10/04/2026 (C. Lizárraga) <br>
Updated: 10/06/2026 (C. Lizárraga)
