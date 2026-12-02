---
title: "About."
permalink: /about/
layout: single
author_profile: true
---

I am a PhD candidate in **Information Systems and Management** at **Carnegie Mellon University**'s Heinz College, where I am very fortunate to be advised by [Professor Peter Zhang](https://www.andrew.cmu.edu/user/yunz2/). My research is about **making smart decisions under uncertainty with AI**. I use AI to make better decisions, and I use decision-making methods to make AI work better.

## Core: decision making under uncertainty

Real decisions are made before we know what will happen. My methods come from **stochastic programming** (optimizing the average outcome over possible futures) and **distributionally robust optimization** (optimizing for the worst case among probability models that fit the data). The goal is plans that hold up when the data is limited and that scale to real problem sizes.

My main application is transportation. With Eojin Han and Peter Zhang, I design on-demand transit service: how to split a city into service districts, how many vehicles each district needs, and when vehicles should leave, all while demand is uncertain. In Pittsburgh simulations, these designs cut riders' total time and vehicle travel compared with fixed-route service. A paper on autonomous vehicle fleet sizing and district design is under review at *Transportation Research Part B*.

## AI for decision making and optimization

Writing an optimization model by hand takes expert time. I study **LLM agents that read a problem in plain words, write the optimization model, and solve it**. On Apple's central operations research team, I built and deployed a self-improving agent of this kind. I also wrote a [scoping review of LLM agents for optimization modeling]({{ "/or-agents-survey/" | relative_url }}), which finds that reported benchmark scores are hard to compare and that accuracy drops sharply on large, realistic problems.

Trust matters when AI makes or supports decisions. With colleagues in our department, I have studied whether LLMs keep their answers consistent across a conversation (ACL Findings 2025), how LLMs can use their own confidence, and how LLMs behave in multi-turn interactions.

## Optimization for AI

Running AI systems costs money and time, so using them well is itself a decision problem. I work on **confidence-based routing between LLM judges**: a cheap model answers first, and the question goes to a stronger model only when the cheap one is unsure, with fees and latency counted explicitly. I also study **scaling laws for multi-epoch pretraining**, which describe how model quality changes when training data has to be reused for several passes, to help decide how to spend a fixed compute budget.

## Industry

- **Apple**, central operations research team: built an LLM agent that formulates and solves optimization models, and a manufacturing-planning tool that reduced backlog by over 25% against the existing heuristic on real data.
- **Cardinal Operations** (developer of the COPT solver): reformulated vehicle duty scheduling as a mixed-integer program, cutting solve time by 43%.

## Background

- **PhD**, Information Systems and Management, Carnegie Mellon University, 2023 – present (advised by [Professor Peter Zhang](https://www.andrew.cmu.edu/user/yunz2/))
- **MS**, Applied Mathematics & Operations Research (double degree), University of Michigan, 2021 – 2023
- **BE**, Industrial Engineering, Xi'an Jiaotong University, 2017 – 2021

## Contact

The fastest way to reach me is by [email](mailto:ydmiao@cmu.edu).
