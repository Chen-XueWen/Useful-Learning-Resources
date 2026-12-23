# After Coding Is Solved: What Remains for Software Engineers?

> **Source Video:** [寫程式交給 AI 之後，工程師還剩什麼？五位重量級人物的共識與分歧](https://youtu.be/soLgqhirjt4) by **Semi AI Radar** (Dec 15, 2026)
> **Scope:** English write-up synthesizing five 2026 interviews and talks from Simon Willison, Boris Cherny, Andrej Karpathy, Satya Nadella, and Kent Beck.

In 2026, two veteran engineers looked at the same AI coding wave and reached opposite headlines. Boris Cherny (Head of Claude Code at Anthropic) stated that coding is largely solved. Kent Beck (creator of Extreme Programming and Test-Driven Development) called the claim that AI writes better code than humans "balderdash."

Despite the sharp rhetoric, comparing five major 2026 interviews and keynotes reveals a clear pattern: all five leaders agree on **four structural shifts** in software engineering, and remain divided on **three open questions** about roles, full automation, and the human cost of the transition.

---

## The Five Heavyweights and Their Spectrum

Ranked from strongest agreement that "coding is solved" to sharpest pushback:

| Speaker | Role & Background | Stance on "Coding Is Solved" | Defining 2026 Signal |
| :--- | :--- | :--- | :--- |
| **Boris Cherny** | Head of Claude Code, Anthropic | Most bullish | Has not manually edited code since Nov 2025; ships 10 to 30 PRs/day with ~5 parallel agents |
| **Simon Willison** | Independent developer, Django co-creator (27 years coding) | Strongly agrees | 98% of his code in the past 6 months was AI-written; agents run for hours or days |
| **Satya Nadella** | CEO, Microsoft (started career as a software engineer) | Pragmatic shift | Code moved from input to output; building software factories inside Windows |
| **Andrej Karpathy** | OpenAI co-founder, former Tesla Autopilot lead; coined "vibe coding" | Conditional agreement | Intelligence is "jagged"; separates vibe coding from agentic engineering |
| **Kent Beck** | Creator of XP and TDD | Explicitly opposed | Admits 3 of his own craft books are obsolete, yet treats AI as a literal genie that demands adversarial review |

![Is Coding Solved? Five Heavyweights on One Spectrum](imgs/01-five-heavyweights-spectrum.png)

---

## The Four Consensuses

### Consensus 1: Only the Inner Coding Loop Is Solved

Simon Willison frames coding as an iterative loop: **write code, run tests, inspect the result, modify, repeat**. Earlier models lost track of what they were doing after roughly 20 turns. Current agents execute that loop continuously for hours or even days.

* **Simon Willison:** 98% of the code he produced over the past six months was written by AI.
* **Boris Cherny:** Has not hand-edited a line of code since November 2025, merges 10 to 30 pull requests per day, and kept roughly five agents running even while recording his podcast interview.
* **Kent Beck:** Even as the most skeptical voice in the group, he acknowledges that at least three books he wrote on line-level programming craft are now obsolete and should be discarded. Micro-level decisions (variable naming, splitting small functions, formatting) no longer carry the leverage they once did.

### Consensus 2: The Bottleneck Moved to Specification and Verification

When writing code becomes cheap, scarcity shifts to both ends of the pipeline. Satya Nadella summarizes what Microsoft is observing: **code moved from being an input** (written line by line by humans) **to being an output** (produced by agents). Two tasks now dominate:

1. **Specification and intent:** Stating clearly what you actually want built.
2. **Verification:** Treating every failure as a signal to add a regression test case that proves the fix holds.

Kent Beck compares AI to a **genie in a lamp**: it grants your wish literally, which is often not what you truly wanted. He cites an experiment where someone spent **$10,000 in tokens** to have AI build a C compiler; on closer inspection, it only *looked* like a compiler. Historically, clean, well-structured code served as a reliable heuristic for trustworthy code. Beck argues that heuristic is now broken, and engineers must inspect AI output with skepticism and an adversarial mindset.

The sharpest verification crisis is **cybersecurity**:

* **Vulnerability avalanche:** Willison notes that 2026 models became abruptly stronger at finding vulnerabilities and writing exploits. A **21-year-old bug in the Linux kernel** was uncovered, and a single release of his own software patched **13 security vulnerabilities** at once.
* **Deployment reality:** Finding a flaw is only half the work. If **1 million smart refrigerators** run vulnerable firmware, someone still has to roll out and verify updates across 1 million devices.
* **Triage overload:** Open-source maintainers are flooded with AI-generated vulnerability reports, and experienced engineers are still required to separate real risks from noise.
* **Dual-layer review:** Even Boris Cherny emphasizes that while 100% of his code is written by Claude, he still reads it to verify correctness and safety. At Anthropic, every pull request goes through an automated Claude review followed by a mandatory human review.

![Where the Software Engineering Bottleneck Moved](imgs/02-bottleneck-shift.png)

### Consensus 3: Understanding Cannot Be Outsourced

Asked what remains worth learning deeply when intelligence becomes cheap, Andrej Karpathy quotes a line he keeps returning to:

> *"You can outsource your thinking, but you can't outsource your understanding."*

Karpathy describes model capability as **jagged**. The same frontier model can refactor a 100,000-line codebase and discover zero-day vulnerabilities, yet if you ask whether to drive or walk to a car wash 50 meters away to get your car washed, it may recommend walking because it is close. Because failure modes are uneven, humans must remain in the loop and track what the system is doing.

What "understanding" means has also shifted:

* **Not memorizing APIs:** Karpathy admits he no longer remembers exact PyTorch details like `reshape` or `permute`, and does not need to.
* **Systems mental models:** You still need to know how data is laid out in memory and when an operation triggers an extra memory copy. Taste, engineering judgment, and design remain human responsibilities.
* **Knowing what NOT to build:** Karpathy spent substantial effort building an app called **MenuGen** (photograph a text-only restaurant menu, generate photos for each dish), only to realize he could drop the menu photo directly into Gemini and ask it to render the dishes. His verdict: the app should never have existed.
* **Knowing what IS possible:** When one of **40 unopened moving boxes** in Simon Willison's home began beeping from a low-battery smoke detector, he used two phones, two laptops, and an iPad as **five microphones** and directed an agent to build an acoustic triangulation system accurate to **within 40 cm**. Because he understood the underlying physics and feasibility, a short prompt was enough to delegate it.

Karpathy draws a sharp line between two modes of AI-assisted development:

| Mode | Core Purpose | Quality Standard |
| :--- | :--- | :--- |
| **Vibe Coding** | Raises the floor for everyone; anyone can assemble working prototypes | Best-effort, exploratory |
| **Agentic Engineering** | Preserves professional software quality bars while accelerating output far beyond 10x | Zero tolerance for added bugs or vulnerabilities; full human accountability |

### Consensus 4: Engineers Are Shifting from Executors to Orchestrators

Simon Willison describes a Sunday spent advancing **six projects simultaneously** by switching between parallel agents. Programmers who spent their careers avoiding the engineering management track suddenly find that delegation, context-switching, and review are now the core of the job.

* **Interruptions are cheap now:** Historically, interrupting a programmer destroyed the mental stack they had built up. Now that working context lives inside the agent, you can pause, switch tasks, and ask the agent where you left off.
* **Who adapts fastest:** Willison observes that former tech leads and engineering managers adapt most smoothly, whereas engineers who deliberately avoided management roles feel the most disoriented.
* **Organizational scale (Software Factories):** Satya Nadella describes the Windows team turning crash-dump-to-fix workflows into a software factory. Because Windows is a decades-old **brownfield** system, teams must harden version control, build infrastructure, and CI/CD in the right order before scaling automation.
* **The AI-native growth unit:** Nadella defines how AI-native companies scale: start with **one human plus one token budget**. When that person maxes out their token budget, hire the next human and allocate the next token budget to their factory.
* **Trust architecture:** Nadella warns that models are getting more capable, **not more reliable**. Agents must not hold raw permissions directly; an explicit trust and observability layer must sit in the middle so humans can see and govern every action.

![Four Consensuses vs. Three Open Debates](imgs/03-consensuses-vs-debates.png)

---

## The Three Open Debates

### Debate 1: Generalist Builder vs. Deep Specialist

* **The Builder camp (Boris Cherny):** Predicts the title "Software Engineer" will fade in favor of "Builder." He compares the shift to the 15th-century printing press: when fewer than 1% of Europeans were literate scribes, one scribe remarked after print arrived that he never liked copying text anyway; he preferred illustrating and binding books. Inside Cherny's team, engineering, product management, and design already overlap by roughly **50%**. Curious cross-disciplinary generalists thrive.
* **The Deep Specialist camp (Simon Willison & Satya Nadella):** Willison uses a **plumber analogy**: free plumbing tutorials exist all over the internet, yet most people still pay a licensed plumber. Engineers who only convert specs into code are at highest risk, while deep specialists who tackle complex systems and security remain essential. Nadella notes that one of Microsoft's fastest-growing roles is the **Forward Deployed Engineer (FDE)**, embedded directly alongside customers to build real systems end to end.
* **The Junior Engineer question:** Willison originally expected mid-level engineers to struggle most, but revised his view: **junior engineers** face the toughest market because many companies paused entry-level hiring. At the same time, some firms intentionally recruit AI-native juniors who carry no legacy habits and sometimes move faster than seniors.

### Debate 2: Can the "Dark Factory" Run Without Humans?

* **Toward full autonomy (Boris Cherny):** Pushes workflows toward higher automation. Claude already reads user feedback, bug reports, and telemetry data to propose what to fix and what to build next.
* **Why human learning stays essential (Kent Beck):** Beck models the economic value of software as:

  > **Economic Value = Current Features + Future Options**

  Every feature added consumes some of your future ability to change the codebase. Without deliberate pauses to refactor, eliminate duplication, or throw code away and rewrite it cleanly, the system collapses to **absolute zero** (any change breaks something else, forcing a full rewrite).

  > *"It used to take us a hundred people ten years to get to this absolute zero state where we can't make any changes without breaking something else. And now, with AI, I can do this in the privacy of my own office. One person, one week."* (Kent Beck)

  Beck illustrates software as a learning process with a story from his early days pairing with **Ward Cunningham** (inventor of the wiki). After spending a full afternoon getting messy code barely working, Ward switched off the computer without saving. The next morning, they rebuilt the entire afternoon's work in **15 minutes**, far cleaner than before. Because software is a byproduct of learning, Beck is deeply pessimistic about fully unattended **Dark Factories** and "write a perfect spec, generate in one shot" workflows, which he dismisses as a revival of waterfall development.

![Features vs. Future Options: Why Unchecked AI Hits Zero Fast](imgs/04-kent-beck-options-curve.png)

### Debate 3: More Joy or More Exhaustion (and Measuring the Wrong Things)?

* **Higher joy (Boris Cherny):** Says he has never enjoyed building software more, because agents handle tedious implementation details.
* **AI Mania and "Deep Blue" blues (Simon Willison):** Reports the opposite. He expected tools to make life easier, yet feels more challenged and exhausted than ever. He coins **AI Mania** for the compulsion where any idle agent feels like wasted time, disrupting even sleep. He also names the quiet identity loss among engineers **Deep Blue** (after the IBM chess computer that beat Garry Kasparov in 1997). Still, he pushes back against doom: if engineers were truly obsolete, he would not be working harder and generating more value than ever.
* **Measuring the wrong link in the chain (Kent Beck):** Warns against mistaking volume for value. Having an AI generate **200,000 lines of code** or dozens of pull requests measures only **input**, not whether user behavior changed or whether the shared mission moved forward.

```mermaid
flowchart LR
    A["Input<br/>(200k LOC, PR count,<br/>token spend)"] --> B["Output<br/>(Shipped features,<br/>artifacts)"]
    B --> C["Outcome<br/>(User behavior<br/>actually changes)"]
    C --> D["Mission<br/>(Shared goal of builders<br/>& users advances)"]

    style A fill:#FBE3DD,stroke:#24303A,stroke-width:2px,color:#1B252E
    style B fill:#F4DCA0,stroke:#24303A,stroke-width:2px,color:#1B252E
    style C fill:#CFECE1,stroke:#24303A,stroke-width:2px,color:#1B252E
    style D fill:#6BB39B,stroke:#24303A,stroke-width:2px,color:#10241D
```

---

## Three Priorities Going Forward

Synthesizing all five perspectives leaves three concrete areas where engineering leverage concentrates:

1. **Decide what to build (and how far to take it):** Grounded in understanding that cannot be outsourced.
2. **Prove that it is right:** Rigorous verification, security discipline, and healthy skepticism toward plausible-looking AI output.
3. **Design systems for both agents and change:** Build reliable harnesses, trust boundaries, and clean architectures that preserve future options rather than crashing into absolute zero.

Simon Willison's closing reflection captures the core boundary between tools and builders:

> *"The one thing I don't think agents have is agency... that I still think is a uniquely human trait."*

Once coding is handed over to AI, deciding where to go and what is worth changing remains a human responsibility.

---

## Primary Sources

* **Synthesis Video:** Semi AI Radar, [*寫程式交給 AI 之後，工程師還剩什麼？五位重量級人物的共識與分歧*](https://youtu.be/soLgqhirjt4) (Dec 15, 2026)
* **Simon Willison:** Lenny's Podcast, [*Coding is solved: Now what do we do?*](https://www.youtube.com/watch?v=izuAcwXLDso) (Nov 29, 2026)
* **Boris Cherny:** Lenny's Podcast, [*Head of Claude Code: What happens after coding is solved*](https://www.youtube.com/watch?v=We7BZVKbCVw) (Feb 19, 2026)
* **Andrej Karpathy:** Sequoia Capital AI Ascent, [*From Vibe Coding to Agentic Engineering*](https://www.youtube.com/watch?v=96jN2OCOfLs) (Apr 29, 2026)
* **Satya Nadella:** The Pragmatic Engineer, [*Software engineering after code becomes cheap*](https://www.youtube.com/watch?v=0NE89Nzfk20) (Nov 16, 2026)
* **Kent Beck:** Rise8 Prodacity 2026, [*Software Engineering in the Age of AI*](https://www.youtube.com/watch?v=F8fBgDCf2Y4) (2026)
