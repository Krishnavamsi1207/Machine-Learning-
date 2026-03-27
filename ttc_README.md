# Test-Time Compute & Chain-of-Thought Reasoning


> Beyond-course topic covering how modern LLMs (o1, R1) scale inference compute to improve reasoning.

## Contents

| File | Description |
|---|---|
| `ttc_tutorial.docx` | Full tutorial with figures, derivations, and exercises |
| `ttc_tutorial.ipynb` | Jupyter notebook with runnable CoT, self-consistency, and PRM code |
| `README.md` | This file |
| `LICENSE` | MIT licence |

## Quick Start

```bash
cd ttc-tutorial
pip install numpy matplotlib jupyter
jupyter notebook ttc_tutorial.ipynb
```

## Topics Covered

- Test-time compute (TTC) vs training compute scaling
- Chain-of-Thought prompting (zero-shot and few-shot)
- Self-consistency majority voting
- Tree-of-Thought deliberate search (BFS/DFS/MCTS)
- Process Reward Models (PRMs) vs Outcome Reward Models (ORMs)
- o1 and DeepSeek-R1: RL + TTC reasoning models

## Accessibility

- Colourblind-safe cyan/amber palette throughout
- All figures include alt-text in notebook Markdown cells
- Distinct line styles on all multi-series plots
- Hatch patterns on all bar charts

## References

See tutorial and notebook for full citations with DOIs/arXiv links.

## Licence

MIT — see [LICENSE](LICENSE)
