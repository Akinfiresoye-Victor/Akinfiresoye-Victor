<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:4c2bd6,100:00b8a3&height=230&section=header&text=Victor%20Akinfiresoye&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Founder%20of%20Estate%20Web%20and%20ZenoLabs%20%C2%B7%20AI%20Engineer&descSize=18&descAlignY=60" width="100%" />

<a href="https://github.com/Akinfiresoye-Victor">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1400&color=00B8A3&center=true&vCenter=true&width=780&lines=Founder+of+Estate+Web.;Founder+of+ZenoLabs.;Author+of+zai-agent-tools.+pip+install+zai-agent-tools;Local-first.+Understood+end+to+end.+Python+all+the+way." alt="Typing animation" />
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-akinfiresoye-bb2210337)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:victorakinfiresoye30@gmail.com)
[![PyPI](https://img.shields.io/badge/pip%20install-zai--agent--tools-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/zai-agent-tools/)

</div>

---

## Who I am

I'm an AI engineer and a two-time founder, building from Akure, Ondo State, Nigeria while studying Computer Science.

- **Estate Web** is my biggest project: A complete real estate management platform built for companies, agents, customers and Landlords (https://estatewebng.com).
- **ZenoLabs** is my second venture: a connected family of AI products that I'm finishing completely before I launch them.
- **zai-agent-tools** is the Python package I released that both of them stand on.

```python
# profile.py
me = {
    "role":       ["Founder, Estate Web", "Founder, ZenoLabs", "AI Engineer"],
    "language":   "Python",
    "base":       "Akure, Ondo State, Nigeria",
    "studying":   "Computer Science",
    "published":  "zai-agent-tools  ->  pip install zai-agent-tools",
    "rule":       "If I can't explain how it works, I haven't finished building it.",
}
```

---

## How it all fits together

Everything I build shares one foundation. I wrote the agent tools once, released them as a package, and every product uses them.

```mermaid
flowchart TB
    Z["zai-agent-tools<br/>released on pip<br/>shared AI agent tools"]

    Z --> E["Estate Web<br/>live real estate platform"]
    Z --> L["ZenoLabs<br/>family of AI products"]

    L --> T["ZenoThistle<br/>desktop assistant"]
    L --> M["ThistleMini<br/>hotkey sidekick"]
    L --> P["ZenoPilot<br/>AI social media manager"]
    L --> C["ZenoConnect<br/>phone to laptop"]

    P -. "promotes" .-> E
```

**How to read this:** the box at the top is the base layer. A *package* is code you can install with one command so you never rewrite it. Because my tools live in a package, a fix or a new ability made once reaches every product that uses it. The dotted arrow means ZenoPilot, the social media manager, exists partly to promote Estate Web.

---

## Estate Web

> My biggest project, and the one I'm proudest of.

Estate Web is a real estate platform for property companies and agents, built with Django and Django REST Framework. It covers the whole business, not just listings:

| Area | What it does |
|---|---|
| Listings | Properties for sale and for rent, with search, comparison and wishlists |
| Leads | A pipeline that follows a customer from first enquiry to a closed deal |
| Appointments | Scheduling and managing property viewings |
| Team | Staff and agents under one company account |
| Analytics | How each listing performs and how it ranks in the market |
| Recommendations | An AI engine that suggests the right properties |

I designed it, built it, and deployed it myself on my own server with automatic deployments from GitHub.

---

## ZenoLabs

ZenoLabs is the home of my AI products. They share one idea: **a small team of specialised agents beats a single model doing everything.**

```mermaid
flowchart LR
    U([You]) --> T["Thistle<br/>orchestrator"]
    T --> R{"Model router"}
    R --> C["Cloud models<br/>Gemini, Claude, OpenAI,<br/>Groq, OpenRouter"]
    R --> L["Local models<br/>Ollama"]

    T --> B["Bud<br/>builds the work"]
    B --> G["Gladiolus<br/>tests the result"]
    G -- "passes" --> D([Delivered])
    G -- "bug found" --> O["Orchid<br/>supervises and sets safety rules"]
    O -- "fix instructions" --> B
```

**How to read this:** you ask Thistle for something. Thistle chooses a model, either in the cloud or running on your own laptop. **Bud** builds. **Gladiolus** is the only agent allowed to say "this works", because it actually runs and tests the result. When it finds a bug, **Orchid**, the supervisor, tells Bud how to fix it, and the loop repeats. The builder never grades its own homework.

I'm not launching these one at a time. I'm finishing the whole family first, so that when ZenoLabs opens, every product is solid and they work together.

---

## zai-agent-tools

```bash
pip install zai-agent-tools
```

A lightweight Python package of the basic building blocks that AI agents need. I built it because I kept writing the same tools for every project. Now they live in one place, and my products depend on it. It's also open for anyone else building agents in Python.

---

## Status board

```mermaid
flowchart LR
    subgraph RELEASED["Released"]
        A["zai-agent-tools"]
        B["Estate Web"]
    end

    subgraph BUILDING["Building"]
        C["ZenoThistle"]
        D["ThistleMini"]
        E["ZenoPilot"]
        F["Ollambo"]
    end

    subgraph PLANNED["Planned"]
        G["ZenoConnect"]
        H["App connectors<br/>Google, email"]
    end

    subgraph LAUNCH["Then"]
        I(["ZenoLabs opens<br/>to the public"])
    end

    RELEASED --> BUILDING --> PLANNED --> LAUNCH
```

---

## Where my attention goes

```mermaid
mindmap
  root((Victor))
    Agent systems
      Orchestration
      Builder and tester loops
      Supervisor and safety agents
    Local-first AI
      Ollama and local models
      Works offline
      No credit anxiety
    Inference efficiency
      Quantization
      Speculative decoding
      Test-time compute
    Backend foundations
      Django and DRF
      PostgreSQL
      Deployment and CI/CD
```

---

## How I got here

```mermaid
timeline
    title Four years, one direction
    2022 : Wrote my first C# on paper : Typed it into a phone to see it run
    2024 : Learned Python : Started studying Computer Science
    2025 : Backend depth with Django, Flask, PostgreSQL and sockets
    2026 : Founded Estate Web and ZenoLabs : Released zai-agent-tools : Completed my SIWES internship
    Next : Launch the ZenoLabs family
```

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,django,flask,postgres,react,ts,tailwind,git,github,linux&perline=10" alt="Tech stack icons" />

<br/><br/>

![LLM orchestration](https://img.shields.io/badge/LLM%20orchestration-4c2bd6?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-00b8a3?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1c3c3c?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## How I work

I learn by building until I can explain every moving part. I'd rather ship one system I fully understand than ten I only assembled. That's also why my agents test each other's work: trust comes from checking, not from confidence.

---

## Let's talk

If you're building agents, local AI, or a real estate business that needs better software, get in touch. If you use `zai-agent-tools` and something breaks or is missing, open an issue.

<div align="center">

<br/>

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Akinfiresoye-Victor&show_icons=true&theme=tokyonight&hide_border=true&title_color=00b8a3&icon_color=4c2bd6" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Akinfiresoye-Victor&layout=compact&theme=tokyonight&hide_border=true&title_color=00b8a3" alt="Top languages" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:4c2bd6,100:00b8a3&height=110&section=footer" width="100%" />

</div>
