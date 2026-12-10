---
title: A click feels weightless
authors: Chiara Giancamilli, Lars Müller
---

At a wedding in China, a bride gives her groom a gaming **graphics processing unit (GPU)**, and he bursts into tears of joy [[wedding gift|https://www.youtube.com/watch?v=w7xjU-sfb0Q]]. The same kind of chip makes every AI image and video, in data centres [[h100 gpu]] [[how they are made|https://www.youtube.com/watch?v=iv-5mZ_9CPY]]. We never see them, but their neighbours hear them [[listen|https://www.youtube.com/watch?v=gc5XZJfF0kQ]]. A click feels weightless. Behind it: real chips, real power, real emissions [[data centre rack]] [[server sound]]. No tears of joy for the planet. **For us, this is where the materiality of AI hides: in speed.** To make AI faster, providers split one job across 2, 4 or 8 GPUs.

*AI is here to stay. But is the speed always worth the electricity?*

We used the [ML.ENERGY Benchmark v3](https://ml.energy/leaderboard) [[Chung et al., 2025. The ML.ENERGY Benchmark|https://arxiv.org/abs/2505.06371|type=bibliography]]: energy and time per output for 7 image and 5 video models on NVIDIA's H100 (2022) and B200 (2024) [[b200 rack]]. Each chip is compared with itself on 1 GPU [[method|GPU electricity only.|type=note]].

For images, more GPUs mostly buy electricity, not speed. In {#8C4A5E|**energy waste**}, they even slow the job down: SANA 1.5 4.8B on 8 B200 GPUs needs **9.1 times** the electricity and twice the time. The other image models mostly land in {#E07B39|**power guzzler**}: a few seconds saved for up to 2.4 times the electricity; the GPUs are busy coordinating. Newer is not greener: on 8 GPUs, all 7 image models need 11–32 % more electricity on the B200 than the H100. All videos land in {#2E8B6E|**eco mode**}. HunyuanVideo is ready in 3.5 minutes instead of 23, for 22 % more electricity, almost four smartphone charges [[US EPA. GHG Equivalencies|https://www.epa.gov/energy/greenhouse-gas-equivalencies-calculator|type=bibliography]].

More GPUs always cost more electricity, but only big jobs gain real time. With data centre electricity set to double by 2030 [[IEA, 2025. Energy and AI|https://www.iea.org/reports/energy-and-ai|type=bibliography]]: {#2E8B6E|**share the big jobs, not the small ones.**}
