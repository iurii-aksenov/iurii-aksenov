# How I work

These are the rules I use with my teams and with AI agents. Most of them were written after something went wrong.

## How a small team ships a new app in about a week

One launch from our studio, with dates from the git history. Code started on September 1. On day 4 the app went to App Store review and the website went live. On day 9 one command created the backend from our template, and the same day login, subscriptions and cancellation worked. Apple review took about a week, longer than the build.

Five things make this possible.

### 1. Every app is built the same way

- We have eight templates: backend, auth, admin panel, landing site, mobile app, reports, web sales funnel and web app.
- A template is a working product with its name replaced by `newproduct` and its keys and URLs replaced by `REPLACE_ME`. One command creates a new product from it. CI blocks the copy while a single placeholder is left.
- Shared logic lives in 100+ packages: payments, subscriptions, cancellation offers, auth, analytics, observability, AI chat. A package does not know which app it runs in. Login, purchase and cancellation are written once.
- A bug found in one app is fixed once, in the template or the package, and ported to every app the same day. If we cannot port it right away, we write down which apps still need it.
- Automated checks catch drift between apps. If one app is missing an alert that the others have, the change does not pass. An exception needs a written reason. Adding an exception just to make the check pass is forbidden by the rules.
- Code becomes shared only when a second app needs it. Once we built a tool "for the future" and spent seven months on it. Nobody used it, and we closed it.

### 2. The rules are written where the AI reads them

- Most of our repositories have a rules folder for AI agents (Claude Code and Cursor), plus a set of playbooks for common tasks: split a spec into tasks, run an experiment, open a pull request.
- A rule is short, one or two pages, written like instructions for a new colleague, in English.
- After every mistake we add a rule so the agent does not repeat it. Example: a release used to stop halfway when a shared package was more than 28 days old. Now the agent checks package age before every release.
- The team's knowledge stays in the rules when a person leaves. Every module has at least two developers and a written description.

### 3. The AI sees the same data we see

About 20 services are connected to the agents: tasks, code, design, docs, analytics, read access to app databases, payments, app stores, crashes and errors, experiments. A simple question like "what is the crash-free rate on Android this month" gets an answer without an analyst.

### 4. A person ships everything that reaches users

This boundary is the reason we can leave the agent alone with everything else.

- Merging a pull request, deploying to production and writing to the issue tracker need an explicit instruction from a person in the current conversation.
- Changes to user data go through a script. It runs as a dry run first. A person runs it for real.
- Access to a production database needs two people: one asks, another approves.
- A new backend version rolls out to 1%, then 5, 25, 50 and 100% of users. A person moves it to the next step after comparing the graphs of the new and the old version.

### 5. No rigid roles

Mobile developers write backend code, backend developers write mobile code. People who know one part deeply review the complex changes. Anyone takes the simple tasks. With the same templates and rules everywhere, a person moved to another app is productive the same day.

Small changes often reach users the day they were requested. We dropped sprints: a task goes straight into work.

## Rules I give AI agents

Paraphrased from our repositories.

**A person decides, the agent proposes.** The agent merges only pull requests it opened in this session for this person. "Merge all PRs" still means only those. Deploys and tracker writes need a direct request.

**Look at the running system before saying done.** After every deploy the agent checks five things and reports each with numbers:
1. The rollout finished and no pod restarted.
2. No new alert is firing.
3. Error rate and p95 latency for 15 minutes after the deploy are no worse than 15 minutes before.
4. Logs show no new kind of error.
5. The behaviour the change was for works.

If something is worse, it proposes a rollback and leaves the decision to a person.

**Search before inventing.** Before designing a mechanism, find how the industry already solves it: the RFC, the OWASP cheat sheet, the named pattern, the vendor's guidance. Check whether our platform already has it. Invent only when nothing fits, and say why.

**Answer plainly.** The first line answers the question. Then the counts behind it, with the denominator: "304 of 406". Then the one caveat that would change the conclusion. Stop there.

**Keep the repo clean.** Minimal diffs. No stray summary or audit files. Never copy a legacy anti-pattern into new code.

**Write for people.** Any text a person will read (tasks, docs, PR descriptions, messages) goes without the usual AI habits: no "not X but Y" contrasts, no em dashes, no lead-ins like "to be honest" or "it is important to note", no rhetorical questions, no jargon where a plain word exists. After every edit the text is checked against the whole list again.

## How we check the agent's work

- **Plans.** Every plan starts with done criteria and goes through at least two critique passes, each from one stated angle: correctness against the code, repository rules, security and privacy, rollout and rollback, simplicity. Reviewers get the task, the criteria and the code, without the author's conclusions, so they do not just confirm them. The last pass is always a minimalist who designs the solution from scratch and cuts everything extra. Every review adds mechanics, and without the minimalist the plan only grows.
- **Code.** Tests, types and a diff against the template run on every change. Hooks stop the agent when it reaches for something it must not touch. A second AI reads complex changes before merge, and a check flags any change where the agent edited the tests.
- **AI features.** When we change the prompt of a support bot or an in-app coach, we replay saved conversations and compare the answers (evals). The first run found three bugs, including a coach that answered in the wrong language.

## Tasks

A task says what to do and why, in words a person understands. How to do it is the developer's call: they know the code, and their agent is set up for that project. Long AI-written specs that guess at the code waste the developer's time.

## Managing people

- Hard on problems, soft on people.
- "I'll do it" instead of "I'll try".
- When there is chaos, stop, understand the system, then act. Quick wins first, long work after.
- Tell people early when their work is not good enough. My test: would I hire this person today?
- One-on-ones are about the person: what they enjoy, what they live for.
- A launch has a checklist and a rollback plan.
- Prefer boring, well-supported libraries.
- When a person does not perform, the manager decides: teach them or replace them.

## Where this is going

I think soon a new product will need two people at the start: a product manager and one engineer who builds both the backend and the app. The team grows when the product does.
