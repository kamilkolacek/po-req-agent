# Instructions: PO Requisition Agent

## Prerequisites

- Python 3.10+
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Git

All data in this repo is synthetic. No real company or personal data is needed.

## Setup and run

```bash
git clone https://github.com/kamilkolacek/po-req-agent.git
cd po-req-agent
pip install -r requirements.txt
# put your PO file in data/input/, then:
python src/main.py --input data/input/PO_Synthetic_Dataset.xlsx
pytest
```

Outputs (Excel register, approval queue, error sheet, run summary and audit log) are written under `outputs/` and `reports/`. Approval tiers are Auto (under $5K), Manager ($5K to $25K) and VP ($25K and above).


## Troubleshooting

- Read `README.md` for the architecture and sample outputs, and `CLAUDE.md` for the rules Claude Code follows in this repo.
- Read `HUMAN_IN_THE_LOOP.md` before connecting this agent to real data or external systems.

## License

MIT. See `LICENSE`.
