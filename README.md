# Keep It Running

> WeCode Coding Club Project 3 · DevOps

**Status: idea.** The team has not started yet. This page explains the idea. We will decide the details together.

## The idea

Websites go down. Big apps notice it within seconds, because they watch their services all the time and have a plan for when something breaks.

In this project we build a small version of this for our club: a **status page** that checks our sites and tells us when one of them is down.

## What we will build

- A list of sites to watch: our club pages (for example the [Mystery Bug app](https://wcc1.tiiny.site/)) and a test site we make ourselves
- A small script that visits each site and checks the answer
- A GitHub Actions workflow that runs the check about every 15 minutes
- A file in the repository where every result is saved
- An issue that opens by itself when a site is down and closes when the site is back
- A status page on GitHub Pages that shows the uptime, for example "99.5% in the last 7 days"
- Automatic checks on every pull request (CI)

## Game day

In the last session the mentor breaks the test site on purpose. The team has to notice it, fix it and write a short report about what happened. The report has no blame: we look at what went wrong, not at who did it.

## The plan: 4 sessions

Each session is about 2 hours.

| Session | Goal |
|---|---|
| 1 | Choose what we watch and what "working" means, and write the check script |
| 2 | Run the check on a schedule, save the results and open issues automatically |
| 3 | Build the status page and add checks to pull requests |
| 4 | Game day and the report |

## What you will learn

- **Code:** CI/CD, monitoring and alerts, automation, YAML
- **Beyond code:** staying calm and communicating clearly when something breaks, and writing an incident report (postmortem)

## Tools

GitHub Actions, GitHub Pages and Python or JavaScript. Everything is free. We don't need a cloud account.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): one milestone per session, small issues and one pull request per issue. We will add these when the project starts.
