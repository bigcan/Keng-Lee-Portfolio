# Keng Lee — portfolio

Career-changing engineer (B.A.Sc., UBC). After 25 years in semiconductor and medical-device commercial leadership, I started learning AI in 2024 and pivoted full-time into applied reinforcement learning.

This repo is a public-facing summary of work I've been doing on my own. Most of it lives in private repos — the trading code is proprietary — but the design decisions and lessons are not. If you're a reviewer for a role and want a live walk-through of any of the codebases, email me: bigcan@gmail.com.

---

## 1. Multi-asset RL trading platform — 2024 to present

A reinforcement-learning trading system running paper-money agents across crypto perpetuals, futures, and CFDs. Stable Baselines 3 agents on PyTorch, training in custom Gymnasium environments, deployed in Docker containers with monitoring.

### What I learned building it (and why I think it generalizes beyond trading)

**The agent isn't the interesting part — the environment is.** Most of my early work focused on RL algorithms — SAC vs PPO vs IQN. Most of my later work focused on environment design: how state is represented, how rewards are shaped, what the agent can and can't observe, where the train/deploy gap hides. The agent's behavior is downstream of these decisions. Reward shape, distribution shift between training and deployment, and the structure of the observation space determine almost everything. RL algorithm choice is a much smaller knob than it looks from the outside.

**Pipeline gates, not just notebooks.** The training pipeline has explicit, validated stages:

```
data prep → HPO → multi-seed training → walk-forward → recent-OOS → paper deploy
```

Each stage produces one canonical artifact (a single Weights & Biases run, a single decision). You cannot promote between stages without a config check. This sounds bureaucratic, but it is the only way I've found to keep myself honest in a domain where it is very easy to fool yourself.

**The failure modes are quiet.** Data that leaks information from the future. Training metrics that look great because of a single configuration choice nobody questioned. Reward terms that drift when you optimize them too hard. Profit-factor calculations that double-count under shorts. None of these throw errors. The codebase is full of guardrails for the failure modes I learned the hard way.

**Deployment is a privilege, not a default.** A backtest that looks compelling does not earn live capital. Agents run on paper money until I can verify them out-of-sample on a regime I haven't seen yet. I think this is the same discipline AI safety asks for, applied to a much smaller domain.

### What I'm still working on

The gap between paper-trading performance and what a live capital deployment would actually require. Slippage modeling, execution friction, and adversarial market microstructure are easy to underweight in a backtest. I have not crossed that line yet, and I am not sure when I will.

### Stack

Python, PyTorch, Stable Baselines 3, Gymnasium, Optuna, Weights & Biases, Docker, Prometheus, Grafana.

---

## 2. PRISM — forecasting and regime-detection service — 2025 to present

A real-time time-series forecasting and regime-detection service. Combines LSTM, XGBoost, and Gaussian-mixture HMM models. Produces quantile forecasts and regime-conditional position-sizing signals, exposed as a REST API. Designed as a feature provider for the RL platform above, but works standalone.

**Why three model families?** Each captures a different aspect of the underlying process. LSTMs catch short-horizon temporal structure. XGBoost handles cross-sectional and engineered features. HMMs partition the regime space (price and volatility separately, with a composite regime matrix on top). Combining them is more robust than any single model, especially across changing conditions.

Validated out-of-sample with statistically significant predictive signal across major crypto and equity index assets at hourly and daily frequencies, with explicit guardrails against lookahead bias.

### Stack

Python, PyTorch, XGBoost, hmmlearn, FastAPI, PostgreSQL, Docker.

---

## 3. OpenClaw deployment — 2025

I run my own self-hosted instance of OpenClaw — the open-source personal AI agent framework. Not original work; the point is to stay current on frontier agent architectures by running them, not just reading about them.

---

## What I want to do next

I'm applying to the Anthropic Fellows Reinforcement Learning workstream. The work I've been doing on my own — environment design, reward shaping, train/deploy distribution shift, operational reliability — sits exactly where applied RL meets AI safety. I want to redirect this engineering capacity from financial RL toward problems that matter beyond P&L: building RL environments for safety-relevant tasks, environments that improve Claude's capabilities, and research on RL algorithms.

---

## Contact

- Email: bigcan@gmail.com
- LinkedIn: [linkedin.com/in/keng-lee-67141a1](https://linkedin.com/in/keng-lee-67141a1)
- Based in Fremont, California
- Canadian and Taiwanese citizen, US permanent resident