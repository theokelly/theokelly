# Theo Kelly

I like understanding how a system works, and then making it work better. Give me a messy problem and I will take it apart until I find the part that is broken, then build whatever is missing.

At home that means a server for our files and media, and small tools for things I do every week. Over the years I’ve built finance trackers and recipe managers, and built them on everything from [Raspberry Pis](https://www.raspberrypi.com) to second-hand servers to virtual machines, all because I wanted my tools to work the way I work. I built this page to share some of that work, pass on what I learned from it, and invite feedback from people doing similar things.

I’ve showcased two selected projects below. The first is a system I built to run my job search, because I was tired of doing a long list of small tasks by hand. The software finds postings, sorts them, and drafts the first version of application materials before I complete final review, edits, and submission.

The second example is a set of personal systems I run at home: the server itself, for files and media, an agent-accessible knowledge base my wife and I share which holds a lot of the information our household runs on, and the infrastructure supporting the personal agent itself.

For that personal agent, I built my own first on [OpenClaw](https://github.com/openclaw/openclaw). Setting it up taught me a lot and I enjoyed the work, and it was also extremely time consuming, with as much time going to maintenance as was saved by the agent’s presence in my life. When Meta released [Muse](https://muse.ai), I retired my build and switched, and that burden mostly went away. I have spent the time since building around Muse instead of inside it, with the agent having a home on my own server and working from the knowledge base I just mentioned, so the setup is not locked in with Meta or any one company's infrastructure.

## Projects

### job-search-pipeline

An agentic pipeline for job discovery, fit scoring, and application-material generation. Tiered models by cost (Haiku prescreen, Sonnet scoring, Opus generation), a grounding check that verifies every claim in a draft against source materials, and a golden-case eval harness. Nothing auto-submits, following a human-in-the-loop approach.

[job-search-pipeline on GitHub](https://github.com/theokelly/job-search-pipeline)

### Personal systems

Case studies on the systems described above: the home server, the shared knowledge base, and the personal agent that runs on both. They start with a build-or-buy decision, a self-built agent retired in favor of an off-the-shelf service, and go on to the work of making that service my own, including clear limits on what the agent can do without asking me first.

[Personal systems case studies](https://github.com/theokelly/personal-systems)

## Background

I started my career in consulting, then spent four years at Meta in operations reporting. After a joint MBA and AI degree at Kellogg, I joined a PE-backed platform in Chicago as Chief of Staff, where I built the company's first data platform and established its first AI adoption program. My wife and I moved to Amsterdam in August 2026, and I am looking for my next role here. 

For more information on my background, visit my [LinkedIn](https://www.linkedin.com/in/theokelly/).