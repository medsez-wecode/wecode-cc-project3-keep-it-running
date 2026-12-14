# Keep It Running

> WeCode Coding Club Project 3 · DevOps

## The idea

Websites go down. Big apps notice it within seconds, because they watch their services all the time and have a plan for when something breaks.

In this project we build a small version of this for our club: a **status page** that checks our sites and tells us when one of them is down. Then we practise what a team does when something really breaks.

## What we will build

- A **watch list**: our club pages (for example the [Mystery Bug app](https://wcc1.tiiny.site/)) and a **test site** we make ourselves
- A **checker**: a small script that visits each site and checks the answer
- A **schedule**: a GitHub Actions workflow that runs the checker about every 15 minutes and saves every result
- **Alerts**: an issue that opens by itself when a site is down and closes when the site is back
- A **status page** on GitHub Pages that shows the uptime, for example "99.5% in the last 7 days"
- **Automatic checks** on every pull request (CI)
- An **incident kit**: who does what when something breaks, and a template for the report

## One system, many owners

This is a team project. Every part has an **owner**: one person or a pair. The parts talk to each other through two shared files: the watch list and the results.

| Part | What the owner builds | Uses | Gives |
|---|---|---|---|
| Test site | A small site with a health page, and notes on how to fix it | — | a site to watch |
| Checker | The watch list (`sites.yml`) and the check script | `sites.yml` | one result line per site |
| Schedule | The workflow that runs the checker and saves the results on a separate `data` branch, so `main` stays clean | the checker | the results file |
| Alerts | Opens and closes incident issues | the results file | issues |
| Status page | Shows the state of each site and its uptime | the results file | the status page |
| CI | Checks every pull request: tests and YAML checks | the code | green or red |
| Incident kit | The roles, a runbook and the report template | the test site notes | the game day plan |

A big team? Two people share a part. A small team? One person owns two parts.

### First we agree

Before anyone builds a part, the team agrees on two things and writes them in `docs/contract.md`.

**1. The watch list (`sites.yml`):** for each site, its address, what a good answer looks like (for example status 200 and the word "OK") and how long we wait for it.

**2. The result line:** what the checker writes after each check. A first draft:

| Field | Example | Meaning |
|---|---|---|
| `time` | 2026-12-14T09:15:00Z | when we checked, in UTC |
| `site` | test-site | the site's name in `sites.yml` |
| `ok` | true | did the site pass the check? |
| `status` | 200 | the HTTP status code |
| `ms` | 182 | how long the answer took, in milliseconds |
| `error` | | what went wrong, if anything |

We also agree on two rules: when is a site **down** (for example "2 failed checks in a row"), and how do we count **uptime** (for example "passed checks ÷ all checks in the last 7 days").

### Nobody waits

Every part can start on the first day:

- The alerts and status page owners start with a **made-up results file** that follows the agreement.
- The checker owner starts with two sites in `sites.yml`.
- The test site owner starts at once: the site only needs a home page and a health page.

### We check each other

- **The next part reviews you.** The alerts and status page owners review every change to the result line. The checker owner reviews every change to `sites.yml`.
- **Game day is a team event.** On a day we announce, the mentor breaks the test site on purpose. The team works in roles: an **incident lead** who decides, **fixers**, a **communicator** who keeps the status up to date, and a **note taker**. Then we write the report together. The report has no blame: we look at what went wrong, not at who did it.

## Milestones

| Milestone | Done when |
|---|---|
| **M1 · Agree** | `docs/contract.md` is agreed and every part has an owner. |
| **M2 · Build the parts** | Every part works on its own, with made-up data where needed. |
| **M3 · Join up** | When we switch the test site off, an issue opens by itself and the status page shows it. When we switch it on again, the issue closes. |
| **M4 · Game day** | The team handles a real break in roles, and the report is merged. |

## What you will learn

- **Code:** CI/CD, monitoring and alerts, automation, YAML
- **Teamwork:** agreeing on shared files, working in roles during an incident
- **Beyond code:** staying calm and communicating clearly when something breaks, and writing an incident report (postmortem)

## Tools

GitHub Actions, GitHub Pages and Python or JavaScript. Everything is free. We don't need a cloud account.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): milestones, small issues and one pull request per issue. You can work on your part at home or in the club. We meet to plan, join the parts, review each other's work and for game day. We will add the issues when the project starts.
