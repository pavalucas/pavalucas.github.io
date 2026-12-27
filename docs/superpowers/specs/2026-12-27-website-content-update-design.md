# Website Content Update Design (2026-12-27)

## Intent and why

The personal site (pavalucas.github.io, Hugo + Toha theme) still contains
template placeholder content in almost every section. The goal is to reflect
Lucas Pavanelli's real profile, using his CV (Lucas_Pavanelli_CV_2026_03.pdf)
and LinkedIn profile (Profile_linkedin.pdf) as sources.

## Sources of truth

- CV: achievement bullets, metrics, patents, education details
- LinkedIn: current employer and dates (newer than the CV)
- Current role: Senior AI Engineer at SINAI Carbon Management (Oct 2026 - Present), confirmed by Lucas
- Stone: July 2025 - October 2026
- Discrepancy rule: dates of the current role come from LinkedIn; achievement
  details come from the CV

## Goals

- Replace all placeholder content in data/en section files with real content
- Sections to update: author, about, experiences, education, skills,
  publications, achievements
- Only 4 companies in experiences: SINAI Carbon Management, Stone, aiXplain,
  Jobzi (older TA/research/intern roles are dropped)
- Keep the existing Toha theme structure and file formats, no theme changes
- English only; the bn (Bengali) data files are unused (no bn language enabled) and left as is

## Non-goals

- No new sections, no layout or theme changes
- No new pages or blog content (posts folder keeps existing sample content)
- No photo replacement for now (placeholder image stays until Lucas provides a headshot)

## Anti-goals

- Inventing experience, metrics, or achievements not present in CV/LinkedIn

## Approaches considered

1. Full refresh of all data/en section files (chosen): one pass, consistent
   profile everywhere, placeholder content gone
2. Minimal edit of experiences and about only: faster but leaves template
   content (fake Ph.D, fake projects) visible, which looks broken
3. Rebuild the site with a new theme: rejected, out of scope, existing theme works

## Decisions made

- Show SINAI Carbon Management publicly (already public on LinkedIn)
- Experiences limited to the 4 main companies
- Education: MSc Computer Science (PUC-Rio, 2022, joint entity and relation
  extraction dissertation) and BSc Computer Engineering with Minor in
  Mathematics (PUC-Rio, 2019)
- Publications: the real ones from CV and LinkedIn (INLG 2024, LREC 2022,
  eHealth-KD 2021, MTLens, LSHSIM, convolution compression)
- Achievements: 2 US patents (US 12041148 B2 issued July 2024, US 20240323264 A1
  filed October 2024), ICPC team member and coach, Brazilian Olympiad in
  Informatics finalist
- Skills: LLMs, intelligent agents, LangChain/LangGraph, fine-tuning,
  PyTorch, Kubernetes, MLOps and related, based on CV/LinkedIn

## Left to the builder

- Exact wording of summaries and skill descriptions
- URLs for companies and publications (verify before adding, skip if unverifiable)
- Section weights/order (keep current weights unless broken)
- Verify the site builds (hugo) after the changes
