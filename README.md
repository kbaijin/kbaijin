# Jin Bai · 白金

**Geometry-aware computer vision and AI agents for Earth observation**

[Academic homepage](https://kbaijin.github.io/) · [Email](mailto:baijin25@mails.ucas.ac.cn) · [ORCID](https://orcid.org/0009-0006-5652-4403)

I’m pursuing a master’s in Computer Technology at the [University of Chinese Academy of Sciences (UCAS)](https://www.ucas.ac.cn/), School of Space Exploration. I conduct research at the [CAS Technology and Engineering Center for Space Utilization (CSU)](http://english.csu.cas.cn/) and received the **2026 National Scholarship**.

As a research intern with THUNLP at Tsinghua University and Qiyuan Lab, I work on remote-sensing foundation models and AI agents.

I’m looking for a **full-time research internship in Beijing (3–6 months)** in AI agents, reinforcement learning, or multimodal models. I’m also exploring **Ph.D. opportunities for fall 2028**.

<details>
<summary>中文简介</summary>

我在[中国科学院大学（UCAS）](https://www.ucas.ac.cn/)星际航行学院攻读计算机技术硕士（**2026年国家奖学金**），并在[中国科学院空间应用工程与技术中心（CSU）](http://english.csu.cas.cn/)开展研究。我在清华大学 THUNLP 与启元实验室担任科研实习生，研究遥感基础模型与 AI 智能体。

我的研究关注几何感知视觉和地球观测智能体。作为第一作者，我在 [FGOS-Net](https://arxiv.org/abs/2603.28503)（ECCV 2026）中研究如何保留细长结构的连通性，也在 [GeoCooker](https://kbaijin.github.io/#geocooker) 中探索如何用训练实验改进遥感模型。我是 [EarthArena](https://kbaijin.github.io/#eartharena) 的共同第一作者，研究如何依据答案、产物和执行证据评测科学智能体。

我正在寻找**北京地区 3–6 个月的全职科研实习**，方向为 AI 智能体、强化学习或多模态模型。我也在关注 **2028 年秋季入学的博士机会**。

</details>

## Selected research

### Computer vision

- **FGOS-Net** · *ECCV 2026 · First author*<br>
  Aligns the scan order with the geometry of thin structures to keep them connected during segmentation.<br>
  **[Code](https://github.com/kbaijin/FGOS-Net)** · [arXiv](https://arxiv.org/abs/2603.28503) · [ECCV poster](https://eccv.ecva.net/virtual/2026/poster/5356)

- **IP-SAM** · *ECCV 2026 · Second author*<br>
  Generates prompts internally to segment camouflaged objects and polyps without a user prompt at inference.<br>
  **[Code](https://github.com/zhang1huiyao/IP-SAM)** · [arXiv](https://arxiv.org/abs/2603.27250) · [ECCV poster](https://eccv.ecva.net/virtual/2026/poster/5354)

### Earth observation agents

- **[GeoCooker](https://kbaijin.github.io/#geocooker)** · *Submitted to CVPR 2027 · First author*<br>
  Uses EO-UCT tree search and training feedback to choose which changes to a remote-sensing model to test next.

- **[EarthArena](https://kbaijin.github.io/#eartharena)** · *Submitted to CVPR 2027 · Co-first author*<br>
  Benchmarks agents on 129 interdependent tasks from 36 Earth-observation studies, with expert-reviewed rubrics for answers, intermediate artifacts, and execution evidence.

- **[TerraWeave](https://kbaijin.github.io/#terraweave)** · *Under review at ICLR 2027 · First author*<br>
  Learns policies and reusable skills from verified tool execution in multi-step Earth-observation workflows.

<details>
<summary>Additional research · Fluxamba and M²F-SAM</summary>

- **[Fluxamba](https://arxiv.org/abs/2601.17288)** · *arXiv 2026 · Under review · First author*<br>
  Follows the topology of geological lineaments when segmenting them in multisource remote-sensing data.
- **[M²F-SAM](https://kbaijin.github.io/#publications)** · *4th China Space Science Assembly, 2025*<br>
  Combines global context and local detail to segment lunar lineaments.

</details>

## Open source

**RSMeM** · *Core contributor*

RSMeM is a remote-sensing agent that runs multi-step geospatial analyses and reuses lessons from failed attempts. The project won **second prize** in the Open Source GeoAI Practice Challenge at IEEE APGRSS 2026.

**[Code](https://github.com/AI9Stars/RSMeM)** · [Live demo](https://modelscope.cn/studios/wbx929/RSMeM) · [ACL 2026 paper](https://aclanthology.org/2026.acl-long.1519/)
