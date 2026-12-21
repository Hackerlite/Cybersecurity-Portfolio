# Risk Register - Assessing My Home Lab (18 Dec 2026)

Lab: Windows laptop (host) running VirtualBox with a **Kali Linux** VM (NAT + Host-only, with Docker)
and a deliberately vulnerable **Metasploitable 2** VM (Host-only only), plus a public **GitHub** portfolio.

A **risk register** is the standard document security teams use to list risks, rate them and record what will be done about each one.
This lab applies it to my own environment.

## 1. Key terms

| Term | Meaning | Example from my lab |
|---|---|---|
| **Threat** | Something that could cause harm | Someone on the same public Wi-Fi scanning for open services |
| **Vulnerability** | A weakness the threat can use | A VM left on its default password |
| **Risk** | Likelihood x Impact of the threat using the weakness | Default password + a VM that others can reach = high risk |

**Likelihood** is the chance that the *harm actually happens* - not the chance that the weakness exists.
A weakness that exists but cannot be reached (for example, a VM on NAT only) has a lower likelihood.

**Risk score vs CVSS:** CVSS (Common Vulnerability Scoring System, 0-10) rates how severe a vulnerability is *in general*, the same for everyone.
A risk score rates how big the risk is *in my environment*, because it includes likelihood.

## 2. Scoring scale (qualitative)

| Score | Likelihood (how often?) | Impact (how bad?) |
|---|---|---|
| 1 | Almost never | Tiny - nothing really lost |
| 2 | Unlikely | Small - quick to fix |
| 3 | Could happen | Medium - hours of work or some data lost |
| 4 | Likely | Serious - lab destroyed or private data leaked |
| 5 | Almost certain | Disaster - everything lost, or a real person or company harmed |

**Risk score = Likelihood x Impact** (1-25). 15+ = High, 10-14 = Medium, below 10 = Low.

## 3. Risk register

> These are typical risks for a home lab like mine, written as "what could go wrong". They do not describe the current state of my systems.
> A real register, with its open and closed items, is kept private because it would show an attacker where to look.

| # | Risk (asset + threat + weakness) | L | I | Score | Treatment | Action |
|---|---|---|---|---|---|---|
| 1 | A VM or web login is left on its **default password**; anyone who reaches it can log in | 5 | 4 | **20 High** | Reduce | Replace default and common passwords with strong, unique ones |
| 2 | Containers are run with **root-level access** to the host; a bad container or command could take over the VM | 3 | 5 | **15 High** | Reduce | Run Docker in **rootless mode** (engine runs as a normal user) |
| 3 | **Metasploitable 2** (deliberately vulnerable) gets exposed if its network is switched from Host-only to NAT/Bridged | 3 | 4 | **12 Medium** | Reduce | Keep it Host-only; check the network setting before every start; snapshot before labs |
| 4 | **Missing backups** - a disk failure would lose VMs, snapshots and lab notes | 4 | 3 | **12 Medium** | Reduce | Weekly copy of lab notes and VM exports to an external drive or cloud storage |
| 5 | Files stored **unencrypted** on a laptop are readable if it is lost or stolen | 3 | 4 | **12 Medium** | Reduce + Accept | Encrypt important files; accept the risk for practice data (no private information) |
| 6 | **Unneeded services** start automatically and listen on the network; reachable if a VM is Bridged on public Wi-Fi | 5 | 2 | **10 Medium** | Reduce | Turn off auto-start; run services only when needed; stay on NAT on public networks |

**Top priority:** risk 1 - the highest score, and also the quickest to fix.

## 4. How the treatments were chosen

There are only four ways to treat a risk:

| Treatment | Meaning | Used here? |
|---|---|---|
| **Avoid** | Stop the activity that causes the risk | No - Kali, Docker and the lab are all still needed |
| **Reduce** | Keep the activity, add a control to make it smaller | Yes - risks 1-6 |
| **Transfer** | Make someone else carry the cost (for example, insurance) | No - not practical for a home lab |
| **Accept** | Live with it, as a recorded decision with a reason | Partly - risk 5, for practice data only |

**Avoid vs Reduce test:** after the action, does the activity still exist?
Yes, but safer = Reduce. No, it is gone = Avoid.
Changing a password or running Docker rootless keeps the activity, so both are **Reduce**, not Avoid.

**Accept** is a written decision by the risk owner, not ignoring the risk. In a company the owner is a manager responsible for the system; in my lab, the owner is me.

## 5. Lessons learned

- A good risk is **specific**: which asset, how it goes wrong, what is lost. "Weak passwords" is a topic; "a VM still uses its default password" is a risk someone can fix tomorrow.
- "No defence in depth" is not a risk on its own - it is a missing principle that makes other risks worse.
- Two ideas often belong together: **public Wi-Fi** is how an attacker gets near, **open services** are what they attack - so they form one risk.
- Do not publish your own open risks: a public register should be generic, and the real one stays private.
- Likelihood depends on reachability: the same default password is a much bigger risk on a Bridged network than on NAT.

## Ethics

This assessment covers only my own lab systems. All vulnerable machines stay on an isolated Host-only network.
