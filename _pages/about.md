---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 📜 Biography
I am a researcher in Alaya Lab, collaborating closely with Dr. [Kaipeng Zhang](https://kpzhang93.github.io/).
I received my Ph.D. degree in 2025 from Beijing Institute of Technology (BIT), won Excellent PhD Student Dissertation Award of BIT, advised by Prof. [Yuwei Wu](https://wu-yuwei-bit.github.io/) and Prof. [Yunde Jia](https://scholar.google.com/citations?user=Sl6TV7gAAAAJ&hl=zh-CN);
Master degree in 2020 from Northeastern University supervised by Prof. [Shukuan Lin](http://www.cse.neu.edu.cn/2019/0303/c6664a159411/page.htm);
and Bachelor degree in 2017 from Harbin University of Science and Technology.

My research area lies at:
- World Model
- Video Generation
- Internet-Augmented Generation
- Compositional Generalization

<p style="color:red;"><strong>Hiring!</strong></p>
We are actively recruiting research interns in the areas of world models, game generation, and game rendering (UE, blender).  
If you are interested, please feel free to reach out via email (can be found below the avatar on the left).

<span class='anchor' id='-xl'></span>

# 🎓 Education
- *2020.09 - 2025.03*, <a href="https://www.bit.edu.cn/"><img class="png" src="/images/BIT_logo.png" width="23pt"></a> Ph.D. in CS, Beijing Institute of Technology, Beijing, China
- *2017.09 - 2020.01*, <a href="https://www.neu.edu.cn/"><img class="png" src="/images/NEU_logo.png" width="23pt"></a> Master in CS, Northeastern University, Shenyang, Liaoning, China
- *2013.09 - 2017.06*, <a href="https://www.hrbust.edu.cn/"><img class="png" src="/images/HRBUST_logo.png" width="23pt"></a>  Bachelor in CS, Harbin University of Science and Technology, Harbin, Heilongjiang, China
 
<span class='anchor' id='-news'></span>

# 🔥 News
- [Dec'2026] **Two** papers are accepted by <u>ICLR 2027</u>.
- [Oct'2026] We release **[MeshAxiom](https://alaya-lab.github.io/MeshAxiom/)**, an agent-native 3D foundation stack for programmable worlds.
- [Sep'2026] **One** paper is accepted by <u>NeurIPS 2026</u>.
- [Sep'2026] We release **[AlayaVista](https://arxiv.org/abs/2609.14462)**, a camera-controllable streaming world model that evolves panoramic latent states and renders high-fidelity perspective videos.
- [Aug'2026] **Two** papers (2 main) are accepted by <u>EMNLP 2026</u>.
- [Aug'2026] We release the **v1.1 full technical report** of **[AlayaWorld](https://arxiv.org/abs/2608.13492)**.
- [Aug'2026] We release **[Alaya-EVOKE](https://arxiv.org/abs/2608.13546)**, an interactive world model with externalized persistent memory that enables long-horizon, endless-world generation at bounded computational cost.
- [Jul'2026] We release the **full technical report** of **[AlayaWorld](https://arxiv.org/abs/2607.18367)**.
- [Jul'2026] **One** paper is accepted by <u>SIGGRAPH Asia 2026</u>.
- [Jul'2026] We release **[AlayaWorld](https://alaya-lab.github.io/AlayaWorld/)**, an interactive autoregressive world model with real-time camera control, prompt switching, and long-horizon memory consistency.
- [Jun'2026] **Four** papers are accepted by <u>ECCV 2026</u>.
- [Jun'2026] **One** paper is accepted by <u>TMLR 2026</u>.
- [May'2026] **One** paper is accepted by <u>ICML 2026</u>.
- [Apr'2026] **Two** papers (1 main, 1 findings) are accepted by <u>ACL 2026</u>.
- [Feb'2026] **Four** papers (3 main, 1 findings) are accepted by <u>CVPR 2026</u>.
- [Jan'2026] **One** paper is accepted by <u>ICLR 2026</u>.
- [Jan'2026] **One** paper is accepted by <u>WWW 2026</u>.
- [Dec'2025] **Two** papers are accepted by <u>AAAI 2026</u>.
- [Sep'2025] **One** paper is accepted by <u>NeurIPS 2025</u>.
- [Aug'2025] **One** paper (1 main) is accepted by <u>EMNLP 2025</u>.
- [Apr'2025] **One** paper is accepted by <u>IJCAI 2025</u>.
- [Feb'2025] **One** paper (1 oral) is accepted by <u>CVPR 2025</u>.
- [Jan'2025] **One** paper is accepted by <u>ICLR 2025</u>.
- [Dec'2024] **One** paper is accepted by <u>AAAI 2025</u>.
- [Sep'2024] **Two** papers (1 spotlight) are accepted by <u>NeurIPS 2024</u>.
- [Sep'2024] **One** paper (1 main) is accepted by <u>EMNLP 2024</u>.
- [Jul'2024] **One** paper is accepted by <u>ECCV 2024</u>.
- [Feb'2023] **One** paper is accepted by <u>CVPR 2023</u>.
- [Dec'2021] **One** paper is accepted by <u>AAAI 2022</u>.

<span class='anchor' id='-report'></span>

# 🚀 Technical Report

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Technical Report</div><div class="video-thumb fitvidsignore" onclick="openMp4Modal('https://alaya-lab.github.io/AlayaVista/assets/AlayaVista_intro_homepage_music.mp4')"><video src="https://alaya-lab.github.io/AlayaVista/assets/AlayaVista_intro_homepage_music.mp4" title="AlayaVista demo" autoplay muted loop playsinline preload="metadata"></video><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **AlayaVista: Streaming World Modeling from Panoramic States to Perspective Video**
  - Jiaming Tan, Mingliang Zhai, Zhen Li, Yuwei Wu, `Chuanhao Li`, and Kaipeng Zhang.
  - (`Chuanhao Li` as **Project Lead** and **Corresponding Author**)
  - [Technical Report] [[paper]](https://arxiv.org/abs/2609.14462) [[homepage]](https://alaya-lab.github.io/AlayaVista/) [[video]](https://alaya-lab.github.io/AlayaVista/assets/AlayaVista_intro_homepage_music.mp4) [[code]](https://github.com/AlayaLab/AlayaVista)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Technical Report</div><div class="video-thumb fitvidsignore" onclick="openVideoModal('QX7PBBaBGdc')"><iframe src="https://www.youtube.com/embed/QX7PBBaBGdc?autoplay=1&mute=1&loop=1&playlist=QX7PBBaBGdc&controls=0&showinfo=0&modestbranding=1&rel=0&playsinline=1" title="Alaya-EVOKE demo" allow="autoplay; encrypted-media"></iframe><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **Alaya-EVOKE: From Linear-Scaling Supervision to Endless World**
  - Yuanyang Yin, Gongxuan Wang, Yifan Zhan, `Chuanhao Li`, Kaipeng Zhang, and Feng Zhao.
  - (`Chuanhao Li` as **Project Lead**)
  - [Technical Report] [[paper]](https://arxiv.org/abs/2608.13546) [[homepage]](https://evoke-world.github.io/Evoke/) [[youtube]](https://www.youtube.com/watch?v=QX7PBBaBGdc) [[code]](https://github.com/AlayaLab/Evoke)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Technical Report</div><div class="video-thumb fitvidsignore" onclick="openVideoModal('n0jIEg7taTI')"><iframe src="https://www.youtube.com/embed/n0jIEg7taTI?autoplay=1&mute=1&loop=1&playlist=n0jIEg7taTI&controls=0&showinfo=0&modestbranding=1&rel=0&playsinline=1" title="AlayaWorld demo" allow="autoplay; encrypted-media"></iframe><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **AlayaWorld: Long-Horizon and Playable Video World Generation**
  - Alaya Lab
  - (`Chuanhao Li` as **Project Lead** and **Core Contributor**)
  - [Technical Report] [[intro report]](https://arxiv.org/abs/2607.06291) [[full report v1.0]](https://arxiv.org/abs/2607.18367) [[full report v1.1]](https://arxiv.org/abs/2608.13492) [[homepage]](https://alaya-lab.github.io/AlayaWorld/) [[youtube]](https://www.youtube.com/watch?v=n0jIEg7taTI) [[code]](https://github.com/AlayaLab/AlayaWorld)
</div>
</div>

<span class='anchor' id='-arxiv'></span>

# ⚡ Preprint
<p style="color:red;"><strong>* indicates equal contribution, 📧 indicates corresponding author</strong></p>
<!-- <p style="color:blue;"><strong> + indicates corresponding author</strong></p> -->
<!-- <span style="color:blue;">+</span> -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><div class="video-thumb fitvidsignore" onclick="openMp4Modal('https://alaya-lab.github.io/WorldRuler/assets/videos/hero-combat-v2-20261117.mp4')"><video src="https://alaya-lab.github.io/WorldRuler/assets/videos/hero-combat-v2-20261117.mp4" poster="https://alaya-lab.github.io/WorldRuler/assets/images/hero-combat-v2-20261117.webp" title="WorldRuler demo" autoplay muted loop playsinline preload="metadata"></video><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **WorldRuler: Interactive World Modeling under Configurable Rules**
  - Mingliang Zhai, `Chuanhao Li`📧, Jiaming Tan, Zhen Li, Yuwei Wu, Yunde Jia, Zian Meng, Yuanyang Yin, and Kaipeng Zhang.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2611.24869) [[homepage]](https://alaya-lab.github.io/WorldRuler/) [[code]](https://github.com/AlayaLab/WorldRuler) [[data]](https://huggingface.co/datasets/AlayaLab/RuleVerse)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><div class="video-thumb fitvidsignore" onclick="openMp4Modal('https://lightchaserx.github.io/assets/pub/2026/meshaxiom/Yu2026MeshAxiom.mp4')"><video src="https://lightchaserx.github.io/assets/pub/2026/meshaxiom/Yu2026MeshAxiom.mp4" title="MeshAxiom demo" autoplay muted loop playsinline preload="metadata"></video><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds**
  - Yonghao Yu, Ruihan Yu, Sho Kuno, Muyao Niu, Yu-Ju Tsai, Zheng-Hui Huang, Fengbo Lan, Guixu Lin, Runyi Li, `Chuanhao Li`, Ming-Hsuan Yang, Kaipeng Zhang📧, and Zhixiang Wang📧.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2611.36484) [[homepage]](https://alaya-lab.github.io/MeshAxiom/) [[code]](https://github.com/AlayaLab/MeshAxiom) [[model]](https://huggingface.co/AlayaLab/MeshAxiom-Base)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/thumbnail/2026-arxiv-marionette.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Marionette: Predicting World States, Rendering Geometry, Painting Appearance**
  - Zian Meng, Zhen Li, `Chuanhao Li`, Qiang Li, and Kaipeng Zhang.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2608.14530) [[homepage]](https://alayalab.github.io/Marionette/) [[code]](https://github.com/AlayaLab/Marionette)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/thumbnail/2026-arxiv-zeroth.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Beyond the Capability Boundary: Zeroth-Order Optimization for Self-Evolving LLM Agents**
  - Bingzhen Liu, Xiaomeng Fan, Yuwei Wu, Zhi Gao, Mingyang Gao, `Chuanhao Li`, and Yunde Jia.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2608.09292)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/thumbnail/2026-arxiv-agenticsts.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **AgenticSTS: A Bounded-Memory Testbed for Long-Horizon LLM Agents**
  - Xiangchen Cheng, Yunwei Jiang, Jianwen Sun, Zizhen Li, `Chuanhao Li`, Xiangcheng Cao, Yihao Liu, Fanrui Zhang, Li Jin, and Kaipeng Zhang📧.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2607.02255) [[homepage]](https://alayalab.github.io/AgenticSTS/) [[code]](https://github.com/AlayaLab/AgenticSTS)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/thumbnail/2026-arxiv-autobg.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **AutoBG: A Board Game Design Assistant with Interactive Ideation, Iterative Rulebook Generation, and Individualized Feedback**
  - Zizhen Li, `Chuanhao Li`, Yibin Wang, Jianwen Sun, Yukang Feng, Fanrui Zhang, Mingzhu Sun, Yifei Huang, and Kaipeng Zhang📧.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2606.01976)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/thumbnail/2026-arxiv-sunjianwen.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **WorldCraft: Agentic Framework to Create Visualizable Worlds via Text**
  - Jianwen Sun<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, Kaining Ying<span style="color:red;">*</span>, `Chuanhao Li`, Zizhen Li, Fanrui Zhang, Jiaxin Ai, Yifan Chang, Yu Dai, Yifei Huang, and Kaipeng Zhang📧.
  - [arXiv 2026] [[paper]](https://arxiv.org/abs/2601.09150) [[code]](https://github.com/HerzogFL/World-Craft)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/thumbnail/2025-arxiv-sun-vispainter.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **From Pixels to Paths: A Multi-Agent Framework for Editable Scientific Illustration**
  - Jianwen Sun<span style="color:red;">*</span>, Fanrui Zhang<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, `Chuanhao Li`, Zizhen Li, Jiaxin Ai, Yifan Chang, Yu Dai, and Kaipeng Zhang📧.
  - [arXiv 2025] [[paper]](https://arxiv.org/abs/2510.27452)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/thumbnail/2025-arxiv-mao.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **YUME: An Interactive World Generation Model**
  - Xiaofeng Mao, Shaoheng Lin, Zhen Li, `Chuanhao Li`, Wenshuo Peng, Tong He, Jiangmiao Pang, Mingmin Chi📧, Yu Qiao, and Kaipeng Zhang📧.
  - [arXiv 2025] [[paper]](https://arxiv.org/abs/2507.17744) [[homepage]](https://stdstu12.github.io/YUME-Project/) [[code]](https://github.com/stdstu12/YUME)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/thumbnail/2025-arxiv-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **IA-T2I: Internet-Augmented Text-to-Image Generation**
  - `Chuanhao Li`<span style="color:red;">*</span>, Jianwen Sun<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, Mingliang Zhai, Yifan Chang, and Kaipeng Zhang📧.
  - [arXiv 2025] [[paper]](https://arxiv.org/abs/2505.15779)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/thumbnail/2025-arxiv-chang.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **SridBench: Benchmark of Scientific Research Illustration Drawing of Image Generation Model**
  - Yifan Chang<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, Jianwen Sun<span style="color:red;">*</span>, Jiaxin Ai, `Chuanhao Li`, S. Kevin Zhou, and Kaipeng Zhang📧.
  - [arXiv 2025] [[paper]](https://arxiv.org/abs/2505.22126)
</div>
</div>

<span class='anchor' id='-lwzl'></span>

# 📝 Selected Publications
<p style="color:red;"><strong>* indicates equal contribution, † indicates project lead, 📧 indicates corresponding author</strong></p>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><div class="video-thumb fitvidsignore" onclick="openVideoModal('QX7PBBaBGdc')"><iframe src="https://www.youtube.com/embed/QX7PBBaBGdc?autoplay=1&mute=1&loop=1&playlist=QX7PBBaBGdc&controls=0&showinfo=0&modestbranding=1&rel=0&playsinline=1" title="Alaya-EVOKE demo" allow="autoplay; encrypted-media"></iframe><span class="video-play">▶</span></div></div></div>
<div class='paper-box-text' markdown="1">
  **Alaya-EVOKE: From Linear-Scaling Supervision to Endless World**
  - Yuanyang Yin, Gongxuan Wang, Yifan Zhan, `Chuanhao Li`<span style="color:red;">†</span>, Kaipeng Zhang, and Feng Zhao.
  - [ICLR 2027] [[paper]](https://arxiv.org/abs/2608.13546) [[homepage]](https://evoke-world.github.io/Evoke/) [[youtube]](https://www.youtube.com/watch?v=QX7PBBaBGdc) [[code]](https://github.com/AlayaLab/Evoke)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/thumbnail/2025-arxiv-zhai.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **ToolEQA: Multi-Step Reasoning for Embodied Question Answering via Tool Augmentation**
  - Mingliang Zhai<span style="color:red;">*</span>, Hansheng Liang<span style="color:red;">*</span>, Xiaomeng Fan<span style="color:red;">*</span>, Zhi Gao, `Chuanhao Li`, Che Sun, Xu Bin, Yuwei Wu, and Yunde Jia.
  - [ICLR 2027] [[paper]](https://arxiv.org/abs/2510.20310) [[homepage]](https://tooleqa.github.io/) [[code]](https://github.com/ToolEQA/ToolEQA) [[data]](https://modelscope.cn/datasets/zmling22/EQA-RT)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/thumbnail/2026-neurips-gameverse.png' alt="GameVerse dataset pipeline and statistics"></div></div>
<div class='paper-box-text' markdown="1">
  **GameVerse: A Minute-Scale Gameplay Dataset for Long-Horizon Interactive World Modeling**
  - Kang He, Wenshuo Peng, `Chuanhao Li`, Zihui Gao, Xiaojie Xu, Zhengyuan Lin, Yuzhe Ding, Donghong Ji, Kaipeng Zhang, and Yongtao Ge.
  - [NeurIPS 2026] [[paper]](https://arxiv.org/pdf/2610.37257) [[homepage]](https://kangverse.github.io/GameVerse/) [[dataset]](https://huggingface.co/datasets/Kangverse/GameVerse) [[code]](https://github.com/kangverse/GameVerse)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img src='images/thumbnail/2026-arxiv-jamer.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **JAMER: Project-Level Code Framework Dataset and Benchmark on Professional Game Engines**
  - Jianwen Sun, `Chuanhao Li`, Zizhen Li, Yukang Feng, Fanrui Zhang, Yifei Huang, Yu Dai, and Kaipeng Zhang📧.
  - [EMNLP 2026] [Main Conference] [[paper]](https://arxiv.org/abs/2606.19830)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img src='images/thumbnail/2025-arxiv-lishilong.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **MM-BrowseComp: A Comprehensive Benchmark for Multimodal Browsing Agents**
  - Shilong Li<span style="color:red;">*</span>, Xingyuan Bu<span style="color:red;">*</span>📧, ..., `Chuanhao Li`, ..., Ruizhe Ding, and Shilei Wen📧.
  - [EMNLP 2026] [Main Conference] [[paper]](https://arxiv.org/abs/2508.13186) [[code]](https://github.com/MMBrowseComp/MM-BrowseComp) [[dataset]](https://huggingface.co/datasets/mmbrowsecomp/MMBrowseComp)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGGRAPH Asia 2026</div><img src='images/thumbnail/2026-sigasia-mugen.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **MUGEN: Interactive Panoramic World Exploration via Camera Control**
  - Jiaming Tan, Zhen Li, Shuwei Shi, Minggui Teng, Siqi Yang, Yuwei Wu📧, Bo Zheng, Kaipeng Zhang📧, and `Chuanhao Li`📧.
  - [SIGGRAPH Asia 2026] [[paper]](https://arxiv.org/abs/2609.38077) [[homepage]](https://alaya-lab.github.io/MUGEN/) [[code]](https://github.com/AlayaLab/MUGEN) [[data]](https://huggingface.co/datasets/AlayaLab/MUGEN)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/thumbnail/2026-arxiv-lizhen.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **WildWorld: A Large-Scale Dataset for Dynamic World Modeling with Actions and Explicit State toward Generative ARPG**
  - Zhen Li<span style="color:red;">*</span>, Zian Meng<span style="color:red;">*</span>, Shuwei Shi, Wenshuo Peng, Yuwei Wu📧, Bo Zheng, `Chuanhao Li`📧, and Kaipeng Zhang📧.
  - [ECCV 2026] [[paper]](https://arxiv.org/abs/2603.23497) [[code]](https://github.com/AlayaLab/WildWorld)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/thumbnail/2026-arxiv-packforcing.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **PackForcing: Short Video Training Suffices for Long Video Sampling and Long Context Inference**
  - Xiaofeng Mao<span style="color:red;">*</span>, Shaohao Rui<span style="color:red;">*</span>, Kaining Ying, Bo Zheng, `Chuanhao Li`, Mingmin Chi📧, and Kaipeng Zhang📧.
  - [ECCV 2026] [[paper]](https://arxiv.org/abs/2603.25730) [[code]](https://github.com/ShandaAI/PackForcing)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/thumbnail/2026-eccv-suprise.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Surprise Forcing: What to Remember, When to Skip in Long Video Generation**
  - Shuwei Shi, Zhen Li, Muyao Niu, `Chuanhao Li`, Bo Zheng, Kaipeng Zhang, Yinqiang Zheng.
  - [ECCV 2026] [[paper]](https://arxiv.org/abs/2607.18436)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/thumbnail/2025-arxiv-zhang.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Code-in-the-Loop Forensics: Agentic Tool Use for Image Forgery Detection**
  - Fanrui Zhang, Qiang Zhang, Sizhuo Zhou, Jianwen Sun, `Chuanhao Li`, Jiaxin Ai, Yukang Feng, Yujie Zhang, Wenjie Li, Zizhen Li, Yifan Chang, Jiawei Liu, and Kaipeng Zhang📧.
  - [ECCV 2026] [[paper]](https://arxiv.org/abs/2512.16300)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026 AIW</div><img src='images/thumbnail/2026-arxiv-black.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **From Pixels to States: Rethinking Interactive World Models as Game Engines**
  - Zhen Li<span style="color:red;">*</span>, Zian Meng<span style="color:red;">*</span>, Shuwei Shi, Mingliang Zhai, Jiaming Tan, `Chuanhao Li`📧, and Kaipeng Zhang📧.
  - [ECCV 2026] [Workshop AIW] **[Oral]** [[paper]](https://arxiv.org/abs/2607.14076)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMLR 2026</div><img src='images/thumbnail/2025-arxiv-sun.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **ARMOR: Empowering Autoregressive Multimodal Understanding Model with Interleaved Multimodal Generation via Asymmetric Synergy**
  - Jianwen Sun<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, `Chuanhao Li`, Fanrui Zhang, Zizhen Li, Jiaxin Ai, Sizhuo Zhou, Pengfei Zhou, Yu Dai, Shenglin Zhang, and Kaipeng Zhang📧.
  - [TMLR 2026] [[paper]](https://arxiv.org/abs/2503.06542) [[code]](https://armor.github.io/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/thumbnail/2025-arxiv-sun-dialogue.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Closing the Expression Gap in LLM Instructions via Socratic Questioning**
  - Jianwen Sun<span style="color:red;">*</span>, Yukang Feng<span style="color:red;">*</span>, Yifan Chang<span style="color:red;">*</span>, `Chuanhao Li`, Zizhen Li, Jiaxin Ai, Fanrui Zhang, Yu Dai, and Kaipeng Zhang📧.
  - [ICML 2026] [[paper]](https://arxiv.org/abs/2510.27410)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><img src='images/thumbnail/2026-arxiv-lizizhen.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **MeepleLM: A Virtual Playtester Simulating Diverse Subjective Experiences**
  - Zizhen Li, `Chuanhao Li`, Yibin Wang, Yukang Feng, Jianwen Sun, Jiaxin Ai, Fanrui Zhang, Mingzhu Sun, Yifei Huang, and Kaipeng Zhang📧.
  - [ACL 2026] [Main Conference] **[Oral]** [[paper]](https://arxiv.org/abs/2601.07251) [[code]](https://github.com/leroy9472/MeepleLM)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><img src='images/thumbnail/2026-arxiv-feng.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **LongCLI-Bench: A Preliminary Benchmark and Study for Long-horizon Agentic Programming in Command-Line Interfaces**
  - Yukang Feng<span style="color:red;">*</span>, Jianwen Sun<span style="color:red;">*</span>, Zelai Yang<span style="color:red;">*</span>, Jiaxin Ai, `Chuanhao Li`, Zizhen Li, Fanrui Zhang, Kang He, Rui Ma, Jifan Lin, Jie Sun, Yang Xiao, Sizhuo Zhou, Wenxiao Wu, Yiming Liu, Pengfei Liu, Yu Qiao, Shenglin Zhang, and Kaipeng Zhang📧.
  - [ACL 2026] [Findings] [[paper]](https://arxiv.org/abs/2602.14337) [[code]](https://github.com/finyorko/longcli-bench)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/thumbnail/2025-arxiv-mao1.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Yume1.5: A Text-Controlled Interactive World Generation Model**
  - Xiaofeng Mao, Zhen Li, `Chuanhao Li`, Xiaojie Xu, Kaining Ying, Tong He, Jiangmiao Pang, Yu Qiao, and Kaipeng Zhang📧.
  - [CVPR 2026] [[paper]](https://arxiv.org/abs/2512.22096) [[code]](https://github.com/stdstu12/YUME)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/thumbnail/2025-arxiv-peng.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **SVBench: Evaluation of Video Generation Models on Social Reasoning**
  - Wenshuo Peng, Gongxuan Wang, Tianmeng Yang, `Chuanhao Li`, Xiaojie Xu, Hui He, and Kaipeng Zhang📧.
  - [CVPR 2026] [[paper]](https://arxiv.org/abs/2512.21507) [[code]](https://github.com/Gloria2tt/SVBench-Evaluation)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/thumbnail/2025-arxiv-ai.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **ProSoftArena: Benchmarking Hierarchical Capabilities of Multimodal Agents in Professional Software Environments**
  - Jiaxin Ai, Yukang Feng, Fanrui Zhang, Jianwen Sun, Zizhen Li, `Chuanhao Li`, Yifan Chang, Wenxiao Wu, Ruoxi Wang, Mingliang Zhai, and Kaipeng Zhang📧.
  - [CVPR 2026] [[paper]](https://arxiv.org/abs/2601.02399)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/thumbnail/2026-cvpr-findings-learning-pathways.png' alt="Learning pathways evaluation overview"></div></div>
<div class='paper-box-text' markdown="1">
  **From Static Snapshots to Dynamic Trajectories: Evaluating and Enhancing the Learning Pathways of Multimodal Large Language Models**
  - Yukang Feng<span style="color:red;">*</span>, Wenxiao Wu<span style="color:red;">*</span>, Jianwen Sun<span style="color:red;">*</span>, `Chuanhao Li`, Fanrui Zhang, Zizhen Li, Jiaxin Ai, Sizhuo Zhou, Yifan Chang, Changxin Gao, Shenglin Zhang, and Kaipeng Zhang📧.
  - [CVPR 2026] [Findings] [[paper]](https://openaccess.thecvf.com/content/CVPR2026F/papers/Feng_From_Static_Snapshots_to_Dynamic_Trajectories_Evaluating_and_Enhancing_the_CVPRF_2026_paper.pdf)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WWW 2026</div><img src='images/thumbnail/2026-www-zhang.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Navigating Truth in Multimodal Fact-checking via Retrieval- and Reasoning-Enhanced Large Language Models**
  - Fanrui Zhang, Qiang Zhang, Jianwen Sun, `Chuanhao Li`, Jiaxin Ai, Yukang Feng, Zizhen Li, Kaipeng Zhang, Jiawei Liu, and Zheng-Jun Zha.
  - [WWW 2026] [[paper]](https://www2026.thewebconf.org/accepted/research-tracks.html)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/thumbnail/2025-arxiv-feng.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **A High-Quality Dataset and Reliable Evaluation for Interleaved Image-Text Generation**
  - Yukang Feng<span style="color:red;">*</span>, Jianwen Sun<span style="color:red;">*</span>, `Chuanhao Li`, Zizhen Li, Jiaxin Ai, Fanrui Zhang, Yifan Chang, Sizhuo Zhou, Shenglin Zhang, Yu Dai, and Kaipeng Zhang📧.
  - [ICLR 2026] [[paper]](https://arxiv.org/abs/2506.09427)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='images/thumbnail/2026-aaai-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Composition-Incremental Learning for Compositional Generalization**
  - Zhen Li, Yuwei Wu, Chenchen Jing, Che Sun📧, `Chuanhao Li`📧, and Yunde Jia.
  - [AAAI 2026] [[paper]](https://arxiv.org/abs/2511.09082)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='images/thumbnail/2025-arxiv-zhou.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **MDK12-Bench: A Multi-Discipline Benchmark for Evaluating Reasoning in Multimodal Large Language Models**
  - Pengfei Zhou<span style="color:red;">*</span>, Fanrui Zhang<span style="color:red;">*</span>, Xiaopeng Peng<span style="color:red;">*</span>, Zhaopan Xu, Jiaxin Ai, Yansheng Qiu, `Chuanhao Li`, Zhen Li, Ming Li, Yukang Feng, Jianwen Sun, Haoquan Zhang, Zizhen Li, Xiaofeng Mao, Wangbo Zhao, Kai Wang, Xiaojun Chang, Wenqi Shao, Yang You📧, and Kaipeng Zhang📧.
  - [AAAI 2026] [[paper]](https://arxiv.org/abs/2504.05782) [[code]](https://github.com/LanceZPF/MDK12)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/thumbnail/2025-arxiv-lizhen.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Sekai: A Video Dataset towards World Exploration**
  - Zhen Li<span style="color:red;">*</span>, `Chuanhao Li`<span style="color:red;">*</span>📧, ..., Yuwei Wu📧, Tong He, Jiangmiao Pang, Yu Qiao, Yunde Jia, and Kaipeng Zhang📧.
  - [NeurIPS 2025] [[paper]](https://arxiv.org/abs/2506.15675) [[homepage]](https://lixsp11.github.io/sekai-project/) [[dataset]](https://huggingface.co/datasets/Lixsp11/Sekai-Project) [[code]](https://github.com/Lixsp11/sekai-codebase)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2025</div><img src='images/thumbnail/2025-emnlp-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **InMind: Evaluating LLMs in Capturing and Applying Individual Human Reasoning Styles**
  - Zizhen Li, `Chuanhao Li`, Yibin Wang, Qi Chen, Diping Song, Yukang Feng, Jianwen Sun, Jiaxin Ai, Fanrui Zhang, Mingzhu Sun, and Kaipeng Zhang📧.
  - [EMNLP 2025] [Main Conference] [[paper]](https://arxiv.org/abs/2508.16072)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCAI 2025</div><img src='images/thumbnail/2025-ijcai-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Multi-Sourced Compositional Generalization in Visual Question Answering**
  - `Chuanhao Li`<span style="color:red;">*</span>, Wenbo Ye<span style="color:red;">*</span>, Zhen Li, Yuwei Wu📧, and Yunde Jia.
  - [IJCAI 2025] [[paper]](https://arxiv.org/abs/2505.23045) [[code]](https://github.com/NeverMoreLCH/MSCG)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025</div><img src='images/thumbnail/2025-cvpr-zhou.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **GATE OpenING: A Comprehensive Benchmark for Judging Open-ended Interleaved Image-Text Generation**
  - Pengfei Zhou<span style="color:red;">*</span>, Xiaopeng Peng<span style="color:red;">*</span>, Jiajun Song, `Chuanhao Li`, Zhaopan Xu, Yue Yang, Ziyao Guo, Hao Zhang, Yuqi Lin, Yefei He, Lirui Zhao, Shuo Liu, Tianhua Li, Yuxuan Xie, Xiaojun Chang, Yu Qiao, Wenqi Shao, and Kaipeng Zhang📧.
  - [CVPR 2025] **[Oral] (Top 3.3%)** [[paper]](https://arxiv.org/abs/2411.18499) [[code]](https://opening-benchmark.github.io/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2025</div><img src='images/thumbnail/2025-iclr-meng.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **MMIU: Multimodal Multi-image Understanding for Evaluating Large Vision-Language Models**
  - Fanqing Meng<span style="color:red;">*</span>, Jin Wang<span style="color:red;">*</span>, `Chuanhao Li`<span style="color:red;">*</span>, Quanfeng Lu, Hao Tian, Jiaqi Liao, Xizhou Zhu, Jifeng Dai, Yu Qiao, Ping Luo, Kaipeng Zhang📧, and Wenqi Shao📧.
  - [ICLR 2025] [[paper]](https://arxiv.org/abs/2408.02718) [[code]](https://mmiu-bench.github.io/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/thumbnail/2025-aaai-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Consistency of Compositional Generalization across Multiple Levels**
  - `Chuanhao Li`<span style="color:red;">*</span>, Zhen Li<span style="color:red;">*</span>, Chenchen Jing📧, Xiaomeng Fan, Wenbo Ye, Yuwei Wu📧, and Yunde Jia.
  - [AAAI 2025] [[paper]](https://arxiv.org/abs/2412.13636) [[code]](https://github.com/NeverMoreLCH/CCG)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/thumbnail/2024-neurips-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **SearchLVLMs: A Plug-and-Play Framework for Augmenting Large Vision-Language Models by Searching Up-to-Date Internet Knowledge**
  - `Chuanhao Li`, Zhen Li, Chenchen Jing, Shuo Liu, Wenqi Shao, Yuwei Wu📧, Ping Luo, Yu Qiao, and Kaipeng Zhang📧.
  - [NeurIPS 2024] [[paper]](https://nips.cc/virtual/2024/poster/93813) [[code]](https://nevermorelch.github.io/SearchLVLMs.github.io/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/thumbnail/2024-neurips-liu.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **ConvBench: A Multi-Turn Conversation Evaluation Benchmark with Hierarchical Capability for Large Vision-Language Models**
  - Shuo Liu, Kaining Ying, Hao Zhang, Yue Yang, Yuqi Lin, Tianle Zhang, `Chuanhao Li`, Yu Qiao, Ping Luo, Wenqi Shao📧, and Kaipeng Zhang📧.
  - [NeurIPS 2024] **[Spotlight]** [[paper]](https://arxiv.org/abs/2403.20194) [[code]](https://github.com/shirlyliu64/ConvBench)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2024</div><img src='images/thumbnail/2024-eccv-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Compositional Substitutivity of Visual Reasoning for Visual Question Answering**
  - `Chuanhao Li`<span style="color:red;">*</span>, Zhen Li<span style="color:red;">*</span>, Chenchen Jing📧, Yuwei Wu📧, Mingliang Zhai, and Yunde Jia.
  - [ECCV 2024] [[paper]](https://eccv.ecva.net/virtual/2024/poster/1492) [[code]](https://github.com/NeverMoreLCH/CG-SPS)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2024</div><img src='images/thumbnail/2024-emnlp-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **In-Context Compositional Generalization for Large Vision-Language Models**
  - `Chuanhao Li`, Chenchen Jing, Zhen Li, Mingliang Zhai, Yuwei Wu📧, and Yunde Jia.
  - [EMNLP 2024] [Main Conference] [[paper]](https://aclanthology.org/2024.emnlp-main.996/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOMM 2024</div><img src='images/thumbnail/2024-tomm-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Adversarial Sample Synthesis for Visual Question Answering**
  - `Chuanhao Li`, Chenchen Jing, Zhen Li, Yuwei Wu📧, and Yunde Jia.
  - [TOMM 2024] [[paper]](https://dl.acm.org/doi/10.1145/3688848)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2023</div><img src='images/thumbnail/2023-cvpr-li.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Exploring the Effect of Primitives for Compositional Generalization in Vision-and-Language**
  - `Chuanhao Li`, Zhen Li, Chenchen Jing📧, Yunde Jia, and Yuwei Wu📧.
  - [CVPR 2023] [[paper]](https://openaccess.thecvf.com/content/CVPR2023/html/Li_Exploring_the_Effect_of_Primitives_for_Compositional_Generalization_in_Vision-and-Language_CVPR_2023_paper.html) [[code]](https://github.com/NeverMoreLCH/SSL2CG)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2022</div><img src='images/thumbnail/2022-aaai-jing.png' alt="sym"></div></div>
<div class='paper-box-text' markdown="1">
  **Learning the Dynamics of Visual Relational Reasoning via Reinforced Path Routing**
  - Chenchen Jing, Yunde Jia, Yuwei Wu, `Chuanhao Li`, and Qi Wu.
  - [AAAI 2022] [[paper]](https://ojs.aaai.org/index.php/AAAI/article/view/19997)
</div>
</div>
    
<span class='anchor' id='-ryjx'></span>

# 🏅 Selected Awards
- *2025.12*, Shanghai Post-doctoral Excellence Program
- *2025.12*, 78th Batch of General Funding — China Postdoctoral Science Foundation
- *2025.06*, Excellent PhD Student Dissertation Award of BIT
- *2023.01*, the second prize in the multi-modal technology innovation competition of the first “Xingzhi Cup” National Artificial Intelligence Innovation Application Competition
- *2016.05*, the first prize in the CCPC Heilongjiang Collegiate Programming Contest
- *2015.05*, the first prize in the CCPC Heilongjiang Collegiate Programming Contest
- *2014.07*, the silver medal in the ACM-ICPC Collegiate Programming Contest Shanghai Invitational

<span class='anchor' id='-xshy'></span>

# 🏛️ Academic Activities
- Area Chair of MM.
- Conference Reviewer of ACL-ARR, CVPR, ECCV, ICCV, ICLR, ICML, IJCAI, MM, NeurIPS, etc.
- Journal Reviewer of T-MM.
- Invited Speaker in [The 3rd SMBU-BIT Machine Intelligence Graduate Student Forum](https://www.smbu.edu.cn/zskxwhj/info/1097/3708.htm).
- Invited Speaker in [The 1st Interactive Intelligence Symposium 2026](https://interactive-intelligence-lab.github.io/iis2026-ws-webpage/).

<span class='anchor' id='-gzsx'></span>

# 💻 Work Experience
- *2025.04 - 2026.03*, Researcher, Shanghai AI Lab, Shanghai, China
- *2024.01 - 2025.04*, Intern, Shanghai AI Lab, Shanghai, China
- *2019.07 - 2019.10*, Intern, UISEE, Beijing, China

<!-- ===== Fullscreen video modal (opened by the Technical Report thumbnail) ===== -->
<div id="video-modal" class="video-modal" onclick="closeVideoModal(event)">
  <div class="video-modal-inner">
    <span class="video-modal-close" onclick="closeVideoModal(event)">&times;</span>
    <div class="video-modal-frame">
      <iframe id="video-modal-iframe" src="" title="video" allow="autoplay; encrypted-media; fullscreen" allowfullscreen></iframe>
      <video id="video-modal-video" title="video" controls playsinline hidden></video>
    </div>
  </div>
</div>

<script>
// ---- Technical Report video: click small thumbnail -> play large in a modal ----
function openVideoModal(id) {
  var m = document.getElementById('video-modal');
  var f = document.getElementById('video-modal-iframe');
  var v = document.getElementById('video-modal-video');
  v.hidden = true;
  v.pause();
  v.removeAttribute('src');
  f.src = 'https://www.youtube.com/embed/' + id + '?autoplay=1&rel=0&playsinline=1';
  f.hidden = false;
  m.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function openMp4Modal(url) {
  var m = document.getElementById('video-modal');
  var f = document.getElementById('video-modal-iframe');
  var v = document.getElementById('video-modal-video');
  f.src = '';
  f.hidden = true;
  v.src = url;
  v.hidden = false;
  m.classList.add('open');
  document.body.style.overflow = 'hidden';
  var play = v.play();
  if (play && play.catch) play.catch(function () {});
}
function closeVideoModal(e) {
  // ignore clicks that land inside the player itself
  if (e && e.target && e.target.closest && e.target.closest('.video-modal-frame')) return;
  var m = document.getElementById('video-modal');
  var f = document.getElementById('video-modal-iframe');
  var v = document.getElementById('video-modal-video');
  m.classList.remove('open');
  f.src = '';
  v.pause();
  v.removeAttribute('src');
  v.load();
  v.hidden = true;
  document.body.style.overflow = '';
}
document.addEventListener('keydown', function (e) { if (e.key === 'Escape') closeVideoModal(); });

// ---- Collapse News / Preprint / Publications to the first N, with a "show more" toggle ----
(function () {
  var LIMIT = 6;
  var SECTIONS = [
    { anchor: '-news',  mode: 'li',  name: 'News' },
    { anchor: '-arxiv', mode: 'box', name: 'Preprint' },
    { anchor: '-lwzl',  mode: 'box', name: 'Publications' }
  ];
  function isAnchor(el) {
    return el.matches && (el.matches('span.anchor') || !!el.querySelector('span.anchor'));
  }
  function collect(cfg) {
    var span = document.getElementById(cfg.anchor);
    if (!span) return null;
    // kramdown wraps the bare <span class="anchor"> in a <p>; iterate from that wrapper's siblings
    var start = (span.parentElement && span.parentElement.tagName === 'P') ? span.parentElement : span;
    var items = [], listParent = null, node = start.nextElementSibling;
    while (node && !isAnchor(node)) {
      if (cfg.mode === 'box') {
        if (node.classList && node.classList.contains('paper-box')) items.push(node);
      } else if (node.tagName === 'UL' && !listParent) {
        listParent = node;
      }
      node = node.nextElementSibling;
    }
    if (cfg.mode === 'li' && listParent) {
      items = Array.prototype.slice.call(listParent.children)
        .filter(function (c) { return c.tagName === 'LI'; });
    }
    return { items: items, listParent: listParent, mode: cfg.mode };
  }
  SECTIONS.forEach(function (cfg) {
    var r = collect(cfg);
    if (!r || r.items.length <= LIMIT) return;
    var hidden = r.items.slice(LIMIT);
    hidden.forEach(function (el) { el.classList.add('pub-collapsed'); });

    var btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'show-more-btn';
    var n = hidden.length, expanded = false;
    var moreText = 'Show ' + n + ' more ' + cfg.name + ' ▾';
    var lessText = 'Show less ' + cfg.name + ' ▴';
    btn.textContent = moreText;
    // drop the divider line under whichever item is currently the last visible one
    // (its border-bottom would otherwise draw a line right above the button)
    function updateEdge() {
      r.items.forEach(function (el) { el.classList.remove('pub-noborder'); });
      var lastVisible = expanded ? r.items[r.items.length - 1] : r.items[LIMIT - 1];
      if (lastVisible) lastVisible.classList.add('pub-noborder');
    }
    updateEdge();
    btn.addEventListener('click', function () {
      expanded = !expanded;
      hidden.forEach(function (el) { el.classList.toggle('pub-collapsed', !expanded); });
      updateEdge();
      btn.textContent = expanded ? lessText : moreText;
    });

    if (cfg.mode === 'li' && r.listParent) {
      r.listParent.parentNode.insertBefore(btn, r.listParent.nextSibling);
    } else {
      var last = r.items[r.items.length - 1];
      last.parentNode.insertBefore(btn, last.nextSibling);
    }
  });
})();

</script>

<script>
(function () {
  var THRESHOLD = 100;
  var CACHE_TTL = 6 * 3600 * 1000;
  var GH_MARK = '<svg class="gh-star-mark" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8z"></path></svg>';

  function fmt(n) { return n >= 1000 ? (n / 1000).toFixed(1).replace(/\.0$/, '') + 'k' : n; }

  /* Verified 2026-12-23. Use only when the visitor has no saved result. */
  var snapshot = {
    "AlayaLab/Evoke": 972,
    "AlayaLab/AlayaWorld": 795,
    "AlayaLab/MeshAxiom": 153,
    "AlayaLab/Marionette": 142,
    "AlayaLab/AgenticSTS": 114,
    "stdstu12/YUME": 690,
    "AlayaLab/WildWorld": 354,
    "ShandaAI/PackForcing": 210,
    "Lixsp11/sekai-codebase": 317
  };

  function cacheGet(repo) {
    try {
      var o = JSON.parse(localStorage.getItem('ghstar:' + repo) || 'null');
      return o && typeof o.n === "number" && typeof o.t === "number" ? o : null;
    } catch (e) { return null; }
  }
  function cacheSet(repo, n) {
    try { localStorage.setItem('ghstar:' + repo, JSON.stringify({ n: n, t: Date.now() })); } catch (e) {}
  }

  function repoOf(box) {
    var links = box.querySelectorAll('.paper-box-text a[href*="github.com/"]');
    for (var i = 0; i < links.length; i++) {
      var m = links[i].getAttribute('href').match(/^https?:\/\/github\.com\/([^\/#?]+)\/([^\/#?]+)/i);
      if (m) return m[1] + '/' + m[2].replace(/\.git$/, '');
    }
    return null;
  }

  function place(box, repo, n) {
    var badge = box.querySelector('.gh-star');
    if (n <= THRESHOLD) {
      if (badge) badge.remove();
      return;
    }
    if (badge) {
      badge.querySelector('.gh-star-count').textContent = fmt(n);
      return;
    }
    var strong = box.querySelector('.paper-box-text strong');
    if (!strong) return;
    var a = document.createElement('a');
    a.className = 'gh-star';
    a.href = 'https://github.com/' + repo;
    a.target = '_blank';
    a.rel = 'noopener';
    a.title = 'Star ' + repo + ' on GitHub';
    a.innerHTML = GH_MARK + '<span class="gh-star-icon">★</span><span class="gh-star-count">' + fmt(n) + '</span>';
    strong.parentNode.insertBefore(a, strong);
  }

  var groups = Object.create(null);
  document.querySelectorAll('.paper-box').forEach(function (box) {
    var repo = repoOf(box);
    if (repo) (groups[repo] || (groups[repo] = [])).push(box);
  });

  var queue = [];
  function render(repo, n, fallback) {
    groups[repo].forEach(function (box) {
      place(box, repo, n);
      var badge = box.querySelector('.gh-star');
      if (badge) badge.title = repo + (fallback ? ' (saved star count)' : ' on GitHub');
    });
  }
  Object.keys(groups).forEach(function (repo) {
    var cached = cacheGet(repo);
    var fresh = cached && Date.now() - cached.t < CACHE_TTL;
    var n = cached ? cached.n : snapshot[repo];
    if (typeof n === 'number') render(repo, n, !fresh);
    if (!fresh) queue.push(repo);
  });

  function refresh() {
    var repo = queue.shift();
    if (!repo) return;
    fetch('https://api.github.com/repos/' + repo)
      .then(function (r) {
        if (r.status === 403 || r.status === 429) queue.length = 0;
        return r.ok ? r.json() : null;
      })
      .then(function (d) {
        if (!d || typeof d.stargazers_count !== 'number') return;
        cacheSet(repo, d.stargazers_count);
        render(repo, d.stargazers_count, false);
      })
      .catch(function () { /* Keep the last known count on network errors. */ })
      .then(refresh);
  }
  if (window.fetch) {
    for (var i = 0; i < 3; i++) refresh();
  }
})();
</script>





























