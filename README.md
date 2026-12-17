# Awesome-Developer-CLI-Tools

## Top Developer CLI Tools Ecosystem



**Curated List of SaaS/Cloud Platform CLIs & Open-Source GitHub Projects**  

*Focused on Cloud & Platform Developer CLIs, Modern Rust/Go Terminal Utilities, Git & Container TUIs, Fuzzy Finders & Shell Productivity*  

**Last updated: December 2026**



This repository tracks notable **SaaS/cloud platform CLIs** and **open-source projects** for **Developer CLI Tools**. These command-line interfaces and Terminal User Interfaces (TUIs) accelerate local cloud emulation, webhook forwarding, serverless edge deployments, Git workflows, container orchestration, high-speed code searching, JSON/YAML querying, and shell navigation directly from the terminal.



**Examples** include Stripe CLI, GitHub CLI, Vercel CLI, AWS CLI, Netlify CLI, Heroku CLI, Supabase CLI, Cloudflare Wrangler, Firebase CLI, and Twilio CLI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, blazing-fast Rust/Go replacements for classic Unix utilities, interactive Git/Docker TUIs, HTTP/API terminal clients, and self-hosted PaaS CLIs — ideal for software engineers, DevOps practitioners, SREs, and terminal power users.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Tool | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CLI](https://amazon.com)** | Unified command-line interface for provisioning, scripting, and managing Amazon Web Services across compute, storage, databases, IAM, and serverless infrastructure. | \ base fee; pay-as-you-go (e.g., EC2 \	3.micro\ ~\.0104/hr, S3 ~\.023/GB/mo) | Up to \ in credits + 12-month free tier (750 hrs/mo EC2 \	2.micro\/\	3.micro\, 750 hrs/mo RDS \db.t3.micro\, 5 GB S3) + 30+ Always Free services | ~\.46B TTM revenue (Amazon, 2026) |
| **[Firebase CLI](https://google.com)** | Command-line suite for managing Firebase projects, running local Firestore/Auth/Functions emulators, and deploying web hosting and security rules. | Blaze Plan: \ base fee; pay-as-you-go above free quotas (e.g., Realtime DB \/GB, Cloud Storage \.026/GB) | Spark Plan (\/mo): 1 GiB Firestore storage, 50K reads/day, 20K writes/day, 50K Auth MAUs, 10 GiB Hosting storage | ~\+ TTM revenue (Alphabet/Google, 2026) |
| **[Stripe CLI](https://stripe.com)** | Official developer CLI for building, testing, and debugging Stripe integrations locally, featuring real-time webhook event forwarding, API request triggering, and live log tailing. | Standard: 2.9% + \.30 per US card transaction (\/mo base fee) | No free transaction volume; \/mo account & sandbox/test mode access with immediate per-transaction fees in production | ~\–\ valuation (2026) |
| **[Cloudflare Wrangler](https://cloudflare.com)** | Official command-line tool for building, testing locally with Miniflare, and deploying Cloudflare Workers, Pages, D1 databases, R2 buckets, and KV namespaces. | Workers Paid: Starts at \/mo (includes 10M requests/mo, 30M CPU ms/mo) | Workers Free (\/mo): 100,000 requests/day, 10 ms CPU time/invocation, 128 MB memory, max 100 Workers | ~\–\ market cap / ~\.17B FY25 revenue |
| **[Twilio CLI](https://twilio.com)** | Developer CLI for interacting with Twilio APIs, inspecting debugger logs, forwarding SMS/voice webhooks locally, and deploying Twilio Serverless functions. | Pay-as-you-go: SMS from \.0083/segment, Voice from \.0085/min inbound (\.15/mo US number), Email API from \.95/mo | 30-day free trial: 100 SMS, 75 voice minutes, 100 WhatsApp messages, 3,000 emails (pre-registered numbers only) | ~\–\ market cap / ~\.07B FY25 revenue |
| **[Supabase CLI](https://supabase.com)** | Developer CLI for running the complete local Supabase stack via Docker, managing Postgres database migrations, generating TypeScript types, and deploying Edge Functions. | Pro Plan: Starts at \/mo per project (includes \ compute credits) | Free Plan (\/mo): 500 MB DB, 50,000 Auth MAUs, 1 GB file storage, 5 GB egress, max 2 active projects (pauses after 1 week inactivity) | ~\.5B–\ valuation / ~\ ARR (2026) |
| **[Vercel CLI](https://vercel.com)** | Command-line workflow tool for running local preview environments, pulling encrypted environment variables, and deploying frontend and serverless apps to Vercel's global edge network. | Pro Plan: Starts at \/seat/mo (includes \ monthly usage credit) | Hobby Plan (\/mo, non-commercial only): 100 GB Fast Data Transfer, 1M CDN requests, 1M function invocations, 4 CPU-hours, 200 projects | ~\.3B valuation / ~\ ARR (2026) |
| **[GitHub CLI (\gh\)](https://github.com)** | Official command-line tool bringing pull requests, issues, GitHub Actions runs, releases, and Copilot workflows directly into the terminal. | Team: \/user/mo; Enterprise: \/user/mo | Free (\/mo): Unlimited public/private repos, 2,000 Actions minutes/mo (private repos), 500 MB Packages storage, 120 Codespaces core-hrs/mo | ~\+ ARR (acquired by Microsoft for \.5B) |
| **[Netlify CLI](https://netlify.com)** | Local development and deployment CLI providing live edge function emulation, environment variable syncing, site previews, and instant production deploys. | Personal: \/mo (1,000 credits); Pro: Starts at \/mo (3,000 credits, unlimited seats) | Free (\/mo): 300 credits/mo hard limit, unlimited deploy previews, custom domains with SSL, 1-day observability retention | ~\ valuation / ~\ ARR (2026) |
| **[Heroku CLI](https://heroku.com)** | Classic PaaS command-line client for creating apps, scaling dynos, streaming real-time application logs, running one-off admin shells, and managing add-ons. | Eco Dynos: Starts at \/mo (1,000 shared compute hrs); Basic: \/mo; Standard: \/mo+ | No free tier (discontinued in 2022); lowest entry is \/mo Eco Dynos (sleeps after 30 min inactivity) | Salesforce subsidiary (acquired 2010; no standalone revenue disclosed) |

## Open-Source GitHub Projects



- **[fzf](https://github.com)**  

  Blazing-fast general-purpose command-line fuzzy finder written in Go for interactively filtering files, command history, Git commits, processes, and shell pipelines.



- **[ripgrep (`rg`)](https://github.com)**  

  Line-oriented recursive search tool written in Rust that respects `.gitignore` rules and searches massive codebases orders of magnitude faster than traditional `grep`.



- **[fd](https://github.com)**  

  Simple, fast, and user-friendly open-source alternative to `find` written in Rust featuring smart case sensitivity, regex support, parallel directory traversal, and colorized output.



- **[bat](https://github.com)**  

  Modern `cat` clone written in Rust featuring syntax highlighting for hundreds of programming languages, Git modification markers in the gutter, and automatic paging.



- **[eza](https://github.com)**  

  Modern, maintained replacement for `ls` written in Rust offering Git status integration, file-type icons, tree views, and human-readable metadata columns.



- **[zoxide](https://github.com)**  

  Smarter `cd` command written in Rust that remembers your most frequently and recently visited directories so you can jump anywhere in the filesystem with a few keystrokes.



- **[lazygit](https://github.com)**  

  Simple, intuitive Terminal User Interface (TUI) for Git commands written in Go enabling effortless interactive staging, rebasing, conflict resolution, and branch management.



- **[lazydocker](https://github.com)**  

  Terminal User Interface (TUI) for Docker and Docker Compose allowing developers to inspect container logs, metrics, layers, and restart services with single-key shortcuts.



- **[k9s](https://github.com)**  

  Terminal-based UI to interact with Kubernetes clusters, providing real-time pod monitoring, log streaming, port-forwarding, and resource troubleshooting.



- **[jq](https://github.com)**  

  Lightweight, flexible command-line JSON processor for slicing, filtering, mapping, and transforming structured API payloads in shell scripts.



- **[yq](https://github.com)**  

  Portable command-line YAML, JSON, XML, CSV, and TOML processor written in Go with `jq`-like syntax for editing Kubernetes manifests and CI/CD configs.



- **[HTTPie CLI](https://github.com)**  

  Modern, user-friendly command-line HTTP client designed for testing and debugging REST APIs with expressive syntax, JSON support, and colorized output.



- **[xh](https://github.com)**  

  Friendly and fast tool for sending HTTP requests written in Rust, reimplementing the core HTTPie syntax in a single zero-dependency binary.



- **[Starship](https://github.com)**  

  Minimal, blazing-fast, infinitely customizable cross-shell prompt written in Rust displaying Git branch status, runtime versions, cloud contexts, and command duration.



- **[Atuin](https://github.com)**  

  Magical shell history tool written in Rust that replaces existing shell history with an SQLite database and optional end-to-end encrypted cross-machine sync.



- **[direnv](https://github.com)**  

  Shell extension that automatically loads and unloads project-specific environment variables (`.envrc`) depending on your current working directory.



- **[just](https://github.com)**  

  Handy command runner written in Rust designed as a modern, ergonomic alternative to `make` for organizing project-specific developer tasks and scripts.



- **[Dokku CLI](https://github.com)**  

  Open-source, Docker-powered mini-Heroku PaaS providing a familiar `git push` deployment workflow and CLI management on your own self-hosted server.



- **[Coolify CLI](https://github.com)**  

  Official command-line tool for managing self-hosted Coolify instances, triggering deployments, and controlling open-source Vercel/Heroku/Netlify alternatives from the terminal.



- **[LocalStack CLI](https://github.com)**  

  Open-source cloud service emulator providing a complete local AWS environment (S3, Lambda, DynamoDB, SQS, SNS) operable directly via `awslocal` and the standard AWS CLI.



### Additional Strong Open-Source Options



- **[delta (`git-delta`)](https://github.com)** — Syntax-highlighting pager for `git`, `diff`, and `grep` output featuring side-by-side views and word-level diff highlighting.

- **[tldr / tealdeer](https://github.com)** — Very fast Rust implementation of `tldr` providing concise, practical command-line examples instead of dense `man` pages.

- **[tmux](https://github.com)** — Classic open-source terminal multiplexer enabling persistent sessions, split panes, and background workflows over SSH.

- **[Zellij](https://github.com)** — Modern, batteries-included terminal workspace and multiplexer written in Rust with floating panes, layouts, and WebAssembly plugins.

- **[ngrok Alternative — frp (Fast Reverse Proxy)](https://github.com)** — High-performance open-source reverse proxy for exposing local development servers and webhook endpoints behind NAT/firewalls to the public internet.



**Frameworks for building custom systems**: Combine **Starship + Atuin + zoxide + fzf** (intelligent shell prompt, encrypted history, and instant navigation), **ripgrep + fd + bat + eza** (modern Rust coreutils), **lazygit + git-delta** (visual terminal Git workflow), and **k9s / lazydocker + LocalStack** (local container and cloud emulation) for a complete, 100% open-source Developer CLI environment.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
