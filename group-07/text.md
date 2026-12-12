---
title: How far can you drive on the electricity of 1,000 AI prompts?
authors: Jennifer Ji, Victoria Mezo
---

**Generative AI** models require different amounts of electricity to answer the same prompts. Our visualisation translates these differences into equivalent driving distances.

{#EB0000|*How far could an electric car drive on the GPU electricity different AI models need to answer the same 1,000 prompts?*}

Using the [Hugging Face AI Energy Score](https://huggingface.co/spaces/AIEnergyScore/Leaderboard), we compared 62 [[open text-generation models|Models with publicly available files]] under standardised conditions, with [[reasoning turned off|Additional reasoning steps are disabled where supported]] [[reasoning off image]] [[Hugging Face. AI Energy Score v2|https://huggingface.co/blog/sasha/ai-energy-score-v2|type=bibliography]].

Our [dataset and calculations](https://docs.google.com/spreadsheets/d/1gV1MIYA_KC-2h9cvhMLrzJ1bjpzuPDZQu6nHo7eDj9E/edit?gid=920061104#gid=920061104) convert {#0EB5BE|[[GPU|Graphics processing unit designed for parallel calculations]]} [[GPU]] electricity into driving distances using an {#1A73E8|electric car} consumption reference of **20.7 kWh per 100 km** [[km formula]] [[Weiss et al., 2024. Energy Consumption of Electric Vehicles in Europe|https://doi.org/10.3390/su16177529|type=bibliography]], along an 18.4 km road from {#1A73E8|Mendrisio} to {#1A73E8|Lugano} [[Electric car]].

The visualisation presents the 19 highest-consuming models. Command R+ travels {#EB0000|**16.55 km**}, while R1-Distill-Qwen-32B travels only {#EB0000|**177 m**}, a 94-fold difference. Eight selected models stop within 400 metres, compared with 51 across the full benchmark.

Colours distinguish three hardware classes: {#F29CF7|single consumer GPU}, {#6D4EFD|single cloud GPU} and {#FB530C|multiple cloud GPUs} [[model classes]] [[Hugging Face, 2025. AI Energy Score documentation|https://huggingface.github.io/AIEnergyScore/|type=bibliography]]. Across all 62 models, their average distances are 74 m, 699 m and 5.71 km, respectively.

Although average consumption increases across hardware classes, individual models do not consistently follow this pattern. Granite-4.0-h-tiny (single consumer GPU) travels **395.3 m**, more than twice the distance of R1-Distill-Qwen-32B (multiple cloud GPUs). Electricity consumption also depends on architecture, workloads and software ([model research sources](https://github.com/Master-Interaction-Design-SUPSI/2026-ddd-group-07/blob/main/sources.md)) [[Fernandez et al., 2025. Energy Considerations of Large Language Model Inference and Efficiency Optimizations|https://arxiv.org/abs/2504.17674|type=bibliography]].

These distances are **calculated equivalents, not actual journeys**. Measurements include only GPU electricity during [[inference|Using a trained model to generate responses]], excluding other data centre consumption. The selected data do not establish differences between prompt types or assess answer quality.
