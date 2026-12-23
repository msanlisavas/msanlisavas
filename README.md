<h1 align="center">Murat Şanlısavaş</h1>

  <p align="center">
    Full-stack engineer building regtech, on-chain governance, and competitive platforms.
  </p>

 <p align="center">
  <a href="https://twitter.com/muratsanlisavas"><img src="https://img.shields.io/badge/-@muratsanlisavas-1DA1F2?style=flat&logo=twitter&logoColor=white" /></a>
  <a href="https://linkedin.com/in/murat-şanlısavaş-7651a1142"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:muratsanlisavas@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://www.nuget.org/profiles/msanlisavas"><img src="https://img.shields.io/badge/-NuGet-004880?style=flat&logo=nuget&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://github.com/msanlisavas/sessionherd/releases/latest"><img src="https://img.shields.io/github/v/release/msanlisavas/sessionherd?logo=rust&label=sessionherd&color=C2410C" /></a>
  <a href="https://github.com/msanlisavas/casper-mcp/pkgs/container/casper-mcp"><img src="https://img.shields.io/badge/ghcr.io-casper--mcp-2496ED?logo=docker&logoColor=white" /></a>
  <a href="https://www.nuget.org/packages/CSPR.Cloud.Net"><img src="https://img.shields.io/nuget/v/CSPR.Cloud.Net?logo=nuget&label=CSPR.Cloud.Net&color=004880" /></a>
  <a href="https://www.nuget.org/packages/CSPR.Cloud.Net"><img src="https://img.shields.io/nuget/dt/CSPR.Cloud.Net?logo=nuget&label=downloads&color=004880" /></a>
  <a href="https://www.nuget.org/packages/CoinMarketCapDotNet"><img src="https://img.shields.io/nuget/v/CoinMarketCapDotNet?logo=nuget&label=CoinMarketCapDotNet&color=004880" /></a>
  <a href="https://www.nuget.org/packages/CoinMarketCapDotNet"><img src="https://img.shields.io/nuget/dt/CoinMarketCapDotNet?logo=nuget&label=downloads&color=004880" /></a>
  <a href="https://www.nuget.org/packages/CoinGecko.Api"><img
  src="https://img.shields.io/nuget/v/CoinGecko.Api?logo=nuget&label=CoinGecko.Api&color=004880" /></a>
    <a href="https://www.nuget.org/packages/CoinGecko.Api"><img
  src="https://img.shields.io/nuget/dt/CoinGecko.Api?logo=nuget&label=downloads&color=004880" /></a>
</p>

  ---

  ### Featured work

  **[Regvion](https://regvion.com)** — Türkiye's regulatory compliance platform for enterprises. Shipped as three layers:
  - **[regvion.com](https://regvion.com)** — marketing + onboarding
  - **[portal.regvion.com](https://portal.regvion.com)** — workflow tool for running regulation processes
  - **[api.regvion.com](https://api.regvion.com)** — multi-tenant REST API powering the portal and integrations

  **[AgentRoost](https://agentroost.app)** — Managed hosting for autonomous software agents. Each subscription gets a persistent workspace running as a Kata Containers microVM on EU bare-metal, with a public subdomain, browser terminal, and the Hermes agent runtime preinstalled. Multi-host bin-packing scheduler, per-workspace egress firewall with monthly soft-cap, live cross-host workspace migration, and an mTLS-secured control plane ↔ runner mesh over Tailscale.

  **[CSPR.Vote](https://cspr.vote)** — Governance and voting infrastructure on Casper Network. Nakamoto-coefficient tracking, multi-option on-chain proposals, live
   network-health dashboards.

  **[CasperAI](https://casperai.ekolsoft.com)** — Answers about Casper Network, verified and cited from its docs and live chain data. Also a hosted MCP server for AI agents, paid per answer by API key or x402.

  **[Ages Below](https://agesbelow.com)** — Free real-time dungeon crawler RPG you play in the browser. Floors, monsters and loot are new on every run, and your best finds can become NFTs on Casper Network. Formerly Era Raid.

  **[Rekabet](https://rekabet.app)** — ELO-based ranking platform for any skill or game. Seasons, ladders, cross-domain leaderboards.

  **[PromptHeist](https://promptheist.net)** — Prompt-reversal heist game. Each round drops an AI output and challenges players to reconstruct the secret prompt behind it.

  <details>
  <summary>More projects</summary>

  - [Era Guardian](https://eraguardian.com) · [Cryptorbix](https://cryptorbix.com) · [Tarım Pozitif](https://tarimpozitif.com) ·
  [Portal](https://portal.tarimpozitif.com)
  - [Areeka (online therapy, revived solo from a dead codebase)](https://areekaweb.com)
  - [GAUS — Gaziantep Smart Transportation](https://gausprojesi.com)
  - [WEglobal](https://weglobal.org) · [Sümerdent](https://sumerdent.com) · [Ekolsoft](https://ekolsoft.com)
  - [Arena Nakliyat](https://arenanakliyat.com) · [Kolay Nakliyat](https://kolaynakliyat.com) · [Kanatçı Tarık BBQ](https://kanatcitarikbbq.com)
  - [Muradiye Mezunları Derneği](https://muradiye.org.tr)

  </details>

  ### Open-source

- **[sessionherd](https://github.com/msanlisavas/sessionherd)** — Session manager for Claude Code. Brings every session back after a reboot, shows which ones need you, and lets you chat with them, approve commands and change models from one page. One small Rust program for Windows, Linux and macOS (experimental).
- **[CHAINLEASH](https://github.com/msanlisavas/chainleash)** — An AI treasury agent on Casper that can rebalance staked CSPR but cannot withdraw it: caps, validator allowlist and kill-switch are enforced by the contract, not the server. Casper Agentic Buildathon 2026. [Live on testnet](https://chainleash.ekolsoft.com).
- **[casper-llms](https://github.com/msanlisavas/casper-llms)** — Casper documentation in a form AI tools can read, a checked directory of MCP servers, skills and APIs for Casper, and a Claude Code plugin marketplace.
- **[casper-mcp](https://github.com/msanlisavas/casper-mcp)** — MCP server giving any AI assistant on-chain access to Casper Network (accounts, blocks, deploys,
  validators, contracts, NFTs). C#, stdio + SSE. Install via `dotnet tool install -g CasperMcp` or `docker pull ghcr.io/msanlisavas/casper-mcp`.
- **[KickInsights](https://github.com/msanlisavas/KickInsights)** — [Chrome
  extension](https://chromewebstore.google.com/detail/kickinsights/nbaidimnboanjpinoffjpeildjoihhnh) that estimates real Kick.com viewer counts by intercepting
  chat WebSockets and applying participation-rate modeling. Live on the Chrome Web Store.
- **[CSPR.Cloud.Net](https://github.com/msanlisavas/CSPR.Cloud.Net)** — .NET wrapper for the CSPR.Cloud API. [![NuGet](https://img.shields.io/nuget/v/CSPR.Cloud.Net?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CSPR.Cloud.Net) [![Downloads](https://img.shields.io/nuget/dt/CSPR.Cloud.Net?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CSPR.Cloud.Net)
- **[CoinMarketCapDotNet](https://github.com/msanlisavas/CoinMarketCapDotNet)** — .NET wrapper for the CoinMarketCap API. [![NuGet](https://img.shields.io/nuget/v/CoinMarketCapDotNet?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CoinMarketCapDotNet) [![Downloads](https://img.shields.io/nuget/dt/CoinMarketCapDotNet?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CoinMarketCapDotNet)
- **[CoinGecko](https://github.com/msanlisavas/CoinGecko)** — .NET stack for the CoinGecko API. Four packages:
  - **[CoinGecko.Api](https://www.nuget.org/packages/CoinGecko.Api)** — strongly typed, AOT-safe client for the REST API (core + onchain). [![NuGet](https://img.shields.io/nuget/v/CoinGecko.Api?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CoinGecko.Api) [![Downloads](https://img.shields.io/nuget/dt/CoinGecko.Api?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CoinGecko.Api)
  - **[CoinGecko.Api.WebSockets](https://www.nuget.org/packages/CoinGecko.Api.WebSockets)** — streaming client for the beta WebSocket endpoint (coin prices, onchain tokens, DEX trades/OHLCV). [![NuGet](https://img.shields.io/nuget/vpre/CoinGecko.Api.WebSockets?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.WebSockets) [![Downloads](https://img.shields.io/nuget/dt/CoinGecko.Api.WebSockets?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.WebSockets)
  - **[CoinGecko.Api.AiAgentHub](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub)** — Microsoft.Extensions.AI function tools that drop CoinGecko capabilities into any IChatClient agent (OpenAI, Anthropic, Gemini, Ollama, Bedrock, …). [![NuGet](https://img.shields.io/nuget/vpre/CoinGecko.Api.AiAgentHub?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub) [![Downloads](https://img.shields.io/nuget/dt/CoinGecko.Api.AiAgentHub?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub)
  - **[CoinGecko.Api.AiAgentHub.Mcp](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub.Mcp)** — MCP client for CoinGecko's hosted MCP servers; same tool-list shape for any IChatClient. [![NuGet](https://img.shields.io/nuget/vpre/CoinGecko.Api.AiAgentHub.Mcp?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub.Mcp) [![Downloads](https://img.shields.io/nuget/dt/CoinGecko.Api.AiAgentHub.Mcp?logo=nuget&label=downloads&color=004880)](https://www.nuget.org/packages/CoinGecko.Api.AiAgentHub.Mcp)

## Stack

**Backend**
<p>
  <img src="https://img.shields.io/badge/-C%23-239120?style=flat&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/-.NET-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-ASP.NET%20Core-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-ABP%20Framework-00C7A7?style=flat" />
  <img src="https://img.shields.io/badge/-OpenIddict-2D2D2D?style=flat" />
  <img src="https://img.shields.io/badge/-Entity%20Framework-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-Dapper-FF6F00?style=flat" />
  <img src="https://img.shields.io/badge/-Hangfire-DA1A32?style=flat" />
  <img src="https://img.shields.io/badge/-Native%20AOT-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-WCF-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-WebAPI-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-SignalR-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-gRPC-244C5A?style=flat" />
</p>

**Data**
<p>
  <img src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/-MariaDB-003545?style=flat&logo=mariadb&logoColor=white" />
  <img src="https://img.shields.io/badge/-MySQL-4479A1?style=flat&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/-SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/-Oracle-F80000?style=flat&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/-SQLite-003B57?style=flat&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/-MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/-Redis-DC382D?style=flat&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/-Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white" />
  <img src="https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white" />
</p>

**Frontend**
<p>
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/-Angular-DD0031?style=flat&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/-Angular%20SSR-DD0031?style=flat&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/-Razor-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/-jQuery-0769AD?style=flat&logo=jquery&logoColor=white" />
  <img src="https://img.shields.io/badge/-Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/-Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/-Phaser.js-FF6E00?style=flat" />
  <img src="https://img.shields.io/badge/-Chrome%20Extensions-4285F4?style=flat&logo=googlechrome&logoColor=white" />
</p>

**AI / Agents**
<p>
  <img src="https://img.shields.io/badge/-Model%20Context%20Protocol-000000?style=flat" />
  <img src="https://img.shields.io/badge/-Claude-DA7756?style=flat&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/-OpenAI-412991?style=flat&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/-Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/-Ollama-000000?style=flat&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/-Bedrock-FF9900?style=flat&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/-RAG-6B6B6B?style=flat" />
  <img src="https://img.shields.io/badge/-Embeddings-6B6B6B?style=flat" />
  <img src="https://img.shields.io/badge/-Function%20Calling-6B6B6B?style=flat" />
</p>

**On-chain**
<p>
  <img src="https://img.shields.io/badge/-Casper%20Network-FF473E?style=flat" />
  <img src="https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/-Odra-FF473E?style=flat" />
  <img src="https://img.shields.io/badge/-Smart%20Contracts-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-CEP--18-FF473E?style=flat" />
  <img src="https://img.shields.io/badge/-CEP--78-FF473E?style=flat" />
  <img src="https://img.shields.io/badge/-NFTs-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Validator%20Ops-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-.NET%20SDK-512BD4?style=flat&logo=dotnet&logoColor=white" />
</p>

**Integrations**
<p>
  <img src="https://img.shields.io/badge/-Stripe-635BFF?style=flat&logo=stripe&logoColor=white" />
  <img src="https://img.shields.io/badge/-Polar.sh-0062FF?style=flat" />
  <img src="https://img.shields.io/badge/-iyzico-1E64FF?style=flat" />
  <img src="https://img.shields.io/badge/-PayTR-00A859?style=flat" />
  <img src="https://img.shields.io/badge/-SendGrid-1A82E2?style=flat" />
  <img src="https://img.shields.io/badge/-Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/-Binance%20API-F0B90B?style=flat&logo=binance&logoColor=white" />
  <img src="https://img.shields.io/badge/-Telegram%20Bot-26A5E4?style=flat&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/-Azure%20Face-0078D4?style=flat&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/-OAuth-2C5BB4?style=flat&logo=auth0&logoColor=white" />
  <img src="https://img.shields.io/badge/-WebHooks-6B6B6B?style=flat" />
</p>

**Practices**
<p>
  <img src="https://img.shields.io/badge/-DDD-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-CQRS-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Event%20Sourcing-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Clean%20Architecture-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Multi--tenancy-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Microservices-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-REST-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-TDD-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-SOLID-2E2E2E?style=flat" />
</p>

**Infra**
<p>
  <img src="https://img.shields.io/badge/-Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/-AWS-232F3E?style=flat&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/-Hetzner-D50C2D?style=flat&logo=hetzner&logoColor=white" />
  <img src="https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/-Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/-containerd-575757?style=flat&logo=containerd&logoColor=white" />
  <img src="https://img.shields.io/badge/-Kata%20Containers-1E68C6?style=flat" />
  <img src="https://img.shields.io/badge/-QEMU%2FKVM-FF6600?style=flat&logo=qemu&logoColor=white" />
  <img src="https://img.shields.io/badge/-microVMs-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Tailscale-242424?style=flat&logo=tailscale&logoColor=white" />
  <img src="https://img.shields.io/badge/-Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white" />
  <img src="https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/-Windows%20Server-0078D6?style=flat&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/-IIS-0078D6?style=flat" />
  <img src="https://img.shields.io/badge/-nginx-009639?style=flat&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/-Certbot-003A70?style=flat&logo=letsencrypt&logoColor=white" />
  <img src="https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/-CI%2FCD-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-NuGet-004880?style=flat&logo=nuget&logoColor=white" />
  <img src="https://img.shields.io/badge/-MinVer-2E2E2E?style=flat" />
  <img src="https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white" />
</p>

  ### Currently

  - Open to startup collaborations and consulting
  - Bug bounty hunter on the side
  - Always up for a chess match!

  <br />

  <p align="center">
    <img src="https://github-readme-stats.vercel.app/api?username=msanlisavas&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs?username=msanlisavas&layout=compact&theme=tokyonight&hide_border=true&langs_count=8"
  height="165" />
  </p>
