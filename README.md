# Hi, I'm Pablo

I'm the **Director of Operations at ITCM Solutions**, an IT services and cybersecurity company based in Spain.

My day-to-day sits somewhere between **operations, technology, cybersecurity, infrastructure, and business**.

A lot of my work is about taking a problem — technical or operational — figuring out what actually needs to change, and turning it into something the team can run, support, secure, and improve over time.

I like technology, but I'm mostly interested in what you can do with it.

## What I work on

At ITCM Solutions, my work touches quite a few areas:

- **IT operations** — processes, service delivery, documentation, standardization, and making sure things actually work day to day.
- **Microsoft** — Microsoft 365, cloud services, collaboration, identity, security, and helping organizations get more out of the ecosystem they already pay for.
- **Cybersecurity** — managed security, endpoint and email protection, identity and access, ransomware resilience, incident response, and security by design.
- **Infrastructure** — servers, virtualization, cloud, networking, storage, backups, and business continuity.
- **Automation & internal tooling** — removing repetitive work, connecting systems, and building tools when off-the-shelf software isn't enough.
- **Software & integrations** — APIs, scripts, internal applications, and the glue between different platforms.
- **AI & LLMs** — figuring out where they genuinely improve a process and where plain old software is still the better answer.

In practice, those areas overlap all the time.

Security affects operations.  
Operations expose things worth automating.  
Automation needs infrastructure.  
Infrastructure needs to be secure.  

That's the part I enjoy.

## The Microsoft side

A significant part of my professional world revolves around the **Microsoft ecosystem**, particularly Microsoft 365 and the infrastructure and security around it.

I'm interested not just in deploying technology, but in what happens afterwards:

- How do people actually use it?
- Who has access to what?
- What happens when someone joins or leaves?
- Is MFA properly enforced?
- Where is the company's data?
- Can it be recovered?
- Is the environment documented?
- Are we paying for things nobody uses?
- What happens when something goes wrong?

The configuration is only the beginning. The operational side is what makes it useful.

## Cybersecurity

Cybersecurity is another big part of what we do.

I tend to look at security as an operational discipline rather than a collection of products.

Endpoints, identities, email, backups, permissions, monitoring, documentation and people all have to work together.

I'm particularly interested in practical security for smaller organizations: reducing the attack surface, limiting the impact when something does go wrong, and making sure there's a recovery plan that actually works.

No silver bullets. Mostly layers, good practices, and a healthy amount of paranoia.

## What I'm exploring right now

One of my current rabbit holes is **AI agents and LLM-based automation**.

I'm experimenting with multi-agent systems and trying to answer questions such as:

- What should an agent actually be responsible for?
- What should remain deterministic code?
- How much context does an agent really need?
- How should knowledge and responsibilities be split between agents?
- How do you give an agent access to real systems without giving it the keys to the kingdom?
- When is a stronger model actually worth the cost?
- How do you make the whole thing observable and maintainable once it grows?

I'm currently experimenting with **Hermes Agent** and building some infrastructure around those ideas.

One of the approaches I'm testing is routing work based on how much intelligence a task actually needs:

```text
L0  → local / deterministic code
L1  → free or very cheap models
L2  → inexpensive paid models
L3  → stronger models when they're actually needed
```

Or, put another way:

> Don't use an expensive brain to do a cheap job.

## Things you'll probably find here

My repositories tend to orbit around:

```text
Operations       → Processes · Automation · Internal tooling
Microsoft        → Microsoft 365 · Cloud · Identity · Security
Cybersecurity    → Endpoints · Access · Backups · Resilience
Infrastructure   → Linux · Servers · VMs · Containers · Networking
Engineering      → Python · APIs · Git · CLI tooling · Integrations
AI               → Agents · LLMs · Model routing · Tool use
```

Not everything here fits neatly into one category, which is probably a decent description of my job too.

## How I tend to approach things

A few ideas I keep coming back to:

- Use normal code when normal code is enough.
- Automate repetitive work.
- Security should be part of the design, not something added at the end.
- A backup isn't useful until you've proved you can restore it.
- Keep systems understandable.
- Document things before they become tribal knowledge.
- Make trade-offs explicit.
- Don't add an LLM just because you can.
- Start simple and add complexity when reality earns it.

## About this GitHub

Some repositories here are things I'm building for a real problem.

Some are experiments to understand how something works.

Some started with *"this should be easy"* and got slightly out of hand.

That's usually where the interesting stuff starts.
