summary: Primeiros Passos com Spec-Driven Development e o Elephant-Goldfish Model (EGM) no Google Antigravity
id: sdd-egm-antigravity-pt-br
categories: AI, Web, Cloud
tags: antigravity, sdd, egm, fastapi, cloud-run, pt-br
status: Published
authors: AlvarDev

# Spec-Driven Development com Antigravity e o Elephant-Goldfish Model (EGM)

## Visão Geral
Duration: 0:05:00

Bem-vindo(a) ao workshop prático sobre **Spec-Driven Development (SDD)** com **Google Antigravity** e o **Elephant-Goldfish Model (EGM)**.

![Elephant-Goldfish Model (EGM)](../docs/img/og-egm.png)

Em vez de "vibe coding" sem estrutura (pedir para uma IA escrever código direto e torcer para dar certo), o Spec-Driven Development trata sua **especificação técnica** como a fonte única da verdade (*Single Source of Truth*). Neste workshop, você vai levar o SDD além usando o plugin open-source [Elephant-Goldfish Model (EGM)](https://github.com/google/elephant-goldfish-model):

* **O Elephant (Contexto de Longo Prazo)**: Colabora com você para levantar requisitos, avaliar trade-offs arquiteturais e redigir uma especificação formal (`docs/designs/retropulse.md`) — sem escrever código de produção.
* **Os Goldfish (Revisores Adversariais Sem Estado)**: Subagentes isolados criados com **zero histórico de conversa** que revisam sua especificação com olhos novos para encontrar premissas implícitas, edge cases esquecidos e ambiguidades antes da primeira linha de código.
* **Você (Arquiteto)**: Toma as decisões arquiteturais, aprova a especificação e governa o alinhamento entre design e código usando **detecção automática de drift**.

### O Que Você Vai Construir
Você vai construir o **RetroPulse**, uma aplicação web leve de *Sprint Retrospective Board*, partindo de uma pasta completamente vazia:
* **Backend**: Python gerenciado com `uv` e **FastAPI** (`main.py`) com estado em memória.
* **Frontend**: Uma interface single-page responsiva de 3 colunas (`static/index.html`) construída com HTML, CSS e JavaScript puro (*Went Well*, *To Improve*, *Action Items*) com criação de cards e votação (`+1`).
* **Sem Conta Google Cloud Obrigatória**: Os Passos 1 a 6 rodam **100% localmente** na sua máquina. O Passo 7 é um bônus opcional para fazer o deploy containerizado no **Google Cloud Run**.

### O Que Você Vai Aprender
* Como transformar uma ideia crua em um `concepts_brief.md` estruturado usando `/egm:egm-brainstorm`.
* Como declarar sua stack (`uv` + FastAPI) e documentar alternativas rejeitadas em `docs/designs/retropulse.md` usando `/egm:egm-draft`.
* Como executar revisões adversariais sem estado na sua especificação usando `/egm:egm-review`.
* Como gerar uma aplicação completa e funcional com um prompt de uma única frase referenciando a spec aprovada.
* Como detectar tanto edições manuais silenciosas quanto features "vibe-coded" usando `/egm:egm-drift-report`.

### Pré-requisitos
* [Google Antigravity App](https://antigravity.google) instalado na sua máquina.
* Python 3.10+ e [uv](https://docs.astral.sh/uv/getting-started/installation/) instalados localmente.
* *(Opcional para o Passo 7)* Um projeto no Google Cloud com faturamento ativo e a [gcloud CLI](https://cloud.google.com/sdk/docs/install) instalada.

---

## Passo 1: Instalar o EGM e Configurar o Workspace
Duration: 0:05:00

Você vai começar totalmente do zero em uma pasta vazia — sem repositório inicial, sem código pronto e sem configuração manual de terminal.

### 1. Instale o Plugin EGM
Abra o **Antigravity App**, clique em **Customizations** na barra lateral esquerda, busque por `egm`, selecione **Elephant-Goldfish Model** e clique em **Install**.

![Instalar Elephant-Goldfish Model em Customizations](../docs/img/step1-install-egm.png)

> aside positive
> **Dica:** Se você também tiver a Antigravity CLI (`agy`) instalada, pode instalar o plugin de qualquer terminal com:
> `agy plugin install https://github.com/google/elephant-goldfish-model`

### 2. Crie e Abra uma Pasta Vazia
1. Crie uma nova pasta vazia no seu computador chamada `retropulse`.
2. No **Antigravity App**, clique em **Create Project**, adicione a pasta `retropulse` (**+ Add Folder**) e clique em **Next**.

![Criar Projeto no Antigravity App](../docs/img/step1-create-project.png)

Sua nova sessão de projeto agora já conta com as skills `/egm:*` (`egm-brainstorm`, `egm-draft`, `egm-review`, `egm-resolve` e `egm-drift-report`) e os subagentes revisores Goldfish prontos para uso.

---

## Passo 2: Brainstorm com o Elephant (`/egm:egm-brainstorm`)
Duration: 0:10:00

No EGM, você nunca pede para o agente escrever código logo de cara. Em vez disso, inicia uma sessão de ideação com o **Elephant** usando `/egm:egm-brainstorm`.

### 1. Inicie a Sessão de Brainstorm
Copie e cole o **Prompt 1** no chat do Antigravity:

```text
/egm:egm-brainstorm Construa uma aplicação web de Sprint Retro Board ("RetroPulse") onde membros do time possam postar cards em três colunas ("Went Well", "To Improve", "Action Items") e votar (+1) nos cards.
```

### 2. Responda às Perguntas do Elephant e Declare Sua Stack
Como a pasta `retropulse` está completamente vazia, o Elephant ainda não conhece seus usuários-alvo, restrições ou qual stack você deseja usar (`uv` + FastAPI vs. Golang ou Node.js).

O Elephant vai entrevistar você no chat sobre problema, usuários, restrições, non-goals, métricas de sucesso e autor.

> aside positive
> **Usa Global Rules ou Skills próprias?**
> Se você já tem [Global Rules](https://antigravity.google/docs/rules#global-rules) pessoais (como `~/.gemini/GEMINI.md`, `AGENTS.md` ou **Customizations > Rules**) ou skills customizadas configuradas no Antigravity, as perguntas do Elephant podem incluir itens extras alinhados às suas regras (por exemplo, autenticação ou padrões de nuvem). Você pode responder a esses itens extras junto com o **Prompt 2** ou desabilitar temporariamente suas regras globais para ter uma sandbox limpa neste workshop.

Copie e cole o **Prompt 2** para responder todas as perguntas de esclarecimento do Elephant e declarar sua arquitetura em um único turno:

```text
Aqui estão nossas respostas e restrições arquiteturais:
- Autor: Participante do Workshop
- Problema e Alternativas Existentes: Hoje nosso único time de engenharia (até 20 pessoas) usa documentos compartilhados improvisados porque ferramentas SaaS (EasyRetro, Miro) exigem contas externas e armazenam feedbacks de sprint fora da máquina. Precisamos de um board efêmero estritamente local, sem login e sem residência externa de dados.
- Modelo de Uso e Concorrência: Um único board compartilhado acessado pelos colegas via HTTP (`http://localhost:8000` ou URL local compartilhada) apoiado na memória do servidor — usando requisições REST síncronas padrão via `fetch` ao carregar a página e em ações do usuário (sem necessidade de WebSockets ou Server-Sent Events na v1).
- Votação e Ciclo de Vida dos Cards: Cada card tem `id`, `text` (não vazio, máximo de 280 caracteres), `category` ("Went Well", "To Improve" ou "Action Items") e `votes` (começando em 0, cliques anônimos ilimitados de `+1` sem limite por usuário ou rastreamento de sessão). Os cards são imutáveis depois de postados — sem edição, exclusão ou movimentação entre colunas.
- Stack Técnica e Persistência: Python gerenciado com `uv`, usando `fastapi` e `uvicorn` (escolhido sobre Golang ou Node.js pela validação rápida de schemas com Pydantic), servindo um frontend single-page em `static/index.html` feito em HTML, CSS e JavaScript puros. O armazenamento é estritamente uma lista/dicionário em memória no `main.py` (sem SQLite, Postgres ou bancos externos; resetar ao reiniciar o servidor é desejado).
- Fora de Escopo (Non-Goals) e Métrica de Sucesso: Sem autenticação de usuários, sem atribuição de autor nos cards e sem múltiplos boards/salas. Usuários conseguem abrir `http://localhost:8000`, postar cards em qualquer uma das 3 colunas e votar com tempo de resposta abaixo de 100ms.
```

### 3. Dispare o Enxame de Goldfish do Brainstorm
Depois de ler suas restrições, o Elephant resume a hipótese ancorada e exibe um menu de confirmação no chat:

1. Selecione **`Review with Goldfishes`**.
2. Nos bastidores, o Elephant dispara **7 subagentes Goldfish sem estado em paralelo** (*Contrarian/YAGNI*, *Cost & Quota*, *UX & Ergonomics*, *Migration*, *Observability*, *Tech Debt* e *Inventive Catalyst*) para desafiar sua proposta.
3. O Elephant sintetiza os apontamentos e salva **`concepts_brief.md`** no seu workspace.

### 4. Finalize o Brief e Avance para a Redação
O Elephant vai destacar 2 a 3 edge cases levantados pelos revisores Goldfish (como atualização do board sem push, processo single-worker e colisões de ID, ou cards pulando na tela durante votação rápida).

Copie e cole o **Prompt 3** para fechar essas decisões e finalizar o brief:

```text
Mantenha o escopo estritamente mínimo para a v1 com estas decisões:
- Rotas de API e Sincronização: Trave `GET /` (serve `static/index.html`), `GET /api/cards`, `POST /api/cards` e `POST /api/cards/{card_id}/upvote`. Chame `GET /api/cards` ao carregar a página, criar card e votar, contando com o refresh padrão do navegador para leitores passivos (sem timers de polling em segundo plano).
- Modelo de Processo e IDs: Execute o Uvicorn estritamente com um único worker (`--workers 1`) e use IDs inteiros sequenciais (`1, 2, 3...`), aceitando abas desatualizadas se o servidor efêmero reiniciar.
- Ordenação, Validação e Memória: Renderize os cards em ordem estável de criação (sem reordenação dinâmica nos cliques de `+1` para que os cards nunca pulem sob o cursor), valide `category` ("Went Well", "To Improve", "Action Items") e `text` com espaços removidos nas pontas de 1..280 caracteres no Pydantic (rejeitando strings vazias ou só com espaços com HTTP 422), e dispense limites rígidos de quantidade de cards para um time confiável de 20 pessoas.

Por favor, registre essas decisões em `concepts_brief.md` e finalize o brief.
```

Quando as opções de próximo passo aparecerem, clique em **`Proceed to egm-draft (Initialize formal design document)`** se o botão for exibido, ou siga direto para o **Passo 3** e rode `/egm:egm-draft`.

---

## Passo 3: Redigir a Especificação (`/egm:egm-draft`)
Duration: 0:10:00

Agora que `concepts_brief.md` está salvo no disco, você vai usar `/egm:egm-draft` para transformar o brief em uma especificação formal de engenharia (`docs/designs/retropulse.md`).

### 1. Inicie o Fluxo de Redação
Se você ainda não iniciou o `egm-draft` pelo botão ao final do Passo 2, copie e cole o **Prompt 4** no chat do Antigravity:

```text
/egm:egm-draft
```

O Elephant detecta e lê automaticamente `concepts_brief.md` do disco e pede confirmação para começar. Se pedir confirmação no chat, responda:

```text
Sim, prossiga com a redação a partir de concepts_brief.md.
```

### 2. Revise e Aprove as 4 Seções da Especificação
Em vez de despejar um documento gigante no chat, `/egm:egm-draft` escreve **`design_draft.md`** seção por seção, pausando após cada checkpoint para manter você no controle.

Em cada checkpoint, clique em **`Review`** (ou abra **`design_draft.md`**) para inspecionar o que foi escrito no disco, selecione **`1. Approve [Section] and proceed to next section`** e clique em **`Submit`**:

1. **Checkpoint 1 — `Overview & Goals`**:
   * Escreve `## Overview`, `## The Problem`, `## Goals`, `## Non-Goals` e `## Critical User Journeys (CUJs)` (verifique se exclusão de cards e autores estão listados em `Non-Goals`).
2. **Checkpoint 2 — `Technical Plan`**:
   * Adiciona `## Technical Plan (Architecture)`, documentando os endpoints FastAPI (`GET /api/cards`, `POST /api/cards`, `POST /api/cards/{card_id}/upvote`), o modelo Pydantic (`max_length=280`), armazenamento em memória e `static/index.html`.
3. **Checkpoint 3 — `Alternatives Considered`**:
   * Adiciona `## Alternatives Considered`, registrando por que **Golang / Node.js** e **SQLite / bancos externos** foram rejeitados em favor de Python (`uv` + FastAPI) e estado em memória.
4. **Checkpoint 4 — `Detailed Implementation`**:
   * Adiciona `## Detailed Implementation Plan`, listando **cada arquivo exato a criar** (`pyproject.toml`, `main.py`, `static/index.html` e testes) junto com o `### Verification Plan` (comandos `uv`) — ainda com **zero código de produção** escrito.

> aside positive
> **Os botões de aprovação não apareceram?**
> Se o agente concluir uma seção sem exibir os botões clicáveis, basta copiar e colar este prompt no chat:

```text
Aprove esta seção e prossiga para a próxima seção.
```

### 3. Salve a Especificação em `docs/designs/`
Após o quarto checkpoint, o Elephant reconcilia `design_draft.md` com `concepts_brief.md` e pergunta onde salvar a especificação final. Selecione **`Save to detected directory: docs/designs/`** se aparecer como botão, ou responda no chat:

```text
Salve a especificação finalizada em docs/designs/retropulse.md.
```

Sua especificação agora está salva no disco em `docs/designs/retropulse.md`.

---

## Passo 4: Revisão Sem Estado com Goldfish (`/egm:egm-review`)
Duration: 0:10:00

Por que o Elephant não deve simplesmente revisar sua própria especificação? Porque o Elephant carrega todo o histórico de conversa e os vieses implícitos dos Passos 2 e 3.

Agora você vai invocar `/egm:egm-review` para disparar **subagentes Goldfish sem estado**, com **zero histórico de conversa**. Eles enxergam apenas `docs/designs/retropulse.md`.

### 1. Execute `/egm:egm-review`
Copie e cole o **Prompt 5** (ajustando o nome do arquivo se sua spec tiver sido salva com outro nome dentro de `docs/designs/`):

```text
/egm:egm-review docs/designs/retropulse.md
```

### 2. Informe o Contexto dos Goldfish
Como este é um projeto novo sem arquivos de código ainda, quando o agente perguntar se você deseja fornecer arquivos extras de `GoldfishContext`, copie e cole o **Prompt 6**:

```text
Prossiga sem arquivos de contexto adicionais.
```

### 3. Escolha o Modo de Execução da Revisão
O EGM apresenta um menu com 4 presets:
* *Interactive review with all review rubrics* (roda todos os 5 estágios com pausas)
* *Consolidated report with all review rubrics* (roda todos os 5 estágios sem interrupção)
* *Feature spec only* (roda os Estágios 5–8 sobre arquitetura)
* *Implementation plan only* (roda o Estágio 9 sobre prontidão de implementação)

Para este workshop de 1 hora, selecione:
* **`Implementation plan only (evaluate design for implementation readiness)`**

> aside positive
> **O que acontece no Estágio 9?**
> O EGM cria subagentes isolados (`egm-implementation-readiness`, `egm-codebase-details` e `egm-style`) em contextos limpos para verificar se o seu `## Detailed Implementation Plan` em `docs/designs/retropulse.md` está claro e completo o bastante para um agente de código sem contexto implementar sem precisar adivinhar.

### 4. Resolva os Apontamentos e Finalize a Spec
Quando a revisão Goldfish termina, ela gera `implementation_readiness_report.md` e exibe um menu de checkpoint:
1. Selecione **`2. Resolve findings with agent (evaluate findings, propose fixes, and apply approved edits)`** e clique em **`Submit`**.
2. O agente compila as correções propostas em `goldfish_review_report.md`. Copie e cole a resposta abaixo para aplicar todas as correções na sua spec:

```text
auto accept
```

Assim que as correções forem aplicadas (se o agente perguntar como prosseguir), selecione **`Conclude review and finalize document`**.

---

## Passo 5: Construir a Aplicação a Partir da Spec Aprovada
Duration: 0:10:00

Olhe o seu workspace: agora você tem uma especificação verificada e autocontida em `docs/designs/retropulse.md` definindo `uv`, `fastapi`, `uvicorn`, `main.py`, `static/index.html`, as rotas da API e as regras de validação (`max_length=280`).

Como tudo está documentado em `docs/designs/retropulse.md`, **você não precisa repetir sua stack nem os requisitos no prompt de implementação.**

### 1. Implemente a Spec com Uma Única Frase
Copie e cole o **Prompt 7** no chat do Antigravity:

```text
Implemente docs/designs/retropulse.md e inicie o servidor local na porta 8000 com --reload.
```

Observe o que o Antigravity faz de forma autônoma a partir dessa única frase:
1. Lê `docs/designs/retropulse.md`.
2. Inicializa o projeto Python com `uv` (`pyproject.toml`) e instala `fastapi` e `uvicorn`.
3. Cria `main.py` com o armazenamento em memória, validação Pydantic (`max_length=280`) e endpoints REST.
4. Cria `static/index.html` com o layout de 3 colunas (*Went Well*, *To Improve*, *Action Items*).
5. Sobe o servidor com `uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload`.

### 2. Teste o RetroPulse no Navegador
1. Abra [http://localhost:8000](http://localhost:8000) no seu navegador.
2. Adicione um card em **Went Well**, **To Improve** e **Action Items**.
3. Clique no botão **Upvote (`+1`)** em um card e confirme que o contador incrementa imediatamente.

---

## Passo 6: Detectar Drift Spec vs. Código (`/egm:egm-drift-report`)
Duration: 0:10:00

Na engenharia do mundo real, especificações costumam envelhecer no instante em que alguém faz uma edição manual rápida no código ou faz "vibe coding" de uma feature urgente em um novo chat sem atualizar o documento de design.

O EGM resolve isso com **`/egm:egm-drift-report`**, que audita suas especificações versionadas (`docs/designs/`) contra o código-fonte real.

### 1. Verifique o Baseline Sem Drift
Primeiro, confirme que sua implementação v1 está alinhada a `docs/designs/retropulse.md`. Copie e cole o **Prompt 8**:

```text
/egm:egm-drift-report docs/designs/
```

Abra o arquivo `{YYYY-MM-DD}_DRIFT_REPORT.md` gerado. Como a aplicação foi construída estritamente a partir de `docs/designs/retropulse.md`, o relatório indica:
* **`No drift detected.`**

### 2. Crie o Drift #1: Uma Edição Manual Silenciosa de 1 Linha
Vamos simular um desenvolvedor alterando silenciosamente uma regra de validação no código:
1. Abra `main.py` no editor do Antigravity App.
2. Encontre o limite máximo de caracteres do texto do card (`280`) no modelo Pydantic ou na validação.
3. Altere manualmente `280` para **`50`** e salve `main.py`.

### 3. Crie o Drift #2: "Vibe Coding" de Uma Nova Feature em Outra Conversa
Agora vamos simular um pedido urgente em que um desenvolvedor pula o SDD e pede direto para a IA em um novo chat:
1. Clique em **`+ New Conversation`** (ou abra uma nova thread de chat) no Antigravity App.
2. Copie e cole o **Prompt 9** na nova conversa:

```text
Em main.py e static/index.html, adicione um campo opcional "author" (com padrão "Anonymous") em cada card e exiba-o na interface do card, e adicione um botão "Clear Board" na interface apoiado por um endpoint DELETE /api/cards.
```

3. Atualize [http://localhost:8000](http://localhost:8000) no navegador — você verá o novo campo **Author** e o botão **Clear Board** funcionando na tela.

### 4. Rode `/egm:egm-drift-report` para Pegar os Dois Drifts!
Agora execute o detector de drift copiando e colando o **Prompt 10**:

```text
/egm:egm-drift-report docs/designs/
```

Abra `{YYYY-MM-DD}_DRIFT_REPORT.md`! O EGM compara `docs/designs/retropulse.md` contra `main.py` e `static/index.html` e pega **as duas** divergências em flagrante:
1. **Drift de Lógica / Validação**: `main.py` aplica limite de `50` caracteres no texto do card em vez dos `280` caracteres especificados em `docs/designs/retropulse.md`.
2. **Drift de Feature e Modelo Não Documentados**: `main.py` e `static/index.html` incluem um campo `author` e um endpoint `DELETE /api/cards` ("Clear Board") não documentados que contradizem os `Non-Goals` da especificação v1.

### 5. Reconcilie Especificação e Código
No EGM, quando um drift é detectado, o arquiteto humano decide se reverte o código ou atualiza a spec. Aqui, queremos **corrigir o bug acidental de `50` caracteres** de volta para `280`, enquanto **adotamos oficialmente as novas features `author` e `Clear Board`** na especificação.

Copie e cole o **Prompt 11**:

```text
Reconcilie o drift entre docs/designs/retropulse.md e o código-fonte:
1. Em main.py (e static/index.html se aplicável), restaure o tamanho máximo do texto do card de volta para 280 caracteres conforme a especificação.
2. Atualize docs/designs/retropulse.md para documentar oficialmente o campo opcional "author" (padrão "Anonymous") e a funcionalidade "Clear Board" com DELETE /api/cards.
3. Rode novamente /egm:egm-drift-report docs/designs/ para confirmar que não resta nenhum drift.
```

Inspecione `{YYYY-MM-DD}_DRIFT_REPORT.md` — sua especificação e seu código estão novamente 100% sincronizados (`No drift detected.`)!

> aside positive
> **Como Adicionar Features em Produção *Sem* Causar Drift**
> Neste passo, quebramos a regra de propósito ("código primeiro, spec depois") para ver o `/egm:egm-drift-report` pegar o desvio. No dia a dia real, inverta a ordem para evitar drift:
> 1. **(Apenas repos legados)** Rode `/egm:egm-bootstrap` uma vez para mapear pastas sem documentação em contratos `README.md`.
> 2. **Spec primeiro:** Atualize `docs/designs/retropulse.md` (ou crie uma nova spec com `/egm:egm-draft`) *antes* de escrever código.
> 3. **Revisão com contexto de código:** Rode `/egm:egm-review` passando os arquivos existentes (`main.py`, `static/index.html`) como `GoldfishContext`.
> 4. **Implemente e verifique:** Gere o código a partir da spec atualizada e rode `/egm:egm-drift-report` como gate de verificação.

---

## Passo 7: (Bônus Opcional) Containerizar e Fazer Deploy no Cloud Run
Duration: 0:05:00

> aside negative
> **Passo Opcional:** Fazer deploy real exige um **Projeto no Google Cloud** com faturamento ativo. Mesmo sem um projeto GCP, você pode executar a primeira parte deste passo para atualizar sua spec e gerar um `Dockerfile` de produção localmente!

Antes de publicar o RetroPulse no [Google Cloud Run](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-fastapi-service), vamos aplicar três [boas práticas de desenvolvimento e segurança do Cloud Run](https://cloud.google.com/run/docs/tips/general):
* **Atualize a spec primeiro**: Documente a containerização em `docs/designs/retropulse.md` antes de criar o `Dockerfile` para manter a spec como Fonte Única da Verdade.
* **Mantenha o container pequeno e non-root**: Use um **Dockerfile multi-stage** que instala dependências no estágio builder e copia apenas a aplicação para uma imagem mínima non-root [Google Distroless](https://github.com/GoogleContainerTools/distroless) (sem shell nem gerenciador de pacotes no container em execução).
* **Use uma Service Account dedicada**: Execute o serviço com identidade mínima própria em vez da Service Account padrão do Compute Engine.

> aside positive
> **Dica — Ferramentas Cloud e MCP no Antigravity:** Ative o pacote oficial [Google Cloud Developer](https://antigravity.google/docs/build-with-google) (**Settings > Customizations > Build with Google Plugins**) para dar ao agente skills oficiais de Cloud Run, IAM e containers — ou conecte o [Cloud Run MCP server](https://cloud.google.com/run/docs/use-cloud-run-mcp) para fazer deploy e inspecionar serviços via MCP.

### 1. Containerize e Faça Deploy com o Antigravity
Copie e cole o **Prompt 12** no Antigravity (substitua `YOUR_GCP_PROJECT_ID` e `YOUR_REGION` — por exemplo, `southamerica-east1` ou `us-central1` — caso vá fazer deploy real):

```text
Atualize docs/designs/retropulse.md primeiro e depois gere um Dockerfile multi-stage leve de produção (usando uv no estágio builder e uma imagem de runtime Python Google Distroless non-root escutando em PORT=8080).

Se eu for fazer deploy real no Google Cloud Run (Project ID: YOUR_GCP_PROJECT_ID, Region: YOUR_REGION), crie uma Service Account dedicada com privilégio mínimo para o RetroPulse e faça o deploy do serviço passo a passo.
```

### Parabéns!
Você construiu uma aplicação web completa do zero usando **Spec-Driven Development (SDD)** no **Google Antigravity** com o **Elephant-Goldfish Model (EGM)** — fazendo brainstorm com o Elephant, revisando com subagentes Goldfish sem estado, construindo a partir de uma especificação única e detectando drift de código automaticamente com `/egm:egm-drift-report`.
