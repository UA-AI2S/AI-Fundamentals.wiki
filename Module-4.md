# Module 4 — AI and Society: Design (Stage 2)

Oct 4, 2026 · @Carlos Lizarraga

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

## Module structure

Module 4 follows the course pattern: one 3-minute introduction video, five curated chapters, one lab and a short re-run of the Personal Eval Set, for about 240 minutes in total.

| # | Component | Objective | What learners do | Minutes |
| --- | --- | --- | --- | --- |
| 0 | Module introduction video (instructor-recorded with slides, \~3 min) | All | Watch; write Field Journal Entry 7 | 15 |
| 4.1 | Chapter: Work and the Economy | 1 | Course page; two short core readings | 30 |
| 4.2 | Chapter: Bias and Fairness | 2 | Course page; one core video; one core reading | 30 |
| 4.3 | Chapter: The Information Ecosystem | 3 | Course page; two short core readings | 25 |
| 4.4 | Chapter: The Material Footprint | 4 | Course page; two short core readings | 25 |
| 4.5 | Chapter: Governing AI | 5 | Course page; one core reading; jurisdiction check | 30 |
| A | Activity: Provenance and Footprint Lab | 3, 4 | Verify three media items; estimate a workflow's energy use | 50 |
| E | Personal Eval Set re-run | — | Re-run 10 items; note changes | 15 |
| J | Field Journal Entry 8 | All | Guided prompts | 5 |
| Q | Knowledge check | 1–5 | Auto-graded quiz, 12 items | 15 |

**Introduction video (script outline, \~3 minutes)**

1. *Hook (0:00–0:30):* one AI system, four people: a worker whose job changes, a patient scored by an algorithm, a voter who sees a fake video, and a town hosting a new data center.
2. *The guiding question (0:30–1:15):* who benefits, who bears the costs, and how do we know?
3. *The route (1:15–2:30):* work, fairness, information, the planet and governance, each with evidence on both sides.
4. *The challenge (2:30–3:00):* the Provenance and Footprint Lab, and a reminder to re-run the Personal Eval Set.

**Balance principle:** every chapter presents documented benefits, documented harms and open questions, and labels evidence by tier, so learners from any background or viewpoint can engage with the material and reach their own conclusions.

## Chapter 4.1 — Work and the Economy

**Hook:** If AI can do part of your job, does that mean your job is at risk, or that it is about to change?

**Key points:** *exposure* (how many of a job's tasks AI could affect) is not the same as *displacement* (jobs lost) · the ILO's 2025 global index estimates that about one in four workers worldwide are in occupations with some generative-AI exposure, but only 3.3% fall in the highest-exposure group, with higher exposure for women (4.7%) than men (2.4%) and for clerical work · most jobs mix many tasks, so transformation is more likely than elimination · early U.S. payroll evidence points to a narrower but real effect: employment of 22–25-year-olds in the most AI-exposed occupations has fallen behind that of their peers in less-exposed jobs, mainly through reduced hiring, while experienced workers in the same occupations have held steady or grown · where AI complements workers rather than substitutes for them, employment is flat or rising · aggregate effects remain small and uncertain so far.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Generative AI and jobs: A refined global index of occupational exposure](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure) — International Labour Organization (Working Paper 140) | Intergovernmental report · 2025 | The most authoritative global view; read the summary page and key findings |
| Core | [No widespread displacement, but the AI employment gap for young workers has widened](https://digitaleconomy.stanford.edu/news/canariesaug26/) — Stanford Digital Economy Lab | Research update · 2026 | The latest results from the "Canaries in the Coal Mine" study, with careful caveats |
| Optional | Brynjolfsson, Chandar & Chen, [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) | Working paper (revised 2026) | The full study, using payroll records for millions of U.S. workers |
| Optional | Eloundou, Manning, Mishkin & Rock, "GPTs are GPTs: Labor market impact potential of LLMs," *Science* 384, 1306–1308 ([doi:10.1126/science.adj0998](https://doi.org/10.1126/science.adj0998)) | Peer-reviewed · 2024 | Highly cited task-exposure study used by much of the later research |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report · 2026 | Productivity, adoption and investment trends in one place |

**Hands-on:** pick your own occupation (or one you hope to enter). Using the Chapter 3.1 task list, mark which tasks AI could affect, which it could complement and which it is unlikely to touch. Is your job more "exposed" or more "augmented"?

## Chapter 4.2 — Bias and Fairness

**Hook:** An algorithm never sees anyone's race, yet it systematically underestimates how sick some patients are. How can that happen?

**Key points:** bias usually enters through data and design choices, not through explicit intent · *proxy variables* can carry bias: in a widely used U.S. health algorithm, using past health-care spending as a stand-in for health need meant that Black patients with the same predicted risk were sicker than white patients, because less had been spent on their care · *unrepresentative data* can produce unequal accuracy: commercial facial-analysis systems misclassified darker-skinned women far more often than lighter-skinned men · audits that break results down by group reveal problems that overall accuracy hides · fixes exist: in the health case, changing what the algorithm predicted greatly reduced the bias, and companies improved facial-analysis systems after the audit was published · fairness also involves trade-offs and value judgments, so who participates in design matters.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | Buolamwini, [How I'm fighting bias in algorithms](https://www.youtube.com/watch?v=UG_X_7g63rY) — TED | YouTube talk, \~9 min · 2016 | An MIT researcher's first-hand account of the "coded gaze" that led to the Gender Shades audit |
| Core | Obermeyer, Powers, Vogeli & Mullainathan, "Dissecting racial bias in an algorithm used to manage the health of populations," *Science* 366, 447–453 ([doi:10.1126/science.aax2342](https://doi.org/10.1126/science.aax2342)) | Peer-reviewed · 2019 | Landmark, highly cited case study of proxy bias and its remedy; read the abstract and summary |
| Optional | Buolamwini & Gebru, [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a.html), FAT\* 2018 | Peer-reviewed · 2018 | The audit itself, one of the most cited papers in AI fairness |
| Optional | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the "fair, with harmful bias managed" characteristic | Government framework · 2023 | How a standards body defines and manages bias in practice |

**Cases in hiring and lending (bridge to Chapter 4.5).** Hiring and credit are exactly the uses the EU AI Act classes as high-risk, so these cases show why regulators focus there and how different systems respond.

| Case | Domain | What happened | Status | Governance link | Source |
| --- | --- | --- | --- | --- | --- |
| Amazon's experimental résumé screener (2014–2017) | Hiring | Trained on a decade of mostly male applicants' résumés, it downgraded résumés containing the word "women's"; fixes could not guarantee it would not find other biased signals, so it was abandoned | Never used as the sole basis for decisions; project ended | Biased training data, the same mechanism as Gender Shades; would fall under EU high-risk rules today | [Reuters](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-idUSKCN1MK08G/) |
| *Mobley v. Workday* (2023–present) | Hiring | A job seeker alleges that an AI screening tool used by many employers rejected applicants over 40 (and on other protected grounds); the court let the age claims proceed as a collective action and ruled in March 2026 that age-discrimination law covers applicants | Ongoing; no finding of liability yet | U.S. approach: existing anti-discrimination law applied to AI, including to software vendors | [Court order (2025)](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00770/pdf/USCOURTS-cand-3_23-cv-00770-1.pdf) |
| New York City Local Law 144 (in force July 2023) | Hiring | Employers using automated hiring tools for NYC jobs must commission an annual independent bias audit, publish a summary and notify candidates | In force; a December 2025 state audit found enforcement weak | First U.S. law mandating bias audits; a local example of transparency rules | [NY State Comptroller audit](https://www.osc.ny.gov/state-agencies/audits/2025/12/02/enforcement-local-law-144-automated-employment-decision-tools) |
| Bartlett, Morse, Stanton & Wallace, "Consumer-lending discrimination in the FinTech era," *Journal of Financial Economics* (2022) | Lending | Latinx and Black borrowers with the same credit risk paid higher U.S. mortgage interest rates, costing them over $450 million a year; algorithmic FinTech lenders showed similar or smaller gaps than traditional lenders, depending on the loan type | Peer-reviewed evidence | Algorithms can reduce but not remove bias; credit scoring is EU high-risk, and U.S. fair-lending law already prohibits disparate impact | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0304405X21002403) |

**Discussion prompt (optional, D2L Discussions):** if a hiring tool were found to screen out older applicants, who should be responsible: the vendor that built it, the employer that used it, or both? How would the EU and U.S. approaches in Chapter 4.5 answer differently?

**Hands-on:** ask your AI tool to generate short descriptions of five professionals (a nurse, an engineer, a CEO, a teacher, a pilot). Note any patterns in gender, age or background, then ask the tool to explain them.

## Chapter 4.3 — The Information Ecosystem

**Hook:** A dramatic video of a public figure is spreading online. You have two minutes before you share it. What do you check?

**Key points:** realistic synthetic images, audio and video are now cheap and fast to make · "AI detectors" that judge whether content is synthetic are unreliable and should not be trusted alone · *content provenance* takes the opposite approach: Content Credentials, an open standard from the C2PA coalition, attach a signed record of who made a file and how it was edited, including AI use · provenance proves origin when it is present, but its absence proves nothing, since many tools do not add it and it can be stripped · AI is also changing how people find news: in 2026, weekly use of AI chatbots for news rose to 10% globally (16% among under-35s), chatbot users are less likely to click through to original sources, and overall trust in news stands at 37% · practical habits: check the source before the content, look for the same claim elsewhere, and look for provenance where available.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Digital News Report 2026: Overview and key findings](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary) — Reuters Institute, University of Oxford | Annual survey report · 2026 | The leading global survey of news use, covering nearly 100,000 people in 48 countries, including AI chatbots for news |
| Core | [Content Credentials](https://contentcredentials.org/) — C2PA and the Content Authenticity Initiative | Open standard and public tool · current | Plain explanation of provenance, plus the free verification tool used in the lab |
| Optional | [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html) — C2PA | Technical standard explainer · current | How provenance records are created and verified, for learners who want depth |
| Optional | [AI and the Future of News](https://reutersinstitute.politics.ox.ac.uk/ai-journalism-future-news) — Reuters Institute | Research collection · ongoing | Ongoing research on how newsrooms and audiences use AI |

**Hands-on:** pick one recent viral image or claim. Spend five minutes checking it: who first posted it, whether reliable outlets report it, and whether it carries Content Credentials.

## Chapter 4.4 — The Material Footprint

**Hook:** Is asking an AI a question like boiling a kettle, or like running a refrigerator for a day? How would you find out?

**Key points:** a single AI text prompt uses little energy: Google reports its median Gemini text prompt in May 2025 used about 0.24 watt-hours and 0.26 milliliters of water, comparable to a few seconds of television · independent experts note that such figures depend on what is counted, for example whether water used to generate the electricity is included · image and especially video generation use far more energy than text · at global scale the totals are large: the International Energy Agency estimates data centers used about 485 TWh of electricity in 2025 and projects roughly 950 TWh by 2030, about 3% of global demand · impacts are local and uneven: data centers cluster in a few regions, where they strain grids and water supplies · the footprint also includes chips, minerals and electronic waste · good estimates state their assumptions and give a range, not a single number.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [Key Questions on Energy and AI — Executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) — International Energy Agency | Intergovernmental report · 2026 | The most authoritative global estimates of data-center electricity use, updated from the 2025 report |
| Core | [Measuring the environmental impact of AI inference](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference) — Google Cloud | Company disclosure · 2025 | The first detailed per-prompt measurement from a major provider; read alongside its critiques |
| Optional | Elsworth et al., [Measuring the environmental impact of delivering AI at Google scale](https://arxiv.org/abs/2508.15734) | Technical paper (preprint) · 2025 | The method behind the per-prompt figures, including how system boundaries change results |
| Optional | [Energy and AI](https://www.iea.org/reports/energy-and-ai) — International Energy Agency | Intergovernmental report · 2025 | The full report, with regional detail and energy-supply scenarios |
| Optional | Luccioni, Jernite & Strubell, [Power Hungry Processing: Watts Driving the Cost of AI Deployment?](https://arxiv.org/abs/2311.16863), ACM FAccT 2024 | Peer-reviewed · 2024 | Independent measurements showing image generation uses far more energy than text tasks |

**Hands-on:** estimate how many AI prompts you send in a typical week. Using a low and a high per-prompt figure from the readings, calculate a weekly range, then compare it with an everyday activity of similar energy use.

## Chapter 4.5 — Governing AI

**Hook:** Your organization wants to use AI to screen job applicants. Which rules apply, and who decides?

**Key points:** governments take different approaches, and the picture is changing quickly · *European Union:* the AI Act classifies AI by risk; bans on unacceptable practices, an AI-literacy duty for organizations that deploy AI, and rules for general-purpose models already apply; transparency duties, such as telling people they are interacting with AI and labeling AI-generated content, took effect on 2 August 2026; a 2026 amendment (the "Digital Omnibus") moved most high-risk obligations, which cover uses like hiring, credit and education (see the cases in Chapter 4.2), to December 2027, or August 2028 for AI built into regulated products · *United States:* there is no comprehensive federal AI law; a December 2025 executive order seeks to challenge and preempt state AI laws, but as of September 2026 preemption was unresolved and state laws remained in force · *voluntary frameworks:* the OECD AI Principles and the NIST AI Risk Management Framework guide many organizations worldwide · in practice, most people meet AI governance through their employer's or institution's AI policy.

**International comparison (as of September 2026).** Major AI powers take four broad approaches: a comprehensive risk-based law (EU, South Korea), targeted binding rules on specific uses (China), guidelines plus existing laws (India, UK, Japan), and a law still in the legislature (Brazil). The U.S. remains a federal–state patchwork.

| Jurisdiction | Approach | Main instruments | Status | Source |
| --- | --- | --- | --- | --- |
| European Union | Comprehensive, risk-based law | AI Act (2024), amended by the Digital Omnibus (2026) | In force in stages; high-risk duties from Dec 2027 | [White & Case](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act) |
| United States | Federal executive action plus state laws | Executive orders; state laws such as Colorado's and California's; NIST framework (voluntary) | No federal AI statute; preemption of state laws disputed | [Tech Policy Press](https://www.techpolicy.press/where-state-ai-legislation-stands-half-way-into-2026/) |
| China | Targeted, binding administrative rules from the internet regulator (CAC) | Generative AI Interim Measures (2023); mandatory labeling of AI-generated content (Sept 2025); rules for human-like AI companions (July 2026) | In force; no single national AI law | [White & Case](https://www.whitecase.com/insight-our-thinking/ai-watch-global-regulatory-tracker-china) |
| South Korea | Comprehensive framework law, promotion-first | AI Basic Act | In force since 22 Jan 2026; one-year grace period before fines | [U.S. International Trade Administration](https://www.trade.gov/market-intelligence/south-korea-ai-basic-act) |
| Japan | Promotion law with no penalties | AI Promotion Act (2025) | In force; relies on guidance and cooperation | [CASRAI comparison](https://casrai.org/compare/korea-japan-taiwan-ai-basic-acts-compared) |
| India | Principles-based guidelines plus existing IT law | India AI Governance Guidelines (Nov 2025); 2026 IT Rules amendments on deepfakes and synthetic content | No standalone AI law; binding rules for platforms on synthetic content | [Government of India guidelines](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc2025115685601.pdf) |
| United Kingdom | Sector-led, using existing regulators | 2023 AI White Paper principles; data, financial and online-safety laws; planned regulatory sandboxes | No AI-specific statute or government AI bill | [Bird & Bird tracker](https://www.twobirds.com/en/capabilities/artificial-intelligence/ai-legal-services/ai-regulatory-horizon-tracker/uk) |
| Brazil | Comprehensive, risk-based bill (EU-inspired) | Bill PL 2338/2023 | Passed the Senate (Dec 2024); still in the Chamber of Deputies | [Library of Congress](https://www.loc.gov/item/global-legal-monitor/2025-05-23/brazil-senate-advances-discussions-on-bill-to-regulate-ai-use/) |

Two cross-cutting patterns are worth noticing: labeling or disclosure of AI-generated content is emerging almost everywhere, and most frameworks pair rules with explicit support for their domestic AI industries.

| Role | Source | Type · year | Why it is here |
| --- | --- | --- | --- |
| Core | [EU AI Omnibus enters into force, amending the AI Act](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act) — White & Case | Legal analysis · 2026 | Clear, current summary of what the EU AI Act requires and when, after the 2026 amendment |
| Optional | [Where State AI Legislation Stands Half Way Into 2026](https://www.techpolicy.press/where-state-ai-legislation-stands-half-way-into-2026/) — Tech Policy Press | Policy analysis · 2026 | The U.S. state-federal picture, including the preemption effort |
| Optional | [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — NIST | Government framework · 2023 (revision in progress) | Widely used voluntary framework: Govern, Map, Measure, Manage |
| Optional | Regulation (EU) 2024/1689, the AI Act (Article 4 on AI literacy) | Legislation · 2024, amended 2026 | The primary source, for learners who want the legal text |

**Hands-on (jurisdiction check):** answer three questions: Which country or region's rules apply where you work, and where does it sit in the comparison table? Does your employer or institution have an AI-use policy, and what does it require? Would any AI tool you use count as "high-risk" under the EU's categories?

**Currency note:** this chapter is the most time-sensitive in the course. Facts are stated as of September 2026 and must be checked at every six-month review.

## Activities

Module 4 has one two-part lab and a short re-run of the Personal Eval Set started in Module 3.

### Provenance and Footprint Lab (about 50 minutes)

**Part A — Provenance (25 minutes).** Learners check three media items: one provided image that carries Content Credentials, one provided image without them, and one item they find themselves.

1. Upload each image to the free [Content Credentials verify tool](https://contentcredentials.org/verify) and record what it shows.
2. For the item without credentials, use lateral reading: who first posted it, and do reliable sources confirm it?
3. Complete the provenance log.

| Item | Credentials found? | What they say (creator, tools, AI use) | Other evidence checked | Your judgment and confidence |
| --- | --- | --- | --- | --- |
| 1 (provided) |  |  |  |  |
| 2 (provided) |  |  |  |  |
| 3 (your choice) |  |  |  |  |

**Part B — Footprint (25 minutes).** Learners estimate the energy use of one AI workflow they actually use, such as a weekly report drafted with AI or a month of image generation.

1. Describe the workflow and count the prompts or generations per month.
2. Choose a low and a high per-item energy figure from the Chapter 4.4 readings, and say why.
3. Calculate a monthly range in watt-hours and convert it to an everyday comparison.
4. State two assumptions that most affect the result and one thing the estimate leaves out (for example, training, hardware or water).

**Completion criteria:** provenance log complete for three items; footprint estimate with a low–high range, units and stated assumptions; a 200-word reflection on what was easy and hard to verify or estimate.

### Personal Eval Set re-run (about 15 minutes)

Learners re-run their 10 test items from Module 3, ideally in the same tool, and record new scores alongside the old ones.

- Note any score that changed and a possible reason (tool update, different wording, or chance).
- Add one new item inspired by Module 4, for example a task that touches fairness or verification.

Completion is checked; the results feed the capstone in Module 5.

## Field Journal prompts

Module 4 adds Entries 7 and 8, which ask learners to place their own AI use in a wider social context.

**Entry 7 — My stake (after the introduction video)**

- Of the five areas in this module (work, fairness, information, the planet, governance), which affects you most directly, and how?
- Which do you know least about?

**Entry 8 — Weighing costs and benefits (after the lab)**

- What did the provenance check and the footprint estimate change about how you see your own AI use?
- Choose one societal issue from this module. State the strongest argument on each side, and the evidence you would need to decide.
- Name one practice you will adopt, at work or at home, as a result of this module.

Each entry is 150–250 words, submitted to the private Journal folder; completion is checked, not graded for content.

## Knowledge check

The quiz draws 12 items from a pool of 24, mostly scenario-based; passing is 80%, with unlimited retakes and feedback on each item.

| Objective | Items per attempt | Pool size | Item type |
| --- | --- | --- | --- |
| 1 · Exposure vs. displacement | 2 | 4 | Scenario-based multiple choice |
| 2 · Bias cases | 3 | 6 | Scenario-based multiple choice |
| 3 · Provenance and verification | 2 | 4 | Scenario-based multiple choice |
| 4 · Footprint estimation | 2 | 4 | Calculation, multiple choice |
| 5 · Governance approaches | 3 | 6 | Multiple choice, matching |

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

Module 4 reuses the course D2L structure; the new elements are two provided test images for the lab and a time-stamped governance chapter.

| Element | D2L tool | Setup notes |
| --- | --- | --- |
| Introduction video and Chapters 4.1–4.5 | Content (one unit, five sub-modules) | Instructor-recorded video with slides and captions; external sources linked in a new tab; Chapter 4.5 shows an "accurate as of" date |
| Lab test images | Content (downloadable files) | One image with Content Credentials and one without, both cleared for educational use |
| Provenance and Footprint Lab | Assignments (file submission) | Provenance log and footprint worksheet as .docx and spreadsheet; completion rubric |
| Personal Eval Set re-run | Assignments (file submission) | Learners upload the updated template from Module 3 |
| Field Journal Entries 7–8 | Assignments (private folder) | Same course-wide journal folder |
| Knowledge check | Quizzes, with a question pool | 12 of 24 items; 80% pass; unlimited attempts; governance items flagged for review |
| Sequencing | Release Conditions | Module 4 unlocks after Module 3; Module 5 unlocks after the quiz is passed and the lab and re-run are submitted |

**Six-month review checklist**

- [ ] Chapter 4.5: update EU AI Act dates, U.S. federal and state status, the NIST framework revision and every row of the international comparison table; refresh quiz items 5 and 6
- [ ] Chapter 4.1: replace with the newest ILO, Stanford and AI Index findings; Chapter 4.2: update the status of Mobley v. Workday and NYC Local Law 144 enforcement
- [ ] Chapter 4.4: update IEA figures and any new per-prompt disclosures from AI providers
- [ ] Chapter 4.3: update to the newest Reuters Institute Digital News Report; confirm the Content Credentials tool still works
- [ ] Confirm the lab's test images still verify as expected
- [ ] Verify every link and video; review quiz item statistics
- [ ] Log changes in a learner-visible version note

## Open questions for the Module 4 build


- [ ] Who will source the two lab test images (one with Content Credentials, one without), and confirm they can be used in the course?

*** 
Created: 10/04/2026 (C. Lizárraga) <br>
Updated: 10/04/2026 (C. Lizárraga)