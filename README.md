<div align="center">

<img src="assets/matrify-banner.svg" alt="Matrify — Sistema de Apoio ao Planejamento de Roadmaps de Software baseado na Matriz Bublitz de Carga Estrutural" width="100%" />

<h1>Matrify</h1>

<p>
  <strong>Sistema de apoio ao planejamento de roadmaps de software baseado na Matriz Bublitz de Carga Estrutural</strong>
</p>

<p>
  <a href="https://tcc-matrify.vercel.app"><strong>Acessar Plataforma em Produção (Vercel)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://projectdesignmanagement.com.br/produto/revista120/"><strong>Artigo Base (MundoPM nº 120)</strong></a>
  &nbsp;·&nbsp;
  <a href="LICENSE"><strong>Licença MIT</strong></a>
</p>

<p>
  <a href="#visão-geral">Visão Geral</a> ·
  <a href="#principais-recursos">Recursos</a> ·
  <a href="#matriz-bublitz-de-carga-estrutural">Matriz Bublitz</a> ·
  <a href="#demonstração-visual">Telas do Sistema</a> ·
  <a href="#arquitetura-do-sistema">Arquitetura</a> ·
  <a href="#qualidade-e-segurança">Qualidade e Segurança</a> ·
  <a href="#publicação-científica-e-tcc">TCC e Referência</a>
</p>

</div>

---

> [!NOTE]
> Este repositório público reúne a documentação funcional, arquitetural e a vitrine visual do **Matrify**. O código-fonte completo permanece em repositório privado. A aplicação pode ser acessada em produção em **[tcc-matrify.vercel.app](https://tcc-matrify.vercel.app)**.

---

## Visão Geral

O **Matrify** é uma plataforma web desenvolvida como Trabalho de Conclusão de Curso (TCC) em Ciência da Computação para resolver um problema recorrente na Engenharia de Software: **a definição de cronogramas e roadmaps desconectados da capacidade produtiva real das equipes**.

Em vez de alocar fases inteiras em datas arbitrárias ou depender exclusivamente de estimativas subjetivas em horas, o Matrify aplica na prática a **Matriz Bublitz de Carga Estrutural** — metodologia publicada na *Revista Project Design Management (MundoPM) nº 120, pp. 20–27*. Cada fase do projeto recebe um peso estrutural na escala de Fibonacci modificada (`2, 3, 5, 8, 13, 21`) a partir do cruzamento entre **Tamanho** e **Complexidade**, sendo fatiada de forma determinística ao longo dos períodos do roadmap sem ultrapassar o teto de capacidade da equipe.

---

## Principais Recursos

- **Planejamento determinístico por capacidade:** cada equipe trabalha com faixa operacional por período (*conservadora* e *máxima*); o motor matemático em Python distribui as fases na fila de prioridades e fatia automaticamente aquelas que excedem o saldo disponível do ciclo.
- **Previsibilidade Histórica (*Planejado × Entregue × Pausado*):** painel no Centro de Controle que compara, período a período, os pontos planejados, efetivamente entregues e pausados em relação à capacidade configurada, calculando a aderência histórica.
- **Roadmap Studio de alta densidade:** busca rápida por fase ou projeto, filtros por status, alternância entre modo **Compacto** e **Detalhado**, cabeçalho e coluna lateral fixos no scroll, modal de detalhes por barra e exportação direta do roadmap em **PNG** e **PDF**.
- **Execução acompanhada em tempo real:** iniciar, pausar (inclusive com `0` ponto consumido e registro obrigatório de motivo), retomar com deslocamento por prioridade e concluir fases ou fatias; ajustar a capacidade do período aberto (*downgrade* / *upgrade*); e puxar (*pull*) uma fase futura por decisão gerencial explícita mediante registro auditável.
- **Versionamento, Comparador (*Diff*) e Histórico de Entregas:** cada replanejamento ou ajuste operacional grava uma versão imutável comparável no Gantt, com trilha completa de entregas e eventos por fase.
- **Múltiplas visões + Backlog e Simulador:** visão de **Equipe**, **Projeto** e **Global**, além das telas **Fases e Backlog** (fila unificada do portfólio com KPIs e filtros) e **Simulador de Capacidade** (projeção interativa da Matriz Bublitz conectada às equipes reais).
- **Multi-idioma, temas e produtividade:** suporte completo a **Português (`pt-BR`)**, **Inglês (`en-US`)** e **Espanhol (`es-ES`)**, temas **Claro** e **Escuro** e Command Palette (`Ctrl+K` / `Cmd+K`).
- **Acesso corporativo controlado:** sem auto-cadastro público; o administrador gera convites de uso único com vínculo a múltiplas equipes, ativação guiada e envio opcional por e-mail.

---

## Matriz Bublitz de Carga Estrutural

A matriz cruza duas dimensões simples e auditáveis (**Tamanho** e **Complexidade**) para traduzir características estruturais da fase em pontos discretos:

<div align="center">

| Tamanho \ Complexidade | Baixa | Média | Alta |
| :--- | :---: | :---: | :---: |
| **Pequeno** | **`2` pts** | **`3` pts** | **`8` pts** |
| **Médio** | **`3` pts** | **`5` pts** | **`13` pts** |
| **Grande** | **`5` pts** | **`8` pts** | **`21` pts** |

*Escala discreta por fase:* **`2, 3, 5, 8, 13, 21` pontos**.

</div>

### Invariantes Formais do Motor de Fatiamento (`I1 – I4`)

Todo roadmap gerado ou replanejado pelo motor matemático obedece a quatro propriedades formais:

1. **Conservação da Carga Estrutural ($I_1$):** a soma dos pontos de todas as fatias alocadas e concluídas de uma fase $t$ é estritamente igual ao seu peso estrutural $W(t)$:
   $$\sum_{k} s_{t,k} = W(t)$$
2. **Respeito ao Teto de Capacidade ($I_2$):** em qualquer período $p$, a carga alocada pelo planejador automático nunca excede a capacidade vigente $C_p$ da equipe ($\sum_{t} s_{t,p} \le C_p$), salvo em antecipações manuais explícitas (*pull*) registradas pelo gestor.
3. **Preservação de Precedência e Prioridade ($I_3$):** a ordem de alocação respeita a prioridade global do projeto no portfólio e a sequência interna das fases dentro de cada projeto.
4. **Monotonicidade de Horizonte ($I_4$):** para um mesmo backlog, o número de períodos necessários sob capacidade máxima ($P_{\max}$) nunca supera o horizonte sob capacidade conservadora ($P_{\min}$), isto é, $P_{\max} \le P_{\min}$.

---

## Demonstração Visual

Capturas reais da plataforma:

### 1. Site Institucional e Entrada da Plataforma
![Landing Page do Matrify](assets/01-landing.png)

### 2. Seção Interativa da Matriz Bublitz
![Matriz Bublitz de Carga Estrutural no Matrify](assets/02-matriz-bublitz.png)

### 3. Centro de Controle e Previsibilidade Histórica
![Centro de Controle e Previsibilidade Histórica](assets/03-centro-de-controle-previsibilidade.png)

### 4. Roadmap Studio — Fatiamento por Período (Modo Claro)
![Roadmap Studio — Fatiamento por Período](assets/04-roadmap-studio-claro.png)

### 5. Versões do Planejamento e Histórico de Entregas
![Versões e Histórico de Entregas](assets/05-versoes-e-historico.png)

### 6. Fases e Backlog Unificado do Portfólio
![Fases e Backlog Unificado](assets/06-backlog-portfolio.png)

### 7. Simulador Interativo de Capacidade
![Simulador Interativo de Capacidade](assets/07-simulador-capacidade.png)

---

## Arquitetura do Sistema

O Matrify adota uma arquitetura distribuída em três serviços desacoplados, na qual o motor matemático em Python opera de maneira *stateless* e isolada do banco de dados relacional:

```mermaid
flowchart LR
    subgraph Cliente["Camada de Apresentação (Vercel)"]
        FE["Frontend SPA<br/>React 18 + TypeScript + Vite 7"]
    end

    subgraph Aplicacao["Camada de Aplicação e Domínio (Render)"]
        BE["API Backend<br/>Node.js 24 + Fastify 5 + Prisma 6.12"]
        PY["Motor Matemático<br/>Python 3.13 + FastAPI + Pydantic"]
    end

    subgraph Dados["Camada de Persistência (Supabase)"]
        DB[("PostgreSQL 17<br/>Row-Level Security (RLS)")]
    end

    FE -- "HTTPS / REST (/api)" --> BE
    BE -- "Prisma ORM (Transações Atômicas)" --> DB
    BE -- "Cálculo & Fatiamento (X-API-Key)" --> PY
```

- **Frontend (`React 18 + TypeScript + Vite`):** interface responsiva com TanStack Query, i18n (`pt-BR`, `en-US`, `es-ES`), exportação de roadmaps e controle de sessão.
- **Backend (`Node.js + Fastify + Prisma`):** regras de negócio, RBAC, revisão em quatro olhos, versionamento imutável e transações atômicas no PostgreSQL.
- **Motor Matemático (`Python + FastAPI + Pydantic`):** recebimento do vetor de fases, prioridades, histórico preservado e limites de capacidade para cálculo determinístico de fatiamento.
- **Persistência (`Supabase PostgreSQL 17`):** banco relacional com Row-Level Security (RLS) e migrations versionadas.

---

## Qualidade e Segurança

O projeto conta com suíte automatizada multicamadas e esteira DevSecOps contínua:

- **Backend (`Vitest`):** testes cobrindo invariantes de replanejamento, transações atômicas, recusas de capacidade, RBAC, revisão em quatro olhos e controllers.
- **Motor Python (`pytest` + `ruff`):** validação do algoritmo de fatiamento, invariantes $I_1\text{–}I_4$, validação estrita Pydantic e headers de segurança.
- **Frontend (`node:test` + `Vitest` + `tsc`):** validação de roadmaps, progresso de período, calendário, exportação e componentes React.
- **Ponta a Ponta (`Playwright`):** jornadas completas de geração, aprovação, execução, replanejamento, convites, múltiplas equipes e Content Security Policy (CSP).
- **Segurança Contínua:** varreduras de segredos, SAST, SCA e análise dinâmica (DAST).

---

## Publicação Científica e TCC

Este software materializa a pesquisa desenvolvida no Curso de Bacharelado em **Ciência da Computação** do **Centro Universitário de João Pessoa (UNIPÊ)**, aplicando a metodologia publicada na **Revista Project Design Management (MundoPM)**:

- **Título do TCC:** *Sistema de apoio ao planejamento de roadmaps de software baseado na Matriz Bublitz de Carga Estrutural*
- **Autores do TCC:** Jorge Luis Heringer Bublitz, Nicolas Brito Fernandes da Costa e Erick de Lucena Chianca
- **Orientador:** Prof. Me. Israel da Costa Cunha
- **Metodologia de Referência:** BUBLITZ, Jorge Luis. *Do “eu acho” ao dado: quantificando portfólios com a Matriz Bublitz de Carga Estrutural*. **Revista MundoPM – Project Design Management**, Curitiba, n. 120, p. 20–27, jun./jul. 2026.

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [`LICENSE`](LICENSE) para mais informações.
