# Multi-Agent Systems Examples

Practical notebooks to learn core LangGraph agent patterns, with support for both:
- OpenAI API (`OPENAI_API_KEY`)
- Azure OpenAI (`AZURE_OPENAI_*`)

## 1) Create a virtual environment (recommended)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

## 2) Install dependencies

```bash
pip install -r requirements.txt
```

## 3) Configure environment variables

Copy the template:

```bash
cp .env.example .env
```

### Option A: OpenAI API key (default and easiest)

```env
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-your-openai-api-key-here
OPENAI_MODEL=gpt-5-nano
```

### Option B: Azure OpenAI

```env
LLM_PROVIDER=azure
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=gpt-5-nano
AZURE_OPENAI_API_VERSION=2024-12-01-preview
AZURE_OPENAI_API_KEY=your-azure-openai-api-key
```

Notes:
- `LLM_PROVIDER=openai` keeps the original flow for users with a standard OpenAI key.
- `LLM_PROVIDER=azure` switches notebooks to Azure OpenAI (deployment-based calls).
- For Azure mode, notebooks accept `AZURE_OPENAI_API_KEY` or fallback to `OPENAI_API_KEY`.

## 4) Run notebooks

```bash
jupyter lab
```

Then open and run:
- `01-chain.ipynb`
- `02-re-act.ipynb`
- `03-router.ipynb`
- `04-supervisor.ipynb`
- `05-plan-and-execute.ipynb`

## Notebook summary

- `01-chain.ipynb`: Linear chain pattern with messages, one LLM call, and tool binding.
- `02-re-act.ipynb`: ReAct loop (reason-act-observe) with iterative tool use.
- `03-router.ipynb`: Routing pattern that decides between direct answer vs tool execution.
- `04-supervisor.ipynb`: Multi-agent supervisor that delegates tasks to specialist agents.
- `05-plan-and-execute.ipynb`: Planner + executor workflow with replanning until completion.

## Presentation

- Drive link: `PASTE_DRIVE_PRESENTATION_URL_HERE`

## Authors

- Pablo Posada (Deus)
- Bruno Cabado (Deus)
