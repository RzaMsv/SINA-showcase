# SINA: Safavi Internal Node Agent

> **Project showcase.** This page describes SINA and shows how it looks. The source code and app downloads are not public.

**A desktop app for University of Utah researchers who can't code, or don't want to, and still want to use HPC environments through AI agents.** You need a CHPC account to sign in.

Sign in once, then run terminals, move files, submit and watch Slurm jobs, switch conda environments, and talk to AI coding agents, all in one window. It runs on macOS and Windows and needs no admin rights.

<p align="center"><img src="docs/login.jpg" alt="SINA sign-in screen" width="760"></p>

## What it is for

Computational work on an HPC cluster means learning SSH, Slurm, modules, conda and file transfer before you can do any science. SINA is built so a lab member who knows the *terms* (cluster, partition, GPU, job) can still get real work done:

- **Describe a job, get a working Slurm script.** Pick CPUs, memory and a GPU, and the script writes itself. You learn how Slurm scripts look as you go.
- **Let an AI agent write the commands.** Open an agent, ask in plain English, paste the commands it gives you into a job, and submit.
- **Stop typing paths and flags.** Browse, upload, download, copy and delete files with buttons. Click a conda environment to switch it on.

SINA is a helper, not a replacement for understanding your tools. You are still responsible for the parameters you choose and the results you get.

## What's inside

<p align="center"><img src="docs/workspace.png" alt="SINA workspace: shell, agents, conda environments and file browser" width="900"></p>

| Area | What it does |
|---|---|
| **Sign-in** | uID, campus password and Duo. Choose Granite, Notchpeak, Kingspeak, Lonepeak, Frisco or Redwood. Your password is never stored. |
| **AI agents** (left) | Four agents, all named SINA: **SINA (GPT)** (Codex, signs in with your U of U ChatGPT Edu account), **SINA (Free)** (CHPC's local Qwen model, no sign-in), **SINA (Claude)** (needs your own subscription or API key) and **SINA (OpenCode)** (CHPC-hosted model, no sign-in). They share one lab memory, described below. Hidden on Redwood, where CHPC doesn't allow them. |
| **Conda environments** (left) | Lists your environments. Click one to activate it in the open shell, or add it to a batch job. |
| **Shell and agent tabs** (middle) | Real terminals on the cluster, as many tabs as you like. |
| **Files** (right) | Home and Scratch, upload and download (files or folders), copy, cut, paste, new folder, **Delete**, and **Copy path** for the folder you are in. |
| **Jobs** (right) | Submit, Monitor, Stats and Cluster tabs, described below. |
| **Focus mode** | Hide the left sidebar and the Files/Jobs panel to give the shell the whole window. SINA remembers the sidebar setting. |
| **Search and viewer** | Search inside any terminal's output, and double-click a file to read it in a pop-up viewer. |

## Shared memory: the lab hive mind

AI agents forget everything when a session ends, and each one normally starts from zero. SINA gives its agents two memory layers instead:

- **A private memory for each user.** What an agent learns about your projects and preferences stays with you.
- **A shared lab memory, the "hive mind."** Lab-wide knowledge, such as how to write a Slurm script for the lab's account and GPUs, is kept in one place that every lab member's agents can read.

Codex, Claude Code and OpenCode all use the same memory, so you can switch between them without re-explaining your setup, and each can submit and monitor jobs.

## Submitting jobs

<p align="center"><img src="docs/submit.png" alt="Submit tab with the live Slurm script pop-up" width="900"></p>

Under **Jobs, Submit** you can run a **Batch job** (`sbatch`) or open an **Interactive** session (`salloc`) on a compute node.

For a batch job there are two ways to write the Slurm script:

1. **Fill in the options.** Set the job name, cluster, partition, CPUs, memory, GPUs and time. A movable pop-up shows the script and rewrites itself as you change the options.
2. **Write the script myself.** The options panel goes away and you edit the script directly.

Either way, **Submit job** sends exactly that script followed by the commands you typed in box 2. A copy is saved in `~/sina-jobs/` on the cluster. Every script gets an `.out` and an `.err` file, and when you pick a conda environment, SINA first loads CHPC's `miniforge3` module and then activates it.

The default is the Safavi Lab's GPU node on Granite, with an RTX 4000 Blackwell and an RTX 6000 one click away.

## Watching jobs

<p align="center"><img src="docs/monitor.png" alt="Monitor tab showing the lab's jobs" width="900"></p>

- **Monitor:** your jobs, your lab's jobs, everyone's, or one user's, with running and waiting counts, cores and GPUs in use, and a per-user breakdown.
- **Stats:** history from 7 days to 12 months.
- **Cluster:** partitions, your allocation and quota.

## Using it in another lab

SINA starts set to the Safavi Lab. Every tab that uses a lab has a **Change lab** button next to "Lab:". Type your lab's Slurm account name (usually your PI's last name, for example `smith`). Job lists then search for that name, and new Slurm scripts use it as the account. If CHPC shows a GPU partition for your lab on Granite (named like `smith-gpu-grn`), SINA uses it automatically. Run `mychpc batch` on CHPC if you are not sure of the name.

## Good to know

- **Sensitive or unpublished data:** Codex and Claude Code send what the agent reads to outside servers (OpenAI, Anthropic). Qwen runs on CHPC's own GPUs. Never put human or patient data on the general clusters. That belongs on Redwood.
- **No internet for the agents:** CHPC's agent modules are set up so agents cannot reach the web. Download what you need first, then point the agent at the local copy.
- **Delete is permanent.** CHPC has no trash bin. SINA asks for confirmation and refuses to delete top-level folders such as your home folder.
- **Scratch** is fast, not backed up, and old files are deleted after about 60 days of inactivity.
- SINA is an independent lab tool. It is not made or endorsed by CHPC, OpenAI or Anthropic.

## Built with

Electron, xterm.js and ssh2. Runs on macOS and Windows.

## Availability

The source code and app builds are kept private. If you are a reviewer or a University of Utah researcher who would like to see it running, get in touch through my GitHub profile, [@RzaMsv](https://github.com/RzaMsv).

© Reza Moosavi. All rights reserved.
