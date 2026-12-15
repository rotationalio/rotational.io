---
title: "Decomposition Is the Workflow: Agentic Coding as a Team"
author: Benjamin Bengfort
date: 2026-12-14
tags: [agentic-coding, zed, claude, workflow, code-review, shortcut, github]
---

# Decomposition Is the Workflow: Agentic Coding as a Team

Last weekend I set out to answer a question that has been bothering me for a while: how do we use coding agents *as a team*, not just as individuals each running our own private chat sessions? After a weekend testing, experimenting and iterating I think I have a solution that works for our team's personality. 

The short version: **the workflow is mostly about decomposition.** The agent writes the code, but the real leverage comes from breaking work down into pieces small enough that a human can review them, and from storing every bit of state somewhere the whole team can see it.

It's bad news for me - as our PM knows, I'm the worst at maintaining Shortcut. However, with a little help from Claude ... I'm being engaged at the systems and design level which is one of the things I love about software engineering.

## Memory doesn't belong on your laptop

The most important idea in this workflow is where the memory lives.

Every agent has its own memory system. Claude has one, Zed's native agent has another, and they compact and forget context in different ways. If you have a long-running session, or if you accidentally archive a thread (which I did, live, during the demo), you lose whatever that session knew.

**Editor's note: I'm told you can get it back and there is a thread history, but I moved forward with new threads and even my history got convoluted!"**

So we stop relying on agent memory. Instead, the state of the work lives in the tools we already use to collaborate:

- **Shortcut** holds the goals, decisions, requirements, and plans in epic and story descriptions, plus comments recording changes along the way.
- **Git** holds the implementation, one commit per step.
- **GitHub** holds the progress, in a draft PR that lists every step and whether it's done.
- **The repository** holds the rules, in a project-specific `AGENTS.md`.

As long as everyone installs the Shortcut MCP server and either the GitHub MCP server or the `gh` CLI, any agent, in any thread, on anyone's machine, can pick up where the last one left off. You can close threads, archive them, switch models, or hand a story to a teammate, and nothing is lost. That's what makes collaborating outside of agent threads possible.

## Part 1: Scoping the work

Planning is the expensive part, and it's where I've been weakest as a project manager in the past. The workflow forces it.

### 1. Epic first

Everything starts with the epic description, because that's the initial state for all the work that follows. A `/create-epic` skill drives this iteratively. You run it *inside the repository* so the agent knows what code already exists. You state the requirements, the agent asks you design questions, you make decisions, and you iterate. The result goes into the epic description in Shortcut:

- The large-scale goal
- The decisions made along the way
- How the relevant system works today
- Requirements and acceptance criteria
- What's explicitly **out of scope**
- Spike stories for decisions you want to defer

Epics belong to project owners. If you own a library, writing its epic (and its `AGENTS.md`) is your job.

### 2. Stories second

An `/epic-stories` skill reads the epic and breaks it into stories. Its key job is figuring out dependencies: which stories can be done in parallel and which are blocked by other work. It produces a dependency chart so the shape of the epic is easy to see.

Each story gets acceptance criteria and a definition of done, and the definition of done always includes **tests and documentation**.

### 3. A step-by-step plan for every story

Each story gets a plan made of small, understandable steps. The constraints I've landed on:

- No more than **8 files** touched per step
- Fewer than **1,200 lines of code** per step, excluding generated code
- Tests must pass at the end of every step (stub functions, structs, and interfaces are fine if that's what it takes)

I played with these limits a lot. In the demo I quoted five files and a thousand lines; I've since loosened them slightly. The exact numbers matter less than the principle: each step has to be small enough that you, the engineer, can actually read and understand it.

### 4. Points come from steps

Estimates fall out of the plan: 1–3 steps is 1 point, 4–6 steps is 2 points, and so on.

At this point the full scope of the epic is logged in Shortcut, broken into stories, ordered by dependency, planned, and estimated, before anyone writes a line of code.

## Part 2: Executing a story

Execution is a loop of five skills.

### `/next-story [epic]`

Reads the epic and works out what to do next. It looks at dependencies, Shortcut state (what's ready, what's in the backlog, what's unassigned), open branches, and owners. It recommends a story and offers a few alternatives with their estimates.

### `/start-story [story]`

Checks out the branch, moves the story to in progress, assigns it to you, and makes sure it has an estimate. Then it reads the plan and compares it against related stories and the current state of the code, since things may have changed since the plan was written. It asks any design questions or open questions *before* starting.

(One change coming out of the demo: `/start-story` currently jumps straight into step one. I'm updating it to present the plan for review first.)

### `/next-step`

Implements one step and then stops so you can review it. This is where the human work happens, and it's real work. I never had a step I didn't change. Either I edited the code directly or I asked the agent to revise it, every single time. Stick to your guns. Don't let the agent make choices for you; keep the implementation the way you want it.

When you run `/next-step` again, it commits the previous step and starts the next one. After the first step it opens a **draft PR** whose description contains the plan and the status of each step. Changes to the plan and decisions made along the way get recorded as Shortcut comments. GitHub now has a live record of the execution: one commit per step, and a checklist of what's done and what's pending.

### `/finish-story`

Waits for CI. If it passes, it marks both the story and the PR as ready for review. Once the PR is merged, it checks out `main` and deletes the working branch. Then you're ready for `/next-story` again.

## Working in Zed

I think Zed is a better tool for us than Cursor, largely because it enabled this workflow. I also don't think anyone writing code should use Claude Code in a bare terminal as their editor. It isn't an IDE, and having an agent make trivial edits for you is slower than just making them.

Zed organizes agent work into **threads**, where each thread is a chat session with a model. There are two kinds:

- **Claude agent threads** connect to the Claude agent through Zed's Agent Client Protocol (ACP). You're effectively using Claude Code inside the Zed IDE, with Claude's configuration, skills, and memory.
- **Zed agent threads** use Zed's native agent with whatever API keys you provide. I have both Claude and OpenRouter keys configured, so I can switch models (I spent a while on GPT-6 this weekend) without paying Zed anything.

The two agents keep skills in different places. I sync mine so they're the same everywhere. The skills themselves work with either agent.

A few practical notes from the demo and the questions afterward:

**Customize it.** Out of the box, the file browser is on the right. It took me 30 minutes to move it. Set up your themes and layout; I'm happy to help.

**Reviewing diffs.** Zed shows changes inline in the gutter: green for added, red for deleted, blue for modified, and you can click to expand any of them. There's also a Git panel for a more traditional side-by-side or unified view, and you can point `git difftool` at your favorite external diff tool.

**No accept/decline step.** Cursor makes you approve each chunk. In Zed the agent's edits go straight into the working tree. Zed does support chunk-by-chunk review with its native agent, but not with ACP agents like Claude. I found I didn't miss it, because each step is already small. Your setup is your own, though, and if you need that review flow we'll find a way to get it to you.

**Edit by hand, then reference it.** Use `@` to add files to context, or copy a line reference to point the agent at specific code. Often the fastest way to communicate a change is to make it yourself and then tell the agent, "I changed this function; update the tests to match." That works much better than describing the change in prose.

**Steps are flexible.** The agent ignores files you edit outside the current step unless you tell it to include them. And you can ask it to add steps to the end of the plan ("not now, but add a step to do X"), which it pushes to GitHub and notes in Shortcut.

**One code thread at a time.** I experimented with working on several repositories at once, reviewing one project while the agent worked on another. Don't do this unless the work is tightly related (fixing a bug in one library that another one surfaced, for example). It gets overwhelming fast. It's fine to run a *research* thread or a *project management* thread alongside your code thread, but keep it to one story at a time.

**Be present.** This takes patience. While the agent works, don't switch to email or pick up your phone. You can start reading changes while a step is still in progress, as long as you don't edit. Like learning to listen to audiobooks, our coding brains have to learn to stay engaged when we're not the ones typing.

## Permissions and security

Patrick raised a good point: if you have to approve every command, you'll eventually stop reading them, and that's worse for security than a deliberate policy.

Here's what I allowed:

- Unrestricted file system access to the local repository
- Read-only access to sibling repositories
- Unrestricted `git`, `gh`, `cspell`, and Go tooling, including commands in the repo's own `cmd` directory

And here's what I kept for myself:

- Unlocking the GPG agent to sign commits
- Starting and stopping Docker Compose and otherwise managing the environment, which I ran in my own terminal windows

Heavy use of aliases helps too. A named command is easier to approve at a glance than a `sed` one-liner. Specify these commands in `AGENTS.md` so the agent uses them. Claude does its own sandboxing, and Zed sandboxes its native agent; Chris has shared settings files for both. Next year we'll write an AI security policy that spells out what's forbidden and what's left to each engineer's judgment.

## The missing piece: stepwise review

The part of the workflow I haven't built yet is review, and it's the part I care most about getting right.

Agent-written PRs are going to be bigger. They come with far more tests and documentation than we'd write by hand. Delegating review to an agent isn't the answer; there has to be a human in the loop. But reviewing a huge diff with files sorted alphabetically is a terrible way to read code. Steve described jumping between files hunting for the order things were built in, which is exactly the problem.

Because every commit is a step, and every step is described in the story (including plan changes made along the way), we can review a PR **in the order it was written**. I'm picturing a review skill that:

1. Checks out the branch
2. Shows the story, its acceptance criteria, and its tests
3. Explains what was done
4. Walks you through the PR one commit at a time, in implementation order
5. Posts suggestions and changes to GitHub through the MCP server, or lets you approve and merge from the editor

If you want to build this with me after the holidays, let me know.

## Supporting practices

A few more things turned out to matter a lot.

**`AGENTS.md` must be specific to the repository, and it must be kept up to date.** Generic templates don't work. Honu's `AGENTS.md` covers its golden test vectors for the serialization format, the Hugo docs build, and exactly which package errors go in. Quarterdeck's covers its repository layout, its commands, and its error-handling conventions. Even testing style differs: `require` versus `assert`, suites with setup and teardown versus table-driven tests with `t.Run`. Some sections, like PR instructions and commit attribution, carry over. The rest is the repository's memory of its own rules.

**Spelling matters, so use `cspell`.** LLMs are sensitive to spelling, and we're now generating a lot of prose in epics, stories, and PRs. I've added `cspell` and project word lists to our repositories. You'll need to install it (`brew install cspell`) along with a few other tools I'll document.

**Prose matters too.** Your `/readable-prose` skill has been extremely valuable for keeping all that generated text readable.

## Beyond our own team

This approach also travels. For client work where Shortcut isn't shared, the same structure maps onto GitHub: issues for stories, GitHub Projects for epics and their descriptions, and labels to mark scope. If a client is building with agents too, sharing the skills and a well-maintained `AGENTS.md` keeps everyone's agents working from the same plan and the same rules. Ryan put it well: if the structure is there, the agent will follow it.

We also talked about how agent skills relate to the tasks in our Endeavor platform. They overlap, but they aren't the same thing. A skill is a detailed description of a unit of work that gets layered into a session's prompt. An Endeavor task is an actual execution of a unit of work, with a governed endpoint, a vetted and security-approved snapshot of its instructions, and the most cost-effective model for the job. Bringing an Endeavor MCP server (and maybe an Endeavor agent) into this workflow is an idea worth exploring once the OIDC epic lands.

## What's next

- I'll package the CLI tools and configuration (GPG agent unlocking, GPG config, `cspell`) with install instructions.
- I'll help everyone connect Zed to the Claude agent running in Claude Desktop.
- Everyone should install the Shortcut MCP server, the GitHub MCP server or `gh`, and `cspell`.
- `/start-story` will show the plan for review before starting step one.
- Prema and I will refine the epic skills on the Endeavor epics for the first sprint of the new year.
- After the break, we'll build the stepwise review skill.

The skills live in our `awesome-agents` repository. Try them, break them, and tell me what doesn't fit how you work. The point isn't my workflow; it's a shared one we refine together.
