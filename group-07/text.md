---
title: How far can you drive on the electricity of 1,000 AI prompts?
authors: Jennifer Ji, Victoria Mezo
---

**Generative AI** feels weightless, yet every answer to a text prompt is computed on physical chips, known as {#0EB5BE|[[**GPUs**|Graphics processing units designed for parallel calculations.]]} [[GPU]], that consume electricity. Our visualisation translates this otherwise invisible consumption into a familiar, everyday experience.

{#EB0000|*How far could an electric car drive on the GPU electricity different AI models need to answer the same 1,000 prompts?*}

Using the [Hugging Face AI Energy Score](https://huggingface.co/spaces/AIEnergyScore/Leaderboard), we compared 62 [[open text-generation models|Models with publicly available files.]] under standardised benchmark conditions, with [[reasoning turned off|Additional reasoning steps are disabled where supported.]] [[reasoning off image]] [[Hugging Face. AI Energy Score v2|https://huggingface.co/blog/sasha/ai-energy-score-v2|type=bibliography]].

We converted their electricity consumption into equivalent driving distances using an {#1A73E8|electric vehicle} [[Electric car]] reference of **20.7 [[kWh|Kilowatt-hour, a unit of energy.]] per 100 km** [[km formula]] [[Weiss et al., 2024. Energy Consumption of Electric Vehicles in Europe|https://doi.org/10.3390/su16177529|type=bibliography]]. Each model follows the same 18.4 km road from {#1A73E8|Mendrisio} [[Mendrisio station]] to {#1A73E8|Lugano} [[Lugano]], calculated using OSRM and [OpenStreetMap](https://www.openstreetmap.org) data.

Our visualisation follows the 19 highest-consuming models. Command R+ travels {#EB0000|**16.55 km**}, stopping 1.85 km before Lugano, while R1-Distill-Qwen-32B stops after just {#EB0000|**177 m**} — a {#EB0000|**94-fold difference**} for the same number of prompts.

Even within this selection, {#EB0000|**8 of the 19 models**} stop within the first 400 metres. Across the full benchmark, {#EB0000|**51 of the 62 models**} stop within this distance.

The route becomes progressively darker as equivalent electricity consumption increases. Numbered markers indicate model rankings, while {#F29CF7|pink}, {#6D4EFD|purple} and {#FB530C|orange} distinguish three hardware classes: single consumer GPU, single cloud GPU and multiple cloud GPUs [[model classes]] [[Hugging Face, 2025. AI Energy Score documentation|https://huggingface.github.io/AIEnergyScore/|type=bibliography]]. Electricity consumption varies considerably even within the same hardware class.

These distances are **calculated equivalents, not actual journeys**. Measurements account only for GPU electricity during [[inference|Using an already trained AI model to generate responses.]], excluding cooling and other data centre consumption. They do not assess answer quality.

[Dataset and calculations](https://docs.google.com/spreadsheets/d/1gV1MIYA_KC-2h9cvhMLrzJ1bjpzuPDZQu6nHo7eDj9E/edit?gid=920061104#gid=920061104) · [Research sources](https://github.com/Master-Interaction-Design-SUPSI/2026-ddd-group-07/blob/main/sources.md).
