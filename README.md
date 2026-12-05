<!-- A little corner of the internet, built by Rahul. -->

# Hey, I'm Rahul! 👋

<img align="right" src="./assets/coding.gif" width="230" alt="Animated pixel-art desk with a coding screen, a rainy window and a warm cup of coffee" />

I'm a software engineer who enjoys building useful products, working with AI, and making software easy to use.

- 💻 Former SDE Intern at **NextGen CTO**
- 🏆 **3rd globally** at the GeekRoom × Bifrost AI Hackathon
- 🎓 B.Tech CSE (AI) at MAIT, 2024–2028
- 🌱 President of **Aivolutions**, MAIT's CSE-AIML society

[![Portfolio](https://img.shields.io/badge/Portfolio-24292f?style=flat-square&logo=firefoxbrowser&logoColor=white)](https://rahull.tech/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahulkumarmait/) [![LeetCode](https://img.shields.io/badge/LeetCode-24292f?style=flat-square&logo=leetcode&logoColor=FFA116)](https://leetcode.com/u/Rahulll007/) [![Email](https://img.shields.io/badge/Email-24292f?style=flat-square&logo=gmail&logoColor=white)](mailto:letsmailrahul07@gmail.com)

<br clear="right" />

## A little more about me

```ts
const rahul = {
  role: "Software Engineer",
  interests: ["Full-Stack Development", "AI Systems", "Product Design"],
  experience: "6 months of production engineering",
  education: { college: "MAIT", degree: "B.Tech CSE (AI)", cgpa: 9.0 },
  hackathonAwards: 4,
  bestHackathonResult: "3rd globally",
  enjoys: "Turning ideas into products people can use"
};
```

## Things I've built 🛠️

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Rahulkumar0407/StillMark"><img src="./assets/stillmark.svg" width="100%" alt="StillMark — prompt cache diagnostics; stable fingerprints match while a changed fingerprint signals drift" /></a>
      <h3>StillMark</h3>
      <p>A plugin for Bifrost that finds and explains why AI prompt caches stop working efficiently, without logging raw prompts or credentials.</p>
      <p><code>Go</code> <code>Bifrost</code> <code>Node.js</code></p>
      <a href="https://github.com/Rahulkumar0407/StillMark">Source code ↗</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.sociq.live/"><img src="./assets/sociq.svg" width="100%" alt="SocIQ — research, verify claims and publish with approval" /></a>
      <h3>SocIQ</h3>
      <p>An AI platform for creating LinkedIn posts backed by research. It checks claims and lets creators approve content before publishing.</p>
      <p><code>Next.js</code> <code>Supabase</code> <code>AI</code></p>
      <a href="https://www.sociq.live/">Live demo ↗</a> · <a href="https://github.com/Rahulkumar0407/Sociq">Source code ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://getcareersaarthi.vercel.app/"><img src="./assets/careersaarthi.svg" width="100%" alt="CareerSaarthi — resume building, interview practice and job search in a shared profile" /></a>
      <h3>CareerSaarthi</h3>
      <p>An AI career mentor with resume building and analysis, mock interviews, LinkedIn profile improvement and job discovery.</p>
      <p><code>Next.js</code> <code>Supabase</code> <code>Gemini</code></p>
      <a href="https://getcareersaarthi.vercel.app/">Live demo ↗</a> · <a href="https://github.com/Rahulkumar0407/CareerSaarthi">Source code ↗</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://adhyayaa.vercel.app/"><img src="./assets/adhyaya.svg" width="100%" alt="Adhyaya — learning roadmap for DSA, system design and DBMS" /></a>
      <h3>Adhyaya</h3>
      <p>A learning platform with study roadmaps, progress tracking and AI doubt assistance for DSA, System Design and DBMS.</p>
      <p><b>40+ active learners · 1st Runner-Up, BPL Hackathon</b></p>
      <p><code>MERN</code> <code>Gemini</code></p>
      <a href="https://adhyayaa.vercel.app/">Live demo ↗</a> · <a href="https://github.com/Rahulkumar0407/Adhyaya">Source code ↗</a>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 Curious about how these projects work?</b></summary>

### StillMark
- Uses HMAC-SHA256 fingerprints to compare prompts without logging their raw contents.
- Flattens nested JSON structures up to 16 levels and 512 paths to identify changes.
- Uses bounded LRU storage isolated by tenant, supports SSE streaming, and recovers from plugin panics without blocking requests.
- Includes a one-command Node.js CLI verifier.

### SocIQ
- Uses a creator's persona, Story Bank and research from Hacker News, GitHub, arXiv and RSS.
- A deterministic provenance analyzer blocks unverified claims before scheduled publishing.
- Encrypts user-provided AI keys with AES-256-GCM.
- Uses PostgreSQL `FOR UPDATE SKIP LOCKED` to coordinate publishing jobs and Cloudflare Workers for scheduled triggers.
- Built with Next.js 16, React 19, TypeScript, Supabase, PostgreSQL, Groq and Gemini.

### CareerSaarthi
- All tools share the same user profile. Resume analysis uses `pdf-parse`.
- Routes Gemini and OpenRouter requests through server-side API proxies, with model fallbacks and Gemini key rotation.
- Uses JWT and Google OAuth for authentication.
- Built with Next.js 16, React 19, TypeScript, Supabase, PostgreSQL and Tailwind CSS v4.

### Adhyaya
- Uses Express REST APIs and MongoDB models for learning progress and sessions.
- Uses Gemini for personalized roadmaps and doubt assistance.
- Built with MongoDB, Express, React, Node.js and Tailwind CSS.

</details>

## Where I've worked 💻

<table>
  <tr>
    <td width="64" align="center" valign="top"><h2>01</h2><sub>FEB 2026</sub><br/>│<br/>│<br/><sub>JUL 2026</sub></td>
    <td valign="top">
      <h3>NextGen CTO Private Limited</h3>
      <b>Software Development Engineer Intern · Full-Stack</b><br/>
      <sub>6 months · Remote</sub>
      <p>Worked on a production EdTech platform used by students, college admins and super admins.</p>
      <ul>
        <li>Improved <b>7+ major LMS pages</b> and built course management features, course variants and bundles.</li>
        <li>Built email workflows, a custom email composer, student invitations and onboarding.</li>
        <li>Improved Razorpay payment and enrollment flows, and investigated and debugged payment and course-access issues.</li>
        <li>Tested features across tenants and used Playwright, Vitest and React Testing Library for regression and automated UI testing.</li>
      </ul>
      <p><code>Next.js</code> <code>TypeScript</code> <code>React</code> <code>Supabase</code> <code>PostgreSQL</code></p>
    </td>
  </tr>
</table>

## My toolbox ⚡

| | Technologies |
| :-- | :-- |
| **Languages** | <img src="https://skillicons.dev/icons?i=ts,js,cpp,py,go&amp;theme=dark" height="34" alt="TypeScript, JavaScript, C++, Python, Go" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=nextjs,react,tailwind&amp;theme=dark" height="34" alt="Next.js, React, Tailwind CSS" /> |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs,express&amp;theme=dark" height="34" alt="Node.js, Express.js" /> |
| **Databases** | <img src="https://skillicons.dev/icons?i=postgres,supabase,mongodb&amp;theme=dark" height="34" alt="PostgreSQL, Supabase, MongoDB" /> |
| **Testing & tools** | <img src="https://skillicons.dev/icons?i=git,vitest&amp;theme=dark" height="34" alt="Git, Vitest" /> <br/> Playwright · React Testing Library |

## Some moments I'm proud of 🏆

<div align="center">
  <img src="./assets/awards.svg" width="100%" alt="3rd globally at the Global AI Hackathon, with 3,044 participants, 1,735 teams and 60+ countries" />
</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <b>🥇 Winner</b><br/>
      HackTheCircle · MAIT<br/>
      <sub>November 2026 · 400+ students</sub>
    </td>
    <td width="50%" valign="top">
      <b>🥈 First Runner-Up</b><br/>
      BPL Hackathon · Adhyaya<br/>
      <sub>70+ teams</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🏅 Neighborly Choice Award</b><br/>
      Codex Hackathon · MAIT<br/>
      <sub>NexaGen AI</sub>
    </td>
    <td width="50%" valign="top">
      <b>4 hackathon wins &amp; awards</b><br/>
      College, national and global competitions
    </td>
  </tr>
</table>

## Beyond coding 🌱

| 🎓 Education | 🤝 Leadership |
| :--- | :--- |
| **Maharaja Agrasen Institute of Technology (MAIT)** | **President — Aivolutions** |
| B.Tech, CSE (Artificial Intelligence) | Official CSE-AIML society at MAIT |
| 2024–2028 · **9.0/10 CGPA** | Helping students collaborate, learn and build together |

---

<div align="center">
  <b>Always happy to talk about tech, ideas and things worth building.</b><br/>
  <a href="https://rahull.tech/">Visit my portfolio ↗</a> · <a href="mailto:letsmailrahul07@gmail.com">Say hello ↗</a>
  <br/><br/>
  <sub>Thanks for stopping by. 🌿</sub>
</div>
