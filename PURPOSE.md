# PURPOSE: minRLHF

A (somewhat) minimal library for finetuning language models with PPO on
human feedback. Primarily for educational purposes; usable for training up
to ~1B parameter models. Inspired by Andrej Karpathy's minGPT and OpenAI's
Spinning Up.

## Goals

- Stay a minimal, readable teaching implementation of PPO-based RLHF.
- Keep the examples under `examples/` runnable as the primary
  documentation.

## Non-goals

- Production-scale or distributed training; framework features.
- The JAX port and the dependency-free minGPT demo listed under README
  "Future work" are ideas, not active goals.

## Success conditions

- A clean checkout installs with `pip install .` and every module under
  `minRLHF/` is valid, importable Python.
- `examples/huggingface_example.ipynb` runs end to end on a CUDA machine
  and produces the reward/KL logging shown in README.md.
