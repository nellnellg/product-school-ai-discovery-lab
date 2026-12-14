# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A regular viewer who wants something good tonight but freezes in front of a huge, noisy catalog.
- **Goal , what this user is ultimately trying to achieve:** To be told, quickly and confidently, what's worth watching for her mood right now.
- **Friction / moment of misery , the specific pain blocking their goal:** Priya scrolls for 20 minutes and closes the app without watching anything. Beth can't browse by mood, and search fails on "slow quiet French drama" (BUG-1080). Half the focus group said the number of choices made them anxious.
- **Current workaround , the external tool or manual process they rely on (M2):** YouTube, DVDs and asking friends or her book club. She also falls back on rewatching the same few comfort shows inside the app instead of discovering anything new.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop losing our most valuable viewers to curated rivals by giving film lovers a trusted place inside StreamLine to discover great cinema, instead of making them search outside the app.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Spotlight gives film lovers a premium, curated space inside StreamLine, with hand picked cinema, context on why each title matters, and a reason to trust our picks again. It brings back the viewers we're losing without changing the main app for everyone else. It's urgent because curated services are building their audiences right now, and every month we wait, those viewers make a rival their go to place for good film.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** Mostly confirms, with one twist.

Where it confirms: 71% of visitors browse titles, but only 29% start playing. Losing more than half of browsers before anything plays matches Priya scrolling for 20 minutes and leaving. "Content searched then played" also dropped from 41% to 34%, which backs up the search failure (BUG-1080). And daily active users fell 21%, so the problem is growing.

Where it diverges: the steepest drop isn't only before playing, it's after. Of the 29% who start a title, only 11% reach a 30+ minute session, down from 19%. My Module 2 friction was about choosing, but this shows people also leave once they've started. That could mean the picks don't hold their interest, but it also points to the playback crash after buffering (BUG-1042) and resume not working across devices (BUG-1061). That's the reliability problem curation alone won't fix.

One open question: Spotlight is already used by 18% of users, but this snapshot doesn't show whether those users watch longer. That's the number I'd want next.
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** Yes, it lines up, and it's the strongest support for Spotlight so far.

The workaround shows up early. Every cohort loses the most people in the first month: 32 to 37% for Full Library cohorts, and still 21 to 26% for Spotlight cohorts. That fits my persona. A new subscriber opens the app, scrolls, can't find anything for her mood and gives up before the habit forms. The first month is when "nothing to watch" turns into "why am I paying."

Spotlight helps where it matters. Spotlight cohorts keep more people at Month 1 (74 to 79% vs 63 to 68%), and the gap holds later on: Dec is at 52% at Month 3, compared with 34 to 39% for Full Library cohorts. Full Library cohorts are also getting worse each month, while Spotlight cohorts keep improving.

The nuance: even with Spotlight, a fifth to a quarter of new users still leave in Month 1, so curation alone doesn't fix onboarding. And these cohorts joined in different months, so holiday sign-ups could explain part of the gap. That needs a proper test before we call it proof.
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** My persona is a Wanderer, and the data confirms her pain.

Wanderers are 41% of the base, open the app only about once a week, and watch mostly trending titles (61%) rather than curated ones. That matches my persona: she lands on the loud, new home screen, finds nothing for her mood, and settles for whatever is trending or leaves. Their low LTV ($8.40 vs $14.20 for Power Users) fits someone who doesn't get enough value to stay engaged.

Spotlight helps them most: Wanderers exposed to it churn 22 points less, more than any other group. So the biggest opportunity isn't keeping power users happy, it's turning wanderers into regular viewers.

The pivot this forces: my Module 1 hook said we're losing "film lovers" and our "most valuable viewers." The data says otherwise. Power Users, the film lovers, barely churn. The real leak is Wanderers, a large, low engagement group that Spotlight can win back. My hypothesis should target them.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Priya: "I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want." Half the focus group said they'd rather someone "just tell me what's good tonight."
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Wanderers are 41% of the base but open the app only 1.1 times a week, with the lowest LTV ($8.40). 71% of visitors browse but only 29% start playing. When exposed to Spotlight, Wanderers churn 22 points less than those who aren't.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** A Wanderer: a regular viewer who wants something good tonight but freezes in front of a huge, noisy catalog. Her goal is to be told quickly what fits her mood. The data confirmed her friction: she browses, finds nothing and leaves without watching.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Wanderers can't find something that fits their mood, so they scroll, give up and slowly drift away from StreamLine.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Wanderers find something worth watching quickly, so they open the app more often. More weekly sessions build a habit, which lowers churn and raises LTV across the largest segment of our base.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Weekly sessions per Wanderer, currently 1.1.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Power User weekly sessions (4.8) and churn. Spotlight must not make the app worse for our most engaged viewers.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 90 days, covering at least two new monthly cohorts. To scale, Wanderer weekly sessions must reach 1.3 or more, with no drop in Power User sessions. If sessions don't move, pivot; if Power Users are hurt, stop.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on Wanderers scrolling for up to 20 minutes and leaving without watching, and their low engagement (1.1 sessions a week, 41% of our base), I believe that giving Wanderers mood-based, hand picked picks through Spotlight will result in more frequent viewing and lower churn, as measured by an 18% increase in weekly sessions per Wanderer (1.1 to 1.3). I will protect Power User weekly sessions and will make a go/no-go decision after 90 days.
