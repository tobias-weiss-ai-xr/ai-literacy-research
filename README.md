# AI-Literacy Research Corpus

**Research program** — AI-literacy implementation & evaluation. Close the two
emptiest cells of the business-development corpus (`ai-adoption/development`
and `ai-adoption/evaluation`): *how to implement* AI-literacy programs in
organizations and *how to measure* them.

**Author:** Tobias Weiss
**Contact:** ki-kompetenz-training@tobias-weiss.org
**Website:** [ki-kompetenz-training.org](https://www.ki-kompetenz-training.org)

---

## 🎯 Overview

This repository is the evidence base for the AI-literacy research program:
a corpus of 21,921 papers across 20 AI-literacy disciplines, analyzed with
the same taxonomy → momentum → burst → gap pipeline as
[business-development-research](https://github.com/tobias-weiss-ai-xr/business-development-research)
and [graph-research](https://github.com/tobias-weiss-ai-xr/graph-research).

**Research target:** the definitive, corpus-grounded guides on
(1) **implementing** AI-literacy programs (development gap) and
(2) **evaluating** them (evaluation gap, Kirkpatrick levels 3–4) —
feeding the ALaaS offer, the content site and the learning platform.

### Research Scope

| Metric | Value |
|--------|-------|
| **Papers Analyzed** | 21,921 |
| **AI-Literacy Disciplines** | 20 |
| **Time Span** | 1984-2026 |
| **Research Aspects** | 8 |
| **Taxonomy Cells** | 200 |
| **Saturation** | 94.5% (189/200 cells) |

### Top Evidence Areas

1. **AI Literacy Constructs & Models** — 2184 papers
2. **AI Literacy Pedagogy** — 1903 papers
3. **Compliance & AI Act** — 1707 papers
4. **Attitudes, Trust & Acceptance** — 1473 papers
5. **Learning Design & Curriculum** — 1319 papers
6. **Program Evaluation & Outcomes** — 1294 papers

---

## 📊 The 20-Category Taxonomy

| Category | Papers |
|----------|--------|
| AI Literacy Constructs & Models | 2184 |
| AI Literacy Pedagogy | 1903 |
| Learning Design & Curriculum | 1319 |
| Assessment & Measurement | 1279 |
| Workforce Upskilling | 1250 |
| Org Implementation & Change | 1161 |
| SME Training & Adoption | 688 |
| Compliance & AI Act | 1707 |
| K-12 Education | 497 |
| Higher Education | 792 |
| Professional & Executive Ed | 798 |
| Teacher AI Literacy | 964 |
| Critical & Ethical AI Literacy | 713 |
| Generative AI Skills | 1245 |
| Attitudes, Trust & Acceptance | 1473 |
| Adoption Behavior & Engagement | 825 |
| Program Evaluation & Outcomes | 1294 |
| ROI & Business Impact | 622 |
| Tools, Platforms & AI Tutors | 581 |
| Lifelong & Self-Directed Learning | 626 |

### Research Aspects (Subcategories)

| Aspect | Papers |
|--------|--------|
| Theory | 4483 |
| Mechanism | 1143 |
| Method | 7585 |
| Application | 3558 |
| Development | 599 |
| Systems & Technology | 2796 |
| Evaluation & Benchmarks | 504 |
| Reviews & Surveys | 1015 |

---

## 🚀 Emerging Themes (Last 12 Months)

1. **ai literacy pedagogy** — 9 papers
2. **ai literacy construct** — 2 papers
3. **generative ai skills** — 1 papers
4. **k12 education** — 1 papers
5. **adoption behavior** — 25 papers
6. **measurement** — 458 papers

## 📈 Category Momentum (Last 12 Months)

Ranked by output density × year-over-year growth — the strongest leading indicator for what to study next:

| Category | Total | Last 12m | Growth | 12-m share |
|----------|------:|---------:|-------:|-----------:|
| Assessment | 1279 | 934 | +309.6% | 73% |
| Ai Literacy Construct | 2184 | 1498 | +235.9% | 69% |
| Teacher Ai Literacy | 964 | 632 | +163.3% | 66% |
| Program Evaluation | 1294 | 751 | +170.1% | 58% |
| Ai Literacy Pedagogy | 1903 | 1176 | +159.6% | 62% |
| Workforce Upskilling | 1250 | 768 | +156.0% | 61% |

---

## 🕳️ Research Gaps (Thinnest Cells)

Cells with the fewest papers mark the white space this program targets
(especially `*/development` and `*/evaluation`):

- `compliance/experiment` — 1 papers
- `org-implementation/experiment` — 1 papers
- `generative-ai-skills/survey` — 1 papers
- `k12-education/experiment` — 1 papers
- `professional-education/experiment` — 1 papers
- `adoption-behavior/experiment` — 1 papers
- `learning-design/experiment` — 1 papers
- `program-evaluation/experiment` — 2 papers

---

## 📁 Repository Structure

```
ai-literacy-research/
├── README.md                          # This file
├── papers.json                        # Paper metadata (JSON export)
├── papers.yaml                        # Paper metadata (source of truth)
├── statistics.json                    # Analysis statistics
├── requirements.txt                   # Python dependencies
│
├── assets/visualizations/             # Generated charts and graphs
│
├── docs/
│   ├── research/                      # Research plan, protocol, literature review
│   │   ├── RESEARCH_PLAN.md           # Research program (questions, method) ✨
│   │   ├── PROTOCOL.md                # Systematic review protocol
│   │   └── taxonomy.md                # The 20×8 taxonomy
│   └── topics/                        # Generated content topics
│
├── tools/                             # Research & content tools
│   ├── topic_planner.py               # Topic planner ✨
│   ├── trend_scanner.py               # Emerging trend scanner ✨
│   ├── brief_generator.py             # Brief generator ✨
│   ├── landscape_analyzer.py          # Landscape report ✨
│   └── research_gap_analyzer.py       # Ranked research gaps ✨
│
├── scripts/                           # Research pipeline
│   ├── fetch/                         # OpenAlex (primary), arXiv, DBLP/CrossRef
│   ├── analysis/generate_analysis.py  # Statistics + visualizations
│   ├── validate_papers.py             # Corpus validation
│   └── generate_readme.py             # README generator
│
└── examples/                          # Usage examples
```

---

## 🔬 Research Program

| Deliverable | Targets the gap | Status |
|-------------|-----------------|--------|
| **Guide 1: Implementing AI-literacy programs** | `*/development`, `org-implementation`, `learning-design` | planned (see `docs/research/RESEARCH_PLAN.md`) |
| **Guide 2: Evaluating AI-literacy programs** | `*/evaluation`, `program-evaluation`, `roi-measurement` | planned |
| **Assessment instrument** | `assessment` | planned |

## 🛠️ Tools

```bash
cd tools
python3 topic_planner.py --top 10               # ranked evidence areas
python3 trend_scanner.py --months 6             # keyword bursts
python3 brief_generator.py "EU AI Act literacy obligations" --papers 5
python3 landscape_analyzer.py --write-doc       # full landscape
python3 research_gap_analyzer.py --write-doc    # ranked research gaps
```

---

## 🔄 Research Pipeline

1. **Discover** — `python3 scripts/fetch/fetch_openalex.py --months 3`
2. **Validate** — `python3 scripts/validate_papers.py`
3. **Analyze** — `python3 scripts/analysis/generate_analysis.py`
4. **Gap analysis** — `python3 tools/research_gap_analyzer.py --write-doc`
5. **Visualize** — `python3 scripts/visualize_statistics.py`
6. **Report** — `python3 scripts/analysis/generate_reports.py`
7. **Generate** — `python3 scripts/generate_readme.py`

CI (`.github/workflows/validate.yml`) validates and regenerates on every push;
a weekly scheduled job opens a PR with newly discovered papers.

---

## 🔗 Related Repositories

- **Source corpus:** [business-development-research](https://github.com/tobias-weiss-ai-xr/business-development-research) — the `ai-adoption` category (380 papers) this program grew out of
- **Content site:** [ki-kompetenz-training](https://github.com/tobias-weiss-ai-xr/ki-kompetenz-training)
- **Analogous corpus:** [learning-research](https://github.com/tobias-weiss-ai-xr/learning-research)
- **Analogous corpus:** [graph-research](https://github.com/tobias-weiss-ai-xr/graph-research)

---

## 📄 License

**© 2026 KI-Kompetenz-Training | Tobias Weiss**

- **Research corpus:** Proprietary
- **Tools:** MIT License

---

## 🙏 Acknowledgments

This corpus synthesizes 21,921 papers across 1984-2026 to create the
evidence base for the AI-literacy implementation and evaluation research
program — and ultimately for better AI-literacy programs everywhere.

---

**Want to explore the corpus?**
`cd tools && python3 landscape_analyzer.py`
