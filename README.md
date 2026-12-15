# TrialSignal

**Are rare-disease clinical trials measuring what patients say matters most?**

When the FDA holds patient listening sessions, patients describe their symptoms, their daily lives and what they most want a treatment to fix. Clinical trials, though, measure whatever their *endpoints* say, and those endpoints decide what a new drug can claim to improve. TrialSignal uses NLP and a multi-agent LLM pipeline to compare the two at scale.

> **Result:** On average, a trial in our sample measures **25.7%** of what its patients said matters (532 trials across 7 rare diseases).

![Results by disease](images/results.png)

---

## Data

| Source | What it contains | Size |
|---|---|---|
| FDA *Voice of the Patient* reports | Patient-described symptoms, impacts, and treatment hopes, one report per disease | 7 reports → 102 priorities (73 used for scoring) |
| ClinicalTrials.gov API v2 | Registered primary and secondary endpoints for interventional trials | 970 trials, 8,445 endpoints → 532 scored |

**Diseases:** sickle cell disease, hereditary angioedema, spinal muscular atrophy, Friedreich's ataxia, Dravet syndrome, primary FSGS, FSHD.

## Pipeline

1. **Trial collection and screening.** Pulled every trial for each disease from the API, then removed wrong-disease, mixed-population, withdrawn and non-treatment studies.
2. **Patient-priority extraction (RAG).** Report PDF → chunks → MiniLM embeddings → retrieval → LLM extraction → human review. Every priority keeps its exact quote and page number.
3. **Candidate retrieval.** Cosine similarity shortlists the 10 closest endpoints per priority–trial pair. A correction keeps trials with more endpoints from scoring higher just for having more.
4. **Agent verification.** LLM agents decide whether each candidate truly measures the priority (details below).
5. **Scoring.** A deterministic Python step: `trial score = (direct + ½ partial) ÷ priorities`.

## The agent pipeline (my contribution)

![Agent pipeline](images/agent-pipeline.png)

I designed and built the agent stage:

- **Semantic Match Agent:** labels each endpoint a *direct*, *partial* or *no* match for a patient priority, based on what the endpoint actually measures rather than shared keywords. I refined it over several versions and tested it against human-labeled cases. In the blind test, it wrongly called **0 of 38** non-matches a match.
- **Scope Agent:** checks that the evidence applies to the target disease and patient group.
- **Orchestrator:** accepts a match, moves on to the next candidate (up to all 10), or flags unclear cases for human review.
- Ran **~37,000 AI checks** in batch across **5,794 priority–trial pairs**.

## Key finding

Trials focus on disease outcomes far more than everyday symptoms. Fatigue was measured in **12% of trials or fewer** in every disease where patients raised it, and 63 of 67 SMA trials don't measure pain.

![Key finding](images/key-finding.png)

## Limitations

- We score what trials *say* they measure, not whether a drug works.
- Results are early and have not yet been reviewed by clinicians.
- Sickle cell disease makes up 285 of the 532 trials, so we also report each disease separately. Weighting each disease equally gives an average of 28.6%.
- Across different ways of counting partial matches, the average stays between 16.6% and 34.8%.

## Files

| File | Description |
|---|---|
| `TrialSignal.ipynb` | Full pipeline: data collection, RAG extraction, retrieval, agents, scoring |
| `TrialSignal_Presentation.pdf` | Final presentation (10 slides) |
| `images/` | Figures used in this README |

**Tools:** Python · pandas · sentence-transformers (all-MiniLM) · OpenAI API · PyMuPDF · ClinicalTrials.gov REST API · Google Colab

## Team

Group project for Unstructured Data Analytics, MS in Business Analytics, UT Austin (Fall 2026).
Cole Pylant · Max Volle · Anthony Truong · **Arjun Rajesh** · Sofia Carballo · Jeeva Srinivasan

---

**Arjun Rajesh** · [Portfolio](https://rajesharjun.github.io) · [LinkedIn](https://www.linkedin.com/in/arjunrajesh21/)
