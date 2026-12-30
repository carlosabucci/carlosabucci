# Carlos Abucci

**Desenvolvedor Full Stack · React, TypeScript, Node.js/NestJS · AWS, Docker e testes E2E**
Londrina, PR · remoto · [Portfólio](https://carlos-abucci.vercel.app) · [LinkedIn](https://www.linkedin.com/in/carlosabucci)

Desenvolvedor full stack com experiência em produção e produtos próprios. Na **Jungle Gaming**, trabalhei de ponta a ponta numa plataforma multi-marca de jogos: arquitetura do front-end do zero, monorepo em micro-frontends, jogos em PixiJS e microsserviços NestJS com AWS Lambda. Fora do trabalho, construo os produtos da **Inserth** — MonitorBoard, Cadence e a suíte Kairos — do design no Figma à infra com Docker e Caddy, passando por autenticação, testes e observabilidade.

Curso Engenharia de Software na UniFil e estou aberto a oportunidades de **desenvolvimento e TI** — full stack, front-end, back-end, analista de sistemas, QA/automação e infraestrutura — remotas ou em Londrina.

---

## Experiência

### Jungle Gaming — Desenvolvedor Full Stack
*jul. 2026 – dez. 2026 · remoto · plataforma multi-marca de jogos em produção*

**Front-end e plataforma**
- Boilerplate e arquitetura do zero, tanto da plataforma quanto dos jogos
- Monorepo reestruturado em **8 micro-frontends com Module Federation**
- Migração do back office e de 3 pacotes compartilhados (autenticação, UI e verificação de identidade) de Next.js para **Vite + TanStack Router**, aposentando o app legado
- Interface em **14 idiomas**, com temas por marca, busca e navegação
- UI kit e componentes compartilhados, interfaces responsivas de 320 px a tablet, com acessibilidade
- Atualizações em tempo real via **WebSocket** e integração com serviços de terceiros, incluindo pagamentos com criptomoedas
- Ambiente de desenvolvimento com mocks (**MSW**), rodando o front-end sem depender do back-end

**Jogos**
- Boilerplate próprio para criação de novos jogos e motor de slot em **PixiJS 8**
- Porte de um jogo completo para React 19 + PixiJS 8, validado por **22 testes automatizados em Playwright**
- Quatro jogos legados baseados em DOM refatorados para canvas com PixiJS

**Back-end e qualidade**
- Microsserviços **NestJS** e funções **AWS Lambda** em produção, com DTOs e tratamento de erros padronizados
- Testes unitários e E2E, code review e planejamento/estimativa de desenvolvimento

`React` `TypeScript` `Vite` `TanStack` `PixiJS` `NestJS` `AWS Lambda` `WebSocket` `Playwright` `Jest`

### Inserth — produtos próprios
*2025 – presente · MonitorBoard, Cadence e suíte Kairos*

- **MonitorBoard**: plataforma de gestão empresarial em app desktop Tauri + React 19, com API NestJS modular (21 módulos, 118 rotas), Prisma/PostgreSQL/Redis, JWT com refresh, 2FA TOTP, RBAC, rate limiting, Helmet, CORS por allowlist e logs de auditoria. UI kit e pacote de acessibilidade próprios, mockups no Figma com paridade de design e estados vazio/carregando/erro/sem permissão. Arquitetura atual migrando o backend para **Rust + axum + sqlx** no padrão do Cadence: domínio isolado com portas e adapters, SSE, HTTPS sempre e testes de contrato.
- **Cadence** *(em equipe)*: app de saúde e bem-estar com integração de smartwatch, monorepo TypeScript, backend modular NestJS/PostgreSQL/Tauri, SSE e cofre de tokens.
- **Kairos**: suíte de ferramentas para o mercado digital — mineração de ofertas, prospecção de leads, tracking de campanhas e sinais de trading, com extensão Chrome MV3, Next.js/Prisma/PostgreSQL, autenticação Argon2id com sessões e lockout, Python/FastAPI e motor em Rust.

### Freelance — desenvolvimento full stack
*2025 – presente · Londrina/remoto*

Sites e sistemas para pequenos negócios, do levantamento de requisitos ao deploy, e automações em Python para prospecção e follow-up.

---

## Stack

**Front-end**
React · TypeScript · JavaScript · Next.js · Vite · TanStack Router/Query · TailwindCSS · Radix UI · shadcn/ui · PixiJS · arquitetura de front-end · micro-frontends · Module Federation · monorepo · UI kit / design system · acessibilidade · responsividade · MSW

**Back-end**
Node.js · NestJS · Python · FastAPI · Flask · APIs REST · Swagger/OpenAPI · Zod · WebSocket · SSE · JWT/RBAC · 2FA TOTP · Argon2id · rate limiting · audit logs

**Dados e infraestrutura**
PostgreSQL · Prisma · Redis · SQL · AWS Lambda · Docker · Docker Compose · Caddy · Ministack · CI/CD · GitHub Actions · Tauri · Rust

**Testes e qualidade**
Testes unitários · testes E2E nível 1 e 2 · Playwright · Jest · pytest · testes de contrato · code review

**Design e ferramentas**
Figma · design de interfaces · Git/GitHub · Postman · FFmpeg · desenvolvimento agêntico com Claude Code e Codex

---

## Projetos em destaque

**[MonitorBoard](https://github.com/carlosabucci/MonitorBoard)** — plataforma de gestão empresarial em app desktop (Tauri + React 19), com tarefas, calendário, equipes, projetos, OKRs, financeiro, RH e notificações. API modular em NestJS no mesmo repositório, segurança de ponta a ponta e backend em migração para Rust + axum.

`Tauri` `React 19` `NestJS` `Prisma` `PostgreSQL` `Redis` `Docker`

<details>
<summary>Ver screenshot</summary>
<br>
<img width="820" alt="MonitorBoard" src="assets/projects/monitorboard-overview.jpg">
</details>

**[Kairos Miner](https://github.com/carlosabucci/kairos-miner)** — extensão Chrome/Brave (Manifest V3) que varre a Biblioteca de Anúncios da Meta e classifica ofertas por volume de anúncios, tempo no ar e teste de criativos, direto no navegador e sem backend.

`TypeScript` `React` `Manifest V3` `TailwindCSS`

<details>
<summary>Ver screenshot</summary>
<br>
<img width="820" alt="Dashboard do Kairos Miner" src="assets/projects/kairos-miner-dashboard.png">
</details>

**[Kairos Leads](https://github.com/carlosabucci/kairos-leads)** — prospecção e CRM que descobre empresas por nicho e cidade, mede a presença digital de cada uma e leva o lead pelo funil comercial até o fechamento. Multi-tenant, com autenticação própria (Argon2id, sessões, lockout progressivo) e auditoria.

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `Python`

<details>
<summary>Ver screenshot</summary>
<br>
<img width="820" alt="Painel de prospecção do Kairos Leads" src="assets/projects/kairos-leads-inicio.png">
</details>

**[Kairos Trading](https://github.com/carlosabucci/kairos-trading)** — sinais e backtest com motor em Rust: um só caminho de código para simulação e ao vivo, custo antes do resultado, cada sinal medido por R líquido e leitura estatística honesta dos números.

`Rust` `Python` `FastAPI` `React 19` `Vite`

<details>
<summary>Ver screenshot</summary>
<br>
<img width="820" alt="Painel do Kairos Trading" src="assets/projects/kairos-trading-inicio.png">
</details>

**[ProspectFlow](https://github.com/carlosabucci/ProspectFlow)** — workspace de prospecção e CRM com automação por agentes de IA, do pipeline ao dashboard.

`React` `TypeScript` `Node.js` `Python`

<details>
<summary>Ver screenshot</summary>
<br>
<img width="820" alt="CRM de leads do ProspectFlow" src="assets/projects/prospectflow-crm.png">
</details>

**Cadence** *(em equipe)* — app de saúde e bem-estar com integração de smartwatch, construído em monorepo com backend modular, SSE e cofre de tokens. É a referência de arquitetura que aplico no MonitorBoard.

`TypeScript` `NestJS` `PostgreSQL` `Tauri` · [Portfólio](https://carlos-abucci.vercel.app)

### Outros projetos

| Projeto | O que é |
|---|---|
| [Process-Detector](https://github.com/carlosabucci/Process-Detector) | Observabilidade local em tempo real: CPU, memória, disco, rede, processos e alertas. `Python` `psutil` |
| [Price-Reveal](https://github.com/carlosabucci/Price-Reveal) | Estima o custo técnico de reconstruir um projeto a partir de qualidade de código, infraestrutura e práticas de engenharia. `Python` |
| [NeuralTrader](https://github.com/carlosabucci/Trader) | Análise de mercado com indicadores e sinais, backend FastAPI + WebSocket para cripto e forex. `Python` `FastAPI` |
| AçõesJá | Web app financeiro em Next.js App Router com RBAC no middleware, separando rotas públicas, autenticadas, premium e admin. `React 19` `TypeScript` `Radix UI` |
| [BoundaryControl](https://github.com/carlosabucci/BoundaryControl) | Plugin Spigot/Paper para controle de áreas restritas em servidores Minecraft. `Java` |

---

## Formação

- **UniFil** — Engenharia de Software, fev. 2026 – dez. 2030 *(em andamento)*
- **Ensino médio** concluído em dez. 2025
- **CEBRAC** — curso técnico de manutenção de computadores e celulares, 2021–2022

## Idiomas

Português nativo · Inglês intermediário · Espanhol básico

## Trabalhando agora

- **MonitorBoard** — migração do backend para Rust + axum no padrão do Cadence, com testes de contrato
- **Kairos** — expandindo a suíte: engine em Rust, tracking próprio e mineração de ofertas com agentes de IA
- **Cadence** — app de saúde e bem-estar em equipe, monorepo com backend modular

---

## Contato

**Aberto a oportunidades de desenvolvimento e TI, remotas ou em Londrina/PR.**

[Portfólio](https://carlos-abucci.vercel.app) · [LinkedIn](https://www.linkedin.com/in/carlosabucci) · [eduardo.abucci@gmail.com](mailto:eduardo.abucci@gmail.com)
