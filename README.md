# SINA — Safavi Internal Node Agent

> A desktop workspace for researchers who use the University of Utah Center for High Performance Computing (CHPC): real cluster terminals, files, Conda environments, Slurm jobs, and AI coding agents in one focused interface.

SINA makes the CHPC workflow easier to operate without hiding what is happening underneath. It does not replace SSH, Slurm, or the command line. Instead, it brings the practical pieces of an everyday research workflow into one place, exposes the job script being submitted, and gives users a clearer path from a scientific question to a reproducible compute job.

Built for the Safavi Lab, SINA is designed around the reality of modern computational biology: researchers may need to navigate large files, activate an environment, submit a GPU job, inspect output, and ask an AI agent for help—all during the same session.

<p align="center"><img src="docs/login.jpg" alt="SINA sign-in screen" width="760"></p>

## Why SINA exists

HPC systems are powerful, but the routine work around a scientific computation is fragmented. Researchers often switch between a terminal, an SSH client, a file-transfer app, scheduler documentation, environment notes, and an AI assistant just to launch and monitor one analysis.

SINA is a single desktop control room for that workflow. It helps users:

- connect to a CHPC cluster through their own university account and Duo approval;
- work in real shell sessions rather than a simulated terminal;
- browse, transfer, and organize files in Home and Scratch;
- activate Conda environments and attach them to jobs;
- build, inspect, submit, and monitor Slurm jobs; and
- open AI coding-agent sessions directly alongside the computational work they support.

The goal is not to conceal the cluster. The goal is to make its important controls legible, repeatable, and much less error-prone.

## The workspace

<p align="center"><img src="docs/workspace.png" alt="SINA workspace with shell, agents, Conda environments, files, and jobs" width="900"></p>

| Area | Purpose |
|---|---|
| **Sign-in** | Connect with a University of Utah uID, campus password, and Duo. Credentials are used for the session and are not stored by SINA. |
| **Clusters** | Work with Granite, Notchpeak, Kingspeak, Lonepeak, Frisco, or the protected Redwood environment. |
| **Agent runtimes** | Launch Codex, CHPC-hosted Qwen, Claude Code, or OpenCode from the same research workspace. Agent availability and sign-in requirements depend on the selected runtime and cluster. |
| **Conda environments** | See available environments, activate one in an open shell, or add it to a batch-job workflow. |
| **Shell and agent tabs** | Keep multiple live terminal and agent sessions open side by side. These are real sessions on the selected CHPC system. |
| **Files** | Browse Home and Scratch; upload, download, copy, move, create folders, view text files, and copy paths without leaving the application. |
| **Jobs** | Build and submit batch or interactive Slurm jobs, then inspect queue state, usage history, and cluster information. |
| **Focus mode** | Collapse side panels when you want a full-width shell or agent view. |

## AI assistance and the lab's “hive mind”

SINA treats AI agents as part of a research workflow, not as a separate chat window. An agent can help interpret an error, draft a Slurm script, explain an environment, or guide a user through a file-based task while the associated terminal and job controls remain visible.

The Safavi Lab calls SINA's shared knowledge layer the **hive mind**: a deliberately informal name for a practical, file-based memory system that lets useful context accumulate across sessions and collaborators.

The SINA workflow provides two durable layers of research context:

- **Shared lab memory** captures reusable lab knowledge such as infrastructure conventions, recurring workflows, troubleshooting notes, and project context.
- **Private memory** keeps a user's conversation archives and personal working notes separate from the shared lab knowledge base.
- **Attributed memory files** record their creator and date, making it possible to preserve provenance as the shared knowledge base grows.

The hive mind is not model retraining or a claim of collective intelligence. It is a transparent, inspectable knowledge layer that helps agents begin with useful lab context instead of rediscovering the same operational details in every session.

## From idea to Slurm job

<p align="center"><img src="docs/submit.png" alt="SINA Submit tab with a live Slurm script preview" width="900"></p>

SINA supports both batch jobs (`sbatch`) and interactive allocations (`salloc`). For batch work, users can choose either path:

1. **Configure the job visually.** Set the cluster, account, partition, CPU cores, memory, GPUs, wall time, and job name. SINA generates a live Slurm-script preview as options change.
2. **Write the script directly.** Switch to a script-first view and edit the complete job script yourself.

In either mode, SINA submits the visible script and the requested commands. It saves a copy in `~/sina-jobs/`, creates standard `.out` and `.err` output files, and can load the selected Conda environment through CHPC's Miniforge module before the job runs.

For the Safavi Lab, the interface starts with sensible Granite GPU defaults while keeping the underlying scheduler settings visible and editable.

## Monitor what is running

<p align="center"><img src="docs/monitor.png" alt="SINA Monitor tab showing Slurm job state" width="900"></p>

The Jobs workspace provides an operational view of the cluster work that matters to a researcher:

- **Monitor** shows active and queued jobs for the current user, the selected lab account, all users, or a chosen user.
- **Stats** summarizes usage history from one week to one year.
- **Cluster** shows partitions, allocations, and quota information.

The point is to answer practical questions quickly: *Did my job start? Why is it waiting? Which GPU is in use? Where are the output files?*

## Designed for a lab, adaptable to another one

SINA begins with Safavi Lab defaults, including its Slurm account and common GPU workflow. Other CHPC users can change the active lab account from the interface; SINA then uses that account for job listings and newly generated scripts. The user remains responsible for confirming their available accounts, partitions, and quotas through CHPC.

## Data, safety, and boundaries

- **Real infrastructure, real responsibility.** SINA makes scripts and job settings easier to construct, but users remain responsible for parameters, resource requests, data handling, and scientific interpretation.
- **Protected data stays protected.** Human or patient data belongs in the appropriate protected environment, not on general CHPC clusters. External-agent runtimes may transmit any content they read to their provider; CHPC-hosted local models keep processing within CHPC.
- **No web access for CHPC agents.** Download needed materials first, then point the agent to the local copy.
- **Deletion is permanent.** SINA asks for confirmation before deletion and protects obvious top-level targets, but CHPC does not provide a desktop-style trash bin.
- **Scratch is temporary.** It is fast and useful for active computation, but it is not backup storage and inactive files may be removed under CHPC retention policies.

SINA is an independent lab tool. It is not created by or endorsed by CHPC, OpenAI, Anthropic, or the University of Utah.

## Built with

Electron, xterm.js, and ssh2. SINA runs on macOS and Windows without requiring local administrator privileges.

## Availability

The source code and application builds are currently private. University of Utah researchers or reviewers who would like to see SINA in operation can contact [@RzaMsv](https://github.com/RzaMsv).

© Reza Moosavi. All rights reserved.
