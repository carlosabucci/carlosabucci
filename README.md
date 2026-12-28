# Carlos Abucci

**Desenvolvedor Full Stack · React, TypeScript, Node.js** · Londrina, PR · [Portfólio](https://carlos-abucci.vercel.app)

Desenvolvedor full stack com experiência em produção. Na Jungle Gaming trabalhei de ponta a ponta numa plataforma multi-marca de jogos: boilerplate e arquitetura do front-end do zero, monorepo em micro-frontends, jogos em PixiJS e microsserviços NestJS com AWS Lambda. Fora do trabalho construo meus próprios produtos — ferramentas de automação com agentes de IA, app desktop em Tauri com React 19, apps web em Next.js — e uso desenvolvimento agêntico todo dia. Curso Engenharia de Software na UniFil e estou aberto a posições full stack júnior.

## Experiência

<details>
<summary><b>Jungle Gaming</b> — Desenvolvedor Full-Stack · jul. 2026 – dez. 2026 · Remoto</summary>

<br>

Atuação de ponta a ponta em uma plataforma web multi-marca de jogos em produção: do back office e dos componentes compartilhados no front-end aos microsserviços e funções AWS Lambda no back-end, além do motor dos jogos.

**Front-end e plataforma**
- Boilerplate e arquitetura do zero, tanto da plataforma quanto dos jogos
- Monorepo reestruturado em 8 micro-frontends com Module Federation
- Migração do back office e de 3 pacotes compartilhados (autenticação, UI e verificação de identidade) de Next.js para Vite + TanStack Router, aposentando o app legado
- Interface em 14 idiomas, com temas por marca, busca e navegação
- Integração com serviços e provedores de terceiros, com dados em tempo real e pagamentos com criptomoedas
- Atualizações e notificações em tempo real via WebSocket
- Interfaces responsivas de 320 px a tablet, com acessibilidade e carregamento otimizado
- Ambiente de desenvolvimento com mocks (MSW), rodando o front-end sem depender do back-end

**Jogos**
- Boilerplate próprio para a criação de novos jogos
- Motor de jogos de slot em PixiJS 8
- Porte de um jogo completo para React 19 e PixiJS 8, validado por 22 testes automatizados em Playwright
- Quatro jogos legados baseados em DOM refatorados para canvas com PixiJS

**Back-end**
- Microsserviços NestJS e funções AWS Lambda em produção, com DTOs e tratamento de erros padronizados

`React` `TypeScript` `Vite` `PixiJS` `NestJS` `AWS Lambda` `WebSocket` `Playwright`

</details>

## Stack

**Front-end:** ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![PixiJS](https://img.shields.io/badge/PixiJS-8B5CF6?logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logoColor=white) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logoColor=white) ![Radix UI](https://img.shields.io/badge/Radix_UI-161618?logoColor=white)<br>
**Back-end:** ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logoColor=black) ![JWT/RBAC](https://img.shields.io/badge/JWT%2FRBAC-000000?logoColor=white)<br>
**Dados e infra:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?logo=awslambda&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)<br>
**Automação e outros:** ![Flask](https://img.shields.io/badge/Flask-000000?logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-05998B?logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logoColor=white) ![Tauri/Rust](https://img.shields.io/badge/Tauri%2FRust-FFB13C?logoColor=black)<br>
**Ferramentas:** ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logoColor=white)<br>
**IA:** Claude Code · Codex · ChatGPT

## Projetos em destaque

<details>
<summary><b>Kairos</b> — suíte de ferramentas para o mercado digital <i>(código privado)</i></summary>

<br>

Mineração de ofertas com agentes de IA, geração de leads B2B, tracking de campanhas e sinais de trading — a família de produtos abaixo.

`Next.js` `TypeScript` `PostgreSQL` `Python` `Rust` · **Diferencial:** motor multi-agente com revisão humana · [Portfólio](https://carlos-abucci.vercel.app)

</details>

<details>
<summary><b>Kairos Miner</b> — extensão que minera ofertas escaladas na Biblioteca de Anúncios <i>(código privado)</i></summary>

<br>

<img width="820" alt="Dashboard do Kairos Miner" src="assets/projects/kairos-miner-dashboard.png">

Extensão Chrome/Brave (Manifest V3) que varre a Biblioteca de Anúncios da Meta e classifica as ofertas por volume de anúncios, tempo no ar e teste de criativos. Roda local no navegador, com servidor de pixel próprio para atribuir vendas às campanhas.

`TypeScript` `React` `Manifest V3` `TailwindCSS` · **Diferencial:** classificação de ofertas fortes, cedo demais ou velhas direto no navegador, sem backend

</details>

<details>
<summary><b>ProspectFlow</b> — prospecção e CRM com agentes de IA</summary>

<br>

<img width="820" alt="CRM de leads do ProspectFlow" src="assets/projects/prospectflow-crm.png">

Plataforma de prospecção e CRM com automação por agentes de IA, do pipeline ao dashboard.

`React` `TypeScript` `Node.js` · **Diferencial:** arquitetura monorepo com agentes executando tarefas de CRM · [Repo](https://github.com/carlosabucci/ProspectFlow) · [Portfólio](https://carlos-abucci.vercel.app)

<img width="820" alt="Painel de prospecção do ProspectFlow" src="assets/projects/prospectflow-dashboard.png">

</details>

<details>
<summary><b>Kairos Leads</b> — captação de empresas e CRM de prospecção <i>(código privado)</i></summary>

<br>

<img width="820" alt="Painel de prospecção do Kairos Leads" src="assets/projects/kairos-leads-inicio.png">

<img width="820" alt="Pipeline comercial do Kairos Leads" src="assets/projects/kairos-leads-pipeline.png">

Plataforma que descobre empresas por nicho e cidade, mede a presença digital de cada uma e leva o lead pelo funil comercial até o fechamento. Multi-tenant, com autenticação própria (Argon2id, sessões, lockout progressivo) e auditoria.

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `Rust` · **Diferencial:** captação por fonte geográfica somada a um CRM com funil, orçamento, financeiro e comissões no mesmo lugar

</details>

<details>
<summary><b>Cadence</b> — app de saúde e bem-estar <i>(código privado, em equipe)</i></summary>

<br>

App de saúde e bem-estar com integração de smartwatch, construído em monorepo com backend modular.

`TypeScript` `NestJS` `PostgreSQL` `Tauri` · **Diferencial:** backend modular com SSE e cofre de tokens · [Portfólio](https://carlos-abucci.vercel.app)

</details>

<details>
<summary><b>MonitorBoard</b> — plataforma de gestão empresarial</summary>

<br>

<img width="820" alt="Visão geral do MonitorBoard" src="assets/projects/monitorboard-overview.jpg">

App desktop (Tauri + React 19) integrado a uma API REST modular em NestJS com 21 módulos — tarefas, calendário, equipes, projetos, OKRs, relatórios, financeiro, RH, recrutamento e notificações. Segurança de ponta a ponta: JWT (access/refresh), 2FA via TOTP, RBAC, rate limiting, Helmet, CORS por allowlist e logs de auditoria.

`Tauri` `React` `NestJS` `Prisma` `PostgreSQL` `Redis` `Docker` · **Diferencial:** app desktop leve, com a empresa inteira em um só lugar · [App](https://github.com/carlosabucci/MonitorBoard) · [API](https://github.com/carlosabucci/inserth-api)

</details>

<details>
<summary><b>Kairos Trading</b> — motor de sinais e painel de execução <i>(código privado)</i></summary>

<br>

<img width="820" alt="Painel do Kairos Trading com dados sintéticos" src="assets/projects/kairos-trading-inicio.png">

Motor em Rust com um só caminho de código para simulação e ao vivo: o custo entra antes do resultado, cada sinal é medido por R líquido depois de spread, slippage e comissão, e o painel mostra calibração, acerto líquido e leitura estatística honesta do que os números provam. A imagem é do gerador de demonstração (dados sintéticos, lado sorteado), não do mercado.

`Rust` `Python` `FastAPI` `React 19` `Vite` `TailwindCSS` · **Diferencial:** nenhum resultado vale sem custo — e o painel diz explicitamente quando o efeito é indistinguível de zero

</details>

<details>
<summary><b>NeuralTrader</b> — motor de sinais de trading algorítmico <i>(código privado)</i></summary>

<br>

API FastAPI orientada a eventos com execução automática via MetaTrader 5. Motor próprio ("4 camadas + 6 gates + score") combinando regime de mercado, Smart Money Concepts e estrutura de risco, com gestão de risco automatizada (Position Guard) e backtest determinístico com validação out-of-sample.

`Python` `FastAPI` `asyncio` `Pydantic v2` `pandas-ta` `WebSocket`

</details>

<details>
<summary><b>AçõesJá</b> — web app financeiro <i>(código privado)</i></summary>

<br>

Web app financeiro em Next.js App Router com RBAC no middleware (cookies de token, cargo e tier), separando rotas públicas, autenticadas, premium e admin.

`React 19` `TypeScript` `TailwindCSS` `React Query` `Recharts` `Zod` `Radix UI`

</details>

<details>
<summary><b>Plataforma de Inteligência de Mercado</b> — análise de presença digital <i>(código privado)</i></summary>

<br>

Descobre empresas por nicho e cidade e analisa presença digital (site, SSL, SEO, WhatsApp, redes sociais, velocidade), gerando um Score de Oportunidade de 0 a 100. Cache com TTL, coleta incremental, backoff/jitter, circuit breaker, CSRF e security headers.

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `shadcn/ui` `Python`

</details>

## Outros repositórios

| Repo | O que é |
|---|---|
| [process-observer](https://github.com/carlosabucci/process-observer) | Dashboard em tempo real de CPU, memória, disco, rede e processos, com alertas comportamentais. `Python` `psutil` |
| [BoundaryControl](https://github.com/carlosabucci/BoundaryControl) | Plugin Spigot/Paper para controle de áreas restritas (arenas, PvP, eventos). `Java` |
| [Price-Reveal](https://github.com/carlosabucci/Price-Reveal) | Estima o valor técnico de reconstrução de um projeto a partir de qualidade de código, maturidade de infraestrutura e práticas de engenharia. `Python` |
| [Productivity-SystemTray](https://github.com/carlosabucci/Productivity-SystemTray) | App de bandeja do Windows com popup rápido de ferramentas, sem janela nem barra de tarefas. `Tauri` `Rust` `React` `TypeScript` |
| GithubAutomation (código privado) | Automação de fluxos GitHub. `Python` |

## Trabalhando agora

- **Kairos** — expandindo a suíte: engine em Rust, tracking próprio estilo ads manager e mineração de ofertas com agentes de IA.
- **MonitorBoard** — app desktop em Tauri + React 19 sobre a API modular em NestJS.
- **Cadence** — app de saúde e bem-estar em equipe, monorepo com backend modular.
- Desenvolvimento agêntico em projeto real todo dia, com Claude Code e Codex.

## Contato

**Aberto a oportunidades remotas como Desenvolvedor Fullstack Júnior.**

[LinkedIn](https://www.linkedin.com/in/carlosabucci) · [eduardo.abucci@gmail.com](mailto:eduardo.abucci@gmail.com) · [Portfólio](https://carlos-abucci.vercel.app)
