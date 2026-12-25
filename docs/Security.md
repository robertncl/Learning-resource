[Back to Index](index.html)

# Security

Focused on the two areas this repo prioritises — **Application Security** (secure coding, APIs, supply chain, policy-as-code) and **Azure Cloud Security** (Defender, Sentinel, SC-100/SC-200) — with a lean set of cloud-security foundations and a curated news/tools list at the end. :star: marks standout, widely recommended titles.

# ***Learning Path*** :dart:

A short, ordered route through the catalogue below: start at your level and move on when the checkpoint feels easy. Every pick is out now and has its full entry further down the page.

Two tracks. Take **Application Security** if you write software, **Azure Cloud Security** if you run it; the advanced stages overlap.

## Application Security track

### Stage 1 · Beginner

Recognise the common vulnerabilities and why they happen.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 1 | [Grokking Web Application Security](https://learning.oreilly.com/library/view/-/9781633438262/) | Book · 336 pp | The gentlest serious introduction, organised around real attacks and their fixes. |
| 2 | [Software Security for Developers](https://learning.oreilly.com/library/view/-/9781617298585/) | Book · 360 pp | Carries those ideas into everyday code and design. |

**Move on when** you can explain the OWASP Top 10 and spot an injection flaw in code review.

### Stage 2 · Intermediate

Attack and defend web apps and APIs.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 3 | [Web Application Security, 2nd Edition](https://learning.oreilly.com/library/view/-/9781098143923/) | Book · 444 pp | Recon, offence and defence in one book. |
| 4 | [Secure APIs](https://learning.oreilly.com/library/view/-/9781633436633/) | Book · 376 pp | Tokens, authorization and gateways done properly. |

**Move on when** you've worked through the core labs in the free PortSwigger Web Security Academy (linked below).

### Stage 3 · Advanced

Design against real attackers, and secure the pipeline.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 5 | [Hacking APIs](https://learning.oreilly.com/library/view/-/9781098130244/) | Book · 368 pp | Hands-on API testing from the attacker's side. |
| 6 | [Threat-Driven Software Development](https://learning.oreilly.com/library/view/-/9780135567289/) | Book · 401 pp | Starts from how real threat actors operate. Written at Microsoft. |
| 7 | [Software Supply Chain Security](https://learning.oreilly.com/library/view/-/9781098133696/) | Book · 244 pp | Dependencies, SBOMs, signing and provenance. |

**Move on when** you can threat-model a service and verify where its artifacts came from.

### Stage 4 · Expert

Build security controls other teams rely on.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 8 | [Authorization in Action](https://learning.oreilly.com/library/view/-/9781633435179/) | Book · 464 pp | RBAC, ABAC, ReBAC and policy engines, compared in depth. |
| 9 | [Policy as Code](https://learning.oreilly.com/library/view/-/9781098139179/) | Book · 556 pp | Enforces guardrails automatically across pipelines and clusters. |

**Move on when** your controls are automated, tested and used by teams you've never met.

## Azure Cloud Security track

AZ-500 was retired on 31 August 2026, so this track is built on SC-900, SC-300, SC-200 and SC-100.

### Stage 1 · Beginner

Learn cloud security basics and Microsoft's security vocabulary.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 1 | [Exam Ref SC-900 Microsoft Security, Compliance, and Identity Fundamentals, 2nd Edition](https://learning.oreilly.com/library/view/-/9780138363727/) | Book · 193 pp | A short map of Entra, Defender, Sentinel and Purview. |
| 2 | [Learning Cloud Security](https://learning.oreilly.com/library/view/-/9781098179410/) | Book · 336 pp | The provider-neutral concepts behind those products. |

**Move on when** you can describe shared responsibility and Zero Trust with Azure examples.

### Stage 2 · Intermediate

Get identity right, then harden workloads.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 3 | [Microsoft Identity and Access Administrator SC-300 Exam Guide - Second Edition](https://learning.oreilly.com/library/view/-/9781836200390/) | Book · 594 pp | Identity is the real perimeter in Azure. Covers Entra ID in depth. |
| 4 | [Practical Cloud Security, 2nd Edition](https://learning.oreilly.com/library/view/-/9781098148164/) | Book · 230 pp | Concise advice on data, assets, detection and response. |

**Move on when** you can replace standing admin access with conditional, just-in-time access.

### Stage 3 · Advanced

Detect, respond, and build secure Azure applications.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 5 | [Exam Ref SC-200 Microsoft Security Operations Analyst, 2nd Edition](https://learning.oreilly.com/library/view/-/9780135590805/) | Book · 323 pp | Sentinel and Defender for security operations, updated in 2026. |
| 6 | [Microsoft Sentinel Security Operations](https://learning.oreilly.com/videos/-/9781808653292/) | Video · 12 h | Hands-on KQL hunting, analytics rules and automation. |
| 7 | [Designing and Developing Secure Azure Solutions](https://learning.oreilly.com/library/view/-/9780137908790/) | Book · 528 pp | Joins both tracks: threat modelling, secure code and Azure services. From 2022, so check product names. |

**Move on when** you can write a KQL detection and trace an alert back to its cause.

### Stage 4 · Expert

Set security strategy for an organisation.

| # | Resource | Format | Why this one |
|---|---|---|---|
| 8 | [Microsoft Cybersecurity Architect Exam Ref SC-100 - Second Edition](https://learning.oreilly.com/library/view/-/9781836208518/) | Book · 300 pp | End-to-end Zero Trust strategy, governance and operations. |
| 9 | [Security Architecture for Hybrid Cloud](https://learning.oreilly.com/library/view/-/9781098157760/) | Book · 476 pp | A repeatable method for documenting and defending an architecture. |

**Move on when** you can present a multi-year security architecture and its trade-offs to leadership.

# ***Books*** :books:

### Application Security

[Software Security for Developers](https://learning.oreilly.com/library/view/-/9781617298585/) :star:

<img src="https://learning.oreilly.com/covers/9781617298585/800w/" width="380" height="550" />

> A developer-first guide to building security in — common vulnerability classes, secure coding, and defensive design patterns.

[Grokking Web Application Security](https://learning.oreilly.com/library/view/-/9781633438262/) :star:

<img src="https://learning.oreilly.com/covers/9781633438262/800w/" width="380" height="550" />

> Malcolm McDonald's friendly introduction to how web apps are attacked and how to defend them — the place to start.

[Web Application Security, 2nd Edition](https://learning.oreilly.com/library/view/-/9781098143923/) :star:

<img src="https://learning.oreilly.com/covers/9781098143923/800w/" width="380" height="550" />

> Andrew Hoffman's modern guide to how web apps are attacked and defended — recon, offensive techniques, and secure architecture.

[Hacking APIs](https://learning.oreilly.com/library/view/-/9781098130244/) :star:

<img src="https://learning.oreilly.com/covers/9781098130244/800w/" width="380" height="550" />

> Corey Ball's hands-on guide to discovering and exploiting API vulnerabilities — the go-to book for testing and hardening APIs.

[Secure APIs](https://learning.oreilly.com/library/view/-/9781633436633/)

<img src="https://learning.oreilly.com/covers/9781633436633/800w/" width="380" height="550" />

> Patterns and practices for designing and operating secure APIs — authentication, tokens, authorization, and gateways.

[Software Supply Chain Security](https://learning.oreilly.com/library/view/software-supply-chain/9781098133696/)

<img src="https://learning.oreilly.com/covers/9781098133696/800w/" width="380" height="550" />

> Securing the modern build-and-release pipeline — dependency risk, SBOMs, artifact signing, and provenance.

[Policy as Code](https://learning.oreilly.com/library/view/policy-as-code/9781098139179/)

<img src="https://learning.oreilly.com/covers/9781098139179/800w/" width="380" height="550" />

> Codify and automate security and compliance guardrails (e.g. with OPA) so policy is enforced continuously across pipelines.

[Threat-Driven Software Development: Defending online services from modern threat actors](https://learning.oreilly.com/library/view/-/9780135567289/) :star:

<img src="https://learning.oreilly.com/covers/9780135567289/800w/" width="380" height="550" />

> Michael Howard and Microsoft colleagues on designing and building services around how real attackers operate.

[Authorization in Action](https://learning.oreilly.com/library/view/-/9781633435179/)

<img src="https://learning.oreilly.com/covers/9781633435179/800w/" width="380" height="550" />

> Phillip Windley on designing application authorization — RBAC, ABAC, ReBAC, and policy engines.

[Mastering DevSecOps](https://learning.oreilly.com/library/view/-/9798868832284/)

<img src="https://learning.oreilly.com/covers/9798868832284/800w/" width="380" height="550" />

> Secure software delivery from code to cloud — shifting security into every stage of the pipeline.

[Practical MCP Security](https://learning.oreilly.com/library/view/-/9781807307578/)

<img src="https://learning.oreilly.com/covers/9781807307578/800w/" width="380" height="550" />

> Threats and defenses for Model Context Protocol servers and the AI agents that use them.

[Securing Non-Human Identities for AI](https://learning.oreilly.com/library/view/-/9781807609498/)

<img src="https://learning.oreilly.com/covers/9781807609498/800w/" width="380" height="550" />

> Managing secrets, service accounts, and agent identities — the machine identities AI systems depend on.

### Azure Cloud Security

[Exam Ref SC-900 Microsoft Security, Compliance, and Identity Fundamentals, 2nd Edition](https://learning.oreilly.com/library/view/-/9780138363727/)

<img src="https://learning.oreilly.com/covers/9780138363727/800w/" width="380" height="550" />

> Microsoft Press's short guide to the SC-900 exam — Entra, Defender, Sentinel, and Purview at a beginner's level.

[Microsoft Cybersecurity Architect Exam Ref SC-100 - Second Edition](https://learning.oreilly.com/library/view/-/9781836208518/) :star:

<img src="https://learning.oreilly.com/covers/9781836208518/800w/" width="380" height="550" />

> Design end-to-end security strategy across Azure and Microsoft 365 — Zero Trust, identity, and governance — for the SC-100 architect exam.

[Microsoft Defender for Cloud Cookbook](https://learning.oreilly.com/library/view/-/9781801076135/) :star:

<img src="https://learning.oreilly.com/covers/9781801076135/800w/" width="380" height="550" />

> Recipe-driven coverage of securing workloads with Microsoft Defender for Cloud — posture management (CSPM) and workload protection.

[Exam Ref SC-200 Microsoft Security Operations Analyst, 2nd Edition](https://learning.oreilly.com/library/view/-/9780135590805/)

<img src="https://learning.oreilly.com/covers/9780135590805/800w/" width="380" height="550" />

> Threat detection and response with Microsoft Sentinel and the Defender suite, mapped to the SC-200 security-operations exam.

[Unified SecOps Playbook](https://learning.oreilly.com/library/view/-/9781837632862/)

<img src="https://learning.oreilly.com/covers/9781837632862/800w/" width="380" height="550" />

> A practical playbook for Microsoft's unified security-operations platform, bringing Sentinel and Defender XDR together for detection and response.

[Microsoft Identity and Access Administrator SC-300 Exam Guide - Second Edition](https://learning.oreilly.com/library/view/-/9781836200390/)

<img src="https://learning.oreilly.com/covers/9781836200390/800w/" width="380" height="550" />

> Identity, access, and governance with Microsoft Entra ID — the foundation of Azure security — mapped to the SC-300 exam.

[Designing and Developing Secure Azure Solutions](https://learning.oreilly.com/library/view/-/9780137908790/) :star:

<img src="https://learning.oreilly.com/covers/9780137908790/800w/" width="380" height="550" />

> Michael Howard and colleagues on threat modelling, secure coding, and hardening Azure services — application and cloud security in one book.

[Microsoft Defender for Endpoint in Depth - Second Edition](https://learning.oreilly.com/library/view/-/9781837026111/)

<img src="https://learning.oreilly.com/covers/9781837026111/800w/" width="380" height="550" />

> A deep, practical guide to deploying, tuning, and operating Microsoft Defender for Endpoint at scale.

[Mastering Cloud Security Posture Management (CSPM)](https://learning.oreilly.com/library/view/mastering-cloud-security/9781837638406/)

<img src="https://learning.oreilly.com/covers/9781837638406/800w/" width="380" height="550" />

> Continuously find and fix cloud misconfigurations — the discipline behind Defender for Cloud and similar posture tools.

[Enhancing Your Cloud Security with a CNAPP Solution](https://learning.oreilly.com/library/view/enhancing-your-cloud/9781836204879/)

<img src="https://learning.oreilly.com/covers/9781836204879/800w/" width="380" height="550" />

> How cloud-native application protection platforms (CNAPP) unify posture, workload, and runtime security in one place.

### Cloud Security Foundations

[Practical Cloud Security, 2nd Edition](https://learning.oreilly.com/library/view/practical-cloud-security/9781098148164/) :star:

<img src="https://learning.oreilly.com/covers/9781098148164/800w/" width="380" height="550" />

> A pragmatic, provider-agnostic guide to securing cloud workloads — identity, data protection, detection, and response.

[Learning Cloud Security](https://learning.oreilly.com/library/view/-/9781098179410/)

<img src="https://learning.oreilly.com/covers/9781098179410/800w/" width="380" height="550" />

> Ric Messier's approachable, provider-neutral introduction to securing cloud workloads — identity, data, networking, and monitoring.

[Certificate of Cloud Security Knowledge (CCSK v5) Study Guide](https://learning.oreilly.com/library/view/-/9781098173401/)

<img src="https://learning.oreilly.com/covers/9781098173401/800w/" width="380" height="550" />

> Prep for the Cloud Security Alliance's vendor-neutral CCSK v5 certificate — cloud security fundamentals and best practices.

[Security Architecture for Hybrid Cloud](https://learning.oreilly.com/library/view/security-architecture-for/9781098157760/)

<img src="https://learning.oreilly.com/covers/9781098157760/800w/" width="380" height="550" />

> A Zero Trust-based reference architecture for securing hybrid and multicloud environments end to end.

[Cloud Native Security Cookbook](https://learning.oreilly.com/library/view/cloud-native-security/9781098106294/)

<img src="https://learning.oreilly.com/covers/9781098106294/800w/" width="380" height="550" />

> Hands-on recipes for securing cloud-native systems across AWS, Azure, and GCP.

[Cybersecurity Myths and Misconceptions](https://learning.oreilly.com/library/view/cybersecurity-myths-and/9780137929214/) :star:

<img src="https://learning.oreilly.com/covers/9780137929214/800w/" width="380" height="550" />

> Debunks the dangerous misunderstandings that quietly derail security programs — hard-won wisdom from Spafford, Metcalf, and Dykstra.

[(ISC)2 CCSP Certified Cloud Security Professional Official Study Guide, 3rd Edition](https://learning.oreilly.com/library/view/isc-2-ccsp-certified/9781119909378/)

<img src="https://learning.oreilly.com/covers/9781119909378/800w/" width="380" height="550" />

> The official preparation guide for the vendor-neutral CCSP cloud-security certification.

[Security in Computing, 6th Edition](https://learning.oreilly.com/library/view/security-in-computing/9780137891375/)

<img src="https://learning.oreilly.com/covers/9780137891375/800w/" width="380" height="550" />

> A comprehensive academic foundation spanning the breadth of information security.

[Adversarial Cloud Security](https://learning.oreilly.com/library/view/-/9783112232620/)

<img src="https://learning.oreilly.com/covers/9783112232620/800w/" width="380" height="550" />

> Cloud security from the attacker's perspective — attack paths through identity, misconfiguration, and workloads, and how to defend them.

[Learning Cybersecurity Fundamentals](https://learning.oreilly.com/library/view/-/9798341623590/)

<img src="https://learning.oreilly.com/covers/9798341623590/800w/" width="380" height="550" />

> A clear O'Reilly introduction to core security concepts, threats, and controls.

[Blue Team Handbook: SOC, SIEM, and Threat Hunting](https://learning.oreilly.com/library/view/-/9798341649958/)

<img src="https://learning.oreilly.com/covers/9798341649958/800w/" width="380" height="550" />

> Don Murdoch's practical field guide to running a SOC, tuning SIEM, and hunting threats.

[CompTIA Security+ SY0-801 Certification Guide - Fourth Edition](https://learning.oreilly.com/library/view/-/9781808087554/)

<img src="https://learning.oreilly.com/covers/9781808087554/800w/" width="380" height="550" />

> Ian Neil's guide to the new Security+ SY0-801 exam.

# ***Courses*** :computer:

[SC-200 Microsoft Security Operations Analyst](https://learning.oreilly.com/videos/-/9781836201632/)

<img src="https://learning.oreilly.com/covers/9781836201632/800w/" width="380" height="550" />

> Security-operations training for Microsoft Sentinel and the Defender suite, mapped to the SC-200 exam.

[Certified Cloud Security Professional (CCSP)](https://learning.oreilly.com/course/certified-cloud-security/9780138170622/)

<img src="https://learning.oreilly.com/covers/9780138170622/800w/" width="380" height="550" />

> Video preparation for the vendor-neutral CCSP cloud-security certification.

[CompTIA Security+ SY0-701](https://learning.oreilly.com/course/comptia-security-sy0-701/9780138251062/)

<img src="https://learning.oreilly.com/covers/9780138251062/800w/" width="380" height="550" />

> The standard entry-level certification covering core defensive security concepts.

[CISSP, 4th Edition](https://learning.oreilly.com/course/cissp-4th-edition/9780135328613/)

<img src="https://learning.oreilly.com/covers/9780135328613/800w/" width="380" height="550" />

> Comprehensive preparation for the gold-standard CISSP information-security certification.

[AI Security and Responsible AI Practices](https://learning.oreilly.com/course/ai-security-and/9780138361600/)

<img src="https://learning.oreilly.com/covers/9780138361600/800w/" width="380" height="550" />

> Securing AI systems and applying responsible-AI principles — safety, bias mitigation, and governance.

[Microsoft Sentinel Security Operations - SC-200, KQL, SIEM & Security Copilot](https://learning.oreilly.com/videos/-/9781808653292/) :star:

<img src="https://learning.oreilly.com/covers/9781808653292/800w/" width="380" height="550" />

> Hands-on Microsoft Sentinel for SC-200 — KQL hunting, analytics rules, automation, and Security Copilot.

[Application Security Essentials for Vibe Coders](https://learning.oreilly.com/videos/-/9781808651052/)

<img src="https://learning.oreilly.com/covers/9781808651052/800w/" width="380" height="550" />

> Security essentials for developers shipping AI-generated code — common vulnerabilities and how to catch them.

[Secure Software Maturity: CMMI, Secure-by-Design, and DevSecOps Foundations](https://learning.oreilly.com/videos/-/9781808825118/)

<img src="https://learning.oreilly.com/covers/9781808825118/800w/" width="380" height="550" />

> Building a secure software development program with CMMI, Secure-by-Design principles, and DevSecOps practices.

[Agentic AI for Cybersecurity](https://learning.oreilly.com/videos/-/9780135887837/)

<img src="https://learning.oreilly.com/covers/9780135887837/800w/" width="380" height="550" />

> Omar Santos on applying AI agents to security operations — and on securing those agents.

[AI for Cybersecurity (Video Collection)](https://learning.oreilly.com/videos/-/9780136193739/)

<img src="https://learning.oreilly.com/covers/9780136193739/800w/" width="380" height="550" />

> Omar Santos, Tim Warner, and William Easttom on using AI for defense — and securing AI systems themselves.

# ***Resources*** :bookmark_tabs:

<p>
&nbsp;&nbsp; <a href="https://owasp.org/www-project-top-ten/"><b>OWASP Top 10</b></a> - the standard awareness document for the most critical web application security risks.<br>
&nbsp;&nbsp; <a href="https://cheatsheetseries.owasp.org/"><b>OWASP Cheat Sheet Series</b></a> - concise, high-value guidance on application security topics.<br>
&nbsp;&nbsp; <a href="https://learn.microsoft.com/en-us/security/zero-trust/"><b>Microsoft Zero Trust Guidance</b></a> - Microsoft's official Zero Trust adoption and architecture guidance.<br>
&nbsp;&nbsp; <a href="https://learn.microsoft.com/en-us/azure/security/"><b>Azure Security Documentation</b></a> - official documentation for securing Azure workloads and services.<br>
&nbsp;&nbsp; <a href="https://thehackernews.com/"><b>The Hacker News</b></a> - leading news source dedicated to promoting awareness for security experts and hackers.<br>
&nbsp;&nbsp; <a href="https://latesthackingnews.com/"><b>Latest Hacking News</b></a> - provides the latest hacking news, exploits and vulnerabilities for ethical hackers.<br>
&nbsp;&nbsp; <a href="https://securitynewsletter.co/"><b>Security Newsletter</b></a> - security news as a weekly digest (email notifications).<br>
&nbsp;&nbsp; <a href="https://security.googleblog.com/"><b>Google Online Security Blog</b></a> - the latest news and insights from Google on security and safety on the Internet.<br>
&nbsp;&nbsp; <a href="https://blog.qualys.com/"><b>Qualys Blog</b></a> - expert network security guidance and news.<br>
&nbsp;&nbsp; <a href="https://www.darkreading.com/"><b>DARKReading</b></a> - connecting the Information Security Community.<br>
&nbsp;&nbsp; <a href="https://www.darknet.org.uk/"><b>Darknet</b></a> - latest hacking tools, hacker news, cybersecurity best practices, ethical hacking & pen-testing.<br>
&nbsp;&nbsp; <a href="https://twitter.com/disclosedh1"><b>publiclyDisclosed</b></a> - public disclosure watcher who keeps you up to date about the recently disclosed bugs.<br>
&nbsp;&nbsp; <a href="https://www.reddit.com/r/hacking/"><b>Reddit - Hacking</b></a> - a subreddit dedicated to hacking and hackers.<br>
&nbsp;&nbsp; <a href="https://packetstormsecurity.com/"><b>Packet Storm</b></a> - information security services, news, files, tools, exploits, advisories and whitepapers.<br>
&nbsp;&nbsp; <a href="https://sekurak.pl/"><b>Sekurak</b></a> - about security, penetration tests, vulnerabilities and many others (PL/EN).<br>
&nbsp;&nbsp; <a href="https://nfsec.pl/"><b>nf.sec</b></a> - basic aspects and mechanisms of Linux operating system security (PL).<br>
</p>

# ***Free Learning Resources*** :free:

Top free, community-recommended videos and hands-on labs to complement the books and courses above, focused on **application security** and practical skills. :star: marks standouts.

### :tv: Videos & Hands-On Labs

* [PortSwigger Web Security Academy](https://portswigger.net/web-security) :star: — 200+ free interactive labs and write-ups covering every OWASP Top 10 vulnerability; the single best free way to learn web hacking.
* [Solving XSS challenges from the Web Security Academy (NahamSec)](https://www.classcentral.com/course/youtube-solving-xss-challenges-from-portswigger-s-web-academy-179293) — video walkthroughs of real cross-site scripting labs.
* [Hacker101 (HackerOne)](https://www.hacker101.com/) :star: — a free web-security class with video lessons, guides, and a hands-on CTF.

### :page_facing_up: Articles, Docs & Practice

* [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) :star: — a deliberately insecure web app for safely practising attacks and defences.
* [TryHackMe](https://tryhackme.com/) — guided, hands-on security rooms with a generous free tier.
* [Cyber Security roadmap (roadmap.sh)](https://roadmap.sh/cyber-security) — a community-curated learning path covering AppSec, networking, and more.
* [OWASP Web Security Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/) :star: — the premier free, community-driven web application testing methodology.
* [Microsoft SC-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-900) — the official prep path for Security, Compliance & Identity Fundamentals (Azure security).
