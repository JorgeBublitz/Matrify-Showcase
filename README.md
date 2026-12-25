<div align="center">

<img src="assets/matrify-banner.svg" alt="Matrify — Sistema de Apoio ao Planejamento de Roadmaps de Software baseado na Matriz Bublitz de Carga Estrutural" width="100%" />

<h1>Matrify</h1>

<p>
  <strong>Plataforma de planejamento de roadmaps baseada na Matriz Bublitz de Carga Estrutural</strong>
</p>

<p>
  <a href="https://tcc-matrify.vercel.app"><strong>Acessar Plataforma</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@j0rg3_33"><strong>Demonstrações (YouTube)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://projectdesignmanagement.com.br/produto/revista120/"><strong>Artigo Base (MundoPM nº 120)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/JorgeBublitz/Matrify-Showcase/issues/new/choose"><strong>Feedback &amp; Bugs</strong></a>
  &nbsp;·&nbsp;
  <a href="LICENSE"><strong>Licença MIT</strong></a>
</p>

<p>
  <a href="#visão-geral">Visão Geral</a> ·
  <a href="#demonstração-visual">Telas</a> ·
  <a href="#desafios-de-engenharia-resolvidos">Engenharia</a> ·
  <a href="#matriz-bublitz-de-carga-estrutural">Matriz Bublitz</a> ·
  <a href="#arquitetura-do-sistema">Arquitetura</a> ·
  <a href="#publicação-científica-e-tcc">TCC</a>
</p>

</div>

---

> [!NOTE]
> Este repositório público reúne a documentação funcional, visão arquitetural, capturas de tela e canal de feedback do **Matrify**. O código-fonte permanece em repositório privado. A aplicação em produção pode ser acessada em **[tcc-matrify.vercel.app](https://tcc-matrify.vercel.app)**.

---

## Case em 5 frases

1. **Problema:** Roadmaps de software frequentemente ignoram a capacidade produtiva real das equipes, gerando atrasos crônicos e acúmulo invisível de débito estrutural.
2. **Solução:** Desenvolvi como TCC uma plataforma full-stack (React 18 + Fastify + FastAPI + Supabase PostgreSQL) que aplica a **Matriz Bublitz de Carga Estrutural** para fatiar entregas de forma determinística respeitando o teto da squad.
3. **Decisão-chave:** Isolei o motor matemático em Python/FastAPI sem acesso direto ao banco, protegi a persistência com PostgreSQL RLS (`25/25` tabelas) + 11 gates DevSecOps + auto-ban de IP e circuit breaker anti-flood, e expus a API Pública v1 com cota unificada, Upstash Redis e borda Cloudflare — detalhados em [ADR-001](./architecture/ADR-001-allocation-engine.md) e [ADR-002](./architecture/ADR-002-devsecops-pipeline.md).
4. **Prova real de qualidade:** **1.050+ verificações automatizadas** (`857` backend + `99` Python + `92+` frontend + `8` jornadas E2E `Playwright`), metodologia de referência publicada na *Revista MundoPM nº 120* (utilizada como fonte externa) e aplicação em produção (**`v4.0.5`**) em [tcc-matrify.vercel.app](https://tcc-matrify.vercel.app).
5. **Próximo passo natural:** Conectar importação bidirecional com Jira/Linear preservando a calibração histórica de capacidade por período.

---

## Visão Geral

O **Matrify** é uma plataforma web desenvolvida a partir de 15 de abril de 2026 como Trabalho de Conclusão de Curso (TCC) em Ciência da Computação — aprovado com nota máxima — para resolver um problema recorrente na Engenharia de Software: **cronogramas e roadmaps desconectados da capacidade produtiva real das equipes**.

Em vez de alocar fases inteiras em datas arbitrárias ou depender apenas de estimativas subjetivas em horas, o Matrify aplica a **Matriz Bublitz de Carga Estrutural** (publicada na *Revista Project Design Management / MundoPM nº 120, p. 20–27*). Cada fase recebe um peso estrutural na escala de Fibonacci modificada (`2, 3, 5, 8, 13, 21`) a partir do cruzamento entre **Tamanho** e **Complexidade**, sendo fatiada de forma determinística ao longo dos períodos do roadmap sem ultrapassar o teto da equipe.

### Principais Recursos

- **Planejamento determinístico por capacidade livre (v3):** cada equipe define sua faixa inteira por período (`1..500` pts, *conservadora* e *máxima*) e pode calculá-la automaticamente pela **composição da squad** (`Estagiário=3`, `Júnior=5`, `Pleno=8`, `Sênior=12`, `Tech Lead=8` pts/sprint multiplicados pela cadência, sempre com `Math.ceil` para preservar margem de segurança).
- **Modo SRE / Manutenção (`1 pt`) + Regra Prática com Folga (v3):** além da grade clássica `2..21` da Matriz Bublitz, demandas de SRE e manutenção podem usar peso fixo de `1 pt`, com guia rápido de estimativa com folga (*3 dias → 5 pts · 5 dias → 8 pts*).
- **Calibração Histórica Real & Previsibilidade:** cálculo de capacidade baseado nos períodos efetivamente finalizados da equipe, além do painel *Planejado × Entregue × Pausado* no Centro de Controle.
- **Roadmap Studio v4 & Comparador de Versões:** Gantt em largura total com **Modo Resumo** padrão + **Modo Detalhado** com *swimlanes*, selo `HOJE`, barras proporcionais com pontos dentro da pílula, modo **Ver tudo** sem truncamento, barra unificada (**Equipe | Projeto | Global** + **Cronograma | Histórico**), comparador visual entre versões (`v1..vN`), restauração em 1 clique, **exportação executiva em PNG/PDF** e **CSV pronto para Excel/Sheets** (período legível `Q4 2026`, status traduzido em PT/EN/ES, pontos numéricos e proteção anti-injeção de fórmula).
- **Execução acompanhada e registro de pausas:** iniciar, pausar (inclusive com `0` ponto entregue e motivo obrigatório), retomar com deslocamento por prioridade, concluir fatias, ajustar teto do período aberto e antecipar fases (*pull*) sob registro auditável.
- **Multi-idioma 100%, acessibilidade WCAG AA e mobile (`360px`):** suporte integral a **Português (`pt-BR`)**, **Inglês (`en-US`)** e **Espanhol (`es-ES`)** (incluindo busca rápida `Ctrl+K`, páginas públicas e eventos de auditoria), temas Claro e Escuro em conformidade WCAG AA, alvos de toque `≥44px`, `/status` sincronizado em tempo real com `/health` e convites de uso único com reenvio/rotação de link.
- **Plano Free aberto, Workspace Isolado & OAuth2 (v4):** auto-cadastro em [`/cadastro`](https://tcc-matrify.vercel.app/cadastro) protegido por **Cloudflare Turnstile**, bloqueio de e-mails descartáveis + validação **DNS MX** ou login via **GitHub / Google OAuth2**, com workspace isolado (`15` gerações/mês sem débito em erro ou cache, `30` modificações/mês, até `2` equipes, `15` fases por chamada e até `5` chaves ativas) separado das equipes corporativas (`ENTERPRISE`).
- **API Pública v1, Try It Interativo & Borda Cloudflare (v4):** endpoint `POST /api/v1/public/roadmaps/plan` via `X-API-Key` ou `Bearer` (chaves `mtf_live_...` em hash SHA-256), cota mensal unificada entre site e API, rate limit distribuído em **Upstash Redis** (`10 req/min`), Worker de borda (**Cloudflare Workers**) e documentação interativa com *syntax highlight* e *Try It* ao vivo em [`/docs`](https://tcc-matrify.vercel.app/docs).
- **Segurança OWASP API, 2FA & Conformidade LGPD (v4):** **2FA (TOTP)** com códigos de recuperação, gestão de **sessões ativas**, exportação completa de dados pessoais (`JSON`/`CSV`), exclusão self-service de conta, **circuit breaker global** contra cadastro em massa (`MAX_FREE_SIGNUPS_PER_HOUR=30`), **auto-ban automático de IP abusivo** (15 min após infrações repetidas de `429` ou força bruta `401`) e hardening anti-DoS/Slowloris (`bodyLimit: 256 KB`, timeouts de 30s).

---

## Demonstração Visual

<p align="center">
  <img src="assets/demo.gif" alt="Walkthrough do Matrify — Matriz Bublitz, Centro de Controle e Roadmap Studio" width="90%" />
</p>

Capturas reais da plataforma em operação:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/01-landing.png" alt="Landing Page do Matrify" />
      <br />
      <strong>1. Site Institucional e Proposta de Valor</strong>
      <br />
      <sub>Apresentação da plataforma e simulação visual de limite por período.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/02-matriz-bublitz.png" alt="Seção interativa da Matriz Bublitz" />
      <br />
      <strong>2. Matriz Bublitz Interativa</strong>
      <br />
      <sub>Cruzamento Tamanho × Complexidade na escala 2 a 21 pontos.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/03-centro-de-controle-previsibilidade.png" alt="Centro de Controle e Previsibilidade Histórica" />
      <br />
      <strong>3. Centro de Controle e Previsibilidade</strong>
      <br />
      <sub>Comparativo Planejado × Entregue × Pausado por período e aderência.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/04-roadmap-studio-claro.png" alt="Roadmap Studio em Modo Claro" />
      <br />
      <strong>4. Roadmap Studio (Fatiamento)</strong>
      <br />
      <sub>Distribuição automática de fatias entre períodos respeitando o teto.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/05-versoes-e-historico.png" alt="Versões e Histórico de Entregas" />
      <br />
      <strong>5. Versões e Histórico de Entregas</strong>
      <br />
      <sub>Trilha auditável de alterações, pausas e entregas por versão do plano.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/07-simulador-capacidade.png" alt="Simulador Interativo de Capacidade" />
      <br />
      <strong>6. Simulador de Capacidade</strong>
      <br />
      <sub>Projeção interativa conectada à carga real das equipes.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/08-cadastro-plano-free.png" alt="Cadastro Público e Plano Free" />
      <br />
      <strong>7. Cadastro Público &amp; Plano Free (v3.2)</strong>
      <br />
      <sub>Auto-cadastro com Turnstile, GitHub OAuth2 e aceite LGPD.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/09-api-publica-chaves.png" alt="Painel de API Keys e Cota Unificada" />
      <br />
      <strong>8. API Pública &amp; Chaves de Acesso (v3.2)</strong>
      <br />
      <sub>Geração de chaves SHA-256, cota unificada e snippets prontos.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="assets/10-documentacao-api.png" alt="Documentação Interativa da API Pública" width="75%" />
      <br />
      <strong>9. Documentação Interativa da API v1 (`/docs`)</strong>
      <br />
      <sub>Endpoints copiáveis, badges HTTP, tabela de parâmetros e exemplos cURL/Node/Python.</sub>
    </td>
  </tr>
</table>

---

## Desafios de Engenharia Resolvidos

| Desafio | Solução Aplicada | Resultado |
| :--- | :--- | :--- |
| **Separação entre projeção pura e operação ao vivo** | O motor em Python é *stateless* e gera apenas a projeção inicial determinística; após aprovação em 4 olhos, todo replanejamento operacional roda no backend dentro de transações ACID. | Elimina condições de corrida distribuídas e garante versões imutáveis a cada mudança. |
| **Integridade de carga e concorrência no banco** | Bloqueios transacionais (`SELECT ... FOR UPDATE`), `409 Conflict` determinístico para estados obsoletos e gerações simultâneas, `16/16` restrições `CHECK` validadas (`0` `NOT VALID`) e `9` índices parciais no PostgreSQL 17. | Garante conservação de pontos, zero registros inválidos e no máximo uma timeline ativa por equipe no nível do SGBD. |
| **Segurança de sessão e isolamento multi-equipe** | Autenticação exclusivamente via cookies `httpOnly` (`Path=/api/auth`), `Cache-Control: no-store`, autorização (RBAC) vinculada ao recurso da URL e *Row-Level Security* (RLS) em `25/25` tabelas no PostgreSQL 17. | Zero tokens expostos no navegador e isolamento estrito entre equipes e perfis. |

---

## Matriz Bublitz de Carga Estrutural

A matriz cruza **Tamanho** e **Complexidade** para traduzir características da fase em pesos estruturais discretos:

<div align="center">

| Tamanho \ Complexidade | Baixa | Média | Alta |
| :--- | :---: | :---: | :---: |
| **Pequeno** | **`2` pts** | **`3` pts** | **`8` pts** |
| **Médio** | **`3` pts** | **`5` pts** | **`13` pts** |
| **Grande** | **`5` pts** | **`8` pts** | **`21` pts** |

*Escala discreta por fase:* **`2, 3, 5, 8, 13, 21` pontos** *(+ **`1 pt`** opcional para SRE / Manutenção na v3; capacidade por equipe livre de **`1` a `500` pts/período**)*.

</div>

### Invariantes Formais do Motor (`I1 – I4`)

1. **Conservação da Carga Estrutural ($I_1$):** a soma dos pontos de todas as fatias alocadas e concluídas de uma fase $t$ é estritamente igual ao seu peso estrutural $W(t)$ ($\sum_k s_{t,k} = W(t)$).
2. **Respeito ao Teto de Capacidade ($I_2$):** em qualquer período $p$, a carga alocada pelo planejador automático nunca excede a capacidade vigente $C_p$ ($\sum_t s_{t,p} \le C_p$), salvo em antecipações manuais explícitas (*pull*) registradas pelo gestor.
3. **Preservação de Precedência e Prioridade ($I_3$):** a ordenação respeita a prioridade global do projeto no portfólio e a sequência interna das fases dentro de cada projeto.
4. **Monotonicidade de Horizonte ($I_4$):** para um mesmo backlog, o número de períodos necessários sob capacidade máxima ($P_{\max}$) nunca supera o horizonte sob capacidade conservadora ($P_{\min}$), isto é, $P_{\max} \le P_{\min}$.

---

## Arquitetura do Sistema

O Matrify adota uma arquitetura distribuída em três serviços desacoplados:

```mermaid
flowchart LR
    subgraph Borda["Borda e Anti-Bot (Cloudflare)"]
        CF["Cloudflare Worker<br/>Edge Gateway + Turnstile"]
    end

    subgraph Cliente["Camada de Apresentação (Vercel)"]
        FE["Frontend SPA<br/>React 18 + TypeScript + Vite 7"]
    end

    subgraph Aplicacao["Camada de Aplicação e Domínio (Render)"]
        BE["API Backend<br/>Node.js 24 + Fastify 5 + Prisma 6.12"]
        PY["Motor Matemático<br/>Python 3.13 + FastAPI + Pydantic"]
    end

    subgraph Dados["Persistência & Rate Limit"]
        DB[("PostgreSQL 17 (Supabase)<br/>Row-Level Security (RLS)")]
        RD[("Upstash Redis<br/>Rate Limit Distribuído")]
    end

    CF --> FE
    FE -- "HTTPS / REST (/api)" --> BE
    BE -- "Prisma ORM (Transações Atômicas)" --> DB
    BE -- "Sliding Window" --> RD
    BE -- "Cálculo & Fatiamento (X-API-Key)" --> PY
```

- **Frontend (`React 18 + TypeScript + Vite`):** SPA com TanStack Query, i18n (`pt-BR`, `en-US`, `es-ES`) e exportação de roadmaps.
- **Backend (`Node.js + Fastify + Prisma`):** regras de negócio, RBAC, revisão em quatro olhos, versionamento imutável e transações ACID.
- **Motor Matemático (`Python + FastAPI + Pydantic`):** cálculo determinístico de fatiamento isolado do banco de dados.
- **Persistência (`Supabase PostgreSQL 17`):** banco relacional com Row-Level Security (RLS) e migrations versionadas.

---

## Qualidade e Segurança

- **1.050+ verificações automatizadas em 4 camadas:** suítes unitárias e de integração no Backend (`Vitest` — **857 testes**), invariantes matemáticos no Motor Python (`pytest` + `ruff` — **99 testes**), validação de componentes e regras no Frontend (`node:test` + `Vitest` + `tsc` — **92+ testes**) e **8 jornadas** ponta a ponta com `Playwright`.
- **Hardening contínuo (OWASP API Top 10 + PostgreSQL 17):** cookies `httpOnly` com `Path=/api/auth`, `Cache-Control: no-store`, rotação de refresh token com detecção de reuso, **2FA (TOTP)** e gestão de sessões ativas, `25/25` tabelas com RLS, `16/16` constraints `CHECK` validadas, **Turnstile anti-bot**, bloqueio de e-mails descartáveis + **DNS MX**, rate limit distribuído em **Upstash Redis**, **circuit breaker global** anti-flood de cadastros, **auto-ban automático de IP abusivo** (15 min), hardening anti-DoS/Slowloris (`bodyLimit: 256 KB`, timeouts de 30s), CSP estrita, varredura de segredos, SAST, SCA e análise dinâmica (DAST).

---

## Publicação Científica e TCC

Software desenvolvido como Trabalho de Conclusão de Curso (TCC) em **Ciência da Computação** no **Centro Universitário de João Pessoa (UNIPÊ)**, aplicando a metodologia publicada na **Revista Project Design Management (MundoPM)**:

- **Título do TCC:** *Sistema de apoio ao planejamento de roadmaps de software baseado na Matriz Bublitz de Carga Estrutural*
- **Autores do TCC:** Jorge Luis Heringer Bublitz, Nicolas Brito Fernandes da Costa e Erick de Lucena Chianca
- **Orientador:** Prof. Israel da Costa Cunha
- **Metodologia de Referência:** *Matriz Bublitz de Carga Estrutural* — *Do “eu acho” ao dado: quantificando portfólios com a Matriz Bublitz de Carga Estrutural*. **Revista MundoPM – Project Design Management**, Curitiba, n. 120, p. 20–27, jun./jul. 2026. O Matrify utiliza essa metodologia como fonte externa; Jorge Luis Heringer Bublitz é coautor do TCC e autor do Matrify, não autor da Matriz.

---

## Feedback e Contato

Encontrou algum comportamento inesperado ou tem alguma sugestão de melhoria para o Matrify?
Abra uma issue na aba **[Issues](https://github.com/JorgeBublitz/Matrify-Showcase/issues/new/choose)** ou acesse **[tcc-matrify.vercel.app](https://tcc-matrify.vercel.app)**.

Distribuído sob a licença **MIT** ([`LICENSE`](LICENSE)).

---

## Evidências Arquiteturais (ADRs)

Como o repositório principal do Matrify é privado (TCC), as decisões arquiteturais centrais estão documentadas abaixo para avaliação técnica:

- [ADR-001: Motor Determinístico de Alocação de Recursos](./architecture/ADR-001-allocation-engine.md)
- [ADR-002: Pipeline CI/CD DevSecOps (11 Gates Automatizados)](./architecture/ADR-002-devsecops-pipeline.md)

> *Walkthrough ao vivo do código-fonte, suíte de 1.050+ verificações e histórico de CI disponível em entrevistas técnicas.*
