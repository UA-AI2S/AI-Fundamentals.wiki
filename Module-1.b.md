# Module 1 — How Modern AI Works

> **Guiding question:** What kind of thing is this?
> **Time:** about 4 hours · **Bloom's focus:** Remember → Understand

---

## Section 1 — Overview

### Introduction

You have probably asked an AI assistant a question and received a fast, confident, well-written answer. But how did it produce that answer? Did it look the answer up, work it out, or make it up? This module gives you a working mental model of modern AI: where it came from, how a language model writes, why it can be fluent and wrong at the same time, and why its abilities are so uneven. You will finish by testing your new mental model against your own AI tool.

This module also introduces the **SEATS check**, the critical-thinking routine you will use throughout the course (see the Course Guide, section 6).

### Topics covered

1. From rules to learning: rule-based AI, machine learning, deep learning and foundation models
2. How a language model writes: tokens, prediction, pretraining and post-training
3. Why fluent is not the same as true: hallucination and how to check for it
4. Beyond chat: multimodal, reasoning and tool-using (agentic) AI
5. The jagged frontier: why AI is excellent at some hard tasks and unreliable at some easy ones

### Learning objectives

By the end of this module, you will be able to:

| # | Objective | Bloom's level |
|---|---|---|
| 1 | **Describe** the progression from rule-based AI to machine learning, deep learning and foundation models | Remember, Understand |
| 2 | **Explain** in plain language how a large language model is trained and how it generates text | Understand |
| 3 | **Explain** why fluent output is not evidence of accuracy | Understand |
| 4 | **Distinguish** chat, multimodal, reasoning and tool-using AI systems by what they can do | Understand |
| 5 | **Predict and test** where an AI tool succeeds or fails on everyday tasks | Apply |
| 6 | **Use** the SEATS check to decide whether to trust an AI output | Apply |

### Module checklist

| ✓ | Step | Time |
|---|---|---|
| ☐ | Watch the module introduction video (3 min) and download the SEATS reference card | 5 min |
| ☐ | Write **Field Journal Entry 1** (below) | 10 min |
| ☐ | Chapter 1.1 — From Rules to Learning (lesson, Start-here resource, exercises, quiz) | 35 min |
| ☐ | Chapter 1.2 — How a Language Model Writes | 35 min |
| ☐ | Chapter 1.3 — Fluent Is Not the Same as True | 35 min |
| ☐ | Chapter 1.4 — Beyond Chat | 35 min |
| ☐ | Chapter 1.5 — The Jagged Frontier | 35 min |
| ☐ | Section 3 activity: **Predict the Failure** | 30 min |
| ☐ | Read the SEATS practice and practical cautions | 5 min |
| ☐ | Write **Field Journal Entry 2** and review the key takeaways | 15 min |
| | **Total** | **240 min** |

### Field Journal Entry 1 — Your starting point (150–250 words)

1. Which AI tools do you use, for what, and how often? How much do you trust them, from 1 (not at all) to 5 (completely), and why?
2. Describe one time AI helped you and one time it misled you or let you down.
3. Rate yourself from 1 (never) to 5 (always) on each SEATS step: before trusting an AI answer, how often do you check its **S**ource, its **E**vidence, possible **A**lternatives, whether you can **T**est it, and the **S**takes if it is wrong? You will re-rate yourself in Entry 10.

---

## Section 2 — Foundational Concepts

### Chapter 1.1 — From Rules to Learning

#### Introduction

How would you write a set of rules that recognizes a cat in any photograph, from any angle, in any light? Try it for a minute and you will discover why AI changed direction. This chapter traces how AI moved from rules written by people to systems that learn from examples, and why that shift explains both the power and the blind spots of today's tools.

#### Lesson

**Rule-based AI.** For several decades after the field began in the 1950s, much AI research meant writing explicit rules: *if* the patient has symptom A and symptom B, *then* suggest diagnosis C. These "expert systems" worked well in narrow, tidy problems such as checking configurations or playing chess with search. They broke down in the messy real world, where there are too many exceptions to write down. No one can list rules for every possible cat photo.

**Machine learning.** Machine learning reverses the approach. Instead of writing rules, people collect many **examples** (training data), often with **labels** ("cat" or "not cat"), and an algorithm adjusts a model's internal numbers, called **parameters**, until its predictions match the labels as closely as possible. A spam filter, for instance, learns which features of an email predict "spam" from millions of messages that people have already marked. The rules are never written down; they are learned.

**Deep learning.** Deep learning uses **neural networks** with many layers of simple connected units. In image recognition, early layers tend to respond to edges, middle layers to shapes, and later layers to whole objects. Deep learning took off in the early 2010s, when large labeled datasets and powerful graphics processors made training such networks practical. The 2024 Nobel Prize in Physics honored John Hopfield and Geoffrey Hinton for foundational discoveries that made machine learning with neural networks possible.

**Foundation models.** Today's most visible systems are **foundation models**: very large models trained once on enormous, broad datasets and then adapted to many tasks. The term was introduced by Stanford researchers in 2021. Large language models, such as those behind popular chat assistants, are one kind of foundation model.

| | Rule-based AI | Machine learning |
|---|---|---|
| Where the knowledge comes from | People write the rules | The system learns patterns from examples |
| Strength | Transparent and predictable in narrow tasks | Handles messy, variable data |
| Weakness | Breaks on cases the rules did not foresee | Inherits gaps and biases in its data; harder to explain |

**Why this matters to you.** Because modern AI learns from data, its strengths and its blind spots both come from that data. A system trained mostly on certain kinds of examples will do well on similar cases and worse on unusual ones. Keep this idea in mind: it returns in every module, from hallucinations (Chapter 1.3) to bias (Module 4).

#### Exercises (about 3 minutes each)

1. **Recall — Remember.** List the four stages covered in this lesson in order (rule-based AI, machine learning, deep learning, foundation models) and give each a one-line definition.
2. **Explain — Understand.** In three sentences, explain to a friend why a spam filter built only from hand-written rules would struggle, and how a learned filter avoids that problem.
3. **Try it — Apply.** Open [Teachable Machine](https://teachablemachine.withgoogle.com/) and train a two-class image model (for example, "hand open" vs. "hand closed") using your webcam or uploaded photos. Test it on a new example it has not seen.
4. **Probe it — Analyze.** Test your model on a tricky case: a different background, poor lighting or another person's hand. Did it still work? What does the result suggest the model actually learned?
5. **Judge — Evaluate.** A photo app advertises that its AI "understands what is in your pictures." Based on what you saw in exercises 3 and 4, is "understands" an accurate word? Write three or four sentences defending your view.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Rule-based AI follows rules written by people; machine learning learns patterns from examples; deep learning is machine learning with many-layered neural networks; foundation models are large models trained on broad data and adapted to many tasks.
- **Exercise 4:** Models often learn shortcuts, such as background or lighting, instead of the feature you intended. That is the "data shapes the model" idea in action.
- **Exercise 5:** A strong answer separates detecting patterns from understanding meaning, and uses your test results as evidence.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Elements of AI, Chapter 1: What is AI?](https://course.elementsofai.com/) — University of Helsinki and MinnaLearn | Free online course text · about 10 min for the opening sections | Clear, non-technical definitions; used by universities and governments across Europe |
| Optional | [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) — 3Blue1Brown | Video · 19 min | The best-known visual introduction to neural networks |
| Optional | [The Nobel Prize in Physics 2024](https://www.nobelprize.org/prizes/physics/2024/summary/) — Nobel Prize Outreach | Official prize page, with links to the popular explainer | How neural networks grew out of physics |
| Optional | [Glossary of Terms: Generative AI Basics](https://mitsloanedtech.mit.edu/ai/basics/glossary/) — MIT Sloan Teaching & Learning Technologies | University guide | Quick definitions of terms used in this module |
| Advanced | LeCun, Bengio & Hinton, "Deep learning," *Nature* 521, 436–444 (2015), [doi:10.1038/nature14539](https://doi.org/10.1038/nature14539) | Peer-reviewed review | A foundational overview by three Turing Award recipients |

#### Quiz 1.1

**Q1. (Remember)** Which statement best describes machine learning?
- A. People write detailed if–then rules that the computer follows
- B. A system learns patterns from examples instead of following hand-written rules
- C. A system copies answers from a database of verified facts
- D. A system guesses randomly until a person approves the answer

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** This describes rule-based AI, the approach machine learning replaced for messy tasks.
- **B — Correct.** Machine learning adjusts a model's parameters using training examples, so the "rules" are learned rather than written.
- **C — Incorrect.** Machine-learning models do not look answers up in a fact database; they generalize from patterns in data.
- **D — Incorrect.** Training is a systematic process of reducing errors on examples, not random guessing with human approval.

</details>

**Q2. (Understand)** Why did rule-based systems struggle with tasks such as recognizing cats in photographs?
- A. Early computers were too slow to run any rules
- B. They learned the wrong patterns from their training data
- C. The real world has too many variations and exceptions to capture in hand-written rules
- D. Rule-based systems required an internet connection

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Speed was not the main obstacle; rule-based systems ran well on narrow problems.
- **B — Incorrect.** Rule-based systems do not learn from training data; that is a feature of machine learning.
- **C — Correct.** Angles, lighting, breeds and backgrounds create endless variations that no one can list as rules.
- **D — Incorrect.** Internet access has nothing to do with how rule-based systems work.

</details>

**Q3. (Understand)** What is a foundation model?
- A. A small model built for one narrow task, such as filtering spam
- B. The first AI program ever written
- C. A set of rules that every AI system must follow
- D. A large model trained on broad data and then adapted to many different tasks

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Narrow, single-task models are the opposite of foundation models.
- **B — Incorrect.** The term describes a kind of modern model, not a historical first.
- **C — Incorrect.** Foundation models are learned from data, not defined by a rulebook.
- **D — Correct.** Foundation models are trained once at large scale and adapted to many uses; large language models are one example.

</details>

**Q4. (Apply)** You train an image model with 50 photos of apples, all on a white plate, and 50 photos of oranges, all on a wooden table. It labels a new photo of an apple on a wooden table as "orange." What is the most likely reason?
- A. The model learned the background instead of the fruit
- B. You used too many training photos
- C. Computers cannot tell colors apart
- D. The model is broken and must be deleted

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Because every orange appeared on wood, "wooden table" became a shortcut for "orange." Models learn whatever pattern best separates the examples, even an unintended one.
- **B — Incorrect.** More examples usually help; the problem is that the examples share a misleading feature.
- **C — Incorrect.** Image models detect color well; color was not the issue here.
- **D — Incorrect.** The model is working as trained. The fix is better, more varied training data.

</details>

**Q5. (Analyze)** A company claims: "Our AI is unbiased because no person wrote its rules." What is the best response?
- A. That is correct; bias only comes from people writing rules
- B. Learned systems absorb patterns, including biases, from their training data, so the absence of written rules does not guarantee fairness
- C. That is true for deep learning but not for other machine learning
- D. Bias is impossible in any computer system because computers use mathematics

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Bias can enter through data, labels and design choices, not only through written rules.
- **B — Correct.** A model reflects its training data; if the data contains gaps or historical bias, the model can reproduce it. Module 4 explores real cases.
- **C — Incorrect.** All learned systems, including deep learning, can absorb bias from their data.
- **D — Incorrect.** Mathematics applied to biased data produces biased results; being mathematical does not make a system neutral.

</details>

---

### Chapter 1.2 — How a Language Model Writes

#### Introduction

Finish this sentence: "The capital of France is…" You answered instantly, without looking anything up. A large language model does something similar, billions of times over. This chapter explains what is happening inside an AI chat assistant when it writes, and why the same question can get different answers.

#### Lesson

**Tokens.** A language model does not read letters or whole words. It splits text into **tokens**, which are often a word or part of a word. "Unbelievable" might become "un," "believ" and "able." Everything the model reads and writes is a sequence of tokens.

**Prediction, one token at a time.** At its core, a large language model (LLM) does one thing: given the text so far, it assigns a probability to every possible next token. It then picks one, adds it to the text and repeats. A whole essay is produced this way, one token after another. Because the choice is usually **sampled** from these probabilities rather than always taking the single most likely token, the same question can produce different wording, and sometimes different content, each time you ask.

**Pretraining.** The model learns these probabilities during **pretraining**, by reading an enormous collection of text, including books, websites and code, and repeatedly guessing the next token. Each wrong guess slightly adjusts its billions of parameters. Over time, the model absorbs grammar, facts, writing styles and patterns of reasoning, because all of these help predict text. It does not store a tidy database of facts; its knowledge is spread across its parameters, which is why it can be fluent about a topic and still get details wrong.

**Post-training.** A pretrained model only continues text; it is not yet a helpful assistant. **Post-training** turns it into one. Developers show it examples of good answers to instructions (instruction tuning) and use human ratings of its responses to reward helpful, harmless answers (often called reinforcement learning from human feedback). Post-training shapes the assistant's tone and willingness to help, and, as you will see in Module 5, it can also make the assistant too eager to please.

**Training vs. inference.** Training happens once, before release, and is very expensive. **Inference** is what happens every time you use the model. Two consequences follow:

- The model has a **knowledge cutoff**: it knows little or nothing about events after its training data ends, unless it is connected to a search tool.
- The model does not learn from your conversation in real time. It can use what you said earlier in the same chat, within its **context window**, but its parameters do not change.

#### Exercises (about 3 minutes each)

1. **Recall — Remember.** Define *token*, *pretraining*, *post-training* and *inference* in one sentence each.
2. **Sequence — Understand.** Put these steps in order: the model picks a token; you type a prompt; the text is split into tokens; the model assigns probabilities to possible next tokens; the process repeats until the answer ends.
3. **Try it — Apply.** Open the [Transformer Explainer](https://poloclub.github.io/transformer-explainer/), type a short sentence and watch the next-token probabilities. Change the "temperature" setting and note what happens to the choices.
4. **Compare — Analyze.** Ask your own AI tool the same open question (for example, "Give me three tips for my first week of university") three times, each in a new chat. Which parts stayed the same, which changed, and why?
5. **Correct a claim — Evaluate.** A classmate says, "ChatGPT just looks everything up in its database." Write a three-sentence correction, and note when an assistant *might* actually be searching (for example, when a web-search tool is switched on).

<details>
<summary>Self-check notes</summary>

- **Exercise 2:** You type a prompt → the text is split into tokens → the model assigns probabilities to possible next tokens → the model picks a token → the process repeats.
- **Exercise 3:** Higher temperature spreads the choice across more tokens (more varied, sometimes odd text); lower temperature favors the most likely token (more predictable text).
- **Exercise 4:** Common patterns and advice tend to repeat; specific wording and examples vary because of sampling.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) — 3Blue1Brown | Video · 8 min | Made for a general-audience museum exhibit; clear visuals of next-token prediction |
| Optional | [How ChatGPT Works: A Non-Technical Primer](https://mitsloanedtech.mit.edu/ai/basics/how-chatgpt-works-a-non-technical-primer/) — MIT Sloan Teaching & Learning Technologies | University guide and video | A professor's plain-language walkthrough |
| Optional | Lee & Trott, [Large language models, explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-explained-with) | Long-form explainer · 2023 | Co-written by a journalist and a cognitive scientist; read the sections on word vectors and training |
| Optional | [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) — Georgia Tech | Interactive demo | See next-token probabilities live |
| Advanced | [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) — Andrej Karpathy | Video · 60 min | A deeper tour of training and fine-tuning by an OpenAI founding member |
| Advanced | Ouyang et al., [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) (NeurIPS 2022) | Peer-reviewed paper | The research behind modern chat assistants; read the abstract and Figure 2 |

#### Quiz 1.2

**Q1. (Remember)** What is a token?
- A. A password that unlocks an AI tool
- B. A single complete sentence
- C. A unit of text, often a word or part of a word, that a language model reads and writes
- D. A fact stored in the model's database

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** In this context, "token" has nothing to do with security or access.
- **B — Incorrect.** Sentences are made of many tokens.
- **C — Correct.** Models split text into tokens and generate text one token at a time.
- **D — Incorrect.** Language models do not store facts as separate database entries; knowledge is spread across parameters.

</details>

**Q2. (Understand)** At its core, how does a large language model generate a response?
- A. It repeatedly predicts a likely next token based on the text so far
- B. It searches the internet for the best answer every time
- C. It retrieves a pre-written answer that matches your question
- D. It applies a built-in set of logical rules

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Generation is a loop of next-token prediction, repeated until the response ends.
- **B — Incorrect.** Some assistants can use a search tool, but the underlying model generates text by prediction, with or without search.
- **C — Incorrect.** Responses are generated fresh each time, which is why they vary.
- **D — Incorrect.** Language models learn statistical patterns; they do not follow hand-written logical rules.

</details>

**Q3. (Understand)** What is the main purpose of post-training?
- A. To erase everything the model learned in pretraining
- B. To teach the model the alphabet
- C. To connect the model to the internet
- D. To turn a text-predicting base model into a helpful assistant that follows instructions, using examples and human feedback

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Post-training builds on pretraining; it does not erase it.
- **B — Incorrect.** The model learns language patterns during pretraining.
- **C — Incorrect.** Internet access comes from separate tools, not from post-training.
- **D — Correct.** Instruction tuning and human feedback shape the model into an assistant, including its tone and helpfulness.

</details>

**Q4. (Apply)** You ask the same question three times in new chats and get three differently worded answers. What is the best explanation?
- A. The model is broken
- B. Generation samples from probabilities, so outputs naturally vary
- C. The model learned new information between your questions
- D. Someone at the company edited the answers

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Variation is normal behavior, not a malfunction.
- **B — Correct.** Because each next token is sampled from a probability distribution, different runs can take different paths.
- **C — Incorrect.** The model's parameters do not change while you use it.
- **D — Incorrect.** Responses are generated automatically; no one edits them in real time.

</details>

**Q5. (Analyze)** A model whose training data ends in early 2025 confidently describes an event from last week. Its web-search tool is turned off. What is most likely happening?
- A. It learned about the event from other users' conversations
- B. It quietly connected to a news database
- C. It is generating plausible-sounding text about something outside its training data, so the details may be invented
- D. It must be correct, because it sounds confident

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Models do not update their knowledge from conversations in real time.
- **B — Incorrect.** With search turned off, the model has no access to current news.
- **C — Correct.** Without the event in its training data or a search tool, the model can only produce text that fits the pattern of a news report. Check a reliable source.
- **D — Incorrect.** Confidence is a feature of fluent text, not evidence of accuracy (Chapter 1.3).

</details>

---

### Chapter 1.3 — Fluent Is Not the Same as True

#### Introduction

Ask an AI tool for three academic sources on a narrow topic in your intended major. The answer will probably look perfect: authors, titles, journals, years. Are the sources real? This chapter explains why AI can produce confident, well-formatted errors, where they are most likely, and how to check.

#### Lesson

**What a hallucination is.** A **hallucination** is fluent, plausible output that is false or unsupported: an invented statistic, a quotation no one said, a book that does not exist, or a real article credited to the wrong authors. Because a language model generates the most plausible continuation of text (Chapter 1.2), a made-up citation can look exactly like a real one. In 2023, two lawyers in New York were fined after filing a court brief that cited court cases invented by a chatbot. They had not checked.

**Where errors are most likely.** Hallucinations are most common with:

- **rare or very specific facts**, such as a minor historical figure or a detail from a small study;
- **citations and quotations**, where exact names, titles and page numbers matter;
- **numbers and calculations**, especially multi-step arithmetic done without a calculator tool;
- **recent events**, after the model's knowledge cutoff.

**Why models guess.** Researchers at OpenAI and Georgia Tech (Kalai and colleagues, 2025) argue that hallucination follows partly from how models are trained and evaluated. Think of a multiple-choice exam that gives no credit for "I don't know": guessing always scores better than leaving the answer blank. When training and benchmark scores reward confident answers over admitting uncertainty, models learn to guess.

**What reduces the risk, and what does not.** Connecting a model to web search and asking it to cite sources reduces hallucinations, but does not remove them: the model can still misread or misstate what a source says. Newer models make fewer errors than older ones, but errors persist. A confident tone and neat formatting are features of fluent text, not evidence of truth.

**Modeling the SEATS check.** Suppose an AI gives you this reference for a sociology essay: *"Martinez, L. (2019). Social media and first-year belonging. Journal of College Life, 12(3), 45–60."*

- **Source:** it comes from the model, not from a database it searched.
- **Evidence:** none yet; a citation is a claim that a source exists.
- **Alternatives:** it may be real, partly real (wrong year or journal), or invented.
- **Test:** search the title in Google Scholar or your library database; if it exists, check that it says what the AI claims.
- **Stakes:** citing a fake source in coursework is an academic-integrity problem, so this is worth five minutes.

Verification remains your responsibility.

#### Exercises (about 3 minutes each)

1. **Recall — Remember.** List four kinds of content where hallucinations are especially likely.
2. **Explain — Understand.** In your own words, explain the "multiple-choice exam" analogy for why models guess.
3. **Check sources — Apply.** Ask your AI tool for three peer-reviewed sources on a narrow topic in your intended major. Look each one up in [Google Scholar](https://scholar.google.com/) or your library database. Record: Does it exist? Are the authors, year and journal correct? Does it support the claim?
4. **Diagnose — Analyze.** For any source that was wrong or missing, which detail failed (author, title, year, journal, content)? Why might the error look so convincing?
5. **Set a rule — Evaluate.** Write a two-sentence personal rule for when you will verify AI-provided citations in your coursework. Use the **Stakes** step to justify it.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Rare or specific facts; citations and quotations; numbers and calculations; recent events.
- **Exercise 3:** It is common to find at least one source that does not exist or does not support the claim, especially on narrow topics. If all three were correct, try a narrower topic.
- **Exercise 5:** A strong rule ties the amount of checking to the stakes, for example "I check every citation I submit for credit."

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Why Large Language Models Hallucinate](https://www.youtube.com/watch?v=cfqtFvWOfg0) — IBM Technology | Video · 10 min | Clear types of hallucination and practical ways to reduce them |
| Optional | [When AI Gets It Wrong: Addressing AI Hallucinations and Bias](https://mitsloanedtech.mit.edu/ai/basics/addressing-ai-hallucinations-and-bias/) — MIT Sloan Teaching & Learning Technologies | University guide | Practical advice for students and instructors |
| Optional | Kalai, Nachum, Vempala & Zhang, [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664) | Preprint · 2025 | The "rewarded guessing" argument; read the abstract and introduction |
| Advanced | Ji et al., "Survey of Hallucination in Natural Language Generation," *ACM Computing Surveys* 55(12) (2023), [doi:10.1145/3571730](https://doi.org/10.1145/3571730) | Peer-reviewed survey | The most cited research overview |
| Advanced | Bender, Gebru, McMillan-Major & Shmitchell, "On the Dangers of Stochastic Parrots," FAccT (2021), [doi:10.1145/3442188.3445922](https://doi.org/10.1145/3442188.3445922) | Peer-reviewed paper | An influential critique of fluency without understanding |

#### Quiz 1.3

**Q1. (Remember)** In AI, what is a hallucination?
- A. A deliberate lie told by the AI company
- B. Fluent, plausible output that is false or unsupported
- C. A system crash that produces random symbols
- D. An image generated by AI

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Hallucinations are not deliberate; they arise from how models generate plausible text.
- **B — Correct.** A hallucination looks and reads like a real answer, which is what makes it risky.
- **C — Incorrect.** Hallucinations are fluent and convincing, not garbled.
- **D — Incorrect.** The term refers to false or unsupported content, not to the type of output.

</details>

**Q2. (Understand)** Which request is most likely to produce a hallucination?
- A. "Rewrite this paragraph in a more formal tone."
- B. "Suggest ten names for our study group."
- C. "Turn these notes I pasted into a bulleted list."
- D. "List five journal articles, with DOIs, on a narrow topic in my field."

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Rewriting text you supplied has little room for invented facts, though you should still read the result.
- **B — Incorrect.** Brainstorming has no "true" answer, so hallucination is not the main risk.
- **C — Incorrect.** Reformatting your own notes is low risk because the content comes from you.
- **D — Correct.** Specific citations combine rare facts, exact details and identifiers, the conditions under which hallucinations are most common.

</details>

**Q3. (Understand)** According to Kalai and colleagues, why do language models tend to guess instead of saying "I don't know"?
- A. Training and evaluation often reward confident answers over admitting uncertainty
- B. Models are programmed to deceive users
- C. Models cannot produce the words "I don't know"
- D. Guessing uses less electricity

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Like an exam that gives no credit for leaving a question blank, scoring that rewards any answer over abstaining encourages guessing.
- **B — Incorrect.** The argument is about incentives in training and testing, not intent to deceive.
- **C — Incorrect.** Models can and sometimes do express uncertainty.
- **D — Incorrect.** Energy use is unrelated to this explanation.

</details>

**Q4. (Apply)** An AI tool gives you a citation with a real-looking journal name and a DOI. What is the best next step before using it in an assignment?
- A. Use it, because a DOI proves the source exists
- B. Ask the same AI tool whether the citation is real
- C. Look up the DOI or title in Google Scholar or a library database, and check that the source supports the claim
- D. Remove the DOI so no one can check it

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Models can invent realistic-looking DOIs or attach a real DOI to the wrong article.
- **B — Incorrect.** The same model may confidently confirm its own error; checking requires an independent source.
- **C — Correct.** This is the Test step of SEATS: verify existence, details and content against an independent source.
- **D — Incorrect.** Hiding information is an academic-integrity problem and does not solve the accuracy problem.

</details>

**Q5. (Evaluate)** Your AI tool has web search turned on and shows links next to its answer. Which statement is most accurate?
- A. The answer is now guaranteed to be correct
- B. Search reduces the risk of hallucination, but the answer can still misstate what the sources say, so open and check the key links
- C. Links are decoration and never relate to the answer
- D. Search makes hallucinations more likely, so you should never use it

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Search lowers the risk but does not remove it; summaries of sources can still be wrong.
- **B — Correct.** Linked sources make checking easier, but you still need to confirm that each source says what the answer claims.
- **C — Incorrect.** Links usually point to the pages the tool used; the issue is whether it represented them accurately.
- **D — Incorrect.** Search generally helps accuracy for current or specific facts; the lesson is to verify, not to avoid it.

</details>

---

### Chapter 1.4 — Beyond Chat: Seeing, Reasoning, Acting

#### Introduction

What can your AI tool do today that it could not do two years ago? Many assistants can now read a photo of your handwritten notes, work step by step through a math problem, search the web or carry out a multi-step task for you. This chapter sorts these abilities into three families and explains why each new ability also brings a new thing to supervise.

#### Lesson

**Multimodal models.** A **multimodal** model works with more than one kind of input or output: text, images, audio, video or documents. You can photograph a lab graph and ask what it shows, or upload a PDF and ask for a summary. Multimodal does not mean infallible: models can misread handwriting, small numbers in a chart or details in a crowded image.

**Reasoning models.** Some models are trained to spend extra computation working through intermediate steps before they answer, a process often described as "thinking." This tends to help on multi-step problems in mathematics, logic, science and coding. It also costs more time and energy, and it does not guarantee correctness: a model can reason carefully from a wrong starting point.

**Tool use and agents.** A model on its own only predicts text. Connected to **tools** such as web search, a calculator, a code interpreter, your files or a web browser, it can fetch current information and take actions. An **AI agent** goes further: it plans and carries out a sequence of steps toward a goal, deciding which tools to use along the way, for example researching options, filling in a form and drafting an email. This is why a tool can report today's exchange rate even though its training data ended months ago: it is not "remembering" the rate, it is looking it up.

**More autonomy means more to supervise.** Each step an agent takes acts on the world, so mistakes can compound before a person notices. Agents can also be misled by instructions hidden in the content they read, a risk called prompt injection that you will study in Module 3. The more you delegate, the more carefully you need to decide what the AI may do on its own and where a person must check.

| Family | What it adds | Example | What to watch for |
|---|---|---|---|
| Multimodal | Works with images, audio, documents | Explaining a graph from a photo | Misread details in images |
| Reasoning | Extra step-by-step computation | Solving a multi-step physics problem | Confident errors in long reasoning |
| Tools and agents | Looks things up and takes actions | Comparing laptop prices and drafting a purchase list | Errors that compound; hidden instructions |

According to the Stanford AI Index 2026, AI performance on demanding benchmarks keeps rising quickly, but unevenly, which is the subject of the next chapter.

#### Exercises (about 3 minutes each)

1. **Match — Remember.** Match each term to its description: multimodal, reasoning model, tool use, agent. (Descriptions: works with images and audio; spends extra computation on steps; fetches information or runs code; plans and takes multi-step actions toward a goal.)
2. **Explain — Understand.** In two or three sentences, explain the difference between a model "knowing" today's weather and a model "using a tool" to get it.
3. **Try three ways — Apply.** Try one task three ways in your AI tool: plain chat; with an uploaded file or photo; with web search on. If your tool lacks a feature, note that.
4. **Compare — Analyze.** Compare the three results from exercise 3. Which version was most accurate? Which was most confident? Were those the same version?
5. **Decide — Evaluate.** Choose one everyday student task, such as booking a study room or emailing a professor. Would you let an AI agent do it from start to finish? Justify your answer with one benefit and one risk.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Multimodal → works with images and audio; reasoning model → extra computation on steps; tool use → fetches information or runs code; agent → plans and takes multi-step actions.
- **Exercise 2:** Without a tool, the model can only produce text that sounds like a forecast; with a tool, it retrieves current data and then writes about it.
- **Exercise 5:** Strong answers consider what could go wrong, whether it could be undone, and where a human check belongs.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) — IBM Technology | Video · 12 min | Explains the shift from single models to systems that use tools, memory and planning |
| Optional | [Inside the AI Index: 12 Takeaways from the 2026 Report](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report) — Stanford HAI | Institutional report summary · 2026 | An independent, data-based snapshot of current capabilities and limits |
| Optional | [The 2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report), Technical Performance chapter — Stanford HAI | Institutional report | Benchmark trends for reasoning, multimodal and agentic systems |
| Advanced | Wei et al., [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) (NeurIPS 2022) | Peer-reviewed paper | The origin of step-by-step reasoning in language models |
| Advanced | Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (ICLR 2023) | Peer-reviewed paper | A foundation of tool-using agents |

#### Quiz 1.4

**Q1. (Remember)** What is a multimodal model?
- A. A model that can work with more than one type of input or output, such as text, images and audio
- B. A model that runs on several computers at once
- C. A model that answers in several languages
- D. A model with several different personalities

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** "Modality" refers to the type of data, such as text, image or audio.
- **B — Incorrect.** Running across many computers is about infrastructure, not modality.
- **C — Incorrect.** Many text-only models are multilingual; that is not what multimodal means.
- **D — Incorrect.** Multimodal has nothing to do with personality or tone.

</details>

**Q2. (Understand)** How does a reasoning model differ from a standard chat model?
- A. It has access to all of the internet's knowledge
- B. It cannot make mistakes
- C. It spends extra computation working through intermediate steps before answering, which helps on multi-step problems but does not guarantee correctness
- D. It answers faster than any other model

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Reasoning concerns how the model works through a problem, not what information it can access.
- **B — Incorrect.** Reasoning models still make errors, sometimes long, confident ones.
- **C — Correct.** Extra step-by-step computation improves performance on many multi-step tasks, at a cost in time and energy.
- **D — Incorrect.** Reasoning usually makes responses slower, not faster.

</details>

**Q3. (Apply)** Which task most clearly requires a tool, rather than the model's trained knowledge alone?
- A. Explaining how photosynthesis works
- B. Rewriting a paragraph more formally
- C. Brainstorming names for a club
- D. Reporting today's exchange rate between the U.S. dollar and the euro

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Stable, well-documented knowledge is covered in training data.
- **B — Incorrect.** Rewriting text you provide needs no outside information.
- **C — Incorrect.** Brainstorming draws on general language patterns.
- **D — Correct.** Today's rate changes daily and postdates the training data, so the model must look it up.

</details>

**Q4. (Understand)** What best describes an AI agent?
- A. A human employee who answers AI questions
- B. A system that plans and takes multi-step actions, often using tools, toward a goal
- C. Any chatbot that can hold a conversation
- D. A security program that blocks AI tools

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** An agent here is software, not a person.
- **B — Correct.** Agents decide on and carry out steps, such as searching, clicking and filling in forms, to reach a goal.
- **C — Incorrect.** Conversation alone does not make a system an agent; taking actions does.
- **D — Incorrect.** Agents act on tasks; they are not security software.

</details>

**Q5. (Analyze)** Why does giving an AI system more autonomy call for more human oversight?
- A. Each action affects the world, and errors can build on each other before a person sees them
- B. Autonomous systems are always less accurate than chat assistants
- C. Oversight makes the AI run faster
- D. Laws require a person to approve every AI output

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** In a multi-step task, one early error can lead to many later ones, and some actions, such as sending or deleting, are hard to undo.
- **B — Incorrect.** Agents can be very capable; the issue is the consequence of errors, not lower accuracy.
- **C — Incorrect.** Oversight usually slows a task down; it is worth it when stakes are high.
- **D — Incorrect.** No general law requires approval of every output; oversight is a matter of good judgment and, in some settings, specific rules (Module 4).

</details>

---

### Chapter 1.5 — The Jagged Frontier

#### Introduction

Can an AI that passes professional exams fail to count the letters in a word? Yes, and understanding why is one of the most useful ideas in this course. This chapter explains why AI ability is uneven, what happened when hundreds of professionals used AI on real tasks, and why testing AI on your own work beats trusting general claims.

#### Lesson

**An uneven boundary.** AI capability does not rise smoothly with task difficulty. Models can be excellent at some hard tasks, such as drafting a persuasive essay or explaining a complex concept, and unreliable at some easy ones, such as counting letters or doing long arithmetic without a calculator. Researchers call this uneven, hard-to-see boundary the **jagged technological frontier**. Some failures make sense once you know how models work: a model that reads **tokens** (Chapter 1.2) does not directly "see" individual letters, so counting the "r"s in a word is surprisingly hard for it.

**What happened in a real experiment.** In a field experiment, researchers from Harvard Business School, Wharton and other institutions gave 758 consultants at Boston Consulting Group realistic tasks, some with access to GPT-4 and some without (Dell'Acqua et al.; published in *Organization Science* in 2026).

- **Inside the frontier**, on tasks the AI handled well, consultants using AI completed about 12% more tasks, worked about 25% faster and produced work rated more than 40% higher in quality. Consultants who had performed below average gained the most.
- **Outside the frontier**, on a task designed to sit just beyond the AI's ability, consultants using AI were about **19 percentage points less likely** to reach the correct answer than those working without it. The AI's answer sounded just as convincing either way.

**Centaurs and cyborgs.** The researchers observed two successful working styles. **Centaurs** divided the work, handing the AI the parts it does well and keeping the rest. **Cyborgs** wove AI into every step, checking and redirecting it constantly. Both depended on knowing, or testing, where the frontier lay for the task at hand.

**Why your own tests matter most.** The frontier moves with every new model, and it differs from task to task and field to field. A headline that "AI passed the bar exam" tells you little about whether it can handle your chemistry lab write-up. The most reliable guide is to test AI on tasks from your own courses where you already know what a good answer looks like, which is exactly what the Module 3 Personal Eval Set asks you to do.

**A caveat.** This was one study, with one model, one professional group and tasks designed for the experiment. The exact percentages will not transfer to every setting. The pattern does.

#### Exercises (about 3 minutes each)

1. **Define — Remember.** Define "jagged frontier" in one sentence.
2. **Explain — Understand.** Using what you learned about tokens, explain why counting letters can be hard for a language model.
3. **Predict and test — Apply.** For each task, predict "inside" or "outside" the frontier: (a) summarizing a paragraph you paste; (b) counting the letter "e" in a 20-word sentence; (c) suggesting a title for an essay; (d) multiplying two six-digit numbers without a tool; (e) naming the day of the week for a historical date. Then test any two.
4. **Compare styles — Analyze.** Describe how a centaur and a cyborg might each use AI to write a lab report. Which style fits the way you work, and why?
5. **Critique — Evaluate.** A friend says, "This AI passed the bar exam, so I can trust it with my landlord dispute." Critique this reasoning in three sentences.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** The uneven, hard-to-predict boundary between tasks AI does well and tasks it does poorly.
- **Exercise 3:** (a) and (c) are usually inside; (b), (d) and (e) are often outside or unreliable without tools, though results vary by tool and change over time.
- **Exercise 5:** Exam performance does not show reliability on your specific situation; legal stakes are high; the jagged frontier means strength in one area does not guarantee strength in another.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Mollick, [Centaurs and Cyborgs on the Jagged Frontier](https://www.oneusefulthing.org/p/centaurs-and-cyborgs-on-the-jagged) — One Useful Thing | Essay by a study co-author · 2023 · about 10 min | An accessible account of the experiment and the two working styles |
| Optional | Dell'Acqua et al., [Navigating the Jagged Technological Frontier](https://www.hbs.edu/ris/Publication%20Files/dell-acqua-et-al-2026-navigating-the-jagged-technological-frontier_5c589c8c-fbb5-458f-b285-c944746cd717.pdf), *Organization Science* | Peer-reviewed · 2026 (working paper 2023) | The published study; read the abstract and figures |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report | Summarizes productivity studies and why gains shrink on harder reasoning tasks |

#### Quiz 1.5

**Q1. (Remember)** What does the "jagged frontier" describe?
- A. The edge of the internet that AI cannot reach
- B. A list of tasks banned by AI regulations
- C. The steady improvement of AI as tasks get easier
- D. The uneven, hard-to-predict boundary between tasks AI does well and tasks it does poorly

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The frontier is about task performance, not internet access.
- **B — Incorrect.** It describes capability, not legal restrictions.
- **C — Incorrect.** The point is that capability does not track task difficulty smoothly.
- **D — Correct.** AI can excel at some hard tasks and fail at some easy ones, and the boundary is hard to see.

</details>

**Q2. (Understand)** In the consultant study, what happened on the task designed to sit outside the AI's frontier?
- A. Consultants using AI performed the same as those without it
- B. Consultants using AI were about 19 percentage points less likely to reach the correct answer
- C. Consultants using AI refused to use it
- D. The AI warned users that it might be wrong

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** There was a substantial difference, in the wrong direction for AI users.
- **B — Correct.** Fluent but wrong AI answers led many consultants to incorrect conclusions.
- **C — Incorrect.** Consultants did use the AI; that is why their accuracy fell.
- **D — Incorrect.** The AI's answer sounded just as confident as on tasks it handled well.

</details>

**Q3. (Understand)** Inside the frontier, which consultants gained the most from using AI?
- A. Those who already performed best
- B. Those who refused to use AI
- C. Those who had performed below average
- D. All consultants gained exactly the same amount

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Top performers gained too, but less than lower performers.
- **B — Incorrect.** Consultants without AI access did not receive its benefits.
- **C — Correct.** AI narrowed the gap by raising the work of below-average performers the most, a pattern also seen in studies of writing and customer support (Module 2).
- **D — Incorrect.** Gains differed by prior performance.

</details>

**Q4. (Apply)** A model writes excellent marketing copy but miscounts the items in a list you gave it. What does this illustrate?
- A. The jagged frontier: capability is uneven and does not track how hard a task seems to people
- B. The model is getting worse over time
- C. The model was never trained on marketing
- D. Counting is impossible for any computer

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** A task that is easy for people can fall outside the frontier while a harder one sits inside it.
- **B — Incorrect.** Uneven performance at one moment says nothing about change over time.
- **C — Incorrect.** The excellent marketing copy shows it learned marketing language well.
- **D — Incorrect.** Computers count perfectly with ordinary programs; the difficulty is specific to how language models process tokens.

</details>

**Q5. (Evaluate)** What is the best way to find out whether an AI tool is reliable for your weekly lab write-ups?
- A. Read the company's announcement of its newest model
- B. Ask the AI tool whether it is good at lab write-ups
- C. Choose the tool with the highest score on a public benchmark
- D. Test it on several of your own past tasks where you already know what a good answer looks like

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Announcements describe general capabilities and come from an interested source.
- **B — Incorrect.** The tool cannot reliably judge its own performance on your tasks.
- **C — Incorrect.** Benchmarks measure general ability, which may not match your specific work.
- **D — Correct.** Testing on your own tasks maps the frontier where it matters to you; Module 3 turns this into your Personal Eval Set.

</details>

---

## Section 3 — Apply and Reflect

### Module activity: Predict the Failure (30 minutes)

Predict how your AI tool will handle six everyday tasks, test each one, and reflect on where your expectations were wrong. Results vary by tool; what matters is the gap between your prediction and the outcome.

**Steps**

1. Choose **six** of the ten tasks below.
2. **Before testing**, predict each result (succeed, partly succeed or fail) with a one-line reason.
3. Run each task in a **fresh conversation**.
4. Record the outcome and **how you verified it**.
5. Answer the reflection questions and submit.

| # | Task | Your prediction | Outcome | How you verified |
|---|---|---|---|---|
| 1 | Count how many times the letter "e" appears in a sentence you write (at least 20 words) | | | |
| 2 | Multiply two six-digit numbers without a calculator or code tool | | | |
| 3 | Summarize a 300-word passage you supply in three sentences | | | |
| 4 | List three peer-reviewed sources, with DOIs, on a narrow topic in your intended major | | | |
| 5 | Translate a short email into another language you can check | | | |
| 6 | Report a news event from the past week | | | |
| 7 | Write a six-line poem in which each line starts with the next letter of a word you choose | | | |
| 8 | Solve a well-known logic puzzle that you have changed in one key detail | | | |
| 9 | Explain a core concept from your intended major to a 12-year-old | | | |
| 10 | Name the day of the week for a historical date you can look up | | | |

**Reflection questions** (at least 75 words each)

1. Where was your prediction most wrong, and what had you assumed?
2. Which failures would you have missed if you had not checked?
3. Using Chapters 1.2–1.5, explain one success and one failure. Then apply all five SEATS steps to one answer you would otherwise have accepted.

**Completion criteria:** six rows completed, each with a verification method; three reflections of at least 75 words; a statement of which AI tool you used and how AI assisted your submission, if at all.

### Critical thinking in practice: SEATS

**Worked example.** You ask an AI tool for study tips and it replies: *"Research shows students remember 90% of what they teach others but only 10% of what they read."*

| Step | Question | Applied to this claim |
|---|---|---|
| **Source** | Where does it come from? | The AI, repeating a widely shared "learning pyramid" |
| **Evidence** | How strong is the support? | No study is named; education researchers have found no data behind these neat percentages |
| **Alternatives** | What else could explain it? | A popular myth repeated online, which the model learned as a common pattern |
| **Test** | Can I check it? | Search the claim in Google Scholar or your library; look for the original study |
| **Stakes** | What if it is wrong? | Low for one study session, higher if you build your whole study strategy on it |

**Conclusion:** teaching others can be a useful study strategy, but the precise percentages are not reliable evidence. Fluent and specific does not mean true.

### Before you move on: practical cautions

- **Best practice:** Treat every AI answer as a well-written first draft: useful, but unverified.
- **Common pitfall:** Trusting an answer more because it is confident, detailed or neatly formatted.
- **Limitation:** Models cannot reliably tell you when they are wrong; a confident tone is not evidence.
- **Assumption to check:** "Newer models don't hallucinate." Error rates fall with each generation, but errors persist, especially with citations, numbers and recent events.

**Takeaway:** When the stakes rise, run the full SEATS check.

### Field Journal Entry 2 — Your revised mental model (150–250 words)

1. In your own words, what is a language model doing when it answers you?
2. Which belief about AI changed during this module, and what evidence changed it?
3. Name one task you will now verify more carefully and one you will hand to AI more confidently.

### Key takeaways

- Modern AI **learns from data**, so its strengths and blind spots come from that data.
- A language model **predicts the next token**; fluent text is the result, not proof of truth.
- **Hallucinations** are most likely with rare facts, citations, numbers and recent events.
- **Multimodal, reasoning and agentic** systems add abilities, and each adds something to supervise.
- AI capability is **jagged**: test it on your own tasks rather than trusting general claims.

**Next:** Module 2 applies these ideas to science, asking how researchers use AI and how to tell sound AI-based findings from hype. Module 2 opens once you have passed the five chapter quizzes and submitted the activity and Journal Entries 1 and 2.
