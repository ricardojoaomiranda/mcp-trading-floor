cat > README.md << 'README_EOF'
# 🏦 MCP Trading Floor

Um "piso de negociação" simulado onde **4 agentes de IA autónomos** gerem cada um uma carteira de ações de 10 000 $. Cada trader tem a sua própria estratégia de investimento, pesquisa o mercado na web, guarda memória entre sessões e compra/vende ações — tudo através de ferramentas expostas pelo **Model Context Protocol (MCP)**.

Projeto desenvolvido na Semana 6 do curso [*AI Agents*](https://github.com/ed-donner/agents) de Ed Donner.

---

## 👥 Os traders

| Trader | Inspirado em | Estratégia |
|---|---|---|
| **Warren Patience** | Warren Buffett | Value investing — empresas de qualidade, longo prazo |
| **George Bold** | George Soros | Macro agressivo — aposta em desequilíbrios do mercado |
| **Ray Systematic** | Ray Dalio | Sistemático — diversificação e gestão de risco |
| **Cathie Crypto** | Cathie Wood | Inovação disruptiva — tecnologia e cripto |

Cada trader alterna entre dois modos a cada execução: **nees) e **rebalancear** (rever a carteira existente). Os traders podem até **mudar a sua própria estratégia** ao longo do tempo.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    subgraph Motor["⚙️ Motor — backend/trading_floor.py"]
        SCHED[Scheduler<br/>a cada N minutos]
        T1[Warren] & T2[George] & T3[Ray] & T4[Cathie]
        SCHED --> T1 & T2 & T3 & T4
    end

    subgraph Agente["🤖 Cada Trader (OpenAI Agents SDK)"]
        TRADER[Agente Trader]
        RES[Agente Researcher<br/>usado como ferramenta]
        TRADER -- "as_tool()" --> RES
    end

    subgraph MCPT["MCP servers do Trader"]
        ACC[accounts_server<br/>saldo, comprar, vender, estratégia]
        PUSH[push_server<br/>notificações Pushover]
        MKT[Market data<br/>Massive API ou simulador]
    end

    subgraph MCPR["MCP servers do Researcher"]
        FETCH[mcp-server-fetch<br/>ler páginas web]
        TAV[tavily-mcp<br/>pesquisa web]
        MEM[mcp-memory-libsql<br/>memória por trader]
    end

   TRADER --> ACC & PUSH & MKT
    RES --> FETCH & TAV & MEM

    DB[(accounts.db<br/>SQLite)]
    ACC --> DB

    subgraph UI["📊 Visualização"]
        GR[Dashboard Gradio<br/>app.py]
        API[FastAPI<br/>backend/api.py :8000]
        FE[Frontend Vite + TypeScript<br/>:5173]
        FE -- "/api (proxy)" --> API
    end

    DB --> GR
    DB --> API
```

### Camadas

**1. Agentes — [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)**
- Cada trader é um `Agent` com instruções próprias e a sua estratégia.
- O **Researcher** é outro `Agent`, transformado numa ferramenta do trader com `.as_tool()` — padrão *agent-as-tool*.
- `Runner.run(..., max_turns=30)` executa o ciclo de raciocínio → ferramenta → raciocínio.
- Cada execução fica registada com `trace()` e um `LogTracer` personalizado que grava os passos na base de dados.

**2. Ferramentas — Model Context Protocol (MCP)**

Os agentes não chamam funções Python diretamente: ligam-se a **servidores MCP** via `stdiom esquema automático.

| Servidor | Tipo | Ferramentas / Recursos |
|---|---|---|
| `accounts_server` | Próprio (FastMCP) | `get_balance`, `get_holdings`, `buy_shares`, `sell_shares`, `change_strategy` + recursos `accounts://...` |
| `push_server` | Próprio (FastMCP) | `push` — notificação para o telemóvel via Pushover |
| `market_server` | Próprio (FastMCP) | `lookup_share_price` (preços simulados, se não houver chave Massive) |
| `mcp_massive` | Externo (`uvx`) | Dados de mercado reais da Massive |
| `mcp-server-fetch` | Externo (`uvx`) | Ler o conteúdo de páginas web |
| `tavily-mcp` | Externo (`npx`) | Pesquisa web (limitado a `tavily_search`) |
| `mcp-memory-libsql` | Externo (`npx`) | Grafo de conhecimento persistente — `memory/<nome>.db` |

**3. Multi-modelo**

Com `USE_MANY_MODELS=true`, cada trader usa um LLM diferente (GPT, DeepSeek, Gemini, Grok), todos através de endpoints compatíveis com a API da OpenAI (`OpenAIChatCompletionsModel`). Por defeito, todos usam `gpt-5.4-mini`.

*counts.db` (SQLite): contas, transações, histórico de valor da carteira e logs.
- Cada conta começa com **10 000 $**; cada transação tem um *spread* de 0,2 %.
- Preços: **Massive API** se houver `MASSIVE_API_KEY`, senão um **simulador determinístico** — o projeto corre sem chaves de mercado.

**5. Visualização** — duas opções, ambas só de leitura:
- **Gradio** (`app.py`) — dashboard com gráficos Plotly, holdings, transações e logs em tempo real.
- **FastAPI + Vite/TypeScript** (`backend/api.py` + `frontend/`) — API JSON e frontend separado.

---

## 📁 Estrutura

```
├── app.py                  # Dashboard Gradio
├── backend/
│   ├── trading_floor.py    # Scheduler: corre os 4 traders periodicamente
│   ├── traders.py          # Classe Trader + agente Researcher
│   ├── templates.py        # Prompts (instruções e mensagens)
│   ├── mcp_servers.py      # Configuração de todos os servidores MCP
│   ├── accounts.py         # LóCP das contas
│   ├── accounts_client.py  # Cliente MCP para ler recursos
│   ├── market.py           # Preços (Massive ou simulador)
│   ├── market_server.py    # Servidor MCP de preços
│   ├── market_simulator.py # Preços simulados
│   ├── push_server.py      # Servidor MCP de notificações
│   ├── database.py         # SQLite
│   ├── tracers.py          # Tracing personalizado
│   ├── reset.py            # Repõe contas e estratégias iniciais
│   └── api.py              # API REST (FastAPI)
├── demo/                   # Componentes da UI Gradio
├── frontend/               # Frontend Vite + TypeScript
└── 1_lab1 … 5_lab5.ipynb   # Notebooks do curso (MCP passo a passo)
```

---

## 🚀 Como correr

### Pré-requisitos
- Python 3.12 e [uv](https://docs.astral.sh/uv/)
- Node.js (para `npx` e para o frontend)

### Instalação

```bash
git clone https://github.com/ricardojoaomiranda/mcp-trading-floor.git
cd mcp-=tvly-...

# Opcionais
MASSIVE_API_KEY=            # preços reais (sem ela usa o simulador)
PUSHOVER_USER=              # notificações no telemóvel
PUSHOVER_TOKEN=
DEEPSEEK_API_KEY=           # só com USE_MANY_MODELS=true
GOOGLE_API_KEY=
GROK_API_KEY=

RUN_EVERY_N_MINUTES=60
RUN_EVEN_WHEN_MARKET_IS_CLOSED=false
USE_MANY_MODELS=false
```

### Inicializar as contas

```bash
uv run -m backend.reset
```

### Executar

Em dois terminais:

```bash
# Terminal 1 — o motor (os traders negoceiam)
uv run -m backend.trading_floor

# Terminal 2 — o dashboard
uv run app.py
```

Ou, com o frontend separado:

```bash
uv run uvicorn backend.api:app --port 8000
cd frontend && npm install && npm run dev   # http://localhost:5173
```

> ⚠️ Cada ciclo faz várias chamadas a LLMs e à pesquisa web. Mantém um intervalo razoável (`RUN_EVERY_N_MINUTES`) para controlar custos.

---

## 🧠 Conceitos demonstrados

- **Agentes autónomos** com objetivos e estratégias próprias
- **MCP** — servidores próprios (FastMstdio`
- **Agent-as-tool** — um agente que usa outro agente como ferramenta
- **Memória persistente** entre execuções (grafo de conhecimento em libSQL)
- **Multi-modelo** — vários LLMs através da mesma interface
- **Observabilidade** — tracing personalizado de cada passo dos agentes
- **Arquitetura desacoplada** — motor, base de dados e UIs independentes

---

## ⚠️ Aviso

Projeto educativo. Os traders negoceiam com **dinheiro simulado**. Nada aqui é aconselhamento financeiro.
