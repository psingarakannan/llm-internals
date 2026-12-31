# LLM Internals

Learning how large language models work by building up from the basics of neural networks: one neuron first, a small GPT at the end.

## Path

1. **Neural network basics**: neurons, loss, gradient descent, backpropagation
2. **Training in practice**: PyTorch, optimizers, initialization, normalization
3. **Language modelling**: bigrams, embeddings, tokenization
4. **Transformers**: attention, positional information, a small GPT
5. **Modern LLMs**: sampling, KV cache, fine-tuning, alignment

The full checklist is in [docs/roadmap.md](docs/roadmap.md).

## Layout

| Path | What it is |
|------|------------|
| `docs/roadmap.md` | Topics in order, with a small build for each phase |
| `PROJECT_INSTRUCTIONS.md` | Tutor instructions shared by Claude chat and Claude Code |
| `CLAUDE.md` | Claude Code setup and repo conventions |
| `AGENTS.md` | Codex setup, which points to the two files above |

Code and notes go in one folder per phase, such as `01-neural-network-basics/`, added as each phase starts.

## Using it with Claude

- **Claude Code** (terminal, desktop app or claude.ai/code): open this repo. `CLAUDE.md` loads automatically.
- **Claude chat** (a claude.ai Project): paste `PROJECT_INSTRUCTIONS.md` into the Project's instructions and add this repo as knowledge through GitHub. Re-sync it after pushing changes.

This repo is the source of truth for both.

## Using it with Codex

Run `codex` from the repo root. `AGENTS.md` loads automatically and sends Codex to the same rules Claude uses.
