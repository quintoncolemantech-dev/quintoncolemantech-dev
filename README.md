# Hi, I'm Quinton Coleman 👋

**Software engineer · Accessibility (Section 508 / WCAG) & security · U.S. Navy veteran**
M.S. Software Engineering, University of Maryland Global Campus (2026)

I build software that is secure and usable by everyone, and I use AI tools with a human check on every result.

### What I work on
- **Accessibility testing:** automated WCAG 2.2 AA checks with Playwright + axe-core, VPATs, screen-reader test plans
- **Application security:** access-control testing, CVSS 3.1 vulnerability scoring, secure CI/CD
- **AI-assisted engineering:** Claude, ChatGPT, GitHub Copilot and Gemini, always verified by hand

### Highlights
- Built a one-command accessibility test tool that checks 13 screens at 3 zoom levels and found 4 defects manual testing missed
- Found and fixed a **Critical** access-control defect in a healthcare caregiver app (OAuth 2.0 / HL7 FHIR)
- Led WCAG 2.2 AA work across web, mobile and desktop: Lighthouse 100, 0 axe violations
- Built a consent-sharing service with 182 automated tests in my capstone
- Raised test coverage from 73.5% to 83.2% and enforced it with a CI quality gate

### Projects (12 public repos, each with passing CI and a demo recording)
| Project | What it shows |
|---|---|
| [rest-api-auth](https://github.com/quintoncolemantech-dev/rest-api-auth) | FastAPI + JWT with patient/staff/admin roles; 13 tests, incl. one that fails the build if any endpoint is left unprotected |
| [secure-ci-pipeline](https://github.com/quintoncolemantech-dev/secure-ci-pipeline) | Least-privilege GitHub Actions pipeline with pytest, Bandit and pip-audit that blocks insecure code |
| [accessibility-test-tool](https://github.com/quintoncolemantech-dev/accessibility-test-tool) | WCAG 2.2 AA checks at desktop, 200% zoom and 320 px reflow: 13 serious findings before, 0 after |
| [secure-code-review-demo](https://github.com/quintoncolemantech-dev/secure-code-review-demo) | Finding and fixing broken access control (OWASP A01), proven with tests |
| [cvss-vulnerability-scoring](https://github.com/quintoncolemantech-dev/cvss-vulnerability-scoring) | CVSS 3.1 calculator matching official NVD scores (15 tests) |
| [prompt-injection-guard](https://github.com/quintoncolemantech-dev/prompt-injection-guard) | Six prompt-injection attacks as tests; a guard (input normalization + output filter) blocks all of them (17 tests) |
| [scan-and-harden-lab](https://github.com/quintoncolemantech-dev/scan-and-harden-lab) | Nmap scan of two deliberately weak services, hardened and rescanned, with attacker's-eye tests |
| [log-triage](https://github.com/quintoncolemantech-dev/log-triage) | Turns 352 lines of SSH log into a 4-line incident timeline, citing a log line for every claim |
| [co2-data-analysis](https://github.com/quintoncolemantech-dev/co2-data-analysis) | NOAA CO2 data cleaned in pandas, annual means in SQL, every year cross-checked (the check caught a real rounding bug) |
| [small-business-site](https://github.com/quintoncolemantech-dev/small-business-site) | Accessible one-page site checked by axe-core in CI; the first check caught a fade-in that hid text |
| [va-claims-checklist](https://github.com/quintoncolemantech-dev/va-claims-checklist) | Evidence checklist for VA claims, built for Veteran Service Officers (fictional data, not legal advice) |
| [tdd-bugfix-demo](https://github.com/quintoncolemantech-dev/tdd-bugfix-demo) | Test-driven bug fix: 4 tests failing against the old code, 6 passing after |

Portfolio with recordings: **[quintoncolemantech-dev.github.io](https://quintoncolemantech-dev.github.io)**

### Class projects (UMGC)
My graduate team work is on my school GitHub account, [@colemaninternational80-cmyk](https://github.com/colemaninternational80-cmyk):
- **CareConnect capstone** (SWEN 670): Medicare Blue Button / HL7 FHIR caregiver app, team repo [umgc/2026_fall_careconnect](https://github.com/umgc/2026_fall_careconnect)
- **CareConnect ADHD** (SWEN 661): accessible medication and appointment app on web, mobile and desktop, team repo [shaynemcp/careconnect-adhd](https://github.com/shaynemcp/careconnect-adhd)

### Tech
`Python` `FastAPI` `TypeScript` `React` `Java / Spring Boot` `Flutter` `PostgreSQL` `Playwright` `axe-core` `Jest` `JUnit` `GitHub Actions` `Bandit` `pip-audit` `Docker` `Kali Linux`

### Currently learning
Google Cybersecurity Certificate · CompTIA Security+ · Nmap · Wireshark · Burp Suite · Splunk

### Connect
- Portfolio: [quintoncolemantech-dev.github.io](https://quintoncolemantech-dev.github.io)
- LinkedIn: [linkedin.com/in/quinton-coleman-swe](https://www.linkedin.com/in/quinton-coleman-swe)
- Email: quinton.coleman.tech@gmail.com
