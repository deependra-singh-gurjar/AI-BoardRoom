# AI Boardroom

AI Boardroom is now configuration-driven and provider-agnostic.

## What is configurable

- Active provider (`config/providers.yaml`)
- Per-agent provider and model routing (`config/providers.yaml`)
- Enabled board agents and execution behavior (`config/board.yaml`)
- Agent instructions and output schema hints (`agents/*.yaml`)

No Python source edit is required to switch providers or models.

## Environment setup

Create `.env` from `.env.example` and fill only the provider credentials you use.

```bash
cp .env.example .env
```

## CLI

Interactive mode:

```bash
python main.py
```

Single idea:

```bash
python main.py --idea "AI startup for compliance automation"
```

Batch mode:

```bash
python main.py --idea-file ideas.txt
```

## Streamlit UI

```bash
streamlit run app.py
```

## Outputs

`run_boardroom()` writes reports under:
- `reports/markdown/`
- `reports/json/`
- `reports/pdf/` (only when `generate_pdf: true`)

Enable or disable report formats in `config/board.yaml`.
# AI-BoardRoom
