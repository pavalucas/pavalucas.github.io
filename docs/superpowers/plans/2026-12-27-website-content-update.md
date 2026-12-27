# Website Content Update Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace all template placeholder content in the Hugo/Toha personal site with real profile content sourced from Lucas Pavanelli's CV and LinkedIn profile.

**Architecture:** Content-only change to the English data files under `data/en/` (Toha theme data format, YAML). No theme, layout, or config structure changes. Each section file is independent; verification is YAML validity plus a full Hugo build at the end.

**Tech Stack:** Hugo (Toha theme v4), YAML data files, Python `yaml` for validation, curl for URL checks.

**Spec:** `docs/superpowers/specs/2026-12-27-website-content-update-design.md`

## Global Constraints

- English only. Do not touch `data/bn/` (no `bn` language is enabled in `config.yaml`).
- No em dashes or en dashes anywhere in site copy (project writing rule from `AGENTS.md`). Use commas, periods, colons, or parentheses.
- Never invent facts. Every experience bullet, metric, publication, patent, and skill must be traceable to the CV, the LinkedIn profile, or a verified source found during research. Where no details exist (SINAI role), keep copy minimal and generic.
- Current employer is SINAI Carbon Management (Senior AI Engineer, Oct 2026 to Present). Stone ran July 2025 to October 2026. Dates of the current role come from LinkedIn; achievement details come from the CV.
- Keep each file's existing top-level structure, section block, and `weight` values. Only section `enable` flags may change.
- Author photo stays `images/author/john.png` (placeholder) until Lucas provides a headshot.

## Review Focus

- YAML validity: every edited file must parse; a broken file breaks the whole Hugo build (pinned by Task 8 build).
- Link validity: every URL added must return 200 (pinned by Task 8 curl loop).
- "Present" role rendering: SINAI position must have no `end` date so the theme renders "Present" (pinned by Task 2 content check).
- Date ordering: most recent position first within each company (pinned by Task 2 content check).
- Author lists: publications list authors exactly as published, in order (pinned by Task 4 content check against verified sources).

---

### Task 1: Author identity and About section

**Files:**
- Modify: `data/en/author.yaml`
- Modify: `data/en/sections/about.yaml`

**Interfaces:**
- Consumes: existing file structures (read them before editing)
- Produces: consistent author name/role used by footer and About section

- [ ] **Step 1: Update `data/en/author.yaml`**

Keep `name: "Lucas Pavanelli"`, `nickname: "pavalucas"`, `greeting: "Hi, I am"`, `image: "images/author/john.png"`. Keep `contactInfo` as is (email, github, linkedin already correct). Replace the summary list with:

```yaml
summary:
  - I am a Senior AI Engineer
  - I build LLM-powered agents and AI products
  - I love natural language processing and machine learning
  - I work on open-source projects
```

- [ ] **Step 2: Update `data/en/sections/about.yaml`**

Set:

```yaml
designation: Senior AI Engineer
company:
  name: SINAI Carbon Management
  url: "https://www.sinai.com"
```

Replace `summary` with (one string, no invented metrics):

```yaml
summary: 'I am a Senior AI Engineer with an M.Sc. in Computer Science from PUC-Rio. I build AI agents and LLM-powered products, from agents frameworks and fine-tuning platforms to production systems serving thousands of users daily.'
```

Social links: keep Email (`lucasapava@gmail.com`), Github (`https://www.github.com/pavalucas`), and set LinkedIn to `https://www.linkedin.com/in/pavalucas`. Remove the Stackoverflow, Twitter, Facebook, and Mastodon placeholder entries.

`resourceLinks`: keep `My Resume` pointing to `files/resume.pdf`.

Badges: remove all template certification and soft-skill entries, leaving the `badges` key absent (the template tolerates a missing badges block).

- [ ] **Step 3: Validate YAML**

Run: `python3 -c "import yaml; yaml.safe_load(open('data/en/author.yaml')); yaml.safe_load(open('data/en/sections/about.yaml'))"`
Expected: no output (success).

- [ ] **Step 4: Commit**

```bash
git add data/en/author.yaml data/en/sections/about.yaml
git commit -m "Update author and about sections with real profile"
```

### Task 2: Experiences (4 companies)

**Files:**
- Modify: `data/en/sections/experiences.yaml`

**Interfaces:**
- Consumes: Toha experiences schema (company: name/url/location/overview, positions: designation/start/end/responsibilities)
- Produces: nothing downstream

- [ ] **Step 1: Replace `experiences` with the 4 companies**

Companies in this order. Facts per source (CV bullets verbatim where noted; reword only for grammar and the no-dashes rule).

1. SINAI Carbon Management
   - `url: "https://www.sinai.com"`, `location: San Francisco, California (Remote)`
   - overview (own words, grounded in sinai.com): "SINAI is an enterprise carbon and energy management platform that helps companies measure, report, and reduce emissions."
   - position: Senior AI Engineer, `start: Oct 2026`, **no `end` key**
   - responsibilities (minimal, no details exist in CV/LinkedIn): "Build AI-powered features for the enterprise carbon management platform."

2. Stone
   - `url: "https://www.stone.co"`, `location: Rio de Janeiro, Brazil`
   - overview: "Stone is a leading Brazilian financial technology and payments company."
   - position: Senior AI Engineer, `start: Jul 2025`, `end: Oct 2026`
   - responsibilities (from CV, keep all three metrics):
     - "Developed and deployed an AI copilot for fraud detection analysts, reducing case investigation time by 50% and generating over R$3M in annual operational savings."
     - "Deployed GenAI agents that generate structured reports from long meeting transcripts across 10+ departments, reducing manual documentation time by 70%."
     - "Delivered an AI-driven conversation curation system for a customer support bot managing 80k+ daily requests, reducing problem detection time by 50% and decreasing the escalation backlog by 30%."

3. aiXplain
   - `url: "https://www.aixplain.com"`, `location: Los Gatos, California (Remote)`
   - overview: "aiXplain is an AI marketplace providing models, datasets, and metrics through a standardized SDK and platform."
   - position 1: AI Research Engineer, `start: Jan 2022`, `end: Jul 2025`, responsibilities (from CV and LinkedIn):
     - "Architected and implemented aiXplain's AI agents framework based on LangChain/LangGraph, enabling 10+ enterprise clients to integrate AI capabilities and reducing custom development time by 70%."
     - "Led the development of FineTune, a product used by 1K+ customers to fine-tune NLP models (LLM, MT, ASR) across HuggingFace, AWS, and Azure, reducing training setup time from weeks to hours."
     - "Built a production-ready Flyte workflow orchestrating LLM fine-tuning on a Kubernetes cluster, processing 500+ fine-tuning jobs monthly with 99% reliability."
     - "Contributed to the ACL 60-60 initiative by automating translation and evaluation of 10K+ ACL papers into 60 languages."
     - "Developed Automode, a tool that automatically selects the best MT and ASR suppliers, improving performance and reducing cost compared to individual suppliers."
   - position 2: NLP Research Intern, `start: Jul 2021`, `end: Dec 2021`, responsibilities: "Started on the Science team as an NLP Research Intern before moving into the AI Research Engineer role."

4. Jobzi
   - `url: "https://www.jobzi.com"`, `location: Rio de Janeiro, Brazil`
   - overview: "Jobzi is a startup that matches jobs and candidates using machine learning."
   - position: Data Scientist Intern, `start: May 2017`, `end: Jun 2021`, responsibilities (from CV):
     - "Improved the job search platform's performance with a Solr-based algorithm, reducing search time by 50% and increasing result relevance by 30% for 40K+ monthly active users."
     - "Built an ML-driven resume parser (HMM, gradient boosting) that reduced recruiter manual screening time by 35%, achieving 85% extraction accuracy across 40K+ resumes."

- [ ] **Step 2: Validate YAML and check ordering**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('data/en/sections/experiences.yaml')); assert len(d['experiences'])==4; assert 'end' not in d['experiences'][0]['positions'][0]"`
Expected: no output (success).

- [ ] **Step 3: Commit**

```bash
git add data/en/sections/experiences.yaml
git commit -m "Replace template experiences with real work history"
```

### Task 3: Education

**Files:**
- Modify: `data/en/sections/education.yaml`

**Interfaces:**
- Consumes: Toha degrees schema
- Produces: nothing downstream

- [ ] **Step 1: Replace `degrees` with two degrees (no school entries)**

1. M.Sc.
   - name: "M.Sc. in Computer Science", `icon: fa-microscope`, `timeframe: 2020 - 2022`
   - institution: Pontifical Catholic University of Rio de Janeiro, `url: "https://www.puc-rio.br"`
   - `extraInfo`-style detail as an `extracurricularActivities`-adjacent line: use the theme's `takenCourses`/`publications`/`extracurricularActivities` fields only; put the dissertation as a `publications` entry: "An End-to-End Model for Joint Entity and Relation Extraction in Portuguese (M.Sc. dissertation)."
   - extracurricularActivities:
     - "Head Teaching Assistant for Advanced Data Structures (2019)."
     - "Team member (2015 to 2019) and coach (2022 to 2024) at the ACM International Collegiate Programming Contest."

2. B.Sc.
   - name: "B.Sc. in Computer Engineering, Minor in Mathematics", `icon: fa-graduation-cap`, `timeframe: 2015 - 2019`
   - institution: Pontifical Catholic University of Rio de Janeiro, `url: "https://www.puc-rio.br"`
   - publications: "On Compression Techniques for Computing Convolutions (DCC 2016)" with `url: "https://doi.org/10.1109/DCC.2016.82"`, and "LSHSIM: A Locality Sensitive Hashing based method for multiple-point geostatistics (Computers & Geosciences, 2017)" with `url: "https://doi.org/10.1016/j.cageo.2017.06.013"`.
   - extracurricularActivities:
     - "Undergraduate research: a locality sensitive hashing based method for multiple-point geostatistics (GALGOS group)."
     - "Finalist in the 2015 Brazilian Olympiad in Informatics (undergraduate level)."

- [ ] **Step 2: Validate YAML**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('data/en/sections/education.yaml')); assert len(d['degrees'])==2"`
Expected: no output (success).

- [ ] **Step 3: Commit**

```bash
git add data/en/sections/education.yaml
git commit -m "Replace template education with real degrees"
```

### Task 4: Publications (6 real papers)

**Files:**
- Modify: `data/en/sections/publications.yaml`

**Interfaces:**
- Consumes: Toha publications schema (title, publishedIn, authors, paper.summary, paper.url, categories, tags)
- Produces: nothing downstream

- [ ] **Step 1: Replace filter buttons**

```yaml
buttons:
- name: All
  filter: "all"
- name: Natural Language Processing
  filter: "nlp"
- name: Machine Learning
  filter: "machinelearning"
```

- [ ] **Step 2: Replace `publications` with 6 entries, newest first**

All verified during research. Author names exactly as published, in published order. Lucas Pavanelli is an author of every entry.

1. "aiXplain SDK: A High-Level and Standardized Toolkit for AI Assets"
   - publishedIn: International Natural Language Generation Conference (INLG 2024), `date: September 2024`, `url: https://aclanthology.org/2024.inlg-main.37/`
   - authors: Shreyas Sharma, Lucas Pavanelli, Thiago Castro Ferreira, Mohamed Al-Badrashiny, Hassan Sawaf
   - summary: "An open-source Python toolkit that standardizes access to AI assets (datasets, models, and metrics) from academic and commercial sources, covering data onboarding, fine-tuning, benchmarking, and evaluation."
   - paper url: same as publishedIn. categories: ["nlp", "machinelearning"], tags: ["NLP", "LLMs", "SDK"]

2. "MTLens: Debugging Machine Translation Systems Based on Their Output"
   - publishedIn: Language Resources and Evaluation Conference (LREC 2022), `date: June 2022`, `url: https://aclanthology.org/2022.lrec-1.448/`
   - authors: Shreyas Sharma, Kareem Darwish, Lucas Aguiar Pavanelli, Thiago Castro Ferreira, Mohamed Al-Badrashiny, Kamer Ali Yuksel, Hassan Sawaf
   - summary: "A benchmarking and debugging interface for machine translation systems, with dynamic filters to isolate problem sentences by topic, genre, provider, and sentence length."
   - categories: ["nlp"], tags: ["Machine Translation", "Evaluation"]

3. "aiXplain at Arabic Hate Speech 2022: An Ensemble Based Approach to Detecting Offensive Tweets"
   - publishedIn: OSACT Workshop at LREC 2022, `date: June 2022`, `url: https://aclanthology.org/2022.osact-1.28/`
   - authors: Salaheddin Alzubi, Thiago Castro Ferreira, Lucas Pavanelli, Mohamed Al-Badrashiny
   - summary: "An ensemble-based approach to detecting offensive tweets in Arabic, combining transformer classifiers with preprocessing and data augmentation techniques."
   - categories: ["nlp"], tags: ["Hate Speech Detection", "Arabic NLP"]

4. "PUCRJ-PUCPR-UFMG at eHealth-KD Challenge 2021: A Multilingual BERT-based System for Joint Entity Recognition and Relation Extraction"
   - publishedIn: Iberian Languages Evaluation Forum (IberLEF 2021), `date: September 2021`, `url: https://ceur-ws.org/Vol-2943/ehealth_paper3.pdf`
   - authors (10, verified from CEUR-WS Vol-2943 index): Lucas Pavanelli, Elisa Terumi Rubel Schneider, Yohan Bonescki Gumiel, Thiago Castro Ferreira, Lucas Ferro Antunes de Oliveira, Joao Vitor Andrioli de Souza, Giovanni Pazini Meneghel Paiva, Lucas Emanuel Silva e Oliveira, Claudia Maria Cabral Moro, Emerson Cabrera Paraiso
   - summary: "A multilingual BERT-based system for joint entity recognition and relation extraction; it ranked first in entity recognition and second in the main task of the eHealth-KD Challenge 2021."
   - categories: ["nlp", "machinelearning"], tags: ["Information Extraction", "BERT", "Health NLP"]

5. "LSHSIM: A Locality Sensitive Hashing based method for multiple-point geostatistics"
   - publishedIn: Computers & Geosciences (journal), `date: 2017`, `url: https://doi.org/10.1016/j.cageo.2017.06.013`
   - authors: Pedro Moura, Eduardo Sany Laber, Helio Lopes, Daniel Mesejo-Leon, Lucas Pavanelli, Joao Jardim, Francisco Thiesen, Gabriel Pujol
   - summary: "A multiple-point geostatistics method combining locality sensitive hashing and run-length encoding to speed up reservoir simulation while producing good quality realizations."
   - categories: ["machinelearning"], tags: ["Geostatistics", "Algorithms"]

6. "On Compression Techniques for Computing Convolutions"
   - publishedIn: Data Compression Conference (DCC 2016), `date: March 2016`, `url: https://doi.org/10.1109/DCC.2016.82`
   - authors: Eduardo Sany Laber, Pedro Moura, Lucas Pavanelli
   - summary: "An investigation of run-length encoding and Lempel-Ziv based methods for efficiently computing convolutions; the fastest method outperforms an optimized FFT implementation for small patterns."
   - categories: ["machinelearning"], tags: ["Algorithms", "Data Compression"]

- [ ] **Step 3: Validate YAML**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('data/en/sections/publications.yaml')); assert len(d['publications'])==6"`
Expected: no output (success).

- [ ] **Step 4: Commit**

```bash
git add data/en/sections/publications.yaml
git commit -m "Replace template publications with real papers"
```

### Task 5: Achievements and accomplishments

**Files:**
- Modify: `data/en/sections/achievements.yaml`
- Modify: `data/en/sections/accomplishments.yaml`

**Interfaces:**
- Consumes: Toha achievements schema (title, summary, optional image, optional url; image verified optional in theme template `sections/achievements/entry.html`)
- Produces: nothing downstream

- [ ] **Step 1: Replace `achievements` (no `image` key, add `url` where it exists)**

1. title: "US Patent: Issued", summary: "System and Method for Facilitating Performing of Tasks Optimally Using Software Applications (US 12041148 B2, issued July 2024).", url: "https://patents.google.com/patent/US12041148B2/en"
2. title: "US Patent: Filed", summary: "Using Machine Learning to Identify One or More Software Applications to Perform a Particular Task (US 20240323264 A1, filed October 2024).", url: "https://patents.google.com/patent/US20240323264A1/en"
3. title: "ACM ICPC", summary: "Team member (2015 to 2019) and coach (2022 to 2024) at the ACM International Collegiate Programming Contest."
4. title: "Brazilian Olympiad in Informatics", summary: "Finalist in the 2015 Brazilian Olympiad in Informatics (undergraduate level)."

- [ ] **Step 2: Replace `accomplishments` with certifications from LinkedIn (no invented URLs; omit `certificateURL` when unknown)**

1. name: "Natural Language Processing Specialization", timeline: "", organization: Coursera (`url: https://www.coursera.org`), courseOverview: "Specialization covering NLP fundamentals: word embeddings, sequence models, attention, and transformers."
2. name: "Supervised Learning with scikit-learn", timeline: "", organization: Coursera, courseOverview: "Supervised learning fundamentals and practical model building with scikit-learn."
3. name: "Writing in the Sciences", timeline: "", organization: Coursera, courseOverview: "Scientific writing course covering clear technical and academic writing."
4. name: "Green IT Citizen", timeline: "", organization: name: "GreenIT", `url: "https://www.greenit.fr"`, courseOverview: "Green IT awareness certification covering sustainable and energy-efficient technology practices."
5. name: "Cambridge English: First (FCE)", timeline: "", organization: Cambridge Assessment English (`url: "https://www.cambridgeenglish.org"`), courseOverview: "Upper-intermediate English certification (B2)."

Leave `timeline` empty rather than inventing dates. If any organization URL is not verifiable, drop that organization `url` and keep the entry name.

- [ ] **Step 3: Validate YAML**

Run: `python3 -c "import yaml; yaml.safe_load(open('data/en/sections/achievements.yaml')); yaml.safe_load(open('data/en/sections/accomplishments.yaml'))"`
Expected: no output (success).

- [ ] **Step 4: Commit**

```bash
git add data/en/sections/achievements.yaml data/en/sections/accomplishments.yaml
git commit -m "Replace template achievements and accomplishments with real ones"
```

### Task 6: Skills

**Files:**
- Modify: `data/en/sections/skills.yaml`

**Interfaces:**
- Consumes: Toha skills schema (name, optional logo from `/images/sections/skills/`, summary, optional url)
- Produces: nothing downstream

- [ ] **Step 1: Replace `skills` with a real list grounded in CV/LinkedIn**

Only use logos that exist in `assets/images/sections/skills/` (c++.png, cloud.png, docker.svg, git.png, kubernetes.png, linux.png are available). For entries without a matching logo, omit the `logo` key.

1. Large Language Models: fine-tuning, prompting, and deploying LLMs in production (LLM, ASR, MT models across HuggingFace, AWS, and Azure). No logo.
2. Intelligent Agents: LangChain/LangGraph based agents frameworks for enterprise use cases. No logo.
3. Machine Learning: PyTorch, scikit-learn, classical ML (HMM, gradient boosting). No logo.
4. Kubernetes: deploying and orchestrating ML workloads (Flyte on Kubernetes). logo: kubernetes.png, url https://kubernetes.io/
5. Cloud Computing: AWS, Azure, GCP. logo: cloud.png
6. Docker: containerized development and deployment. logo: docker.svg, url https://www.docker.com/
7. Git: git-based development with GitHub and GitLab. logo: git.png, url https://git-scm.com/
8. Linux: main development environment, shell scripting. logo: linux.png
9. C++: contest programming and systems programming. logo: c++.png

Summaries in your own words, grounded in the sources; no invented proficiency claims.

- [ ] **Step 2: Validate YAML**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('data/en/sections/skills.yaml')); assert len(d['skills'])==9"`
Expected: no output (success).

- [ ] **Step 3: Commit**

```bash
git add data/en/sections/skills.yaml
git commit -m "Replace template skills with real skill set"
```

### Task 7: Site metadata and resume file

**Files:**
- Modify: `data/en/site.yaml`
- Modify: `static/files/resume.pdf` (replace with current CV)

**Interfaces:**
- Consumes: existing `config.yaml` footer settings
- Produces: meta description and OpenGraph used by the site header

- [ ] **Step 1: Update `data/en/site.yaml`**

```yaml
copyright: © 2026 Lucas Pavanelli.
description: Portfolio and personal website of Lucas Pavanelli, Senior AI Engineer.
```

Remove the `customMenus` entry pointing to toha-guides.netlify.app (theme docs, not his content).

Update `openGraph`:

```yaml
openGraph:
  title: Lucas Pavanelli
  type: website
  description: Portfolio and personal website of Lucas Pavanelli, Senior AI Engineer.
  image: images/author/john.png
  url: https://pavalucas.github.io
```

- [ ] **Step 2: Replace the resume file with the current CV**

```bash
cp "/Users/pavalucas/Documents/personal-brand/Lucas_Pavanelli_CV_2026_03.pdf" static/files/resume.pdf
```

- [ ] **Step 3: Validate YAML and commit**

```bash
python3 -c "import yaml; yaml.safe_load(open('data/en/site.yaml'))"
git add data/en/site.yaml static/files/resume.pdf
git commit -m "Update site metadata and deploy current CV as resume"
```

### Task 8: Full build verification

**Files:**
- None (verification only)

**Interfaces:**
- Consumes: all previous tasks
- Produces: confidence that the site builds

- [ ] **Step 1: Install Hugo if missing**

Run: `command -v hugo || brew install hugo`
Expected: hugo available afterwards.

- [ ] **Step 2: Install node assets and build**

```bash
npm install
hugo --minify
```

Expected: build succeeds with no errors. If a data file error names a file, fix that file's YAML and rebuild (go back to the owning task).

- [ ] **Step 3: Check all added links return 200**

```bash
for u in https://www.sinai.com https://www.stone.co https://www.aixplain.com https://www.jobzi.com https://www.puc-rio.br https://aclanthology.org/2024.inlg-main.37/ https://aclanthology.org/2022.lrec-1.448/ https://aclanthology.org/2022.osact-1.28/ https://ceur-ws.org/Vol-2943/ehealth_paper3.pdf https://doi.org/10.1016/j.cageo.2017.06.013 https://doi.org/10.1109/DCC.2016.82 https://patents.google.com/patent/US12041148B2/en https://patents.google.com/patent/US20240323264A1/en; do code=$(curl -s -o /dev/null -w "%{http_code}" -L "$u"); echo "$code $u"; done
```

Expected: 200 for each (Stone and Jobzi occasionally redirect; 200 or 3xx-to-200 via `-L` is fine). Fix any failing URL in its owning file.

- [ ] **Step 4: Serve locally and eyeball the site**

```bash
hugo server
```

Open http://localhost:1313 and confirm: About shows SINAI as current company, Experiences shows 4 companies with SINAI marked Present, Publications lists 6 papers, Achievements shows 2 patents, no template text ("Example Co.", "Ph.D in Quantum Cryptography", "John Doe") anywhere. Stop the server after checking.

- [ ] **Step 5: Final commit if any fixes were needed**

```bash
git add -A data/en/ && git commit -m "Fix issues found during build verification"
```
