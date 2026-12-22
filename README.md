<p align="center">
  <img src="assets/banner.svg" alt="Awesome Developer CLI Tools Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Developer-CLI-Tools/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Developer-CLI-Tools/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Developer-CLI-Tools?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Developer CLI Tools

> **The Definitive Curated Directory of SaaS/Cloud Platform CLIs & Open-Source Terminal Utilities (2026)**  
> *Cloud & Platform Developer CLIs, Modern Rust/Go Terminal Utilities, Git & Container TUIs, Fuzzy Finders & Shell Productivity*

This repository tracks the best **SaaS/cloud platform CLIs** and **open-source command-line tools** for software engineers, DevOps practitioners, SREs, and terminal power users. Whether you need local cloud emulation, webhook forwarding, serverless edge deployments, interactive Git/Docker TUIs, high-speed code searching, or JSON/YAML querying, these tools supercharge your terminal workflow.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The broader cloud computing and developer tools ecosystem is massive—with global cloud infrastructure valued at **$905B–$1.08T** and core software development tools at **$6.4B–$7.4B** in 2026 (growing >16% CAGR). Market structure is **bifurcated**: foundational cloud platforms and code hosting are **highly concentrated** among hyperscalers (AWS, Microsoft/GitHub, Google), whereas the **CLI, TUI, and specialized developer utility layer is highly fragmented**, fueled by thousands of open-source Rust/Go projects and point-solution startups competing for developer mindshare.

---

## ☁️ SaaS / Hosted Platforms

| Tool | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CLI](https://amazon.com)** | Unified command-line interface for provisioning, scripting, and managing Amazon Web Services across compute, storage, databases, IAM, and serverless infrastructure. | $0 base fee; pay-as-you-go (e.g., EC2 `t3.micro` ~$0.0104/hr, S3 ~$0.023/GB/mo) | Up to $200 in credits + 12-month free tier (750 hrs/mo EC2 `t2.micro`/`t3.micro`, 750 hrs/mo RDS `db.t3.micro`, 5 GB S3) + 30+ Always Free services | ~$797.46B TTM revenue (Amazon, 2026) |
| **[Firebase CLI](https://google.com)** | Command-line suite for managing Firebase projects, running local Firestore/Auth/Functions emulators, and deploying web hosting and security rules. | Blaze Plan: $0 base fee; pay-as-you-go above free quotas (e.g., Realtime DB $5/GB, Cloud Storage $0.026/GB) | Spark Plan ($0/mo): 1 GiB Firestore storage, 50K reads/day, 20K writes/day, 50K Auth MAUs, 10 GiB Hosting storage | ~$471B+ TTM revenue (Alphabet/Google, 2026) |
| **[Stripe CLI](https://stripe.com)** | Official developer CLI for building, testing, and debugging Stripe integrations locally, featuring real-time webhook event forwarding, API request triggering, and live log tailing. | Standard: 2.9% + $0.30 per US card transaction ($0/mo base fee) | No free transaction volume; $0/mo account & sandbox/test mode access with immediate per-transaction fees in production | ~$159B–$200B valuation (2026) |
| **[Cloudflare Wrangler](https://cloudflare.com)** | Official command-line tool for building, testing locally with Miniflare, and deploying Cloudflare Workers, Pages, D1 databases, R2 buckets, and KV namespaces. | Workers Paid: Starts at $5/mo (includes 10M requests/mo, 30M CPU ms/mo) | Workers Free ($0/mo): 100,000 requests/day, 10 ms CPU time/invocation, 128 MB memory, max 100 Workers | ~$122B–$123B market cap / ~$2.17B FY25 revenue |
| **[Twilio CLI](https://twilio.com)** | Developer CLI for interacting with Twilio APIs, inspecting debugger logs, forwarding SMS/voice webhooks locally, and deploying Twilio Serverless functions. | Pay-as-you-go: SMS from $0.0083/segment, Voice from $0.0085/min inbound ($1.15/mo US number), Email API from $19.95/mo | 30-day free trial: 100 SMS, 75 voice minutes, 100 WhatsApp messages, 3,000 emails (pre-registered numbers only) | ~$25B–$29B market cap / ~$5.07B FY25 revenue |
| **[Supabase CLI](https://supabase.com)** | Developer CLI for running the complete local Supabase stack via Docker, managing Postgres database migrations, generating TypeScript types, and deploying Edge Functions. | Pro Plan: Starts at $25/mo per project (includes $10 compute credits) | Free Plan ($0/mo): 500 MB DB, 50,000 Auth MAUs, 1 GB file storage, 5 GB egress, max 2 active projects (pauses after 1 week inactivity) | ~$10.5B–$11B valuation / ~$251M ARR (2026) |
| **[Vercel CLI](https://vercel.com)** | Command-line workflow tool for running local preview environments, pulling encrypted environment variables, and deploying frontend and serverless apps to Vercel's global edge network. | Pro Plan: Starts at $20/seat/mo (includes $20 monthly usage credit) | Hobby Plan ($0/mo, non-commercial only): 100 GB Fast Data Transfer, 1M CDN requests, 1M function invocations, 4 CPU-hours, 200 projects | ~$9.3B valuation / ~$340M ARR (2026) |
| **[GitHub CLI (`gh`)](https://github.com)** | Official command-line tool bringing pull requests, issues, GitHub Actions runs, releases, and Copilot workflows directly into the terminal. | Team: $4/user/mo; Enterprise: $21/user/mo | Free ($0/mo): Unlimited public/private repos, 2,000 Actions minutes/mo (private repos), 500 MB Packages storage, 120 Codespaces core-hrs/mo | ~$2B+ ARR (acquired by Microsoft for $7.5B) |
| **[Netlify CLI](https://netlify.com)** | Local development and deployment CLI providing live edge function emulation, environment variable syncing, site previews, and instant production deploys. | Personal: $9/mo (1,000 credits); Pro: Starts at $20/mo (3,000 credits, unlimited seats) | Free ($0/mo): 300 credits/mo hard limit, unlimited deploy previews, custom domains with SSL, 1-day observability retention | ~$2B valuation / ~$130M ARR (2026) |
| **[Heroku CLI](https://heroku.com)** | Classic PaaS command-line client for creating apps, scaling dynos, streaming real-time application logs, running one-off admin shells, and managing add-ons. | Eco Dynos: Starts at $5/mo (1,000 shared compute hrs); Basic: $7/mo; Standard: $25/mo+ | No free tier (discontinued in 2022); lowest entry is $5/mo Eco Dynos (sleeps after 30 min inactivity) | Salesforce subsidiary (acquired 2010; no standalone revenue disclosed) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars_Count (descending).*

- **[frp (Fast Reverse Proxy)](https://github.com/fatedier/frp)** [![GitHub_Stars](https://img.shields.io/github/stars/fatedier/frp?style=social&color=white)](https://github.com/fatedier/frp/stargazers)  
  High-performance open-source reverse proxy for exposing local development servers and webhook endpoints behind NAT/firewalls to the public internet.

- **[fzf](https://github.com/junegunn/fzf)** [![GitHub_Stars](https://img.shields.io/github/stars/junegunn/fzf?style=social&color=white)](https://github.com/junegunn/fzf/stargazers)  
  Blazing-fast general-purpose command-line fuzzy finder written in Go for interactively filtering files, command history, Git commits, processes, and shell pipelines.

- **[lazygit](https://github.com/jesseduffield/lazygit)** [![GitHub_Stars](https://img.shields.io/github/stars/jesseduffield/lazygit?style=social&color=white)](https://github.com/jesseduffield/lazygit/stargazers)  
  Simple, intuitive Terminal User Interface (TUI) for Git commands written in Go enabling effortless interactive staging, rebasing, conflict resolution, and branch management.

- **[ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep)** [![GitHub_Stars](https://img.shields.io/github/stars/BurntSushi/ripgrep?style=social&color=white)](https://github.com/BurntSushi/ripgrep/stargazers)  
  Line-oriented recursive search tool written in Rust that respects `.gitignore` rules and searches massive codebases orders of magnitude faster than traditional `grep`.

- **[LocalStack CLI](https://github.com/localstack/localstack)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers)  
  Open-source cloud service emulator providing a complete local AWS environment (S3, Lambda, DynamoDB, SQS, SNS) operable directly via `awslocal` and the standard AWS CLI.

- **[bat](https://github.com/sharkdp/bat)** [![GitHub_Stars](https://img.shields.io/github/stars/sharkdp/bat?style=social&color=white)](https://github.com/sharkdp/bat/stargazers)  
  Modern `cat` clone written in Rust featuring syntax highlighting for hundreds of programming languages, Git modification markers in the gutter, and automatic paging.

- **[Starship](https://github.com/starship/starship)** [![GitHub_Stars](https://img.shields.io/github/stars/starship/starship?style=social&color=white)](https://github.com/starship/starship/stargazers)  
  Minimal, blazing-fast, infinitely customizable cross-shell prompt written in Rust displaying Git branch status, runtime versions, cloud contexts, and command duration.

- **[lazydocker](https://github.com/jesseduffield/lazydocker)** [![GitHub_Stars](https://img.shields.io/github/stars/jesseduffield/lazydocker?style=social&color=white)](https://github.com/jesseduffield/lazydocker/stargazers)  
  Terminal User Interface (TUI) for Docker and Docker Compose allowing developers to inspect container logs, metrics, layers, and restart services with single-key shortcuts.

- **[tmux](https://github.com/tmux/tmux)** [![GitHub_Stars](https://img.shields.io/github/stars/tmux/tmux?style=social&color=white)](https://github.com/tmux/tmux/stargazers)  
  Classic open-source terminal multiplexer enabling persistent sessions, split panes, and background workflows over SSH.

- **[fd](https://github.com/sharkdp/fd)** [![GitHub_Stars](https://img.shields.io/github/stars/sharkdp/fd?style=social&color=white)](https://github.com/sharkdp/fd/stargazers)  
  Simple, fast, and user-friendly open-source alternative to `find` written in Rust featuring smart case sensitivity, regex support, parallel directory traversal, and colorized output.

- **[zoxide](https://github.com/ajeetdsouza/zoxide)** [![GitHub_Stars](https://img.shields.io/github/stars/ajeetdsouza/zoxide?style=social&color=white)](https://github.com/ajeetdsouza/zoxide/stargazers)  
  Smarter `cd` command written in Rust that remembers your most frequently and recently visited directories so you can jump anywhere in the filesystem with a few keystrokes.

- **[HTTPie CLI](https://github.com/httpie/cli)** [![GitHub_Stars](https://img.shields.io/github/stars/httpie/cli?style=social&color=white)](https://github.com/httpie/cli/stargazers)  
  Modern, user-friendly command-line HTTP client designed for testing and debugging REST APIs with expressive syntax, JSON support, and colorized output.

- **[just](https://github.com/casey/just)** [![GitHub_Stars](https://img.shields.io/github/stars/casey/just?style=social&color=white)](https://github.com/casey/just/stargazers)  
  Handy command runner written in Rust designed as a modern, ergonomic alternative to `make` for organizing project-specific developer tasks and scripts.

- **[Zellij](https://github.com/zellij-org/zellij)** [![GitHub_Stars](https://img.shields.io/github/stars/zellij-org/zellij?style=social&color=white)](https://github.com/zellij-org/zellij/stargazers)  
  Modern, batteries-included terminal workspace and multiplexer written in Rust with floating panes, layouts, and WebAssembly plugins.

- **[jq](https://github.com/jqlang/jq)** [![GitHub_Stars](https://img.shields.io/github/stars/jqlang/jq?style=social&color=white)](https://github.com/jqlang/jq/stargazers)  
  Lightweight, flexible command-line JSON processor for slicing, filtering, mapping, and transforming structured API payloads in shell scripts.

- **[btop](https://github.com/aristocratos/btop)** [![GitHub_Stars](https://img.shields.io/github/stars/aristocratos/btop?style=social&color=white)](https://github.com/aristocratos/btop/stargazers)  
  Resource monitor TUI written in C++ displaying usage and stats for processor, memory, disks, network, and processes with mouse support.

- **[k9s](https://github.com/derailed/k9s)** [![GitHub_Stars](https://img.shields.io/github/stars/derailed/k9s?style=social&color=white)](https://github.com/derailed/k9s/stargazers)  
  Terminal-based UI to interact with Kubernetes clusters, providing real-time pod monitoring, log streaming, port-forwarding, and resource troubleshooting.

- **[delta (`git-delta`)](https://github.com/dandavison/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/dandavison/delta?style=social&color=white)](https://github.com/dandavison/delta/stargazers)  
  Syntax-highlighting pager for `git`, `diff`, and `grep` output featuring side-by-side views and word-level diff highlighting.

- **[Atuin](https://github.com/atuinsh/atuin)** [![GitHub_Stars](https://img.shields.io/github/stars/atuinsh/atuin?style=social&color=white)](https://github.com/atuinsh/atuin/stargazers)  
  Magical shell history tool written in Rust that replaces existing shell history with an SQLite database and optional end-to-end encrypted cross-machine sync.

- **[Dokku CLI](https://github.com/dokku/dokku)** [![GitHub_Stars](https://img.shields.io/github/stars/dokku/dokku?style=social&color=white)](https://github.com/dokku/dokku/stargazers)  
  Open-source, Docker-powered mini-Heroku PaaS providing a familiar `git push` deployment workflow and CLI management on your own self-hosted server.

- **[hyperfine](https://github.com/sharkdp/hyperfine)** [![GitHub_Stars](https://img.shields.io/github/stars/sharkdp/hyperfine?style=social&color=white)](https://github.com/sharkdp/hyperfine/stargazers)  
  Command-line benchmarking tool written in Rust with statistical analysis across multiple runs, warmup support, and parameterized benchmarks.

- **[eza](https://github.com/eza-community/eza)** [![GitHub_Stars](https://img.shields.io/github/stars/eza-community/eza?style=social&color=white)](https://github.com/eza-community/eza/stargazers)  
  Modern, maintained replacement for `ls` written in Rust offering Git status integration, file-type icons, tree views, and human-readable metadata columns.

- **[yq](https://github.com/mikefarah/yq)** [![GitHub_Stars](https://img.shields.io/github/stars/mikefarah/yq?style=social&color=white)](https://github.com/mikefarah/yq/stargazers)  
  Portable command-line YAML, JSON, XML, CSV, and TOML processor written in Go with `jq`-like syntax for editing Kubernetes manifests and CI/CD configs.

- **[direnv](https://github.com/direnv/direnv)** [![GitHub_Stars](https://img.shields.io/github/stars/direnv/direnv?style=social&color=white)](https://github.com/direnv/direnv/stargazers)  
  Shell extension that automatically loads and unloads project-specific environment variables (`.envrc`) depending on your current working directory.

- **[tokei](https://github.com/XAMPPRocky/tokei)** [![GitHub_Stars](https://img.shields.io/github/stars/XAMPPRocky/tokei?style=social&color=white)](https://github.com/XAMPPRocky/tokei/stargazers)  
  Fast command-line utility written in Rust that counts lines of code, comments, and blanks across 150+ programming languages.

- **[dust](https://github.com/bootandy/dust)** [![GitHub_Stars](https://img.shields.io/github/stars/bootandy/dust?style=social&color=white)](https://github.com/bootandy/dust/stargazers)  
  More intuitive version of `du` written in Rust that gives an instant visual overview of which directories are using disk space.

- **[xh](https://github.com/ducaale/xh)** [![GitHub_Stars](https://img.shields.io/github/stars/ducaale/xh?style=social&color=white)](https://github.com/ducaale/xh/stargazers)  
  Friendly and fast tool for sending HTTP requests written in Rust, reimplementing the core HTTPie syntax in a single zero-dependency binary.

- **[tealdeer (`tldr`)](https://github.com/tealdeer-rs/tealdeer)** [![GitHub_Stars](https://img.shields.io/github/stars/tealdeer-rs/tealdeer?style=social&color=white)](https://github.com/tealdeer-rs/tealdeer/stargazers)  
  Very fast Rust implementation of `tldr` providing concise, practical command-line examples instead of dense `man` pages.

- **[procs](https://github.com/dalance/procs)** [![GitHub_Stars](https://img.shields.io/github/stars/dalance/procs?style=social&color=white)](https://github.com/dalance/procs/stargazers)  
  Modern replacement for `ps` written in Rust featuring colored human-readable output, keyword search, and tree view.

- **[Coolify CLI](https://github.com/coollabsio/coolify-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/coollabsio/coolify-cli?style=social&color=white)](https://github.com/coollabsio/coolify-cli/stargazers)  
  Official command-line tool for managing self-hosted Coolify instances, triggering deployments, and controlling open-source Vercel/Heroku/Netlify alternatives from the terminal.

- **[Claude Limit Saver](https://github.com/aaqilmohamedkt/claude-limit-saver)** [![GitHub_Stars](https://img.shields.io/github/stars/aaqilmohamedkt/claude-limit-saver?style=social&color=white)](https://github.com/aaqilmohamedkt/claude-limit-saver/stargazers)
    Zero-dependency Rust CLI that compresses LLM prompts and context locally (log dedupe, JSON compaction and chat summarization) so Claude usage limits last longer. Open-source (MIT), no network or API key.

> **💡 Frameworks for building custom systems**: Combine **Starship + Atuin + zoxide + fzf** (intelligent shell prompt, encrypted history, and instant navigation), **ripgrep + fd + bat + eza** (modern Rust coreutils), **lazygit + git-delta** (visual terminal Git workflow), and **k9s / lazydocker + LocalStack** (local container and cloud emulation) for a complete, 100% open-source Developer CLI environment.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-CLI-Tools&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-CLI-Tools&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Developer CLI Tools**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it to customize your own stack
- 📢 **Sharing** it with your team and developer community

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Developer-CLI-Tools&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Developer-CLI-Tools_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Developer-CLI-Tools_growth.svg">
  </picture>
</a>
