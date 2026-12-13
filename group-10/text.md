---
title: A click feels weightless
authors: Chiara Giancamilli, Lars Müller
---

At a wedding, a bride gives her groom a gaming **graphics processing unit (GPU)** [[explained|https://www.youtube.com/watch?v=mwDPb3T8bOQ]], and he bursts into tears of joy [[wedding gift]]. The same kind of chip does not evoke tears of joy for the planet. Such chips generate AI images and videos in data centres [[h100 gpu]] [[how they are made|https://www.youtube.com/watch?v=iv-5mZ_9CPY]]. We don't see them, but the environment does. To us, a click feels weightless. Behind it: real chips, real power, real emissions [[data centre rack]] [[server sound]]. **For us, this is where the materiality of AI hides: in speed.** Providers can run a job on 1 GPU or, for speed, split it across 2, 4 or 8.

*AI is here to stay. But is the speed always worth the electricity?*

We used the [ML.ENERGY Benchmark v3](https://ml.energy/leaderboard) [[Chung et al., 2025. The ML.ENERGY Benchmark|https://arxiv.org/abs/2505.06371|type=bibliography]]. [Our dataset](https://docs.google.com/spreadsheets/d/1kCnvcm6_ysAd6M5bM4ClSQVuMl6FivTLt672u8_3rJM/edit?usp=sharing): energy and time per output for 7 image and 5 video models on NVIDIA's H100 (2022) and B200 (2024) [[b200 rack]]. Each chip is compared with itself on 1 GPU [[method|GPU electricity only.|type=note;color=#436894]].

Both SANA image models land in {#8C4A5E|**energy waste**}: slower and hungrier, up to **9.1 times** the electricity and twice the time. The other five gain only seconds, for up to 4.3 times the electricity. Most setups land in {#E07B39|**power guzzler**}. Only some, like FLUX.1-dev on 2 or 4 GPUs, reach {#2E8B6E|**eco mode**}. All videos land in {#2E8B6E|**eco mode**}. HunyuanVideo is ready in 3.4 minutes instead of 23, for 21 % more electricity, more than three smartphone charges [[US EPA. GHG Equivalencies|https://www.epa.gov/energy/greenhouse-gas-equivalencies-calculator|type=bibliography]]. The B200 is faster where splitting helps, and on 1 GPU it uses 14–20 % less electricity for 6 of 7 image models.

More GPUs always use more electricity, but only big jobs gain real time. With data centre electricity set to double by 2030 [[IEA, 2025. Energy and AI|https://www.iea.org/reports/energy-and-ai|type=bibliography]]: {#2E8B6E|**share the big jobs, not the small ones.**}
