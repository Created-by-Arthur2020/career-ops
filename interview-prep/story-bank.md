# Story Bank — Master STAR+R Stories

This file accumulates your best interview stories over time. Each evaluation (Block F) adds new stories here. Instead of memorizing 100 answers, maintain 5-10 deep stories that you can bend to answer almost any behavioral question.

## How it works

1. Every time `/career-ops oferta` generates Block F (Interview Plan), new STAR+R stories get appended here
2. Before your next interview, review this file — your stories are already organized by theme
3. The "Big Three" questions can be answered with stories from this bank:
   - "Tell me about yourself" → combine 2-3 stories into a narrative
   - "Tell me about your most impactful project" → pick your highest-impact story
   - "Tell me about a conflict you resolved" → find a story with a Reflection

## Stories

<!-- Stories will be added here as you evaluate offers -->
<!-- Format:
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** ...
**T (Task):** ...
**A (Action):** ...
**R (Result):** ...
**Reflection:** What I learned / what I'd do differently
**Best for questions about:** [list of question types this story answers]
-->

### [Execution Under Pressure] Log4j Enterprise Remediation
**Source:** Report #002 — Google — TPM II, Network Deployment Optimization
**S:** A critical CVE (Log4Shell) required 100% remediation across Verizon's enterprise infrastructure with a hard external deadline and zero tolerance for disruption to live retail operations.
**T:** Program-manage cross-org remediation — coordinate engineering squads, track progress, escalate blockers, and confirm 100% closure before the deadline.
**A:** Established a central plan of record with daily status cadence, structured escalation paths by squad, and real-time risk dashboard for exec visibility. Identified at-risk systems early and pre-staged remediation resources.
**R:** 100% remediation achieved, zero operational disruption.
**Reflection:** Speed of visibility matters more than speed of fixes. The teams that moved fastest were the ones with the clearest shared dashboard — not the best engineers. I'd front-load the observability layer on any future urgent program.
**Best for questions about:** Technical program execution, risk management, cross-functional coordination, "tell me about a time with a hard deadline," working under pressure

---

### [Delivery Improvement] On-Time Delivery 64% → 87%
**Source:** Report #002 — Google — TPM II, Network Deployment Optimization
**S:** Multi-squad Agile delivery at Verizon was chronically behind — 64% on-time delivery across retail platform programs, with no clear root cause analysis or accountability structure.
**T:** As PO/PE with no direct reports, improve delivery velocity without authority over engineering squads.
**A:** Redesigned sprint ceremonies, introduced dependency mapping between squads, created a lightweight risk register reviewed weekly, and shifted from output-focused standups to blocker-focused ones.
**R:** On-time delivery improved from 64% to 87% over multiple quarters.
**Reflection:** The bottleneck was visibility, not capacity. Teams were working hard on the wrong things. Once we made cross-squad dependencies visible in a shared format, blockers surfaced 2 sprints earlier than before. I'd do the dependency map on day 1 of any new program.
**Best for questions about:** Influence without authority, process improvement, program management, leading without a team, "tell me about a time you improved a process"

---

### [Stakeholder Alignment] $1.3M Retained Value Business Case
**Source:** Report #002 — Google — TPM II, Network Deployment Optimization
**S:** Contact center operations had persistent system-driven friction causing customer churn, but leadership lacked a quantified business case to prioritize platform fixes.
**T:** Translate 1,000+ contact center interactions into an executive-facing case for platform investment.
**A:** Analyzed interaction logs to isolate system-driven failure patterns (vs. human error), modeled the cost of each failure type, and built a retained-value case showing $1.3M at risk annually.
**R:** Executive sponsorship secured; platform changes prioritized in next planning cycle.
**Reflection:** Quantifying the cost of inaction is more persuasive than presenting a solution. Leadership doesn't buy solutions — they buy risk reduction. Frame every business case around what's being lost, not what's being built.
**Best for questions about:** Executive communication, data-driven decisions, influencing without authority, building business cases, "tell me about a time you drove a strategic decision"

---

### [Governance at Scale] Platform Roadmap Governance — 1,000+ Locations
**Source:** Report #002 — Google — TPM II, Network Deployment Optimization
**S:** Verizon's retail platform runs across 1,000+ store locations. Multiple squads contribute to a shared platform roadmap with competing priorities and no single arbiter.
**T:** Own the governance and prioritization process across all contributing squads — 50+ sessions per year.
**A:** Designed and ran a structured prioritization framework (impact vs. effort scoring, quarterly review cadence, stakeholder pre-alignment before sessions). Maintained the plan of record as single source of truth.
**R:** Multi-year platform roadmap executed with clear accountability and reduced priority conflicts across squads.
**Reflection:** The most valuable thing a TPM does in a governance role is reduce the cost of saying no. A clear framework lets teams understand *why* something didn't make the cut — which is more important than the decision itself for maintaining trust.
**Best for questions about:** Program governance, prioritization, roadmap management, "how do you handle competing priorities," stakeholder management at scale
