<picture>
  <source media="(max-width: 620px)" srcset="assets/qa-station/hero-mobile.svg">
  <img src="assets/qa-station/hero.svg" width="100%" alt="MINIKAO QA STATION: Jack Kao’s pink-and-lime mascot in pixel squares">
</picture>

<h1 align="center">Jack Kao</h1>

<p align="center">
  <em>QA engineer focused on cross-platform testing, automation, and human-reviewed AI workflows. I build the <code>mk-*</code> MCP family and ship indie apps.</em>
</p>

<p align="center">
  <a href="https://mcp.chenjundigital.com"><img src="https://img.shields.io/badge/Family%20site-mcp.chenjundigital.com-D4A843?style=flat-square" alt="Family site" /></a>
  <a href="https://dev.to/kao273183"><img src="https://img.shields.io/badge/Dev.to-Blog-black?style=flat-square&logo=dev.to&logoColor=white" alt="Dev.to" /></a>
  <a href="https://www.buymeacoffee.com/minikao"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" /></a>
</p>

---

### About me

```text
$ git log --oneline --max-count=3
● qa       Write tests and make failures easier to investigate
│
● mcp      Build the tools I wish those tests had
│
● apps     Ship 吃吃帖 and 別扣我 on iOS + Android
```

QA engineer by trade. I spend my days writing tests, and my evenings shipping the tools I wish those tests had.

Two parallel tracks:

- **Open source** — the `mk-*` MCP family for the full AI dev pipeline (cards below).
- **Apps** — `吃吃帖` (location-based foodie community) and `別扣我` (driver's dashboard / speed-cam companion), both on iOS + Android.

Hobby is the same as work — build software, chase new tech, try to make QA simpler. Less *"AI replaces testers"* hype, more *"the next round of tests is one prompt away."*

---

### How I work in QA · 工作專業

I build QA workflows that connect requirements, test cases, automation, and release evidence. My day-to-day work spans **iOS, Android (including Flutter), Web, APIs, and back-office CMS**, with coverage across membership, payments, points, and campaigns.

**01 / Test design & quality management**  
I standardize how the team writes and classifies black-box and white-box cases and reports results and defects in Jira. Each expected result points back to the relevant spec section so engineering, product, and QA can review against the same acceptance criteria.

**02 / API automation**  
I build Pytest suites for positive, negative, boundary, and error scenarios, including response-schema checks. I maintain scripts in the test management platform, review changes through PRs, and map tests to API docs to track coverage. I also built a workflow that diffs API spec revisions and alerts the responsible engineers.

**03 / Web & mobile E2E**  
I use Playwright for back-office Web E2E and Maestro on physical Android devices for app E2E. The mobile suites cover authenticated flows in a controlled test environment.

**04 / Test reporting & analytics QA**  
Regression runs generate HTML reports that I publish through AWS S3 and CloudFront. For analytics, I cross-check SDK logs, GTM configuration, and GA4 reports, including events from in-app WebViews. I added safeguards so test traffic stays in the test environment.

**05 / AI-assisted QA**  
I connect Claude Code and MCP with Jira, Sentry, GA4, and a test management platform. AI drafts cases from requirements and API specs; people review them before they enter the platform. I built MCP tools to seed synthetic data and control dedicated test devices, packaged **20+ QA Agent Skills** for repeatable work, and built a Slack agent to summarize QA queues and deployment status, flag spec changes, and track follow-ups.

---

### What I'm building

Open-source MCP servers for the AI-driven dev pipeline. Each member owns one stage:

```
Idea → Plan → Spec → Code (your IDE) → Test → Coverage → Coach
       mk-plan mk-spec your IDE        mk-qa  mk-spec    both
```

The family wraps the *rails*; code-writing stays in your IDE. Three MCPs, one pipeline.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/kao273183/mk-plan-master">
        <img src="assets/qa-station/project-02.svg" width="260" alt="mk-plan-master project card" />
        <br/>
        <strong>mk-plan-master</strong>
      </a>
      <br/>
      <sub>規劃大師</sub>
      <br/>
      <sub>idea triage · RICE scoring · spec-draft bridge</sub>
      <br/><br/>
      <a href="https://pypi.org/project/mk-plan-master/"><img src="https://img.shields.io/pypi/v/mk-plan-master?label=pypi&color=3775A9&logo=pypi&logoColor=white" alt="PyPI" /></a>
      <br/>
      <a href="https://github.com/kao273183/mk-plan-master"><img src="https://img.shields.io/github/stars/kao273183/mk-plan-master?style=social" alt="Stars" /></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/kao273183/mk-spec-master">
        <img src="assets/qa-station/project-03.svg" width="260" alt="mk-spec-master project card" />
        <br/>
        <strong>mk-spec-master</strong>
      </a>
      <br/>
      <sub>規格大師</sub>
      <br/>
      <sub>specs → scenarios · coverage matrix</sub>
      <br/><br/>
      <a href="https://pypi.org/project/mk-spec-master/"><img src="https://img.shields.io/pypi/v/mk-spec-master?label=pypi&color=3775A9&logo=pypi&logoColor=white" alt="PyPI" /></a>
      <br/>
      <a href="https://github.com/kao273183/mk-spec-master"><img src="https://img.shields.io/github/stars/kao273183/mk-spec-master?style=social" alt="Stars" /></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/kao273183/mk-qa-master">
        <img src="assets/qa-station/project-01.svg" width="260" alt="mk-qa-master project card" />
        <br/>
        <strong>mk-qa-master</strong>
      </a>
      <br/>
      <sub>測試大師</sub>
      <br/>
      <img src="https://raw.githubusercontent.com/kao273183/mk-qa-master/main/assets/logo.png" alt="MK QA Master logo" width="36" />
      <br/>
      <sub>cross-runner test gen · run · coach</sub>
      <br/><br/>
      <a href="https://pypi.org/project/mk-qa-master/"><img src="https://img.shields.io/pypi/v/mk-qa-master?label=pypi&color=3775A9&logo=pypi&logoColor=white" alt="PyPI" /></a>
      <br/>
      <a href="https://github.com/kao273183/mk-qa-master"><img src="https://img.shields.io/github/stars/kao273183/mk-qa-master?style=social" alt="Stars" /></a>
    </td>
  </tr>
</table>

---

### Apps I ship

Two indie apps I built, maintain, and dogfood every day. Both iOS + Android.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>吃吃帖</strong> <em>· chichitie</em>
      <br/>
      <sub>Location-based foodie community — see what's good nearby, share what you found, follow what your friends loved.</sub>
      <br/><br/>
      <a href="https://apps.apple.com/tw/app/%E5%90%83%E5%90%83%E5%B8%96/id6758126443">
        <img src="https://img.shields.io/badge/App%20Store-Download-0D96F6?style=flat&logo=app-store&logoColor=white" alt="App Store" />
      </a>
      <a href="https://play.google.com/store/apps/details?id=com.antigravity.foodie_map">
        <img src="https://img.shields.io/badge/Google%20Play-Get%20it-414141?style=flat&logo=google-play&logoColor=white" alt="Google Play" />
      </a>
    </td>
    <td align="center" width="50%">
      <strong>別扣我</strong> <em>· nokou</em>
      <br/>
      <sub>A driver's mobile dashboard — real-time speed, speed-cam alerts, keep your license points off the chopping block.</sub>
      <br/><br/>
      <a href="https://apps.apple.com/tw/app/%E5%88%A5%E6%89%A3%E6%88%91-%E4%BD%A0%E7%9A%84%E8%A1%8C%E5%8B%95%E5%84%80%E8%A1%A8%E6%9D%BF/id6758271584">
        <img src="https://img.shields.io/badge/App%20Store-Download-0D96F6?style=flat&logo=app-store&logoColor=white" alt="App Store" />
      </a>
      <a href="https://play.google.com/store/apps/details?id=com.minikao.speed_defense_system">
        <img src="https://img.shields.io/badge/Google%20Play-Get%20it-414141?style=flat&logo=google-play&logoColor=white" alt="Google Play" />
      </a>
    </td>
  </tr>
</table>

---

### What I work with

**QA / test automation**
<br/>
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=flat&logo=cypress&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![Go test](https://img.shields.io/badge/Go%20test-00ADD8?style=flat&logo=go&logoColor=white)
![Maestro](https://img.shields.io/badge/Maestro-mobile-7C3AED?style=flat)

**AI / MCP**
<br/>
![MCP](https://img.shields.io/badge/MCP-compatible-7C3AED?style=flat)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat)
![Codex](https://img.shields.io/badge/Codex%20CLI-412991?style=flat)

**Mobile**
<br/>
![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)

**Languages + tooling**
<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat&logo=astro&logoColor=white)

---

### Latest writing

<!-- BLOG-POST-LIST:START -->
- [Testing Edge AI from an MCP tool: I pointed mk-qa-master at my webcam and YOLO answered](https://dev.to/kao273183/testing-edge-ai-from-an-mcp-tool-i-pointed-mk-qa-master-at-my-webcam-and-yolo-answered-4gj3) · Thu Jun 04 2026 1:02 AM
- [From mock-only-works to real-world-works: 48 hours of reCAPTCHA debugging](https://dev.to/kao273183/from-mock-only-works-to-real-world-works-48-hours-of-recaptcha-debugging-d6e) · Mon May 25 2026 2:46 AM
- [I open-sourced 24 QA skills for Claude Code — from spec to release](https://dev.to/kao273183/i-open-sourced-24-qa-skills-for-claude-code-from-spec-to-release-2d57) · Fri May 22 2026 3:16 AM
- [The 10% CAPTCHA problem in QA — and why your AI solver should refuse Google login](https://dev.to/kao273183/the-10-captcha-problem-in-qa-and-why-your-ai-solver-should-refuse-google-login-3aoe) · Tue May 19 2026 8:34 AM
- [Claude can drive Schemathesis + Postman through one MCP — I shipped both runners in one day](https://dev.to/kao273183/claude-can-drive-schemathesis-postman-through-one-mcp-i-shipped-both-runners-in-one-day-4m4) · Sun May 17 2026 2:18 PM

<!-- BLOG-POST-LIST:END -->

[See more on Dev.to →](https://dev.to/kao273183)

---

### Stats

[![GitHub contribution grid, 666 contributions in the public snapshot ending December 16, 2026](assets/qa-station/contributions.svg)](https://github.com/kao273183#contribution-graph)

<sub>Snapshot from GitHub’s public contribution calendar. Open the graph for live activity.</sub>

<p>
  <img src="https://img.shields.io/github/followers/kao273183?label=Followers&style=for-the-badge&color=D4A843&labelColor=0D1117" alt="Followers" />
  <img src="https://komarev.com/ghpvc/?username=kao273183&style=for-the-badge&color=D4A843&label=Profile+views" alt="Profile views" />
</p>

<!-- If github-readme-stats.vercel.app ever stops 503-ing, you can re-enable
     the stats cards by uncommenting these:

[![Jack's GitHub stats](https://github-readme-stats.vercel.app/api?username=kao273183&show_icons=true&hide_border=true&bg_color=00000000&icon_color=D4A843&title_color=D4A843&text_color=8B949E)](https://github.com/kao273183)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=kao273183&layout=compact&hide_border=true&bg_color=00000000&title_color=D4A843&text_color=8B949E)](https://github.com/kao273183)

The cards rely on github-readme-stats.vercel.app, which is rate-limited on
the public free tier and 503s frequently. For a reliable version, fork
github-readme-stats and deploy to your own Vercel account, then point
these URLs at <your-deployment>.vercel.app instead.
-->


---

### Connect

- Family site — <https://mcp.chenjundigital.com>
- Dev.to — <https://dev.to/kao273183>
- Buy me a coffee — <https://www.buymeacoffee.com/minikao>
- GitHub — you're already here

<p align="center">
  <sub>Building solo · see each repo for its license · feedback always welcome</sub>
</p>
