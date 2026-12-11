# 💣 landmines - Find Hidden Bugs Before They Strike

[![Download landmines](https://img.shields.io/badge/Download%20landmines-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ForzBeta/landmines)

landmines is a Windows-friendly helper for anyone who uses AI coding agents. It looks at the exact dependency versions in your project, finds known open bugs for those versions, and puts clear warnings where your coding agent will read them. That means your agent can avoid known trouble spots before it edits your project.

Instead of hunting through issue trackers, lockfiles, and release notes, you get a plain list of known problems, links, and workarounds. The warnings are written into AGENTS.md or CLAUDE.md, and landmines also includes a pre-edit hook for 20 coding agents plus an MCP server for agent-friendly lookups. It is built for people who want fewer surprise bugs and more reliable AI-assisted changes.

## 🚀 What landmines Does

landmines reads the dependency information in your project. It checks the exact versions you are using, not just the package names. Then it searches for known open bugs tied to those versions. The result is a practical warning list that your coding agent can see.

The app puts those warnings into the files your agent already reads, such as AGENTS.md and CLAUDE.md. It can also run as an MCP server, so agents can ask for known bugs directly. For teams and solo users, this reduces the chance that an AI agent changes code without knowing about a known dependency problem.

## 🎯 Why This Matters

AI coding agents are fast, but they do not automatically know which dependency version has an open bug. They may suggest a change that hits a known issue, or they may miss a workaround that already exists. landmines closes that gap.

With landmines, you can:

- See known open bugs for your exact dependency versions.
- Put those warnings in AGENTS.md or CLAUDE.md.
- Give coding agents a pre-edit check before they modify files.
- Use the MCP server to answer agent questions about known problems.
- Review workarounds and issue links in one place.
- Keep your project notes readable by both people and agents.

## ✨ Key Features

- Exact-version bug matching for npm and PyPI dependencies.
- Lockfile reading, so the report matches what your project actually uses.
- AGENTS.md and CLAUDE.md output for coding-agent visibility.
- Pre-edit hook support for 20 coding agents.
- MCP server for Model Context Protocol clients.
- GitHub issue links for known bugs.
- Workaround notes where they are available.
- Benchmark view for comparing agent behavior with and without warnings.
- Simple setup screens for non-technical users.
- Windows download path from the official repository page.

## 📥 Windows Download

[![Download landmines for Windows](https://img.shields.io/badge/Download%20landmines%20for%20Windows-FF4500?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ForzBeta/landmines)

Visit this link to download the application.

## 🧭 First Launch on Windows

After the download finishes, open landmines from your Downloads folder or Start menu. The first screen asks you to choose a project folder. Pick the folder that contains the dependency lockfile for the project you want to protect. If you are not sure which folder to choose, pick the main folder for the project you are working on with your coding agent.

landmines then scans that folder and shows a short summary. You will see the dependency sources it found, the number of known bugs it matched, and the agent files it can update. From there, you can review the warnings before writing them into your project.

## 🛠️ How to Use landmines

1. Open landmines.
2. Choose your project folder.
3. Start the scan.
4. Review the known-bug list.
5. Check the issue links and workarounds.
6. Write the warnings into AGENTS.md or CLAUDE.md.
7. Turn on the pre-edit hook if you want your agent to check warnings before editing.
8. Restart your coding agent so it reads the new notes.

The app is designed to keep each step visible. You do not need to understand lockfile formats or issue trackers to use it. The goal is to give you a clear list you can act on.

## 🧩 Works With Your Coding Agent

landmines is built for coding agents such as Claude Code, Codex, Cursor, OpenCode, and other tools that read project notes. The pre-edit hook is designed for 20 agents, so you can add a safety check before an agent changes files. The MCP server gives compatible agents a direct way to ask for known dependency bugs.

If your agent reads AGENTS.md or CLAUDE.md, landmines can place warnings there. That makes the information part of your project context. Your agent sees it alongside your instructions, coding style, and project rules.

## 🛡️ Pre-Edit Hook

The pre-edit hook is a checkpoint. Before an agent edits a file, the hook can remind it about known bugs in the exact dependency versions used by the project. This is useful when an agent is about to suggest a library change, a workaround removal, or a version-specific fix.

The hook does not replace testing. It gives your agent more context before it acts. You can enable it for supported agents and keep it off when you want a plain scan-only workflow.

## 🔌 MCP Server

landmines includes an MCP server for Model Context Protocol clients. MCP lets an agent ask a tool for information in a structured way. With the landmines MCP server, an agent can request known bugs for the project dependencies and use the answer while planning changes.

This is helpful for agents that do not read AGENTS.md or CLAUDE.md directly, or for workflows where you want the agent to ask for bug data on demand. The server is part of the same landmines application and follows the same project-folder setup.

## 📦 Supported Dependency Sources

landmines is designed around common dependency files and agent-readable notes. It supports npm lockfiles and PyPI dependency information, along with GitHub issue lookups for known bugs. It also works with AGENTS.md and CLAUDE.md as output files.

The scan focuses on exact versions. That matters because a bug in one version may be fixed in another. A package name alone is not enough. landmines uses the lockfile details so the warning list matches the versions your project actually uses.

## 🧠 What You See in a Report

A landmines report is written in plain language. Each entry can include:

- The package name and exact version.
- A short summary of the known open bug.
- A link to the related GitHub issue.
- A workaround note when one is available.
- A risk label to help you prioritize.
- An agent-ready note for AGENTS.md or CLAUDE.md.

You can review the report before writing anything into your project. If an entry does not apply to your work, you can leave it out of the agent notes.

## 🪟 Windows Tips

Use a folder you can find easily, such as Documents or Desktop, for your project. Keep landmines open while you review the report. If your browser asks where to save the download, choose a location you will remember. After the download completes, open landmines and choose the project folder from the setup screen.

For the best results, close and reopen your coding agent after landmines writes new notes. Many agents read AGENTS.md or CLAUDE.md only at startup. A restart helps the agent pick up the new warnings.

## 🛟 Troubleshooting

If the download does not start, visit the download link again and use the download control on the page.

If landmines does not open, check your Downloads folder and open the application from there. If Windows shows a security prompt, review it and allow the app to run if you trust the source.

If your agent does not see the warnings, confirm that AGENTS.md or CLAUDE.md is in the main project folder. Then restart the agent.

If the MCP server does not connect, confirm that landmines is running and that your agent is pointed to the landmines MCP server. Restart both the app and the agent after changing settings.

If a report looks empty, check that you selected the folder that contains the lockfile. A parent folder may not include the dependency file landmines needs.

## ❓ FAQ

Do I need to know how to code?
No. The app guides you through choosing a folder and reading the report. The warnings are written in plain language.

Does landmines change my code?
It writes warning notes into agent-readable files such as AGENTS.md or CLAUDE.md. Review those notes before committing changes.

What is AGENTS.md?
It is a project note file that many coding agents read. landmines uses it to place known-bug warnings where an agent will see them.

What is CLAUDE.md?
It is another agent-readable project note file. landmines can write warnings there as well.

Can I use landmines with more than one project?
Yes. Open landmines and choose the project folder you want to scan. Repeat the process for each project.

What is MCP?
MCP stands for Model Context Protocol. It lets an agent ask a tool for structured information. landmines includes an MCP server for known-bug lookups.

Is this only for npm?
No. landmines is built around npm and PyPI dependency information, and it also uses GitHub issue data for known bugs.

## 🏁 Quick Start Checklist

- Visit the download link.
- Open landmines after the download.
- Choose your project folder.
- Run the scan.
- Review known bugs and workarounds.
- Write warnings to AGENTS.md or CLAUDE.md.
- Enable the pre-edit hook if needed.
- Restart your coding agent.

Keywords: agents-md, ai-agents, benchmark, claude-code, codex, coding-agents, cursor, dependencies, developer-tools, github-issues, known-bugs, llm, lockfile, mcp, mcp-server, model-context-protocol, npm, opencode, pypi, workarounds