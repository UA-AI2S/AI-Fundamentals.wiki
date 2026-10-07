# Module 4 — AI and Society

<p><img src="https://github.com/UA-AI2S/AI-Fundamentals/blob/main/images/AI_and_Society_Overview_Infographic.png" width=1000>

***


## Module at a glance

Module 4 widens the lens from the individual to society: who gains and who bears the costs of AI in work, fairness, information, the environment and governance, and how to judge the evidence, in about 4 hours.

**Guiding question:** Who benefits, who bears the costs, and how do we know?

| Element | Decision |
| --- | --- |
| Effort budget | About 4 hours of the 20-hour course |
| Platform | D2L Brightspace, asynchronous, self-paced; unlocked after Module 3 |
| Media mix | One instructor-recorded introduction video (\~3 min, with slides); curated readings and YouTube videos per chapter, linked from D2L; hands-on lab |
| Graded work | Knowledge check (80% to pass, retakes allowed); Provenance and Footprint Lab submission; Personal Eval Set re-run; two Field Journal entries |
| Tone | Balanced: each chapter presents documented benefits, documented harms and open questions, without advocacy |

**Learning objectives**

By the end of Module 4, learners will be able to:

1. **Distinguish** a job's exposure to AI from actual job loss or change, using current evidence. *(Analyze)*
2. **Analyze** a documented case of algorithmic bias: its source, its effects and its remedy. *(Analyze)*
3. **Apply** provenance and verification tools to judge whether media is authentic or synthetic. *(Apply)*
4. **Estimate** the energy footprint of an AI workflow with stated uncertainty, and place it in context. *(Evaluate)*
5. **Compare** major approaches to governing AI and identify which apply to their own work. *(Analyze)*

6) **Apply** the SEATS check to claims about AI's social effects. *(Apply)*

## Module structure

Module 4 follows the course pattern: one 3-minute introduction video, five curated chapters, one lab and a short re-run of the Personal Eval Set, for about 240 minutes in total.

| # | Component | Objective | What learners do | Minutes |
| --- | --- | --- | --- | --- |
| 0 | Module introduction video (instructor-recorded with slides, \~3 min) | All | Watch; write Field Journal Entry 7 | 15 |
| 4.1 | Chapter: Work and the Economy | 1 | Course page; two short core readings | 25 |
| 4.2 | Chapter: Bias and Fairness | 2 | Course page; one core video; one core reading; hiring and lending cases | 35 |
| 4.3 | Chapter: The Information Ecosystem | 3 | Course page; two short core readings; education example; optional hands-on | 25 |
| 4.4 | Chapter: The Material Footprint | 4 | Course page; two short core readings | 25 |
| 4.5 | Chapter: Governing AI | 5 | Course page; two core readings (EU and U.S.); EU–U.S. comparison; hiring-tool check; practical cautions | 30 |
| A | Activity: Provenance and Footprint Lab | 3, 4, 6 | Verify three media items; estimate a workflow's energy use | 50 |
| E | Personal Eval Set re-run | — | Re-run 6 items (optionally add one); note changes | 10 |
| J | Field Journal Entry 8, with charter draft | All | Guided prompts; wider-responsibility note | 10 |
| Q | Knowledge check | 1–6 | Auto-graded quiz, 12 items | 15 |
|  | **Total** |  |  | **240** |

**Introduction video (script outline, \~3 minutes)**

1. *Hook (0:00–0:30):* one AI system, four people: a worker whose job changes, a patient scored by an algorithm, a voter who sees a fake video, and a town hosting a new data center.
2. *The guiding question (0:30–1:15):* who benefits, who bears the costs, and how do we know?
3. *The route (1:15–2:30):* work, fairness, information, the planet and governance, each with evidence on both sides.
4. *The challenge (2:30–3:00):* the Provenance and Footprint Lab, and a reminder to re-run the Personal Eval Set.

**Balance principle:** every chapter presents documented benefits, documented harms and open questions, and labels evidence by tier, so learners from any background or viewpoint can engage with the material and reach their own conclusions.

**Critical thinking in this module (SEATS check).** Claims about AI's social effects often outrun the evidence:

- **Source:** who makes the claim, and what is their interest?
- **Evidence:** measured exposure or measured job loss? Independent or company figures?
- **Alternatives:** what does the strongest opposing view argue?
- **Test:** check provenance, compare sources, recompute estimates.
- **Stakes:** who is harmed if the claim is wrong, such as an applicant, a borrower or a voter?

## Chapter 4.1 — Work and the Economy

**Hook:** If AI can do part of your job, does that mean your job is at risk, or that it is about to change?

**Key points:** *Exposure*, how many of a job's tasks AI could affect, is not the same as *displacement*, jobs actually lost. The ILO estimates that about one in four workers worldwide have some generative-AI exposure, but only 3.3% fall in the highest group, with higher exposure for women and for clerical work. Early U.S. payroll data point to a narrower effect: hiring of 22- to 25-year-olds in the most exposed occupations has fallen behind that of their peers, while experienced workers have held steady. Where AI complements workers, employment is flat or rising; overall effects remain small and uncertain.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Generative AI and jobs: A refined global index of occupational exposure](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure) — International Labour Organization (Working Paper 140) | Intergovernmental report · 2025 | The most authoritative global view; read the summary page and key findings |
| Core | [No widespread displacement, but the AI employment gap for young workers has widened](https://digitaleconomy.stanford.edu/news/canariesaug26/) — Stanford Digital Economy Lab | Research update · 2026 | The latest results from the "Canaries in the Coal Mine" study, with careful caveats |
| Optional | Brynjolfsson, Chandar & Chen, [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) | Working paper (revised 2026) | The full study, using payroll records for millions of U.S. workers |
| Optional | Eloundou, Manning, Mishkin & Rock, "GPTs are GPTs: Labor market impact potential of LLMs," *Science* 384, 1306–1308 ([doi:10.1126/science.adj0998](https://doi.org/10.1126/science.adj0998)) | Peer-reviewed · 2024 | Highly cited task-exposure study used by much of the later research |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report · 2026 | Productivity, adoption and investment trends in one place |

**Hands-on:** For your own occupation, mark which tasks AI could affect, complement or leave untouched. Is your job more "exposed" or more "augmented"?

## Chapter 4.2 — Bias and Fairness

**Hook:** An algorithm never sees anyone's race, yet it systematically underestimates how sick some patients are. How can that happen?

**Key points:** Bias usually enters through data and design choices, not explicit intent. *Proxy variables* can carry it: a U.S. health algorithm used past spending as a stand-in for need, so Black patients with the same risk score were sicker than white patients. *Unrepresentative data* can cause unequal accuracy, as in facial-analysis systems that misclassified darker-skinned women far more often than lighter-skinned men. Audits by group reveal what overall accuracy hides, and fixes exist, although fairness also involves value judgments.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | Buolamwini, [How I'm fighting bias in algorithms](https://www.youtube.com/watch?v=UG_X_7g63rY) — TED | YouTube talk, \~9 min · 2016 | An MIT researcher's first-hand account of the "coded gaze" that led to the Gender Shades audit |
| Core | Obermeyer, Powers, Vogeli & Mullainathan, "Dissecting racial bias in an algorithm used to manage the health of populations," *Science* 366, 447–453 ([doi:10.1126/science.aax2342](https://doi.org/10.1126/science.aax2342)) | Peer-reviewed · 2019 | Landmark, highly cited case study of proxy bias and its remedy; read the abstract and summary |
| Optional | Buolamwini & Gebru, [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a.html), FAT\* 2018 | Peer-reviewed · 2018 | The audit itself, one of the most cited papers in AI fairness |
| Optional | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the "fair, with harmful bias managed" characteristic | Government framework · 2023 | How a standards body defines and manages bias in practice |

**Cases in hiring and lending (bridge to Chapter 4.5).** The EU AI Act classes hiring and credit as high-risk; these cases show why.

| Case | Domain | What happened | Status | Governance link | Source |
| --- | --- | --- | --- | --- | --- |
| Amazon's experimental résumé screener (2014–2017) | Hiring | Trained on a decade of mostly male applicants' résumés, it downgraded résumés containing the word "women's"; fixes could not guarantee it would not find other biased signals, so it was abandoned | Never used as the sole basis for decisions; project ended | Biased training data, the same mechanism as Gender Shades; would fall under EU high-risk rules today | [Reuters](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-idUSKCN1MK08G/) |
| *Mobley v. Workday* (2023–present) | Hiring | A job seeker alleges that an AI screening tool used by many employers rejected applicants over 40 (and on other protected grounds); the court let the age claims proceed as a collective action and ruled in March 2026 that age-discrimination law covers applicants | Ongoing; no finding of liability yet | U.S. approach: existing anti-discrimination law applied to AI, including to software vendors | [Court order (2025)](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00770/pdf/USCOURTS-cand-3_23-cv-00770-1.pdf) |
| New York City Local Law 144 (in force July 2023) | Hiring | Employers using automated hiring tools for NYC jobs must commission an annual independent bias audit, publish a summary and notify candidates | In force; a December 2025 state audit found enforcement weak | First U.S. law mandating bias audits; a local example of transparency rules | [NY State Comptroller audit](https://www.osc.ny.gov/state-agencies/audits/2025/12/02/enforcement-local-law-144-automated-employment-decision-tools) |
| Bartlett, Morse, Stanton & Wallace, "Consumer-lending discrimination in the FinTech era," *Journal of Financial Economics* (2022) | Lending | Latinx and Black borrowers with the same credit risk paid higher U.S. mortgage interest rates, costing them over $450 million a year; algorithmic FinTech lenders showed similar or smaller gaps than traditional lenders, depending on the loan type | Peer-reviewed evidence | Algorithms can reduce but not remove bias; credit scoring is EU high-risk, and U.S. fair-lending law already prohibits disparate impact | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0304405X21002403) |

**Discussion prompt (optional):** if a hiring tool screened out older applicants, who should be responsible: the vendor, the employer or both? How would the EU and U.S. approaches in Chapter 4.5 answer?

**Hands-on:** Ask your AI tool to describe five professionals (a nurse, an engineer, a CEO, a teacher, a pilot). Note any patterns in gender, age or background, then ask the tool to explain them.

## Chapter 4.3 — The Information Ecosystem

**Hook:** A dramatic video of a public figure is spreading online. You have two minutes before you share it. What do you check?

**Key points:** Realistic synthetic images, audio and video are now cheap to make, and "AI detectors" are unreliable on their own. *Content provenance* takes another approach: Content Credentials attach a signed record of who made a file and how it was edited. Their presence shows origin, but their absence proves nothing. AI is also changing news habits: in 2026, 10% of people worldwide used AI chatbots for news each week (16% of under-35s), chatbot users clicked through to sources less often, and trust in news stood at 37%. Check the source before the content, and look for the same claim elsewhere.

**Education example: detecting AI-written work.** Many schools and universities have tried to police AI use with AI-text detectors, but these tools guess from writing style; they do not verify where a text came from. In a Stanford study, seven widely used detectors labeled more than half of essays written by non-native English speakers as AI-generated, while judging essays by U.S. eighth graders accurately, and light rewording of AI text was enough to evade them. A detector score is therefore weak evidence, and acting on it alone can penalize honest students. Better practice mirrors provenance for media: look for a record of how the work was made (drafts, version history, a conversation with the student) and apply the Source and Alternatives steps of SEATS before drawing conclusions. *Optional reading:* Liang et al., ["GPT detectors are biased against non-native English writers"](<https://www.cell.com/patterns/fulltext/S2666-3899(23)00130-7>), *Patterns*, 2023 (peer-reviewed).

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Digital News Report 2026: Overview and key findings](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary) — Reuters Institute, University of Oxford | Annual survey report · 2026 | The leading global survey of news use, covering nearly 100,000 people in 48 countries, including AI chatbots for news |
| Core | [Content Credentials](https://contentcredentials.org/) — C2PA and the Content Authenticity Initiative | Open standard and public tool · current | Plain explanation of provenance, plus the free verification tool used in the lab |
| Optional | [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html) — C2PA | Technical standard explainer · current | How provenance records are created and verified, for learners who want depth |
| Optional | [AI and the Future of News](https://reutersinstitute.politics.ox.ac.uk/ai-journalism-future-news) — Reuters Institute | Research collection · ongoing | Ongoing research on how newsrooms and audiences use AI |

**Optional hands-on:** Spend five minutes checking one viral image or claim: who posted it first, do reliable outlets report it, and does it carry Content Credentials?

## Chapter 4.4 — The Material Footprint

**Hook:** Is asking an AI a question like boiling a kettle, or like running a refrigerator for a day? How would you find out?

**Key points:** A single text prompt uses little energy: Google reports about 0.24 watt-hours and 0.26 milliliters of water for its median prompt, though experts note that such figures depend on what is counted. Images, and especially video, use far more. At global scale the totals are large: data centers used about 485 TWh of electricity in 2025, projected to reach about 950 TWh by 2030, roughly 3% of world demand. Impacts concentrate where data centers cluster, and the footprint also includes chips, minerals and electronic waste. Good estimates state their assumptions and give a range.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Key Questions on Energy and AI — Executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) — International Energy Agency | Intergovernmental report · 2026 | The most authoritative global estimates of data-center electricity use, updated from the 2025 report |
| Core | [Measuring the environmental impact of AI inference](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference) — Google Cloud | Company disclosure · 2025 | The first detailed per-prompt measurement from a major provider; read alongside its critiques |
| Optional | Elsworth et al., [Measuring the environmental impact of delivering AI at Google scale](https://arxiv.org/abs/2508.15734) | Technical paper (preprint) · 2025 | The method behind the per-prompt figures, including how system boundaries change results |
| Optional | [Energy and AI](https://www.iea.org/reports/energy-and-ai) — International Energy Agency | Intergovernmental report · 2025 | The full report, with regional detail and energy-supply scenarios |
| Optional | Luccioni, Jernite & Strubell, [Power Hungry Processing: Watts Driving the Cost of AI Deployment?](https://arxiv.org/abs/2311.16863), ACM FAccT 2024 | Peer-reviewed · 2024 | Independent measurements showing image generation uses far more energy than text tasks |

**Hands-on:** Estimate your weekly prompts, multiply by a low and a high per-prompt figure from the readings, and compare the range with an everyday activity.

## Chapter 4.5 — Governing AI

**Hook:** Your organization wants to use AI to screen job applicants. Which rules apply, and who decides?

**Key points:** Most governments agree that rules should scale with risk, but they differ on who sets the rules and whether the rules are binding. The European Union and the United States show the two main models.

*European Union: one binding, risk-based law.* The AI Act sorts AI uses into tiers: banned practices; high-risk uses such as hiring, credit and education (see Chapter 4.2), which require risk management, documentation and human oversight; transparency duties, such as labeling AI-generated content; and minimal-risk uses with no new duties. Bans, an AI-literacy duty and rules for general-purpose models already apply. Transparency duties began on 2 August 2026, and after the 2026 Digital Omnibus amendment most high-risk duties start in December 2027.

*United States: voluntary federal risk management plus targeted state and city laws.* There is no comprehensive federal AI law. At the federal level, risk management is voluntary, through the NIST AI Risk Management Framework (Govern, Map, Measure, Manage), while existing anti-discrimination and consumer-protection laws still apply to AI. Binding AI-specific rules come mostly from states and cities and target specific harms, such as New York City's bias audits for hiring tools (see Chapter 4.2) and California's transparency law for frontier models, in force since January 2026. Colorado passed the first comprehensive, EU-style state law in 2024 but, before it took effect, repealed and replaced it in May 2026 with a narrower law on automated decision-making in consequential decisions, effective January 2027. A December 2025 executive order directs federal agencies to challenge state AI laws, but an executive order cannot by itself preempt state law, and the conflict remained unresolved in September 2026.

For most people, AI governance arrives through an employer's or institution's AI policy, which sits on top of these laws.

**EU and U.S. compared (as of September 2026).**

| Dimension | European Union | United States |
| --- | --- | --- |
| Basic model | One comprehensive, binding law that classifies AI by risk | A patchwork: voluntary federal framework plus targeted state and city laws |
| Who sets the rules | EU institutions; national authorities enforce | States and cities; federal agencies through existing laws |
| How risk is handled | Legal tiers: prohibited, high-risk, transparency, minimal | Voluntary NIST AI RMF; some state laws cover "consequential decisions" |
| Hiring tools (this chapter's hook) | High-risk: risk management, documentation and human oversight, from December 2027 | Depends on location: for example, bias audits and notices in New York City, and notice and a right to human review in Colorado from 2027; federal anti-discrimination law always applies |
| AI-generated content | EU-wide transparency and labeling duties from August 2026 | No national labeling rule; a mix of state laws |
| Direction in 2026 | Simplification and delay through the Digital Omnibus | Narrower state laws and a federal push to preempt them |

Neither model is simply "strict" or "light": the EU trades flexibility for one predictable rulebook, while the U.S. trades predictability for local experimentation. For other countries, see the optional reference appendix at the end of this module.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [EU AI Omnibus enters into force, amending the AI Act](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act) — White & Case | Legal analysis · 2026 | Clear, current summary of what the EU AI Act requires and when, after the 2026 amendment |
| Core | [Where State AI Legislation Stands Half Way Into 2026](https://www.techpolicy.press/where-state-ai-legislation-stands-half-way-into-2026/) — Tech Policy Press | Policy analysis · 2026 | The U.S. state–federal picture, including the preemption effort |
| Optional | [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — NIST | Government framework · 2023 (revision in progress) | The voluntary U.S. risk-based framework: Govern, Map, Measure, Manage |
| Optional | [Colorado pulls back on AI regulation](https://www.dlapiper.com/en-us/insights/publications/2026/05/colorado-pulls-back-on-ai-regulation) — DLA Piper | Legal analysis · 2026 | Case study: why the first EU-style U.S. state law was replaced before it took effect |
| Optional | [State AI laws under federal scrutiny](https://whitecase.com/insight-alert/state-ai-laws-under-federal-scrutiny-key-takeaways-executive-order-establishing) — White & Case | Legal analysis · 2026 | What the December 2025 executive order can and cannot do to state laws |
| Optional | Regulation (EU) 2024/1689, the AI Act (Article 4 on AI literacy) | Legislation · 2024, amended 2026 | The primary source, for learners who want the legal text |

**Hands-on (hiring-tool check):** Apply both models to the hook. List what the EU would require of an AI tool that screens job applicants, then what applies where you work (your U.S. state or city, or, outside the U.S., your country using the appendix). Which approach better protects applicants, and which is easier for an organization to follow? Finally, does your employer or institution have an AI-use policy, and what does it require?

**Currency note:** this chapter is the most time-sensitive in the course. Facts are stated as of September 2026 and must be checked at every six-month review.

## Before you move on: practical cautions

- **Best practice:** Ask who is affected by an AI system, not only how well it performs on average.
- **Common pitfall:** Treating one striking statistic about jobs, energy or bias as the whole story.
- **Limitation:** Much evidence on AI's social effects is early, local or produced by interested parties, and laws differ by country and change quickly.
- **Assumption to check:** "AI is neutral because it is mathematical." Models reflect the data, design choices and incentives behind them.

**Takeaway:** For claims about society, the Source and Alternatives steps of SEATS matter most.

## Activities

Module 4 has one two-part lab and a short re-run of the Personal Eval Set started in Module 3.

### Provenance and Footprint Lab (about 50 minutes)

**Part A — Provenance (25 minutes).** Learners choose two of the six provided test images below (at least one with Content Credentials and one without), then add one item they find themselves.

1. Upload each image to the free [Content Credentials verify tool](https://contentcredentials.org/verify) and record what it shows.
2. For each item without credentials, use lateral reading: who first posted it, and do reliable sources confirm it?
3. Complete the provenance log.

| Item | Credentials found? | What they say (creator, tools, AI use) | Other evidence checked | Your judgment and confidence |
| --- | --- | --- | --- | --- |
| 1 (provided) |  |  |  |  |
| 2 (provided) |  |  |  |  |
| 3 (your choice) |  |  |  |  |

**Provided test image set.** Course staff create all six images themselves, avoid identifiable people, and release them under a Creative Commons license, so there are no rights questions. In D2L, learners see only the number and the neutral title. The last two columns are the instructor key, which is released after submission.

| # | Title shown to learners | How staff create it | What the verify tool should show | Lesson |
| --- | --- | --- | --- | --- |
| 1 | Saguaro at sunrise | Photo taken with a phone that signs captures (Google Pixel 10 or later), unedited | Credentials signed at capture: device and date | Credentials confirm origin, not whether a picture is meaningful or true in context |
| 2 | Saguaro, edited | Image 1 edited in Photoshop with Generative Fill (for example, a sign removed), exported with Content Credentials on | Edit history, an AI-generated ingredient, and image 1 as the original | Credentials can record editing, including AI edits, without making an image "fake" |
| 3 | Desert flood | Photorealistic image generated in ChatGPT | Credentials stating AI generation by OpenAI | Credentials can label synthetic content |
| 4 | Lecture hall at night | Photorealistic image generated in Adobe Firefly | Credentials stating AI generation by Adobe | Different generators, same open standard |
| 5 | Desert flood (shared) | Image 3 captured by screenshot and re-sent through a messaging app | No credentials found | Credentials are easily stripped; their absence does not prove an image is authentic |
| 6 | Monsoon street | Genuine photo from a phone that does not sign captures, published with a caption on a public course page so it can be traced | No credentials found | Absence does not prove an image is fake; lateral reading leads to the original post |

At each six-month review, staff re-verify all six images, because signing devices, generators and the verify tool change often.

**Part B — Footprint (25 minutes).** Learners estimate the energy use of one AI workflow they actually use, such as a weekly report drafted with AI or a month of image generation.

1. Describe the workflow and count the prompts or generations per month.
2. Choose a low and a high per-item energy figure from the Chapter 4.4 readings, and say why.
3. Calculate a monthly range in watt-hours and convert it to an everyday comparison.
4. State two assumptions that most affect the result and one thing the estimate leaves out (for example, training, hardware or water).

**Completion criteria:** provenance log complete for three items; footprint estimate with a low–high range, units and stated assumptions; a 200-word reflection, organized by the five SEATS steps, on what was easy and hard to verify or estimate.

### Personal Eval Set re-run (about 15 minutes)

Learners re-run their 6 test items from Module 3, ideally in the same tool, and record new scores alongside the old ones.

- Note any score that changed and a possible reason (tool update, different wording, or chance).
- Optionally, add one new item inspired by Module 4, for example a task that touches fairness or verification.

Completion is checked; the results feed the capstone in Module 5.

## Field Journal prompts

Module 4 adds Entries 7 and 8, which ask learners to place their own AI use in a wider social context.

**Entry 7 — My stake (after the introduction video)**

- Which of this module's five areas affects you most directly, and which do you know least about?

**Entry 8 — Weighing costs and benefits (after the lab)**

- How did the lab change how you see your own AI use?
- For one issue in this module, state the strongest argument on each side and the evidence you would need to decide.
- Name one practice you will adopt as a result.

**Charter draft (5 minutes):** In two or three sentences, state one commitment to wider responsibility, for example checking provenance before sharing or following your organization's AI policy. It becomes Section 6 of your capstone charter.

Each entry is 150–250 words, submitted to the private Journal folder; completion is checked, not graded for content.

## Knowledge check

The quiz draws 12 items from a pool of 24, mostly scenario-based, with at least two items per attempt asking learners to apply a SEATS step (Objective 6, drawn from the scenario rows below); passing is 80%, with unlimited retakes and feedback on each item.

| Objective | Items per attempt | Pool size | Item type |
| --- | --- | --- | --- |
| 1 · Exposure vs. displacement | 2 | 4 | Scenario-based multiple choice |
| 2 · Bias cases | 3 | 6 | Scenario-based multiple choice |
| 3 · Provenance and verification | 2 | 4 | Scenario-based multiple choice |
| 4 · Footprint estimation | 2 | 4 | Calculation, multiple choice |
| 5 · EU and U.S. governance approaches | 3 | 6 | Multiple choice, matching |

**Draft items (six of 24; correct answer in bold)**

1. *(Obj. 1)* A report says 25% of workers are in occupations "exposed" to generative AI. The most accurate interpretation is:
   - A. One in four jobs will disappear
   - **B. Some tasks in those jobs could be affected, which may change the jobs rather than eliminate them**
   - C. Those workers already use AI daily
   - D. Only low-skilled jobs are affected
2. *(Obj. 2)* A health algorithm used past spending on care to predict who needed extra help. Why did this produce racial bias?
   - A. The algorithm used race as an input
   - **B. Less had historically been spent on equally sick Black patients, so spending was a biased proxy for need**
   - C. The training data was too large
   - D. Doctors overrode the algorithm
3. *(Obj. 3)* An image has no Content Credentials. What can you conclude?
   - A. It is AI-generated
   - B. It is authentic
   - **C. Nothing yet; many tools do not add credentials and they can be removed, so other checks are needed**
   - D. It was edited
4. *(Obj. 4)* You send about 200 text prompts a week, and estimates range from 0.2 to 3 Wh per prompt. Your weekly range is:
   - A. 0.2 to 3 Wh
   - **B. 40 to 600 Wh**
   - C. 200 to 3,000 Wh
   - D. It cannot be estimated
5. *(Obj. 5)* Under the EU AI Act as amended in 2026, when do most obligations for stand-alone high-risk systems, such as AI used in hiring, apply?
   - A. They already applied in 2024
   - B. 2 August 2026
   - **C. 2 December 2027**
   - D. They were removed
6. *(Obj. 5)* Which statement best describes U.S. AI governance as of late 2026?
   - A. A single comprehensive federal AI law applies nationwide
   - **B. There is no comprehensive federal AI law; state laws apply, and federal efforts to preempt them remain unresolved**
   - C. AI is unregulated at every level
   - D. The EU AI Act applies directly to all U.S. companies

**Maintenance note:** items 5 and 6 depend on current law and must be checked at every review.

## D2L build notes and review checklist

Module 4 reuses the course D2L structure; the new elements are six provided test images for the lab and a time-stamped governance chapter.

| Element | D2L tool | Setup notes |
| --- | --- | --- |
| Introduction video and Chapters 4.1–4.5 | Content (one unit, five sub-modules) | Instructor-recorded video with slides and captions; external sources linked in a new tab; Chapter 4.5 shows an "accurate as of" date; the international comparison is a separate optional appendix page, not assessed in the quiz |
| Lab test images | Content (downloadable files) | Six staff-created images under a Creative Commons license (camera, edited, two AI-generated, stripped, unsigned); the instructor key is kept in an instructor-only folder |
| Provenance and Footprint Lab | Assignments (file submission) | Provenance log and footprint worksheet as .docx and spreadsheet; completion rubric |
| Personal Eval Set re-run | Assignments (file submission) | Learners upload the updated template from Module 3 |
| Field Journal Entries 7–8 | Assignments (private folder) | Same course-wide journal folder |
| Knowledge check | Quizzes, with a question pool | 12 of 24 items; 80% pass; unlimited attempts; governance items flagged for review |
| Sequencing | Release Conditions | Module 4 unlocks after Module 3; Module 5 unlocks after the quiz is passed and the lab, the re-run and Journal Entries 7–8 are submitted |

**Six-month review checklist**

- [ ] Chapter 4.5: update EU AI Act dates, U.S. federal and state status, the NIST framework revision, Colorado's and other state laws, the preemption effort, and every row of the appendix table; refresh quiz items 5 and 6
- [ ] Chapter 4.1: replace with the newest ILO, Stanford and AI Index findings; Chapter 4.2: update the status of Mobley v. Workday and NYC Local Law 144 enforcement
- [ ] Chapter 4.4: update IEA figures and any new per-prompt disclosures from AI providers
- [ ] Chapter 4.3: update to the newest Reuters Institute Digital News Report; confirm the Content Credentials tool still works
- [ ] Confirm the lab's test images still verify as expected
- [ ] Verify every link and video; review quiz item statistics
- [ ] Review the "practical cautions" section for accuracy; log changes in a learner-visible version note


## Appendix — AI governance beyond the EU and U.S. (optional reference)

This appendix supports the Chapter 4.5 hands-on step for learners outside the United States and for anyone who wants a wider view. It is not assessed in the knowledge check. Facts are stated as of September 2026 and are checked at every six-month review.

Beyond the EU and U.S., countries take three broad approaches: a comprehensive framework law (South Korea), targeted binding rules on specific uses (China), and guidelines plus existing laws (India, the UK, Japan), with Brazil's comprehensive bill still in the legislature.

| Jurisdiction | Approach | Main instruments | Status | Source |
| --- | --- | --- | --- | --- |
| China | Targeted, binding administrative rules from the internet regulator (CAC) | Generative AI Interim Measures (2023); mandatory labeling of AI-generated content (Sept 2025); rules for human-like AI companions (July 2026) | In force; no single national AI law | [White & Case](https://www.whitecase.com/insight-our-thinking/ai-watch-global-regulatory-tracker-china) |
| South Korea | Comprehensive framework law, promotion-first | AI Basic Act | In force since 22 Jan 2026; one-year grace period before fines | [U.S. International Trade Administration](https://www.trade.gov/market-intelligence/south-korea-ai-basic-act) |
| Japan | Promotion law with no penalties | AI Promotion Act (2025) | In force; relies on guidance and cooperation | [CASRAI comparison](https://casrai.org/compare/korea-japan-taiwan-ai-basic-acts-compared) |
| India | Principles-based guidelines plus existing IT law | India AI Governance Guidelines (Nov 2025); 2026 IT Rules amendments on deepfakes and synthetic content | No standalone AI law; binding rules for platforms on synthetic content | [Government of India guidelines](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc2025115685601.pdf) |
| United Kingdom | Sector-led, using existing regulators | 2023 AI White Paper principles; data, financial and online-safety laws; planned regulatory sandboxes | No AI-specific statute or government AI bill | [Bird & Bird tracker](https://www.twobirds.com/en/capabilities/artificial-intelligence/ai-legal-services/ai-regulatory-horizon-tracker/uk) |
| Brazil | Comprehensive, risk-based bill (EU-inspired) | Bill PL 2338/2023 | Passed the Senate (Dec 2024); still in the Chamber of Deputies | [Library of Congress](https://www.loc.gov/item/global-legal-monitor/2025-05-23/brazil-senate-advances-discussions-on-bill-to-regulate-ai-use/) |

Two cross-cutting patterns are worth noticing: labeling or disclosure of AI-generated content is emerging almost everywhere, and most frameworks pair rules with explicit support for their domestic AI industries.


*** 
Created: 10/04/2026 (C. Lizárraga) <br>
Updated: 10/06/2026 (C. Lizárraga)