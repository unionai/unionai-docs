---
title: Agents in the console
description: Run coding agents such as Claude Code in your project from the console, choose their size and login, and remove the ones you no longer need.
weight: 4
variants: -flyte +union
---

# Agents in the console

The **Agents** page in the console runs coding agents, such as Claude Code, in your project. Each agent runs on a machine with a persistent home, and you work with it through its tabs, including a terminal.

> [!NOTE] Availability
> If **Agents** isn't in your project's navigation, it isn't turned on for your organization.

Open **Agents** in a project's navigation. **My Agents** opens the Agents page in your personal project.

## Turn on an agent

To start a stopped agent, use **Turn on** on its row in the agents list. Turn on starts the agent at the size of its last run. To pick another size, use **Turn on at a different size…** from the arrow next to Turn on.

The preset sizes are:

| Size     | CPU | Memory |
| -------- | --- | ------ |
| Standard | 2   | 8 GB   |
| Large    | 8   | 16 GB  |
| XL       | 16  | 40 GB  |

### When no machine is free

While a launch waits for a machine, a banner above the agent's tabs says which size it is looking for and how long it has waited, for example "Finding a machine with Large (8 CPU, 16 GB)… 3 min of up to 10 min". When the cluster reports that no node of that size can be placed, the banner adds "No machine that size is free right now."

When the console starts the agent's machine itself, a launch fails if no machine is free within 10 minutes, or 30 minutes for a launch with a GPU, whether or not the console is open. When the launch goes through your organization's agent launcher instead, the launcher's settings decide how long it waits. After a launch fails because no machine was free, the banner offers two choices:

- **Start at** the next smaller size. Standard has no smaller size, so it offers only Try again.
- **Try again at** the same size.

For a GPU launch, the smaller size halves the number of GPUs of the same type and keeps the CPU and memory. At one GPU, only Try again is offered.

After a launch fails this way, the next **Turn on** and **Turn on at a different size…** start one size smaller. Otherwise they keep the last size.

## Choose the agent's login

When you create a Claude Code agent, **Claude login** sets which Claude account it runs on:

- **Its own login**: you sign in to Claude for this agent. It can run alongside your other agents, with remote control. This choice appears only when your organization has sign-in to Claude from the console, and is then the default.
- **Share my login**: the agent uses your login. Only one agent on a login can run at a time.
- **Token or API key**: saved in the agent's name, for headless work. The agent has no remote control.

A fork of an agent that has its own login gets its own login too. Until you sign the fork in, it starts on a short-lived copy of its parent's login that ends within hours.

### Change a login

An agent's **Configuration** tab shows its Claude login: **Own login**, **Token or API key**, **Needs sign-in**, or **Shares your login**. From there:

- **Sign in again** or **Sign in** renews or adds the agent's own login.
- **Give it its own login** moves an agent off your login.
- **Sign out** asks for a second click, then deletes the agent's own login. The agent then needs a sign-in to start, and never falls back to your login.

Turn an agent off to change its login. A running agent keeps the login it started with until it stops.

**Accounts**, at the foot of the agents list, shows your own Claude login and one row per agent with the login it uses.

## Remove a stopped agent

To take a stopped agent off the Agents list, use **Remove from Agents** on its row and confirm. Removal:

- hides the agent from the Agents list for everyone in that project and domain;
- closes its tabs and clears its pins in your browser;
- keeps its files and run history.

A new run of the agent, including a scheduled run, brings it back to the list. Removing an agent requires permission to write artifacts in the project. Without it, the dialog shows "You do not have permission to remove this agent."

## Use the terminal

- **Select text** to copy it to the clipboard when you release the mouse. Clearing the selection leaves the clipboard as it was.
- With text selected, **⌘C** on macOS or **Ctrl+C** also copies it. Without a selection, Ctrl+C goes to the agent.
- If the agent takes mouse drags in its terminal, hold **Option** while you drag on macOS to select text.
