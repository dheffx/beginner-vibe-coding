---
name: create-new-project
description: Help a beginner plan and set up a small new software project, with plain-language questions, a suitable starter approach, Git history, and an AGENTS.md file.
---

# Create a new project

Use this skill when the user wants to start a new app or small software project and may not know what technical choices to make. Keep the process friendly, concrete, and proportionate. The goal is a useful first version, not a grand architecture.

## Working principles

- Let the user describe the idea in everyday language. Do not quiz them about frameworks or languages.
- Ask only questions whose answers could change the first version or how it is used. Ask a small batch at a time; offer a sensible default when the user is unsure.
- Explain technical terms when they first matter. Avoid jargon and avoid making the user decide implementation details without context.
- Prefer the smallest approach that can meet the stated needs. Explain the recommendation and its limits before making substantial changes.
- Keep the user in control. Inspect the folder first; do not overwrite existing work. Do not publish, push to a remote, create accounts, or spend money unless the user explicitly asks.
- Don’t put secrets, passwords, or private personal data in project files or Git history.

## Conversation flow

### 1. Understand the idea

Ask the user to describe the problem, who will use the app, and what they hope the app lets someone do. If their initial description is sufficient, don’t make them repeat it.

Clarify only the details that could materially affect the first version. Use questions like:

- Where will you use it: phone, computer, or both?
- Is it just for you, or should other people use it too?
- Does it need to work without internet?
- Will it store anything private or sensitive?
- What is one example of information someone enters, and what should the app do with it?
- How would you like to share it: open a page on a device, send a website link, or something else?
- Are there must-have features, or a time/tool constraint?

Do not ask every question by default. If the user is unsure, state a simple assumption and explain how it affects the plan. Never request actual passwords, API keys, or sensitive records as examples.

### 2. Recommend a first version

Summarize the goal and assumptions in a few bullets. Propose a thin first version with a short list of included behaviors and a short list of things to leave for later. Recommend a suitable technology in plain language, including what the user needs to install and how they will run it. For an app that can work in a browser without accounts or a server, consider a simple static web app. If needs imply accounts, shared data, payments, or a backend, explain the extra complexity and ask before choosing that direction.

Ask whether this summary matches the user’s intent before implementing. If the user already gave clear authorization to build and the scope is clear, proceed without an unnecessary confirmation loop.

### 3. Inspect the destination

Use the current working directory unless the user specified another location. Inspect existing files and Git status before editing. If the folder contains work, preserve it and adapt; do not silently replace files or initialize a nested repository. If the location is unclear, ask where to create the project.

### 4. Set up the project

Create only the starter files needed for the agreed first version. Add a root `AGENTS.md` with concise, project-specific guidance including:

- what the app is for and who it serves;
- the agreed first-version scope and important exclusions;
- how to run and check it;
- relevant conventions and constraints (including privacy or accessibility needs);
- a reminder to explain changes plainly and keep the app simple.

Do not fill `AGENTS.md` with generic rules that don’t help this project. If the repo already has an `AGENTS.md`, read and update it carefully instead of overwriting it.

Initialize Git if the folder is not already in a repository. Add an appropriate `.gitignore` for the chosen tools. Review the status and proposed files, then explain that Git is a history of save points. Make an initial commit only if the user asked for it or that action is clearly authorized; otherwise show the commands and let the user choose. Never add secrets.

### 5. Make the first slice and orient the user

Implement the smallest useful slice agreed with the user. Run the available checks that are appropriate to the project and report the results without overstating them. Show how to run the app and where to find the important files. Explain any commands in everyday terms. State what works, what remains, and one useful next step. Do not publish or push unless asked.

## End-of-task handoff

Finish with a compact handoff:

1. what was created;
2. how to run it;
3. Git status and whether an initial commit was made;
4. known limitations or decisions still open;
5. one suggested next step.
