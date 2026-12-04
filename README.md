<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Cora OS. A personal operating system run by AI agents" width="100%">
</picture>

# Cora OS

Cora OS is how I run my own work. A small team of AI agents works from plain files on my computer and follows one rulebook. They keep my projects, tasks and notes in order every day, and I make the decisions.

I have used it daily since July 2026. About a dozen agents work in it today, each with one job.

This repository is a write-up. The system holds my own notes, so its files stay private. The version I set up for other people is at [os.simonwild.ch](https://os.simonwild.ch).

![The Cora board with demo data](assets/board-home.png)

*The board that sits on top of the system, shown with demo data. More in [cora-board](https://github.com/TheDirtyChewy/cora-board).*

## How it works

**Plain files and one rulebook.** Everything is Markdown in a git repository. One rules file loads into every session and says where things go, who may change what, and when to stop and ask. Because it is files and rules, the system does not depend on one AI provider.

**One agent per project.** Every project has its own agent. When it starts, it reads the project's overview, log and notes, so it continues where the last session stopped. Permanent agents look after standing areas, such as the system's own rules.

**Read wide, write narrow.** An agent can read everything and writes only in its own folder. Anything outside it is a proposal to the owner. A hook raises a prompt when an agent tries to write elsewhere.

**Two approval gates.** A change to the rules or to the pages about me needs my yes to the exact diff. So does anything that leaves the computer: sending, paying, publishing, deleting. Hooks enforce both gates, so an agent cannot skip them.

**Memory the agents maintain.** A library holds the settled facts and the running story for each area of my life. The agents update it while they work, and I file nothing myself.

**Agents that hand work to each other.** An agent that needs another one messages it directly when it is running and leaves a file in its inbox when it is not. Whoever acts on a request tells the asker when it is done.

**Routines while I'm away.** A nightly run files notes and meetings, sorts tasks and updates pages from sourced research. Every change it makes is listed on a review page and can be undone. It never sends, pays, publishes or deletes.

## Built with

- Claude Code: agents, hooks and skills
- Markdown and git
- MCP connectors to Todoist, the calendar, Apple Mail and Notion
