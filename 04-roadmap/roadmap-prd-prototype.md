# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A Wanderer: a regular viewer who wants something good tonight but freezes in front of a huge, noisy catalog. Wanderers are 41% of our base.
- **Primary success metric (M3), your leading indicator:** Weekly sessions per Wanderer, currently 1.1, with a target of 1.3.
- **Moment of misery (M2), the specific friction blocking the goal:** She scrolls for up to 20 minutes, can't find anything that fits her mood, and closes the app without watching. Search fails on descriptions like "slow quiet French drama" (BUG-1080).
- **Guardrail metric (M3), what must not drop or break:** Power User weekly sessions (4.8) and churn. Spotlight must not make the app worse for our most engaged viewers.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** A4 (Mood-Based Entry Point) is the most direct fix for Wanderers, who can't browse by mood and give up. A1 (Spotlight Curated Rail) is already proven, since Spotlight cohorts kept 12 to 15 points more users at Month 1, so putting it first on the homepage is low effort with clear value. A2 ("Why You'll Love This" Label) cuts the decision paralysis users described and builds the trust they say the algorithm lacks.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):**
  - A11 · Fix My List sync and resume: Value 4 → 5, moved to Now. The AI treated it as a big project to do later. But in Module 3, 30+ minute sessions fell from 19% to 11%, so people leave after they start watching, and Ken never found the film he saved. A Wanderer won't come back if her pick disappears, so this directly affects weekly sessions.
  - A6 · Spotlight Digest Email: Value 4 → 5. Tom cancelled, but he watches both films a competitor emails him each week. That's direct proof a weekly email brings people back, which is exactly what weekly sessions measure.
  - A2 · "Why You'll Love This" Label: Value 4 → 3, moved to Next. It was in my own quick wins, but the reason comes from AI, and Sam said he doesn't trust the algorithm. A short note from a human curator would build trust better than an AI reason.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. It scored Watch Party (A8) and Offline Download (A10), both from Sales, and Advanced Filters (A9), from Engineering, as low value, which matches the research. No interview asked for them, and more filters would add choices for people who already feel overwhelmed. All three go on the Cut List.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, the sync and resume fix (A11). The AI saw it as a bug fix and scored it on effort. The funnel showed the biggest new drop is after people press play, and the critical bug has 340+ tickets. Curation gets Wanderers to start watching, but reliability keeps them there.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** A4 Mood-Based Entry Point, A1 Spotlight Curated Rail, and A11 Fix My List sync and resume. A4 and A1 help Wanderers find something for their mood in seconds. A11 makes sure that once they pick something, it plays, saves and resumes on any device, so they come back.
- **What I cut, and the “no” I’m protecting the scope from:** Watch Party (A8), Offline Download (A10) and Advanced Filters (A9). The first two came from Sales and the third from Engineering, and none of them help a Wanderer who opens the app once a week. More filters would even add choices for people who already feel overwhelmed. The "no" protects a 3-week sprint with 2 engineers and 1 designer for the work that moves weekly sessions.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://nellnellg.github.io/product-school-ai-discovery-lab/04-roadmap/roadmap.html
