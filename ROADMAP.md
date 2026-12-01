# Roadmap — VittaBalance (backend)

## 1. Contexto e premissas

O frontend já existe e funciona com mocks: TanStack Start/Router/Query, React, TypeScript, Tailwind, shadcn/ui, Recharts e Vitest. As telas de login, cadastro, dashboard, extrato, categorias e fontes já expressam o comportamento desejado, e `src/lib/lancamento.ts` já representa valores em **centavos**.

O backend já está **estruturado** com base em **DDD + Clean Architecture**, mas ainda sem implementação de negócio completa: existe o esqueleto de diretórios (`cmd/api` e `internal/{domain,application,http,infrastructure}`) e os artefatos base precisam ser preenchidos. Este roadmap preserva esse esqueleto (ver §7) e prioriza um **monólito modular em Go**, integração em **fatias verticais** com o frontend e operação local via Docker Compose. A implantação em nuvem fica para depois do MVP, mas o **aprendizado AWS começa em paralelo, em laboratórios isolados**, sem bloquear o desenvolvimento local (ver §5 e §8).

**Objetivos de aprendizado declarados:** consolidar conceitos e práticas de mercado em AWS (curso AWS Cloud Practitioner Essentials, atualmente no módulo 3) e estender o estudo ao frontend (S3 como hipótese de hospedagem estática), sem transformar estudo em pré-requisito do MVP. O frontend atual foi **inteiramente gerado por IA** e ainda não foi lido linha a linha; **ler, explicar e se apropriar desse código faz parte do objetivo do projeto** (ver §3.1), não é tarefa opcional.

**Data de referência:** 30/11/2026.

### 1.1 Disponibilidade e ritmo sustentável

A disponibilidade real do usuário é baixa no início e cresce depois. O roadmap deve caber nessa capacidade, não o contrário. Este é um projeto pessoal e de aprendizado: **prazo é previsão revisável, não meta de sucesso**.

**Regra de carga (inequívoca)**

- **Um sprint pode durar várias semanas.** A lista **Must** é o conjunto de itens para **fechar o sprint**, **não** uma meta semanal.
- Em cada semana, escolher **uma única fatia Must pequena, vertical e com teste/aceite**; só então avançar para a próxima. Vertical significa que a fatia atravessa o necessário (ex.: uma rota + seu teste), não que se abre um monte de frentes ao mesmo tempo.
- **Fechar o sprint só quando o Must estiver completo**, sem compensar tempo perdido com maratonas nem puxando trabalho adiante.
- Planejar **~20 h como teto**, **não como quota obrigatória**. Com menos energia/disponibilidade na semana, **reduzir o plano** — não empurrar a fatia para caber.

**Janelas de disponibilidade**

| Janela | Período | Capacidade | Postura |
| --- | --- | --- | --- |
| Preparação | 30/11–13/12/2026 | **≤ 4 h/semana**, no máximo **8 h no total** | Preparar terreno; **não** exigir a fundação completa |
| Ritmo principal | a partir de 13/12/2026 | ~**25 h/semana** | Planejar só ~20 h e guardar ~5 h de margem |

**Período de preparação (30/11–13/12, ≤ 8 h no total).** Não é uma sprint de fundação; é preparação. Decomposição recomendada (ajustável):

- ~2 h — decisões de domínio (§2): fechar fonte vs. categoria, datas, centavos, exclusão, allowlist.
- ~2 h — ler e anotar **um** fluxo do frontend ponta a ponta até o mock (§3.1).
- ~2 h — experimento pequeno em Go: um programa curto + um teste (familiaridade, não fundação).
- ~1 h — ambiente/ferramentas: checar instalações (Go, Docker, Postgres, sqlc, Goose; acesso AWS sandbox só para verificar), sem montar stack.
- ~1 h — planejar a primeira semana pós-13/12 (qual Must da Sprint 1 será atacado primeiro).

Adiar explicitamente para depois de 13/12: **Docker Compose funcional, API, PostgreSQL, Goose, sqlc, CI e OpenAPI**; na AWS, apenas **checar instalação/acesso**, nada de labs hands-on.

**Ritmo semanal a partir de 13/12 (~25 h disponíveis).** Planejar **~20 h** e reservar **~5 h de margem** — a margem absorve imprevistos e evita maratonas. Exemplo (ajustável):

| Bloco | Horas/semana | Uso |
| --- | --- | --- |
| Estudo just-in-time | ~4 h | Só o necessário para a tarefa da semana |
| Implementação | ~11 h | Fatias verticais do Must |
| Teste/revisão/documentação | ~5 h | Aceite, testes, notas |
| Margem | ~5 h | Imprevistos, atrasos, descanso |

O tempo inclui estudo, implementação, depuração e teste — não é só teclado.

**Prioridades e carryover.**

- Cada sprint separa **Must** (um pequeno objetivo de aprendizagem + entrega vertical testada), **Should** (só com capacidade restante) e **Stretch** (opcional).
- No fim da semana, **recarregar/reestimar apenas o Must incompleto**; Should/Stretch não cumpridos são adiados ou removidos. **Nunca** fazer maratona para recuperar atraso.
- Estudo é checklist de apoio, não pré-requisito de domínio: marque o essencial para a tarefa e trate comparações/experimentos como opcionais.
- **Estudo marca-se quando é aplicado.** Nem todo checkbox de estudo precisa ser cumprido no mesmo sprint ou na mesma semana: os checklists são um mapa de referência, não uma prova a zerar. Opções/comparações continuam **opcionais**.
- Segurança essencial (hash, sessão, allowlist, ownership) **não** é rebaixada nem vira Stretch.

**Prazos não definem sucesso.** As datas das sprints são estimativas para orientar o ritmo; conclusão depende da capacidade real e pode escorregar sem que o projeto tenha falhado.

### Requisitos do PDF (obrigatórios)

| Código | Requisito |
| --- | --- |
| RF001 | Cadastro tradicional e login com Google. **Parte de administrador adiada/não aplicável ao MVP:** o sistema é privado e de uso pessoal, portanto o MVP não terá painel admin, papel `admin` nem endpoints administrativos (ver §2.5) |
| RF002 | Sessão rápida ou persistente (“manter conectado”) e logout |
| RF003 | Receitas com título, valor, fonte, data recebida e competência |
| RF004 | Despesas com categoria, fonte, data e competência |
| RF005 | Edição e exclusão de lançamentos |
| RF006 | Gestão de fontes e categorias com inativação e cor |
| RF007 | Filtros combinados e totais sobre o recorte filtrado |
| RF008 | Dashboard por caixa (data de ocorrência) e por competência |

Tudo além disso é **decisão de projeto** ou **opcional**, e está marcado como tal ao longo do documento.

### Stack alvo (explícita)

- **Linguagem/runtime:** Go (versão estável atual no início da Sprint 1).
- **HTTP:** `net/http` + `chi` (router leve; sem framework pesado).
- **Banco:** PostgreSQL.
- **Driver/acesso:** `pgx` (pool `pgxpool`) + **sqlc** para queries tipadas.
- **Migrations:** **Goose**.
- **Contrato:** OpenAPI 3, escrito antes do consumo pelo frontend.
- **Local:** Docker Compose com API + PostgreSQL.
- **Arquitetura:** monólito modular em **DDD + Clean Architecture** (esqueleto já existente no repo), com regras de dependência pragmáticas (ver §7); sem camadas artificiais.
- **Frontend:** o existente, integrado progressivamente por fatias verticais.

## 2. Decisões de domínio a fechar antes das migrations

Estas decisões devem ser registradas no período de preparação (§1.1), antes de congelar o schema. Quando houver recomendação pragmática, ela está indicada; a decisão final precisa ser confirmada com o produto.

### 2.1 Fonte vs. categoria

O PDF usa **fonte** para receitas e despesas e **categoria** para despesas. São conceitos distintos:

- **Fonte** (`sources`): origem/destino do dinheiro (ex.: salário, conta corrente, cartão). Usada por receitas e despesas.
- **Categoria** (`categories`): classificação da despesa (ex.: moradia, alimentação).

**Recomendação:** duas tabelas separadas, ambas com `user_id`, `name`, `color`, `active`. Receita referencia `source_id`; despesa referencia `source_id` e `category_id`. Evita um único campo “classificação” com tipos misturados e atende RF003, RF004 e RF006 sem gambiarra.

**A confirmar:** se “fonte” de despesa é realmente a conta/cartão de pagamento ou se o PDF a trata como sinônimo de categoria em algum fluxo. Fechar isso antes da migration de `entries`.

### 2.2 Data de ocorrência e competência

- `occurred_on` (**DATE**): data em que o dinheiro efetivamente entrou/saiu. Base do **regime de caixa**.
- `competence` (**DATE**): primeiro dia do mês de competência (`YYYY-MM-01`), com `CHECK (EXTRACT(DAY FROM competence) = 1)`. Base do **regime de competência**.
- Não converter datas para timestamp nem depender de fuso do servidor. `DATE` puro evita deslocamento de dia. “Hoje” e agrupamentos de apresentação usam o fuso definido pelo produto (provável `America/Sao_Paulo`), aplicado explicitamente na camada de consulta/apresentação.

**Recomendação:** manter os dois campos separados desde o início. Não derivar um do outro em tempo de escrita.

### 2.3 Formato de valor monetário

**Decisão recomendada:** `BIGINT` em **centavos**, fim-a-fim.

- Backend: `int64`; JSON como inteiro (`amount_cents`).
- Banco: `BIGINT NOT NULL CHECK (amount_cents > 0)`.
- Frontend: já usa centavos em `src/lib/lancamento.ts`.
- **Nunca** `float`/`float64`/`double` em nenhuma camada.
- Formatação para “R$ 1.234,56” é responsabilidade de apresentação.

**Alternativa tecnicamente justificada:** `NUMERIC(14,2)` se surgir necessidade real de frações de centavo ou cálculos decimais no banco. Mesmo assim, o transporte pode continuar em centavos. Não adotar as duas representações ao mesmo tempo.

### 2.4 Exclusão

- **Lançamentos:** exclusão lógica (`deleted_at`) para preservar histórico e permitir auditoria simples. Toda leitura e agregação ignora `deleted_at IS NOT NULL`.
- **Fontes/categorias:** inativação (`active = false`), nunca exclusão física se já referenciadas. Histórico continua legível; itens inativos não aparecem em novos lançamentos (RF006).
- Exclusão física de lançamento só se o produto exigir “apagar de vez”; nesse caso, documentar e testar.

### 2.5 Administrador (adiado — não aplicável ao MVP)

O PDF menciona “administrador criado apenas por administrador”, mas o produto é um **sistema privado, de uso pessoal**. Não há multiusuário nem gestão de terceiros no MVP, então **não haverá painel administrativo, papel `role = admin` nem endpoints administrativos** nesta fase.

**Decisão para o MVP:**

- Sem tabela/papel de admin e sem endpoints `/admin/*`. O requisito de criação de admin é tratado como **adiado/não aplicável**, não como entregue.
- O acesso é fechado a uma **conta pessoal**, sem cadastro público irrestrito. Onboarding restrito por **allowlist de e-mails** (configurada via variável de ambiente/seed), que cobre tanto cadastro tradicional quanto login com Google: qualquer e-mail fora da lista é recusado, e o Google só autentica identidades já allowlisted.
- Provisionamento inicial da conta pessoal por seed/CLI documentado (idempotente), sem endpoint público de criação de conta ou de concessão de acesso.
- Nenhuma tela ou fluxo de gestão de contas na interface.

**Se o produto mudar:** caso surja necessidade real de multiusuário/gestão de terceiros, **reabrir o RF001** e avaliar, conforme o escopo concreto, a introdução de autorização/papéis, painel e endpoints administrativos. Nada disso entra preventivamente no MVP.

### 2.6 Filtros e totais

- Filtros combináveis: tipo, texto, fonte, categoria, intervalo de `occurred_on`/`competence`, status.
- **Totais sempre sobre o recorte completo**, não apenas sobre a página retornada. Isso exige uma consulta de agregação separada (ou window functions) com o mesmo `WHERE` da listagem.
- Extrair o predicado de filtro em um único lugar (query/DAO) para listagem e agregação não divergirem.
- Modos **caixa** e **competência** compartilham filtros, mas mudam a coluna de data usada em período e agrupamento.

### 2.7 Contrato e erros

- OpenAPI define recursos, filtros, paginação, ordenação e erros.
- Formato de erro estável: `{ "error": { "code": "...", "message": "..." } }`, sem vazar detalhes internos.
- Paginação por `limit`/`offset` (simples) ou cursor se o volume justificar; começar simples.

## 3. Visão geral das sprints

As datas semanais originais foram **removidas dos cabeçalhos**: são **previsões revisáveis**, não promessas. O que importa é a ordem e as dependências. O início técnico é **após 13/12/2026**. As faixas abaixo são **aproximadas e revisáveis** (§1.1): o período real de cada etapa é **medido após 1–2 ciclos reais** de trabalho, e **cada semana fecha apenas uma fatia Must**. Etapas complexas (autenticação, dados financeiros/agregações, relatórios/dashboard) podem passar de 2 semanas com naturalidade. Nenhuma data garante conclusão.

| Etapa | Foco principal | RFs | Dependência / estimativa |
| --- | --- | --- | --- |
| Preparação (30/11–13/12) | Decisões de domínio, leitura de um fluxo do frontend, experimento Go, checagem de ambiente | — | ≤ 8 h no total |
| 1 | Fundação incremental Go/Postgres/Compose/CI mínimo, contrato em esboço | base | após preparação; ~1–2 semanas (revisável) |
| 2 | Domínio e schema (users, sources, categories, entries) | base RF003/4/6 | após 1; ~1–2+ semanas (revisável) |
| 3 | Auth tradicional + sessão + login no React | RF001 (parte), RF002 | após 2; **~2+ semanas** (fatiar cadastro → login → logout → guarda) |
| 4 | Fontes/categorias e criação de receitas/despesas | RF006, RF003, RF004 | após 3; ~2 semanas (revisável) |
| 5 | CRUD completo, filtros, totais, extrato e dashboard | RF005, RF007, RF008 | após 4; **~2+ semanas** (fatiar totais → filtros → gráficos) |
| 6 | Google OAuth, containers e endurecimento | RF001 (restante) | após 5; ~1–2 semanas (revisável) |
| Pós-MVP | Deploy real AWS, backup/restore, IaC, estudos opcionais | — | após o MVP |

Sprint 6 é a mais apertada. **Docker Compose e imagem de produção ficam nela; Kubernetes/EKS ficam fora do MVP** (ver §9). A **trilha de estudo do frontend** (§3.1) acompanha todas as sprints, junto das fatias que modificam o frontend.

### Trilha AWS paralela (labs, sem bloquear o MVP)

O aprendizado prático de AWS corre **em paralelo às sprints**, em conta sandbox e recursos isolados, e **não** é pré-requisito para o MVP. Os labs são **Stretch** da trilha paralela: **nunca competem com o Must do MVP**; em semana apertada, o hands-on de AWS é adiado. A produção real só acontece depois do MVP funcional com autenticação e isolamento validados. Progressão detalhada em §5.

| Fase | Janela | Laboratório (sandbox) | Bloqueia o MVP? |
| --- | --- | --- | --- |
| L0 | Preparação–Sprint 2 | Conta sandbox, MFA/root, IAM mínimo + CLI, região, orçamento/alertas (na preparação, só checar acesso; criar recursos após 13/12) | Não |
| L1 | Sprint 2–3 | Estático S3 + CloudFront/OAC (site de teste) | Não |
| L2 | Sprint 4–5 | Adaptar app real: provar build SPA/prerender, deep links/login | Não (validação) |
| L3 | Sprint 6 | Container Go multi-stage não-root → ECR → ECS/Fargate | Não |
| L4 | Pós-MVP | VPC/subnets/SG, RDS PostgreSQL privado, segredos, CloudWatch, HTTPS/DNS | Produção, sim |
| L5 | Pós-MVP | CI/CD com GitHub OIDC; Terraform/CDK após deploy manual | Produção, sim |

---

## 3.1 Trilha de estudo do frontend (aprendizado contínuo, não opcional)

O frontend atual foi **inteiramente gerado por IA** e ainda não foi lido linha a linha. Aprender lendo e explicando esse código **faz parte do objetivo do projeto** — é o caminho para conseguir manter e evoluir a aplicação, não um "extra" para depois. Não é exigido dominar toda a stack antes de começar: o estudo acompanha a fatia que está sendo modificada, do jeito que o código já existe hoje (TanStack Start/Router/Query, React 19, TypeScript, Vite, Tailwind 4, shadcn/Radix, Recharts, Zod, React Hook Form, Vitest).

**Estado atual relevante:** `src/router.tsx` cria o `QueryClient`, `src/server.ts` é a entrada SSR e `vite.config.ts` integra Start + Nitro. `src/lib/mock-data.ts` concentra os mocks; `src/lib/{extrato,analytics,lancamento,categorias,password}.ts` guardam domínio, validações e consultas client-side. As rotas são `/`, `/cadastro`, `/_painel/dashboard`, `/_painel/extrato`, `/_painel/categorias`, `/_painel/admin` (a rota de admin não corresponde ao escopo pessoal do MVP; ver §2.5). Os formulários usam lógica mock local e **ainda não há chamadas à API**.

### Rotina prática (uma sessão de estudo)

- Escolher **um fluxo pequeno** (ex.: cadastro, filtro do extrato) e segui-lo ponta a ponta: **evento → componente → estado/validação → serviço/API → resposta → UI**.
- **Antes de editar**, explicar o fluxo em próprias palavras e escrever **notas curtas** (o que entra, o que sai, o que ainda é mock).
- Alterar **uma coisa por vez**; rodar `typecheck` e testes Vitest; comparar o comportamento antes/depois.
- Buscar fundamentos de JS/TS/React **quando necessários** para entender o trecho, não como curso paralelo.
- Evitar refatorar todo o código gerado ou estudar bibliotecas sem relação com a tarefa atual.

### Sequência por sprint (junto do fluxo que será modificado)

| Sprint | Foco de estudo no frontend | Evidência de compreensão |
| --- | --- | --- |
| 1 | Mapa de pastas/rotas, `package.json`, entradas cliente (`src/router.tsx`) e servidor (`src/server.ts`, `vite.config.ts` com Start + Nitro); seguir um formulário e um fluxo de dados do mock (`src/lib/mock-data.ts`); fundamentos JS/TS/React conforme a necessidade | Explicar o caminho de uma tela até o mock e o que roda no cliente vs. servidor |
| 2 | Tipos/modelos e `src/lib/{extrato,analytics,lancamento,categorias,password}.ts`: contrato de dados e invariantes (centavos, datas, status) | Explicar o contrato que o backend deve respeitar e onde o mock diverge |
| 3 | Router, formulários (React Hook Form + Zod), validação, auth e estado de sessão | Explicar o fluxo de login/cadastro e apontar onde entra a API |
| 4 | Componentes (shadcn/Radix), React Query (`useQuery`/`useMutation`), query keys/invalidation, CRUD e estados loading/error/empty | Explicar uma mutation e quando o cache é invalidado |
| 5 | Search params/filtros, `analytics.ts`, Recharts e testes Vitest | Adicionar/ajustar um teste e explicar o fluxo de filtros |
| 6 | Limites SSR/SPA, build e env públicos, conexão com a API, condicionais de S3/CloudFront | Explicar por que o build padrão não é S3-ready e o que muda no deploy |

O aceite de cada etapa é **demonstrar compreensão** (explicar o fluxo, apontar o ponto de troca de mock por API, adicionar/ajustar teste), não apenas ter código funcionando.

---

## 4. Sprints detalhadas

### Período de preparação — 30/11 a 13/12 (≤ 8 h no total, sem fundação completa)

**Objetivo:** preparar decisões, contexto e ambiente — não construir a fundação. Decomposição em §1.1.

**Must (cabendo em 8 h)**
- [ ] Fechar/registrar as decisões de domínio da §2 em notas (mesmo que provisórias).
- [ ] Ler e anotar **um** fluxo do frontend ponta a ponta (evento → componente → estado → mock → UI) (§3.1).
- [ ] Fazer um experimento Go pequeno: um programa curto + um teste (familiaridade).
- [ ] Checar instalações necessárias (Go, Docker, Postgres, sqlc, Goose; acesso AWS sandbox só para verificar), sem montar stack.

**Should (só se sobrar tempo)**
- [ ] Esboçar rotas/contrato principais em rascunho de OpenAPI (sem publicação/formalização).

**Stretch (opcional)**
- [ ] Iniciar leitura de IAM/regiões do Cloud Practitioner Essentials.

**Fora de escopo neste período:** Docker Compose funcional, API, migrations, sqlc, CI, OpenAPI formal e qualquer lab AWS hands-on.

**Aceite mínimo**
- Notas de decisão e de um fluxo do frontend registradas; experimento Go rodando; ambiente checado; primeira semana pós-13/12 planejada.

---

### Sprint 1 — fundação incremental e contrato (após 13/12; ~1–2 semanas, revisável)

**Prioridade:** ter um esqueleto mínimo reproduzível (API + Postgres local) com um smoke test e CI básica verde. Decisões de domínio (§2) são **Must da preparação**, não se duplicam aqui.

**Must / Should / Stretch (ajustável à capacidade)**
- **Must (fatia 1):** `go mod init` + `cmd/api/main.go` mínimo, config necessária, `GET /healthz`, teste unitário do handler e CI mínima (`gofmt -l`, `go vet`, build, `go test`).
- **Must (fatia 2):** Postgres local via Compose e **uma** migration Goose básica, com smoke test de inicialização e aplicação da migration.
- **Should (fatias seguintes, já pertencentes à Sprint 1 mas não à primeira semana):** `GET /readyz` (checa banco), logger estruturado + request ID + shutdown gracioso, `sqlc` configurado e geração de query trivial, `Makefile` completo (`run`/`test`/`lint`/`migrate`/`sqlc`), esqueleto OpenAPI com health/erros, testes de integração no CI com serviço PostgreSQL, primeiras queries de negócio.
- **Stretch:** `golangci-lint`, lint frontend no CI, refinos de logging.

**Fatia mínima (aceite, uma por semana):**
- **Fatia 1:** API inicia; `/healthz` responde 200; teste do handler e CI mínima passam.
- **Fatia 2:** `docker compose up` sobe API + banco; migration Goose aplica de forma idempotente em banco limpo.
- `/readyz`, sqlc, OpenAPI formal e integração de DB no CI entram nas fatias seguintes — **não são removidos**, apenas incrementais.

**Estudar**

> Os estudos acompanham as tarefas da sprint; nada aqui precisa estar dominado antes de começar a codificar. Itens marcados como *comparação* ou *opcional* não são dependências obrigatórias. Marque cada item **quando for aplicado**; não é preciso fechar todo o checklist no mesmo sprint/semana.

**Go**
- [ ] Fundamentos de Go: `structs`, ponteiros, slices, maps, `errors` e módulos (`go mod`).
- [ ] Estrutura de projeto Go; `chi` e `pgx/pgxpool`.

**Banco de dados**
- [ ] PostgreSQL: `NUMERIC` vs `BIGINT` em centavos (confirmar a decisão de §2.3), `CHECK` e constraints.
- [ ] Goose: migrations versionadas e execução idempotente.
- [ ] sqlc e geração de código tipado a partir das queries.

**API e testes**
- [ ] OpenAPI 3 e geração de tipos/clientes.
- [ ] Testes de integração com PostgreSQL real (serviço no CI ou container).

**AWS** (paralelo e **Stretch**, Cloud Practitioner Essentials a partir do módulo 3)
- [ ] IAM, regiões/AZs, responsabilidade compartilhada. Executar **L0** (§5) em conta sandbox **só se sobrar capacidade**; não compete com o Must.

**Frontend** (§3.1)
- [ ] Mapa de pastas/rotas, `package.json`, entradas cliente/servidor, um formulário e um fluxo de dados do mock; fundamentos JS/TS/React conforme a necessidade.

**Implementar (uma fatia Must pequena por semana)**

*Fatia 1 — API mínima (Must):*
- `go mod init`, `cmd/api/main.go` mínimo e configuração necessária por variáveis de ambiente.
- `GET /healthz` (liveness) respondendo 200.
- Teste unitário/smoke do handler e GitHub Actions mínima (`gofmt -l`, `go vet`, build e `go test`).

*Fatia 2 — banco local (Must):*
- `docker-compose.yml` mínimo com API + PostgreSQL (volume nomeado e healthcheck).
- Goose configurado; **uma** migration inicial básica (extensões/schema mínimo) e comando `up`.
- Teste/smoke de que o serviço sobe e a migration aplica em banco limpo.

*Fatias seguintes (Should):*
- Harmonizar o esqueleto **DDD/Clean** existente (§7) ao subir config/db/logging, sem grande reorganização.
- Logger estruturado (`log/slog`, JSON), request ID e encerramento gracioso.
- `GET /readyz` (checa banco) — só quando não adicionar complexidade prematura.
- sqlc configurado e primeiras queries triviais.
- Esqueleto OpenAPI com health e convenções de erro.
- `Makefile` (ou scripts) para `run`, `test`, `lint`, `migrate`, `sqlc`.
- Testes de integração com serviço PostgreSQL no CI.

**Testar / aceite**
- `docker compose up` sobe API e banco; `/healthz` responde 200.
- A migration Goose inicial aplica de forma idempotente; `goose status` limpo.
- CI executa format/build/testes em PR.
- *(Fatias seguintes)* `/readyz` falha se o banco cair; migrações e testes de integração verdes no CI.
- **Aceite de aprendizado frontend:** explicar uma tela e o caminho do dado até o mock (o que roda no cliente e no servidor).

**Fora de escopo:** autenticação, implementação de novas telas, deploy em nuvem.

---

### Sprint 2 — domínio e schema (após Sprint 1; ~1–2+ semanas, revisável)

**Prioridade:** schema correto e repositórios testados antes de qualquer endpoint de negócio.

**Must / Should / Stretch**
- **Must:** migrations `users`/`sources`/`categories`/`entries` com constraints e índices, sqlc CRUD básico, camada de domínio com validações, seed/provisionamento idempotente, testes de repositório com banco real.
- **Should:** testes extras de soft delete e integridade referencial, revisão de índices.
- **Stretch:** estudo comparativo `NUMERIC`/`decimal` (opcional, não vira dependência).

**Fatia mínima (aceite):** criar/ler lançamento respeitando constraints e isolamento por `user_id`; `goose up` em banco limpo sem surpresas.

**Estudar**

> Os estudos acompanham a sprint; não são pré-requisito para começar a codificar.

**Go**
- [ ] Interfaces implícitas em Go (satisfação estrutural, sem `implements`).
- [ ] `errors.Is` e erros de domínio (sentinelas e wrapping).
- [ ] Table-driven tests.

**Banco de dados**
- [ ] Modelagem relacional de lançamentos financeiros, constraints e índices.
- [ ] Estratégia de soft delete e integridade referencial.
- [ ] Dinheiro — **comparação/opcional:** `shopspring/decimal`/`NUMERIC` frente à representação escolhida **`int64` em centavos** (decisão de §2.3). Enquanto a decisão continuar int centavos, `shopspring/decimal` é **apenas estudo comparativo, não dependência obrigatória**.
- [ ] Testes de repositório com banco real.

**Frontend** (§3.1)
- [ ] Tipos/modelos e `src/lib` — entender o contrato de dados e os invariantes antes de congelar o schema.

**Implementar**
- Migrations: `users`, `sources`, `categories`, `entries` com:
  - `amount_cents BIGINT CHECK (amount_cents > 0)`;
  - `occurred_on DATE`, `competence DATE` (dia 1);
  - `kind` (`income`/`expense`) e constraints de compatibilidade (receita não usa categoria; despesa exige categoria e fonte);
  - `deleted_at` em `entries`; `active` em `sources`/`categories`;
  - FKs com `ON DELETE RESTRICT` para preservar histórico.
- Índices iniciais: `(user_id, occurred_on)`, `(user_id, competence)`, `(user_id, source_id)`, `(user_id, category_id)`.
- sqlc: queries de CRUD básico e leitura por usuário.
- Camada de domínio com validações (valor, campos obrigatórios, compatibilidade de tipo).
- Seed de desenvolvimento e provisionamento inicial da conta pessoal (script/CLI idempotente, sem endpoint público e sem cadastro aberto).

**Testar / aceite**
- Testes de integração: criação, leitura, constraints violadas, soft delete, isolamento por `user_id`.
- `goose up`/`down` (quando suportado) sem surpresas em banco vazio.
- Schema revisado contra §2; nenhuma coluna “pendente”.
- **Aceite de aprendizado frontend:** explicar o contrato de `src/lib` e seus invariantes (centavos, datas, status) e onde o mock diverge do backend.

**RFs:** base de RF003, RF004 e RF006.

---

### Sprint 3 — autenticação tradicional, sessão e React (após Sprint 2; ~2+ semanas, revisável)

**Prioridade:** login/cadastro funcionando fim-a-fim com sessão segura.

**Must / Should / Stretch**
- **Must:** cadastro/login e-mail+senha, allowlist, Argon2id, sessão opaca (hash do token, expiração, revogação), cookie `HttpOnly`/`SameSite`, logout, middleware de auth, rate limit, frontend de login/cadastro consumindo a API.
- **Should:** CSRF double-submit se houver origem cruzada, tratamento de sessão expirada no frontend.
- **Stretch:** métricas/observabilidade de auth, melhorias de UX de erro.

**Fatia mínima (aceite):** cadastro → login → recarregar mantém sessão; logout invalida; e-mail fora da allowlist é recusado; usuário A não acessa recursos de B. **Sessão é fatiada em etapas verticais** (cadastro → login → logout → guarda de rota) e pode durar mais de uma semana.

**Estudar**

> Os estudos acompanham a sprint; não são pré-requisito para começar a codificar.

**Go e HTTP**
- [ ] `context.Context` e cancelamento/timeouts por requisição.
- [ ] Middleware `chi` (auth, request ID, logging, CORS).

**Autenticação e sessão**
- [ ] Password hashing — **comparação:** Argon2id vs bcrypt; **implementar somente Argon2id**, já escolhido no roadmap.
- [ ] Sessão opaca: cookies `HttpOnly`/`SameSite`, CSRF e CORS.
- [ ] JWT vs sessão — **estudo de trade-offs:** manter **sessão opaca**; **não adicionar JWT** só por adicionar.
- [ ] Rate limiting e boas práticas de OWASP para autenticação.

**Frontend** (§3.1)
- [ ] Router, formulários (React Hook Form + Zod), validação, auth e estado de sessão.

**Implementar**
- Cadastro e login e-mail + senha (RF001, parte tradicional).
- Cadastro **restrito por allowlist de e-mails** (variável de ambiente/seed): e-mail fora da lista é recusado, sem cadastro público irrestrito. Provisionamento inicial da conta pessoal por seed/CLI idempotente.
- Hash com **Argon2id** (nunca SHA/MD5; nunca senha em texto).
- Sessão **opaca** em tabela (`sessions`): token aleatório, hash do token, expiração, revogação.
- Cookie `HttpOnly`, `Secure` em produção, `SameSite=Lax`; CORS restrito por allowlist.
- **Sessão rápida** (TTL curto) vs. **persistente** (“manter conectado”, TTL maior) — RF002.
- Logout com revogação da sessão; middleware de autenticação.
- Rate limit em login/cadastro; respostas genéricas para não enumerar contas.
- Frontend: telas de login/cadastro consumindo a API via TanStack Query, guarda de rotas e tratamento de sessão expirada. Remover `CURRENT_USER` apenas nesses fluxos.
- Se cookie for usado em origem cruzada, definir CSRF (token double-submit ou equivalente).

**Testar / aceite**
- Cadastro → login → recarregar página mantém sessão; logout invalida.
- E-mail fora da allowlist é recusado no cadastro.
- Sessão rápida expira antes da persistente; sessão revogada retorna 401.
- Usuário A não acessa recursos de B (teste explícito de ownership).
- Cookie não acessível por JS; CORS rejeita origem não permitida.
- Testes de frontend para os fluxos de auth.
- **Aceite de aprendizado frontend:** explicar o fluxo de cadastro/login e apontar onde a API substitui o mock.

**RFs:** RF001 (tradicional), RF002.

**Não incluir nesta sprint:** Google OAuth (Sprint 6) e 2FA (não está no PDF; opcional).

---

### Sprint 4 — fontes, categorias, receitas e despesas (após Sprint 3; ~2 semanas, revisável)

**Prioridade:** CRUD de classificações com inativação/cor e criação/listagem de lançamentos.

**Must / Should / Stretch**
- **Must:** CRUD de `sources`/`categories` com inativação e cor, criação/listagem de receitas e despesas, validações de backend, `user_id` sempre da sessão, formulários do frontend integrados.
- **Should:** OpenAPI completo da fatia e tipos do frontend revisados, testes de contrato adicionais.
- **Stretch:** duplicar lançamento, refinamentos de UX.

**Fatia mínima (aceite):** criar/listar receita e despesa persistindo no Postgres; item inativado some das opções de criação e segue legível no histórico; categoria em receita é rejeitada.

**Estudar**

> Os estudos acompanham a sprint; não são pré-requisito para começar a codificar.

**Banco de dados**
- [ ] Transações PostgreSQL/pgx (atomicidade entre operações).
- [ ] SQLSTATE `23505` (unique) e `23503` (foreign key), mapeando para erros seguros/sem vazar detalhes internos.
- [ ] Regras de inativação e impacto em histórico.

**API**
- [ ] DTOs e encoding/decoding JSON.
- [ ] Contratos HTTP e validação de payloads; consistência de centavos.

**Frontend** (§3.1)
- [ ] Componentes (shadcn/Radix), React Query (`useQuery`/`useMutation`), query keys/invalidation, CRUD e estados loading/error/empty.

**Implementar**
- CRUD de `sources` e `categories`: nome, cor, ativação/inativação (RF006).
- Endpoints de criação e listagem de receitas (RF003) e despesas (RF004):
  - valor em centavos, fonte, categoria (despesa), `occurred_on`, `competence`;
  - `user_id` sempre da sessão, nunca do corpo.
- Validações no backend: valor > 0, campos obrigatórios, item ativo para novos lançamentos, categoria compatível com despesa.
- Frontend: telas de fontes/categorias e formulários de receita/despesa integrados; itens inativos não selecionáveis em novos lançamentos, mas visíveis no histórico.
- OpenAPI atualizado e tipos do frontend revisados.

**Testar / aceite**
- Criar/listar receita e despesa persistindo no Postgres.
- Fonte/categoria inativada some das opções de criação e permanece legível em lançamentos antigos.
- Tentativa de usar categoria em receita ou fonte de outro usuário é rejeitada.
- Testes de contrato para os endpoints novos.
- **Aceite de aprendizado frontend:** explicar uma mutation, o momento de invalidação do cache e o tratamento de loading/error/empty.

**RFs:** RF006, RF003, RF004 (criação/listagem).

---

### Sprint 5 — CRUD completo, filtros, totais, extrato e dashboard (após Sprint 4; ~2+ semanas, revisável)

**Prioridade:** fechar o núcleo financeiro e entregar números confiáveis.

**Must / Should / Stretch**
- **Must:** edição e exclusão lógica, filtros combinados, paginação, totais sobre o recorte completo, alternância caixa/competência, dashboard, frontend de extrato/dashboard via API.
- **Should:** índices guiados pelas queries reais, testes de frontend adicionais.
- **Stretch:** `EXPLAIN`/otimizações, exportações ou visualizações extras.

**Fatia mínima (aceite):** fixtures conferem em ambos os regimes; filtros retornam o mesmo recorte na lista e nos totais; mês vazio retorna zeros/vazio; edição/exclusão reflete em extrato e dashboard. **Dashboard é fatiado** (totais → filtros → gráficos) e pode durar mais de uma semana.

**Estudar**

> Os estudos acompanham a sprint; não são pré-requisito para começar a codificar.

**Banco de dados**
- [ ] Filtros com sqlc: parâmetros opcionais/queries variantes e as limitações de `COALESCE` em predicados.
- [ ] Agregações `SUM`, `GROUP BY` e `DATE_TRUNC` (caixa vs. competência).
- [ ] `EXPLAIN` e planos de execução; índices guiados pelas queries reais.
- [ ] Total filtrado **independente da paginação** (agregação separada com o mesmo `WHERE`).
- [ ] Regime de caixa vs. competência e casos de borda (mês vazio, edição, exclusão).

**Frontend** (§3.1)
- [ ] Search params/filtros, `analytics.ts`, Recharts e testes Vitest.

**Implementar**
- Edição e exclusão lógica de lançamentos (RF005), com reflexo imediato em listagens e totais.
- Filtros combinados: tipo, texto, fonte, categoria, período e status (RF007).
- Paginação do extrato; **totais sobre todo o recorte filtrado**, não apenas a página.
- Alternância caixa/competência para período, agrupamento e totais (RF008).
- Dashboard: entradas, saídas, saldo, agregações por mês e por categoria, coerentes com os filtros.
- Frontend: extrato e dashboard usando a API, com TanStack Query; manter paridade visual e remover mocks desses fluxos.
- Índices e revisão de queries conforme os filtros reais.

**Testar / aceite**
- Fixtures conhecidas: totais conferem com cálculo manual em ambos os regimes.
- Filtros combinados retornam o mesmo recorte na lista e nos totais.
- Mês sem dados retorna zeros/vazio sem erro.
- Lançamento editado/excluído atualiza extrato e dashboard.
- Testes de integração para filtros/agregações e testes de frontend para extrato/dashboard.
- **Aceite de aprendizado frontend:** adicionar/ajustar um teste Vitest e explicar o fluxo de filtros e a ligação com os totais.

**RFs:** RF005, RF007, RF008; consolida RF003 e RF004.

---

### Sprint 6 — Google OAuth, containers e endurecimento (após Sprint 5; ~1–2 semanas)

**Prioridade:** completar RF001 (Google) e deixar a aplicação empacotada. Kubernetes fica fora.

**Must / Should / Stretch**
- **Must:** Google OAuth (authorization code + PKCE, `state`, ID token e e-mail verificado) restrito à allowlist, `Dockerfile` multi-stage não-root, Compose “prod-like”, endurecimento básico, build/env do frontend.
- **Should:** revisão de headers/limites, documentação de variáveis/segredos, testes de segurança adicionais.
- **Stretch (trilha AWS separada, não compete com Must):** labs L1–L3 (S3/CloudFront, ECS/Fargate); Kubernetes/k3s apenas leitura/experimento.

**Fatia mínima (aceite):** fluxo Google funciona com client próprio; `state` inválido e e-mail não verificado são rejeitados; container sobe não-root e passa healthcheck.

**Estudar**

> Os estudos acompanham a sprint; não são pré-requisito para começar a codificar.

**OAuth e identidade**
- [ ] OAuth 2.0/OIDC com Google: authorization code + PKCE, `state`, validação de ID token e e-mail verificado.
- [ ] `golang.org/x/oauth2` + validação de identidade/token com segurança — **OAuth não é autenticação pronta**; não confiar no que vem do navegador.
- [ ] Restrição de acesso por identidade allowlisted, incluindo login social.

**Containers e deploy**
- [ ] Docker multi-stage e Docker Compose.
- [ ] Imagem final enxuta executando como usuário **não-root**.
- [ ] Lab **ECS/Fargate** (L3, §5), opcional ao MVP.
- [ ] Kubernetes/k3s — **opcional**, apenas leitura/experimento; não bloqueia o MVP.

**Frontend** (§3.1)
- [ ] Limites SSR/SPA, build e env públicos, conexão com a API e condicionais de S3/CloudFront.

**Implementar**
- Login com Google (RF001): validar identidade no backend; não confiar em dados do navegador.
- Vínculo de conta: só associar e-mail verificado; evitar sequestro de conta. Documentar a política.
- **Acesso restrito:** login com Google aceito apenas para e-mails já allowlisted (mesma lista do cadastro tradicional); identidade fora da lista é recusada. Sem cadastro público irrestrito e sem acesso aberto via Google.
- `Dockerfile` multi-stage, imagem final enxuta, execução como usuário **não-root**.
- Compose “prod-like” local e documentação de variáveis/segredos.
- Endurecimento: revisão de headers, limites, tratamento de erros e logs sem PII.

**Testar / aceite**
- Fluxo Google funciona em ambiente de teste com client OAuth próprio; `state` inválido e e-mail não verificado são rejeitados.
- E-mail fora da allowlist é recusado tanto no cadastro tradicional quanto no login com Google.
- Container sobe sem root e passa healthcheck.
- Testes de segurança: sessão revogada, acesso cruzado, payloads malformados.
- **Aceite de aprendizado frontend:** explicar o que é enviado no build, o que é env público e por que S3 exige SPA/prerender.

**RFs:** RF001 (Google). A parte de criação de admin por admin é **adiada/não aplicável ao MVP** (sistema pessoal; ver §2.5).

**Se a sprint apertar:** carregar apenas o Must incompleto para a semana seguinte (Google OAuth pode escorregar sem drama, com decisão registrada); Should/Stretch são adiados. Não mover Kubernetes nem labs AWS para dentro do Must do MVP.

---

## 5. Fase pós-MVP e trilha AWS (após o MVP)

A AWS aparece em **duas trilhas distintas**, que não devem ser confundidas:

- **Laboratórios em paralelo (L0–L3):** aprendizado prático, em conta sandbox, começando após a preparação (Sprint 1–2). Recursos pequenos, descartáveis, sem dados financeiros reais. São **Stretch** e **não bloqueiam nem competem com o Must do MVP**.
- **Deploy real (L4–L5):** só **após o MVP funcional**, com autenticação e isolamento validados. É quando o app real vai para produção.

### Princípios da trilha

- Segurança e custo **antes** do recurso: conta sandbox, MFA, orçamento/alertas configurados antes de criar qualquer coisa.
- **Sem pressupor free tier**: o free tier é limitado no tempo e por serviço; orçar como se fosse tudo pago.
- **Aviso de orçamento não é teto de gasto**: budgets alertam, não bloqueiam. Para parar gasto, é preciso desligar/remover recursos.
- Nunca usar dados financeiros reais em laboratório; produção só com auth/isolamento prontos.
- Planejar **teardown** de cada lab e checar o que persiste (buckets, snapshots de RDS, logs, ECR, IPs elásticos).

### Progressão de laboratórios (L0 → L5)

**L0 — Fundação de conta (após a preparação, Sprint 1–2, sem custo relevante)**
- Conta sandbox separada da conta de produção; **MFA no root**, root sem uso diário.
- Usuário IAM de mínimo privilégio + **AWS CLI** configurada; definir **região**.
- **AWS Budgets + alertas** de custo antes de criar recursos; revisar a fatura.
- Estudar (Cloud Practitioner Essentials, módulo 3 em diante): IAM, regiões/AZs, modelo de responsabilidade compartilhada.

**L1 — Estático S3 + CloudFront/OAC (Sprint 2–3)**
- Site pequeno de teste: bucket **privado**, distribuição CloudFront com **OAC**, default root object.
- Aprender: bucket policy, CDN, cache, roteamento e **invalidation**.
- Objetivo é aprender o mecanismo com um site descartável — **não** publicar o app real ainda.

**L2 — Adaptar o app real (Sprint 4–5, validação, ainda não produção)**
- **Ponto crítico do TanStack Start:** o projeto usa `tanstackStart()` + `nitro()` em `vite.config.ts`, `src/server.ts`, e o build padrão gera `.output/public` (assets) + `.output/server/index.mjs` (runtime SSR). **O build padrão não é "S3-ready"**: S3 não executa o runtime Nitro, e publicar só `.output/public` sem configurar SPA/prerender deixa rotas profundas quebradas.
- O app hoje é essencialmente client-side (sem `createServerFn`, loaders/beforeLoad de servidor ou chamadas HTTP), então **SPA estático é candidato forte**. Confirmar que `spa.enabled` e `prerender.enabled` existem na versão instalada (docs oficiais confirmam na versão atual).
- Antes de publicar: habilitar `spa.enabled: true`, prerender de rotas públicas se útil, e **testar deep links/refresh** e o fluxo de login.
- CloudFront/S3: bucket **privado + OAC**, fallback de 403/404 para o shell, default root object; **assets hashed com cache longo, HTML curto/no-cache**, invalidation de HTML.
- **Não** publicar conteúdo financeiro privado com cache público; validar que respostas/dados sensíveis não ficam em borda/CDN.
- **Se no futuro houver SSR/server functions:** mover o runtime Nitro para ambiente suportado (ECS/Fargate/Node ou Lambda) ou rever a arquitetura. S3+CloudFront só cobre o caso estático.

**L3 — Container Go na AWS (Sprint 6, lab)**
- Imagem **multi-stage** e **não-root** → **ECR**.
- **ECS/Fargate** como primeiro alvo de containers (serviço HTTP contínuo); atentar a ALB e NAT (custo fixo).
- **EKS** apenas como laboratório futuro opcional, nunca no MVP.

**L4 — Produção real: rede, banco e operação (pós-MVP)**
- **VPC** com sub-redes públicas/privadas e **security groups**; ALB na pública, app na privada.
- **RDS PostgreSQL privado**, sem exposição pública, backups habilitados; migrations como tarefa única controlada, com expand/contract.
- Segredos em **Secrets Manager/SSM**; **CloudWatch** para logs/métricas/alarmes; **HTTPS/DNS** (ACM + Route 53 ou equivalente).
- **Testar restauração de backup**, não só habilitar.
- CI/CD com **GitHub OIDC** (sem access keys permanentes); **Terraform/CDK só depois** de entender o deploy manual.

### Custos e riscos a observar

- Componentes que costumam dominar a conta: **Fargate, ALB, RDS, NAT Gateway**, storage/logs e **tráfego de saída**. CloudFront/S3 são baratos em escala pequena, mas não gratuitos.
- **Orçamento ≠ teto**: alertas não impedem gasto; definir rotina de revisão e teardown.
- **Dados financeiros reais** somente em produção com auth, isolamento e HTTPS validados.
- Anexos no **S3** são **futuro** e **distintos** do hosting do frontend (bucket privado, acesso autenticado, sem URL pública).
- **IaC** depois da estabilização; antes disso, aprender o deploy manual.

### Confiabilidade e operação
- Alarmes básicos (erro 5xx, latência, saúde do banco), dashboards mínimos.
- Procedimento documentado de incidente e restauração.

### Estudos opcionais
- Kubernetes/EKS como experimento separado, sem compromisso de produção.
- 2FA/TOTP, exportação CSV, lançamentos recorrentes, anexos no S3, auditoria, tracing.

### Referências oficiais (pesquisa)
- TanStack Start — Hosting: https://tanstack.com/start/latest/docs/framework/react/guide/hosting
- TanStack Start — Static Prerendering: https://tanstack.com/start/latest/docs/framework/react/guide/static-prerendering
- TanStack Start — SPA Mode: https://tanstack.com/start/latest/docs/framework/react/guide/spa-mode
- AWS — S3 + CloudFront com OAC: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
- AWS — Budgets: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html

---

## 6. Práticas transversais (todas as sprints)

### Testes
- **TDD** onde houver regra de negócio (valores, filtros, competência, ownership).
- **Integração com PostgreSQL real** (serviço no CI ou container), não apenas mocks de banco.
- **Contrato:** OpenAPI como fonte; validar que o cliente TypeScript e a API concordam.
- **Ponta a ponta** dos fluxos críticos: cadastro/login, lançar, editar, filtrar, logout.
- Cobertura não é meta absoluta; priorizar caminhos de dinheiro e autorização.

### Autorização
- Toda query de recurso filtra por `user_id` vindo da sessão.
- Nunca aceitar `user_id` do corpo/query como identidade.
- Teste explícito de acesso cruzado por recurso (ler, editar, excluir).
- Sem papel `admin` no MVP: não há endpoints administrativos nem autorização além do ownership da própria conta (ver §2.5).

### Segurança
- Senhas com **Argon2id**; parâmetros documentados.
- Sessão opaca com hash do token no banco; revogação e expiração.
- Cookies `HttpOnly`, `Secure` em produção, `SameSite` adequado.
- CSRF quando cookies forem usados em requisições cross-site; CORS por allowlist.
- Rate limit em login, cadastro e endpoints sensíveis.
- Respostas genéricas contra enumeração de contas.
- Segredos fora do repositório; `.env` local não versionado.
- Validação de entrada no backend mesmo com validação no frontend.

### Observabilidade
- Logs estruturados em JSON com request ID e duração.
- **Sem PII nem valores financeiros sensíveis em logs** (e-mail, token, valor, descrição).
- Métricas mínimas: latência, taxa de erro, saúde do banco.
- Health/readiness separados.

### Banco e migrations
- Migrations versionadas e revisadas; forward-only em produção.
- Mudanças destrutivas via expand/contract (adicionar → migrar → remover).
- Backup antes de mudanças de risco; restauração testada.
- Índices guiados por queries reais.

---

## 7. Estrutura de pastas (esqueleto existente do repo)

O backend já usa **DDD + Clean Architecture**. A árvore abaixo reflete o esqueleto atual e é o mapa a **harmonizar** — não uma exigência de reorganização ampla. Se algum diretório divergir, ajustar incrementalmente.

```text
cmd/api/                     # composição (main): config + infra + use cases + handlers

internal/
  domain/                    # regras de negócio puras, SEM dependência externa
    identity/                # usuário, sessão e conceito de allowlist
    finance/                 # fontes, categorias, lançamentos (valor/competência)
  application/               # use cases / orquestração; definem as portas que precisam
    auth/                    # login, sessão, Google
    category/                # fontes e categorias
    transaction/             # receitas/despesas, filtros
  http/                      # adapter de ENTRADA (driving)
    handler/                 # handlers, DTO <-> use case
    middleware/              # auth, request ID, logging, CORS
  infrastructure/            # adapters de SAÍDA (driven) e detalhes técnicos
    database/                # pgx/sqlc, transações
      migrations/            # Goose
    security/                # Argon2id, tokens de sessão

api/openapi.yaml
queries/                     # SQL para sqlc (se fora de infrastructure/database)
```

### Regras de dependência

- **`domain`**: regras de negócio puras, **sem dependência externa** (nem DB, nem HTTP, nem libs de infraestrutura).
- **`application` (use cases)**: orquestram o domínio e **definem as portas (interfaces) de que precisam** (ex.: repositório de lançamentos). Dependem de `domain`, **não** de `infrastructure` nem de `http`.
- **`infrastructure`**: **implementa as portas** e concentra detalhes técnicos (banco, hashing, tokens). Adaptador de saída.
- **`http`**: **adaptador de entrada**; traduz HTTP → chamadas de use case, sem regra de negócio.
- **Composição em `main` (`cmd/api`)**: escolhe implementações concretas e injeta use cases/handlers; único ponto ciente de tudo.
- Um binário HTTP; sem microserviços.

### Pragmatismo

- Interfaces **só no limite útil** — onde há inversão/troca real (ex.: repositório consumido por um use case). **Não** criar interface para toda struct ou repositório.
- **Não** criar camada/arquivo só por cerimônia; se um fluxo não precisa de use case separado, não force.
- SQL tipado continua no sqlc; validações de negócio ficam no domínio/use case, não no handler.

---

## 8. CI, qualidade e AWS

### GitHub Actions (desde a Sprint 1, ampliado incrementalmente)
- **Mínimo obrigatório na primeira fatia:** `gofmt -l`, `go vet`, build e `go test`.
- *Adicionado ao longo da Sprint 1 e seguintes:* `golangci-lint` (quando adicionado); `go test ./... -race`; testes de integração com serviço PostgreSQL; `sqlc generate` + diff (queries versionadas); `goose up` em banco limpo; build da imagem Docker; frontend (typecheck, lint, Vitest); verificação de contrato OpenAPI.

### Critérios para escolher AWS (pós-MVP)

Trilha detalhada em §5. Resumo das decisões:

- **Backend:** **ECS/Fargate** é o primeiro alvo de aprendizado de containers (serviço HTTP contínuo). **Lambda + API Gateway** fica como alternativa para tráfego esporádico/custo por uso. **EKS** só laboratório futuro opcional.
- **Frontend:** **S3 + CloudFront** é o alvo do estudo/aprendizado. Exige o app preparado como **SPA/prerender** (ver §5, L2); o **build padrão do TanStack Start não é S3-ready** e não deve ser publicado assim.
- Atentar ao custo fixo de **ALB e NAT** (ECS/Fargate) e à configuração de cache/invalidation (CloudFront).
- **Decidir por:** custo mensal estimado, esporadicidade do tráfego, objetivo de aprendizado e simplicidade operacional. Não escolher por moda.

### Requisitos de deploy
- Imagem **multi-stage** e **não-root**; serviço sem estado local.
- Banco em sub-rede privada, sem exposição pública; backups e restauração testada.
- HTTPS; segredos em serviço de segredos; IAM de mínimo privilégio.
- **Alertas de orçamento antes** de ligar recursos; revisar custos de banco, balanceador e rede. Aviso de orçamento não é teto de gasto.
- Deploy via OIDC do GitHub Actions, sem chaves permanentes.
- Frontend: bucket **privado + OAC**, fallback 403/404 para o shell, cache longo para assets hashed e curto/no-cache para HTML; validar deep links/refresh e que conteúdo privado não vaze para cache de borda.
- Migrations com rollback planejado; IaC depois da estabilização.
- Planejar **teardown** dos laboratórios e revisar persistência (buckets, snapshots, logs, ECR).

---

## 9. Fora do MVP e aviso de overengineering

**Fora do MVP:** Kubernetes/EKS, microserviços, Kafka, service mesh, multi-região, alta disponibilidade complexa.

Se Kubernetes for objetivo de estudo, tratá-lo como laboratório separado após o deploy funcional. O mesmo vale para 2FA, recorrência, anexos e tracing: adicionar somente com necessidade concreta.

Hospedagem do frontend em **S3 + CloudFront** está no roadmap (§5, L1–L2 e deploy real), mas **não** no MVP: é laboratório paralelo e produção só pós-MVP. **Anexos no S3** são item futuro e **distinto** do hosting do frontend (acesso autenticado, sem URL pública).

Evitar: abstrações prematuras, interfaces sem segundo uso, camadas por moda, cache antes de medir, otimização sem dados de uso.

---

## 10. Ordem resumida e definição de pronto

**Decisões e contrato → fundação/CI → schema/domínio → auth tradicional e React → classificações e lançamentos → CRUD/filtros/dashboard → Google/containers → AWS e operação → opcionais.** Em paralelo, **como Stretch e sem competir com o Must**, correr a **trilha AWS de laboratórios** (L0–L3); o **deploy real** só após o MVP funcional com auth/isolamento validados. Junto de cada fatia, correr também a **trilha de estudo do frontend** (§3.1), lendo e explicando o código gerado por IA antes de modificá-lo. A ordem é estável; o **ritmo é elástico** (§1.1): Must incompleto é recarregado, Should/Stretch são adiados.

### Definição de pronto (por entrega)
- [ ] **Must** da fatia concluído e testado; Should é desejável e Stretch **não** é exigido para considerar a entrega pronta.
- [ ] Requisito correspondente atendido e mapeado a RF.
- [ ] Testes unitários e de integração verdes; contrato atualizado.
- [ ] Autorização por ownership testada.
- [ ] Sem segredos, PII ou valores financeiros em logs.
- [ ] Migration revisada e aplicável em banco limpo.
- [ ] Frontend integrado quando a fatia incluir UI.
- [ ] Se a fatia tocou o frontend: o fluxo alterado é explicável em próprias palavras, com nota curta e teste correspondente quando aplicável (§3.1).
- [ ] CI verde no PR.
- [ ] Documentação mínima (decisão, endpoint ou operação) atualizada.

### Definição de pronto do MVP
- [ ] RF001–RF008 funcionando com dados persistidos (RF001: cadastro/login tradicional e Google; parte de criação de admin **adiada/não aplicável** por ser sistema pessoal).
- [ ] Fluxos principais operando após recarregar a página.
- [ ] Totais conferidos contra fixtures em caixa e competência.
- [ ] Sessão rápida/persistente, logout e isolamento entre usuários validados.
- [ ] Onboarding restrito por allowlist (sem cadastro público irrestrito e sem Google aberto); provisionamento inicial da conta pessoal documentado.
- [ ] Fluxos de frontend entregues consumindo a API (sem mocks nesses fluxos) e **compreensão registrada** dos fluxos principais: cadastro/login, lançamento, filtros e dashboard.
- [ ] Imagem não-root e Compose reproduzível.
- [ ] Backup/restauração documentados (execução real fica no pós-MVP).

### Definição de pronto dos laboratórios AWS (paralelo, Stretch, não bloqueia MVP)
- [ ] Labs tratados como **Stretch**: não competem com o Must do MVP e podem ser adiados sem afetar a definição de pronto do MVP.
- [ ] Conta sandbox com MFA no root, usuário IAM de mínimo privilégio, região e **budgets/alertas** configurados antes de recursos.
- [ ] Lab estático S3+CloudFront/OAC concluído e **destruído** (ou documentado) ao final.
- [ ] Build do frontend validado como SPA/prerender (deep links/refresh/login) **antes** de cogitar publicação; build padrão não tratado como S3-ready.
- [ ] Container Go multi-stage não-root publicado em ECR e rodando em ECS/Fargate de laboratório.
- [ ] Custos revisados; sem dados financeiros reais; teardown verificado.

### Definição de pronto do deploy real (pós-MVP)
- [ ] Auth, isolamento e HTTPS validados antes de qualquer dado real.
- [ ] Frontend servido por S3 privado + CloudFront/OAC, com cache de HTML/assets e invalidation corretos e conteúdo privado sem cache público.
- [ ] Backend em ECS/Fargate (ou alternativa justificada), imagem não-root, sem estado local.
- [ ] RDS PostgreSQL privado, backups habilitados e **restauração testada**.
- [ ] Segredos em Secrets Manager/SSM, CloudWatch com alarmes, DNS/HTTPS.
- [ ] Deploy via GitHub OIDC (sem chaves permanentes); IaC só após deploy manual entendido.
- [ ] Custos monitorados e teardown/limpeza planejado.
