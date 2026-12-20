<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/hero.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/hero-light.svg">
  <img src="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/hero-light.svg" alt="Rahul Kumar, Delhi, India. B.Tech CSE (AI), MAIT, graduating 2028.">
</picture>

I'm a computer science student in Delhi. I'm doing my B.Tech in CSE (AI) at Maharaja Agrasen Institute of Technology (MAIT) and I graduate in 2028.

- **2024** — Started my B.Tech in CSE (AI) at MAIT, Delhi.
- **Feb–Jul 2026** — Software engineering intern at NextGen CTO (remote), working on an education platform used by students, colleges and admins.
- **Sep 2026** — Became president of Aivolutions, my college's CSE-AIML society.

## Experience

**NextGen CTO** — software development engineer intern, Feb–Jul 2026, remote

I worked with the founder and a few senior people on three portals: one for students, one for colleges, and one for admins.

- Built course builders for free and paid courses — writing content, setting prices, making bundles.
- Redid more than seven pages that students use, including the course catalog and My Courses.
- Built a referral system where students invite other students using coupons.
- Set up automated emails for things like password resets and getting inactive students back. About 40% of inactive students returned after the re-engagement emails.
- Worked on Razorpay payment verification and webhooks, and wrote Playwright and Vitest tests.

## Projects

### StillMark

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/stillmark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/stillmark-light.svg">
  <img src="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/stillmark-light.svg" alt="Diagram: a prompt is fingerprinted, then it is either still cached or changed, and StillMark shows what changed.">
</picture>

StillMark is a plugin for Bifrost, an AI gateway. When you send the same prompt again, the AI provider can reuse its cached answer instead of recomputing it. Sometimes that reuse silently stops working. StillMark tells you whether you changed the prompt or the gateway changed it. It never saves the prompts themselves.

I built it with a team at a hackathon and we came third out of 1,735 teams. In one test, fixing a timestamp issue raised cache reuse from 1.8% to 99%.

Built with Go, plus a small Node.js command-line tool. [GitHub](https://github.com/Rahulkumar0407/StillMark) · [npm](https://www.npmjs.com/package/stillmark)

### SocIQ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/sociq.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/sociq-light.svg">
  <img src="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/sociq-light.svg" alt="Diagram: Hacker News, GitHub, arXiv and RSS flow into checked claims, then a draft in your voice, then posting after you approve.">
</picture>

SocIQ drafts LinkedIn posts from Hacker News, GitHub, arXiv and RSS feeds. It checks the claims in a post before it drafts anything, and it tries to match your writing style using three to five posts you approved earlier. Nothing is posted until you press approve.

I built it on my own with Next.js, TypeScript, Supabase and PostgreSQL.

[Live site](https://www.sociq.live/) · [GitHub](https://github.com/Rahulkumar0407/Sociq)

### CareerSaarthi

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/careersaarthi.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/careersaarthi-light.svg">
  <img src="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/careersaarthi-light.svg" alt="Diagram: one profile branches into a resume builder, mock interviews and job search.">
</picture>

CareerSaarthi is a small toolkit for students looking for jobs. You fill in one profile, and it uses that same profile for a resume builder, resume scoring, mock interviews, LinkedIn feedback and job listings.

Built with Next.js and Supabase. For the AI parts it uses Gemini, with OpenRouter as a fallback if Gemini fails.

[Live demo](https://getcareersaarthi.vercel.app/) · [GitHub](https://github.com/Rahulkumar0407/CareerSaarthi)

### Adhyaya

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/adhyaya.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/adhyaya-light.svg">
  <img src="https://raw.githubusercontent.com/Rahulkumar0407/Rahulkumar0407/master/assets/adhyaya-light.svg" alt="Diagram: three study steps in a row — DSA, System Design, DBMS.">
</picture>

Adhyaya plans your study for three subjects: DSA, system design and DBMS. It also has a chat where you can ask doubts. I built it in 24 hours at BPL Hackathon, where it came second, and about 40 students still use it.

Built with MongoDB, Express, React and Node.js.

[Live demo](https://adhyayaa.vercel.app/) · [GitHub](https://github.com/Rahulkumar0407/Adhyaya)

<details>
<summary><b>Notes on how these are built</b></summary>

**StillMark**

- 11 diagnostic rules run on 4 Bifrost hooks. They work out whether a cache miss came from your prompt changing or from the gateway changing it.
- Prompts are turned into fingerprints with HMAC-SHA256, so the check works without saving your actual prompts.
- I also wrote the small Node.js CLI for installing and checking it, and helped write 92 automated tests in Go and Node.js.

**SocIQ**

- 50 API routes, 26 database tables and 36 migrations, on Next.js, TypeScript, Supabase, PostgreSQL and Cloudflare Workers.
- Before a draft is written, its claims go through 4 checks against the sources. Your API keys are encrypted before they are saved.
- Scheduled posts use database locks, so the same post does not go out twice.

**CareerSaarthi**

- Every tool reads from the same profile. Uploaded resumes are read with `pdf-parse`.
- AI calls go through the server. If Gemini fails, they fall back to OpenRouter.

**Adhyaya**

- Built in 24 hours. Three study tracks with progress tracking and a chat for doubts.
- Around 40 students use it regularly.

</details>

## Tools I use

I use TypeScript and JavaScript most days, and Go for StillMark. On the web side I work with React, Next.js, Tailwind, Node.js and Express. For data I usually use PostgreSQL (often through Supabase) or MongoDB. I have also worked with Cloudflare Workers, Razorpay, and Playwright and Vitest for tests.

## Education and awards

I'm studying at Maharaja Agrasen Institute of Technology in Delhi. My CGPA is 9.0 out of 10. Since September 2026 I've been president of Aivolutions, the CSE-AIML society at MAIT.

- **3rd place** — GeekRoom × Bifrost global AI hackathon, 1,735 teams from more than 60 countries (StillMark).
- **Winner** — HackTheCircle at MAIT, first among 400+ students. EDITH, the project, tracks air quality in Indian cities and suggests times when it's safe to go outside.
- **1st runner-up** — BPL Hackathon, 70+ teams (Adhyaya).
- **Neighborly Choice Award** — Codex Hackathon at MAIT (NexaGen AI).

## Contact

- Email: [letsmailrahul07@gmail.com](mailto:letsmailrahul07@gmail.com)
- Website: [rahull.tech](https://www.rahull.tech/)
- Elsewhere: [LinkedIn](https://www.linkedin.com/in/rahulkumarmait/) · [X](https://x.com/Rahulk_0407) · [LeetCode](https://leetcode.com/u/Rahulll007/)
