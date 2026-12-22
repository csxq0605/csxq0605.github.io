---
permalink: /
title: ""
excerpt: ""
layout: home
redirect_from:
  - /about/
  - /about.html
---

## About Me {#about-me}

I am **Wangjie Su**, an undergraduate at [Peking University](https://www.pku.edu.cn/) pursuing a B.S. in **Theoretical and Applied Mechanics** and a double degree in **Intelligent Science and Technology**. My main interests are **AI agents** and **LLM post-training**. I’m particularly interested in how agents learn from tool use, failed attempts, and feedback they can verify.

I built [Nexgent](https://github.com/csxq0605/Nexgent), a desktop agent that coordinates work across parallel threads. It learns from recurring conflicts and missed handoffs by testing one change to the team’s workflow at a time. At Peking University, I used Nexgent throughout the fusion simulation and optimization cycle, from running simulations to checking results and refining the next iteration.

I’m **seeking internships** in AI agents and LLM post-training. I’m also interested in opportunities in robotics, embodied AI, and scientific computing.

> 谁终将声震人间，必长久深自缄默；谁终将亮如闪电，必长久如云漂泊。——尼采

## Research Interest {#research-interest}

- **Reliable AI Agents and Harnesses:** long-horizon memory and context, tool and knowledge integration, multi-agent orchestration, permission control, failure recovery, and evaluation.
- **LLM Post-Training:** selecting agent trajectories for supervised fine-tuning, reinforcement learning with verifiable rewards, and evaluation on held-out tasks.
- **Scientific Workflows:** agents that plan, execute, inspect, and reproduce simulation or experimental pipelines while keeping state and tool traces auditable.
- **Robotics and Embodied AI:** grounding ReAct-style reasoning in multimodal perception, sensor streams, world models, and physical action to form perception–planning–action–feedback loops.

## News {#news}

- *2026.06*: Joined **Hangzhou Yuanxi Technology** as an independent project lead and one of the startup's first technical team members.
- *2026.03*: Joined the **AI + Fusion Energy Series Project** at Peking University.
- *2025.09*: Received the **National Scholarship** and was named a Merit Student of Peking University.

## Education {#education}

{% include home/timeline.html items=site.data.education quiet=true %}

<p class="tl-note"><strong>GPA:</strong> 3.818/4.0. Selected courses include Machine Learning, Multimodal Artificial Intelligence, and Reinforcement Learning. See my <a href="/cv/">CV</a>.</p>

## Experience {#experience}

{% include home/timeline.html items=site.data.experience %}

{% if site.data.publications.size > 0 %}
## Publications {#publications}

{% include home/publications.html %}
{% endif %}

## Projects {#projects}

{% include home/projects.html %}

## Honors {#honors-and-awards}

- *2025*: National Scholarship and Merit Student, Peking University.
- *2025*: Second Prize, Beijing Division, National College Student Mathematical Modeling Competition.
- *2024*: Outstanding Learning Award and Third Scholarship, Peking University.
- *2024*: First Prize, Beijing College Student Mathematics Competition.
