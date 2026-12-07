---
permalink: /
title: "Song Wang's Academic Website"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<link href="https://fonts.googleapis.com/css2?family=Comic+Neue:wght@400;700&display=swap" rel="stylesheet">
<style>
@import url('https://fonts.googleapis.com/css2?family=Comic+Neue:wght@400;700&display=swap');
*:not(.fa):not(.fas):not(.far):not(.fab):not(.fal):not(.fad):not(.ai):not([class^="icon"]) {
  font-family: 'Comic Neue', 'Comic Sans MS', 'Comic Sans', cursive !important;
}
body, td, th, tr, p, a:not(.fa):not(.fas):not(.fab):not(.ai), span:not(.fa):not(.fas):not(.fab):not(.ai), em, li, h1, h2, h3, h4, strong {
  font-family: 'Comic Neue', 'Comic Sans MS', 'Comic Sans', cursive !important;
  font-weight: 700 !important;
}
/* Global font size override */
body, p, li, td, th, tr, a, span, em, strong { font-size: 17px !important; }
h2, h2 *, h2 em, h2 strong, h2 a { font-size: 27px !important; }
h3, h3 *, h3 em, h3 strong, h3 a { font-size: 21px !important; }
h4, h4 *, h4 em, h4 strong, h4 a { font-size: 18px !important; }
/* Restore icon fonts */
.fa, .fas, .far, .fab, .fal, .fad { font-family: 'Font Awesome 5 Free' !important; font-weight: 900 !important; }
.fab { font-family: 'Font Awesome 5 Brands' !important; font-weight: 400 !important; }
.ai { font-family: 'Academicons' !important; font-weight: normal !important; }
[class^="icon-"], [class*=" icon-"] { font-family: inherit !important; }
.research-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 16px 0; }
@media (max-width: 768px) { .research-grid { grid-template-columns: 1fr; } }
.rc { background: #f8f9fa; border-radius: 10px; padding: 16px 18px; border-left: 4px solid #1772d0; }
.rc h4 { margin: 0 0 6px 0; font-size: 17px; }
.rc p { font-size: 15px; color: #555; margin: 0 0 8px 0; line-height: 1.5; }
.rc .tags span { display: inline-block; background: #fff; border: 1px solid #ddd; border-radius: 12px; padding: 2px 9px; font-size: 13px; color: #666; margin: 2px 2px 2px 0; }
.rc-a { border-left-color: #1772d0; }
.rc-a h4 { color: #1772d0; }
.rc-m { border-left-color: #8e44ad; }
.rc-m h4 { color: #8e44ad; }
.rc-t { border-left-color: #27ae60; }
.rc-t h4 { color: #27ae60; }
.rc-med { border-left-color: #e74c3c; }
.rc-med h4 { color: #c0392b; }
.join-box { background: #f0f7ff; border: 1px solid #d0e3f7; border-radius: 10px; padding: 20px 24px; margin: 12px 0; }
.join-box p { font-size: 16px; color: #444; line-height: 1.6; }
.papertitle { font-size: 16px; font-weight: 700; }
.pub-table { width: 100%; border: 0; border-spacing: 0 10px; border-collapse: separate; }
.pub-table td { vertical-align: middle; }
.pub-img { padding: 12px; width: 20%; }
.pub-img div { width: 140px; height: 105px; border-radius: 8px; display: flex; align-items: center; justify-content: center; }
.pub-text { padding: 8px; width: 80%; }
.pub-text p { font-size: 15px; color: #555; }
/* Increase spacing between sections */
h2, .page__content h2, .page h2, article h2, #main h2, .archive h2 { margin-top: 40px !important; margin-bottom: 16px !important; }
h3, .page__content h3, .page h3, article h3, #main h3 { margin-top: 28px !important; margin-bottom: 12px !important; }
</style>


## 🎓 *About Me*

🏫 I am an **Assistant Professor** in the <a href="https://www.cs.ucf.edu/" target="_blank">Department of CS</a>
and the <a href="https://www.ucf.edu/institute-of-artificial-intelligence/" target="_blank">Institute of AI</a>
at the <a href="https://www.ucf.edu/" target="_blank">University of Central Florida</a>.

📖 I received my Ph.D. in <a href="https://engineering.virginia.edu/department/electrical-and-computer-engineering" target="_blank">ECE</a>
from the <a href="https://www.virginia.edu/" target="_blank">University of Virginia</a>,
where I was fortunately advised by <a href="https://jundongli.github.io/" target="_blank">Prof. Jundong Li</a>.
Before that, I earned my B.E. in <a href="https://www.ee.tsinghua.edu.cn/en/" target="_blank">EE</a>
from <a href="https://www.tsinghua.edu.cn/en/" target="_blank">Tsinghua University</a>, under the supervision of <a href="https://www.ee.tsinghua.edu.cn/en/info/1064/1273.htm" target="_blank">Prof. Ji Wu</a>.

📢 I am actively recruiting motivated Ph.D. students interested in trustworthy AI, agents, and applications in bioinformatics and healthcare. I am also open to collaborations with remote interns and visiting researchers. (Due to the large volume of inquiries, I may not be able to respond to every email.)


<!-- 🤝 **Looking for collaborations to work on impactful projects!** --> 

<!-- 💼 **<span style="color: red;"> I am actively seeking faculty positions! I would greatly appreciate it if you share any opportunities. Thank you!</span>**  --> 

## 🔍 _Research Interests_

Our lab explores four interconnected themes, unified by the goal of building AI that is safe, adaptive, and grounded in real-world impact. Representative papers for each direction are highlighted.

- 🤖 Agentic AI
  - Multi-agent collaboration, adaptive reasoning, and autonomous decision-making with LLM-based agents.

  - Multi-Agent Debate, In-Context Learning, Chain-of-Thought, RAG
    
- 📚 Multi-Modal
  - Bridging vision, language, and structured knowledge for richer AI understanding and reasoning.
  - Knowledge Graphs, Cross-Modal Reasoning, Vision-Language

- ✅ Trustworthy AI
  - Fairness, robustness, and safety of LLMs and graph-based models under distribution shifts.
  - LLM Fairness, Robustness, OOD Generalization, Safety
    
- 🏥 Medical AI
  - AI for healthcare: spatial transcriptomics, brain connectivity, clinical NLP, and biomedical discovery.
  - Spatial Transcriptomics, Brain Networks, Clinical NLP

  


## 🔥 _News and Updates_
- *2026.11.30*: &nbsp;🎉 Two papers, [**MemRouter**](https://arxiv.org/abs/2605.00356) and [**Dual-Cache Latent Space Communication**](https://arxiv.org/abs/2608.20617), were accepted at **AAAI 2027**!
- *2026.11.30*: &nbsp;🎉 **MedSEO: A Dynamic Agentic Framework for Clinical Tasks via Interpretable Specialized Expert Orchestration** was accepted to the **AAAI 2027 Special Track on AI for Social Impact**!
- *2026.09.24*: &nbsp;🎉 Two papers, [**Efficient and Transferable Agentic Knowledge Graph RAG via Reinforcement Learning**](https://arxiv.org/abs/2509.26383) and [**JARVIS-Bench**](https://neurips.cc/virtual/2026/loc/atlanta/poster/138895), were accepted at **NeurIPS 2026**!
- *2026.08.20*: &nbsp;🎉 [**The Menu Is an Execution Prior**](https://aclanthology.org/2026.emnlp-main.1577/) was accepted at **EMNLP 2026 Main**, and [**NS-Copilot**](https://aclanthology.org/2026.findings-emnlp.751/) was accepted to **EMNLP 2026 Findings**.
- *2026.07.08*: &nbsp;🎉 [**Quantization-Robust Unlearning through the Lens of Retain-Forget Loss Landscapes Interaction**](https://arxiv.org/abs/2609.27355) was accepted at **COLM 2026**!
- *2026.04.30*: &nbsp;🎉 Four papers were accepted at **ICML 2026**! See you in Seoul (virtually)!
- *2026.04.04*: &nbsp;🎉 [**Metacognitive Self-Correction for Multi-Agent System**](https://aclanthology.org/2026.findings-acl.1168/) was accepted to **ACL 2026 Findings**.
- *2026.01.22*: &nbsp;🎉 Four papers were accepted at **ICLR 2026**! See you in Rio de Janeiro (virtually)!
- *2025.09*: &nbsp;🎉 Three papers are accepted at **NeurIPS 2025**! See you in San Diego (definitely)!
- *2025.08*: &nbsp;🎉 Six papers (two main conference papers are first-authored) are accepted at **EMNLP 2025** (3 main and 3 findings)! See you in Suzhou (maybe)!
- *2025.07*: &nbsp;🎉 We are hosting [**The 1st Lock-LLM Workshop: Prevent Unauthorized Knowledge Use from LLMs**](https://lock-llm.github.io/) at **NeurIPS 2025**! See you in San Diego!
<!-- - *2025.07*: &nbsp;🎉 One paper **Text-Attributed Graph Anomaly Detection via Multi-Scale Cross- and Uni-Modal Contrastive Learning** is accepted at **ECAI 2025**! -->
- *2025.07*: &nbsp;🎉 One paper **Knowledge Graph Retrieval-Augmented Generation via GNN-Guided Prompting** is accepted at **COLM 2025**! See you in Montreal! 
- *2025.05*: &nbsp;🎉 One paper **Fairness-Aware Graph Learning: A Benchmark** is accepted at **KDD 2025 Dataset Track**! See you in Toronto (definitely)!
- *2025.05*: &nbsp;🎉 One co-first paper **MAPLE: Many-Shot Adaptive Pseudo-Labeling In-Context Learning** is accepted at **ICML 2025**! See you in Vancouver! Yes, we named it MAPLE to match the conference location.
- *2025.01*: &nbsp;🎉 Three papers (one **<span style="color: red;">Spotlight</span>** first-author, one first-author) are accepted at **ICLR 2025**! See you (maybe) in Singapore! 
- *2025.01*: &nbsp;🎉 Our paper (first-author), **Generative Risk Minimization for Out-of-Distribution Generalization on Graphs,** is accepted at **TMLR**! 
- *2024.12*: &nbsp;🎉 Four papers (one first-author **<span style="color: red;">Oral</span>**, one **<span style="color: red;">Oral</span>**) are accepted at **AAAI 2025**! See you in Philadelphia!
- *2024.10*: &nbsp;🎉 Two papers on **Fairness in Large Language Models** are accepted at **NeurIPS SoLaR <span style="color: red;">(One Spotlight)</span>**!
<!-- - *2024.10*: &nbsp;🎉 One paper is accepted at **IEEE BigData 2024**! -->
<!-- - *2024.10*: &nbsp;🎉 One paper is accepted at **WSDM 2024**! -->
<!-- - *2024.10*: &nbsp;🎉 Our paper, **"Federated Graph Learning with Graphless Clients,"** is accepted at **TMLR**!  -->
- *2024.09*: &nbsp;🎉 Our paper, **"Mixture of Demonstrations for In-Context Learning,"** is accepted at **NeurIPS 2024**! See you in Vancouver!
- *2024.09*: &nbsp;🎉 Two papers are accepted at **EMNLP 2024 Main**! See you in Miami!
- *2024.09*: &nbsp;🎉 Published **"Enhancing Distribution and Label Consistency for Graph Out-of-Distribution Generalization"** at **ICDM 2024**.
- *2024.09*: &nbsp;🎉 Our survey **"Knowledge Editing for Large Language Models: A Survey,"** is accepted at **ACM Computing Surveys**.
<!-- - *2024.07*: &nbsp;🎉 Our paper, **"Understanding and Modeling Job Marketplace with Pretrained Language Models,"** is accepted at **CIKM 2024 Applied Research Track**! -->
- *2024.05*: &nbsp;🎉 Two papers are accepted at **ACL 2024 Findings**!
- *2024.02*: &nbsp;🎉 Our paper, **"Interpreting Pretrained Language Models via Concept Bottlenecks"**, is accepted at **PAKDD 2024 with <span style="color: red;">Best Paper Award</span>**!



## 📖 _Education_

- **University of Virginia**: Ph.D. in Electrical and Computer Engineering (2020 – 2025)  
- **Tsinghua University**: B.E. in Electronic Engineering (2016 – 2020)

## 💼 _Professional Experience_
- **University of Central Florida**: Assistant Professor (Sep 2025 – Current)  
  _Orlando, Florida_

- **Meta**: Research Scientist Intern (Sep 2024 – Dec 2024)  
  _Bellevue, Washington_

- **Massachusetts Institute of Technology**: Visiting Ph.D. Student (Jun 2024 – Aug 2024)  
  _Cambridge, Massachusetts_

- **Visa**: Research Intern (May 2023 – Aug 2023)  
  _Atlanta, Georgia_


## 🧑‍🤝‍🧑 _Group Members_

* [**Tianyu Hu**](https://ai.ucf.edu/people/students/#:~:text=Tianyu%20Hu): PhD Student, CS, 2026 - Present

* [**Ziwen Kan**](https://ai.ucf.edu/people/students/#:~:text=Ziwen%20Kan): PhD Student, CS, 2026 - Present

* [**Bo Yan**](https://ai.ucf.edu/people/students/#:~:text=Bo%20Yan): PhD Student, CS, 2026 - Present

* [**Bian Sun**](https://ai.ucf.edu/people/students/#:~:text=Bian%20Sun): PhD Student, CS, 2026 - Present

* [**Lei Shi**](https://ai.ucf.edu/people/students/#:~:text=Lei%20Shi): PhD Student, CS, 2026 - Present, co-advised with [**Dr. Mubarak Shah**](https://vision.eecs.ucf.edu/faculty/shah.html)

* [**Wugeng Zheng**](https://ai.ucf.edu/people/students/#:~:text=Wugeng%20Zheng): PhD Student, CS, 2026 - Present, co-advised with [**Dr. Mubarak Shah**](https://vision.eecs.ucf.edu/faculty/shah.html)

* [**Yajing Bai**](https://ai.ucf.edu/people/students/#:~:text=Yajing%20Bai): PhD Student, CS, 2027 - Present




## 📜 _Selected Publications_

### World Model

- **2026 · arXiv**: *ViLFlow: Parallel Vision-Language Generation with Continuous Latent Flows* [**[PDF]**](https://arxiv.org/pdf/2611.24240)<br>
  Kevin Zhai, Bian Sun, Zhenyi Wang, **Song Wang**.

- **2026 · arXiv**: *PatientWM: Towards Generalizable Clinical World Models via Unified Patient States* [**[PDF]**](https://arxiv.org/pdf/2610.17059)<br>
  Ziwen Kan, Jie Peng, Bo Yan, Davis Hobley, Zheng Zhang, Yu Tian, Tianlong Chen, **Song Wang**.

- **2026 · arXiv**: *SafeDream: Safety World Model for Proactive Early Jailbreak Detection* [**[PDF]**](https://arxiv.org/pdf/2604.16824)<br>
  Bo Yan, Weikai Lin, Yada Zhu, **Song Wang**.

- **2026 · arXiv**: *VLAQuantBench: Closed-Loop Evaluation of Post-Training Quantization for Vision-Language-Action Models* [**[PDF]**](https://arxiv.org/pdf/2609.25376)<br>
  Jiuyi Xu, Qing Jin, Meida Chen, **Song Wang**, Yang Sui, Yangming Shi.

- **2026 · arXiv**: *Quantize by Doing: Task-Guided Mixed-Precision Quantization of Vision-Language-Action Models* [**[PDF]**](https://arxiv.org/pdf/2610.38661)<br>
  Jiuyi Xu, Xiao Hu, Meida Chen, **Song Wang**, Yang Ye, Yangming Shi.

- **2026 · Preprint**: *A Survey of World Model Benchmarks* [**[Project]**](https://world-model-benchmarks.github.io/)<br>
  Zheng Zhang, Zhixiang Guo, Yuan Si, Siyuan Liang, Shunyu Liu, Weibo Gao, **Song Wang**, Leszek Rutkowski, Giuseppe Valenzise, Ming-Hsuan Yang, Lin William Cong, M. Jamal Deen, Sally Cripps, Dacheng Tao.

### Agentic System

#### Security

- **2026 · COLM**: *Quantization-Robust Unlearning through the Lens of Retain-Forget Loss Landscapes Interaction* [**[PDF]**](https://arxiv.org/pdf/2609.27355)<br>
  Jialu Wang, Jianing Deng, Shuqing Luo, Yuanzhe Li, Dongwei Wang, Jingtong Hu, Huanrui Yang, **Song Wang**, Tianlong Chen.

- **2026 · arXiv**: *PROVISO: Provenance-Informed Action Selection for Secure LLM Agents* [**[PDF]**](https://arxiv.org/pdf/2610.27115)<br>
  Bo Yan, Qi Zhang, Ziwen Kan, Fnu Suya, **Song Wang**.

- **2026 · arXiv**: *HarnessRisk: A Lifecycle-Oriented Benchmark for Agent Harness Safety* [**[PDF]**](https://arxiv.org/pdf/2608.17597)<br>
  Yajing Bai, Jinhao Duan, Jie Peng, Xianfeng Wu, Sijia Liu, **Song Wang**, Tianlong Chen.

- **2025 · AAAI <span style="color: red;">Oral</span>**: *Tuning-Free Accountable Intervention for LLM Deployment - A Metacognitive Approach*  [**[PDF]**](https://ojs.aaai.org/index.php/AAAI/article/view/34710)<br>
  Zhen Tan, Jie Peng, **Song Wang**, Lijie Hu, Tianlong Chen, Huan Liu.

- **2024 · EMNLP Main**: *Glue Pizza and Eat Rocks - Exploiting Vulnerabilities in Retrieval-Augmented Generative Models*  [**[PDF]**](https://arxiv.org/pdf/2406.19417)<br>
  Zhen Tan, Chengshuai Zhao, Raha Moraffah, Yifan Li, **Song Wang**, Jundong Li, Tianlong Chen, Huan Liu.

#### Efficiency

- **2027 · AAAI (accepted)**: *MemRouter: Memory-as-Embedding Routing for Long-Term Conversational Agents* [**[PDF]**](https://arxiv.org/pdf/2605.00356)<br>
  Tianyu Hu, Weikai Lin, Weizhi Zhang, Zihan Chen, Yangming Shi, Jing Ma, Zhen Tan, **Song Wang**.

- **2027 · AAAI (accepted)**: *Dual-Cache Latent Space Communication between Heterogeneous Language Models* [**[PDF]**](https://arxiv.org/pdf/2608.20617)<br>
  Jiyao Liu, Qi Zhang, Yaoyi Jia, Ziwen Kan, **Song Wang**.

- **2026 · NeurIPS**: *Efficient and Transferable Agentic Knowledge Graph RAG via Reinforcement Learning* [**[PDF]**](https://arxiv.org/pdf/2509.26383)<br>
  Junhong Lin, Shicheng Liu, Jinyeop Song, **Song Wang**, Julian Shun, Yada Zhu.

- **2026 · EMNLP Main**: *The Menu Is an Execution Prior: State-Path Tool Menus for Online Agents* [**[PDF]**](https://aclanthology.org/2026.emnlp-main.1577.pdf)<br>
  Bo Yan, Weikai Lin, **Song Wang**.

- **2026 · ICLR**: *Plan and Budget: Effective and Efficient Test-Time Scaling on Reasoning Large Language Models* [**[Paper]**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html)<br>
  Junhong Lin, Xinyue Zeng, Jie Zhu, **Song Wang**, Julian Shun, Jun Wu, Dawei Zhou.

- **2026 · arXiv**: *PORA: Learning When More Reasoning Pays Off for LLM Agents* [**[PDF]**](https://arxiv.org/pdf/2610.27119)<br>
  Bo Yan, Qi Zhang, Zhen Tan, Tianlong Chen, **Song Wang**.

- **2025 · NeurIPS**: *BetaConform: Efficient MAP Estimation of LLM Ensemble Judgment Performance with Prior Transfer*<br>
  Huaizhi Qu, Inyoung Choi, Zhen Tan, **Song Wang**, Sukwon Yun, Qi Long, Faizan Siddiqui, Kwonjoon Lee, Tianlong Chen.

- **2025 · NeurIPS**: *Multi-Agent Debate for LLM Judges with Adaptive Stability Detection*<br>
  Tianyu Hu, Zhen Tan, **Song Wang**, Huaizhi Qu, Tianlong Chen.

- **2025 · EMNLP Findings**: *FIER: Fine-Grained and Efficient KV Cache Retrieval for Long-context LLM Inference*<br>
  Dongwei Wang, Zijie Liu, **Song Wang**, Yuxin Ren, Jianing Deng, Jingtong Hu, Tianlong Chen, Huanrui Yang.

#### Utility

- **2026 · NeurIPS**: *JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces* [**[PDF]**](https://arxiv.org/pdf/2611.40844)<br>
  Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang, Liwei Jiang, Zhengxiang Wang, …, **Song Wang**, Aylin Caliskan, Jindong Wang, Xiao Luo, Yankai Chen, Kai Shu, Xue Liu, Philip S. Yu.

- **2026 · KDD**: *How Much Reasoning Do Retrieval-Augmented Models Add beyond LLMs? A Benchmarking Framework for Multi-Hop Inference over Hybrid Knowledge* [**[PDF]**](https://arxiv.org/pdf/2602.10210)<br>
  Junhong Lin, Bing Zhang, **Song Wang**, Ziyan Liu, Dan Gutfreund, Julian Shun, Yada Zhu.

- **2026 · ACL Findings**: *Metacognitive Self-Correction for Multi-Agent System via Prototype-Guided Next-Execution Reconstruction* [**[PDF]**](https://aclanthology.org/2026.findings-acl.1168.pdf)<br>
  Xu Shen, Qi Zhang, **Song Wang**, Zhen Tan, Xinyu Zhao, Laura Yao, Vaishnav Tadiparthi, Hossein Nourkhiz Mahjoub, Ehsan Moradi Pari, Kwonjoon Lee, Tianlong Chen.

- **2026 · ICLR**: *FaithCoT-Bench: Benchmarking Instance-Level Faithfulness of Chain-of-Thought Reasoning* [**[Paper]**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6c7154e394e24c69409256ccf8bf0804-Abstract-Conference.html)<br>
  Xu Shen, **Song Wang**, Zhen Tan, Laura Yao, Xinyu Zhao, Kaidi Xu, Xin Wang, Tianlong Chen.

- **2026 · arXiv**: *SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models* [**[PDF]**](https://arxiv.org/pdf/2610.26793)<br>
  Ruizhi Qian, Lei Shi, Tianyu Hu, Bo Yan, **Song Wang**, Yu Tian.

- **2025 · NeurIPS**: *Hierarchical Demonstration Order Optimization for Many-shot In-Context Learning*<br>
  Yinhan He, Wendy Zheng, **Song Wang**, Zaiyi Zheng, Yushun Dong, Yaochen Zhu, Jundong Li.

- **2025 · EMNLP Main**: *AnyMAC: Cascading Flexible Multi-Agent Collaboration via Next-Agent Prediction* [**[PDF]**](https://arxiv.org/pdf/2506.17784)<br>
  **Song Wang**, Zhen Tan, Zihan Chen, Shuang Zhou, Tianlong Chen, Jundong Li.

- **2025 · EMNLP Main**: *Separate the Wheat from the Chaff: Winnowing Down Divergent Views in Retrieval Augmented Generation*<br>
  **Song Wang\***, Zihan Chen\*, Peng Wang, Zhepei Wei, Zhen Tan, Yu Meng, Cong Shen, Jundong Li.

- **2025 · EMNLP Main**: *Learning from Diverse Reasoning Paths with Routing and Collaboration*<br>
  Zhenyu Lei, Zhen Tan, **Song Wang**, Yaochen Zhu, Zihan Chen, Yushun Dong, Jundong Li.

- **2025 · EMNLP Findings**: *From Cross-Task Examples to In-Task Prompts: A Graph-Based Pseudo-Labeling Framework for In-context Learning*<br>
  Zihan Chen, **Song Wang**, Xingbo Fu, Chengshuai Shi, Zhenyu Lei, Cong Shen, Jundong Li.

- **2025 · EMNLP Findings**: *CoRAG: Enhancing Hybrid Retrieval-Augmented Generation through a Cooperative Retriever Architecture*<br>
  Zaiyi Zheng, **Song Wang**, Zihan Chen, Yaochen Zhu, Yinhan He, Liangjie Hong, Qi Guo, Jundong Li.

- **2025 · ICML**: *MAPLE: Many-Shot Adaptive Pseudo-Labeling In-Context Learning* [**[PDF]**](https://arxiv.org/pdf/2505.16225)<br>
  Zihan Chen\*, **Song Wang\***, Zhen Tan, Jundong Li, Cong Shen.

- **2025 · ICLR**: *Reasoning of Large Language Models over Knowledge Graphs with Super-Relations*  [**[PDF]**](https://openreview.net/pdf?id=rTCJ29pkuA)<br>
  **Song Wang**, Junhong Lin, Xiaojie Guo, Julian Shun, Jundong Li, Yada Zhu.

- **2024 · NeurIPS**: *Mixture of Demonstrations for In-Context Learning* [**[PDF]**](https://proceedings.neurips.cc/paper_files/paper/2024/file/a0da098e0031f58269efdcba40eedf47-Paper-Conference.pdf)<br>
  **Song Wang\***, Zihan Chen\*, Chengshuai Shi, Cong Shen, Jundong Li.

- **2024 · ACM Computing Surveys**: *Knowledge Editing for Large Language Models: A Survey* [**[PDF]**](https://dl.acm.org/doi/full/10.1145/3698590)<br>
  **Song Wang**, Yaochen Zhu, Haochen Liu, Zaiyi Zheng, Chen Chen, Jundong Li.

- **2024 · ACL Findings**: *FastGAS: Fast Graph-based Annotation Selection for In-Context Learning* [**[PDF]**](https://arxiv.org/pdf/2406.03730)<br>
  Zihan Chen, **Song Wang**, Cong Shen, Jundong Li.

- **2024 · ACL Findings**: *Knowledge Graph-Enhanced Large Language Models via Path Selection* [**[PDF]**](https://arxiv.org/pdf/2406.13862)<br>
  Haochen Liu, **Song Wang**, Yaochen Zhu, Yushun Dong, Jundong Li.

- **2024 · EMNLP Main**: *Large Language Models for Data Annotation: A Survey*  [**[PDF]**](https://arxiv.org/pdf/2402.13446)<br>
  Zhen Tan\*, Dawei Li\*, **Song Wang\***, Alimohammad Beigi, Bohan Jiang, Amrita Bhattacharjee, Mansooreh Karami, Jundong Li, Lu Cheng, Huan Liu.

- **2024 · IEEE BigData**: *KG-CF: Knowledge Graph Completion with Context Filtering under the Guidance of Large Language Models*  [**[PDF]**](https://arxiv.org/pdf/2501.02711?)<br>
  Zaiyi Zheng, Yushun Dong, **Song Wang**, Haochen Liu, Qi Wang, Jundong Li.

### Biomedical

- **2027 · AAAI Special Track on AI for Social Impact (accepted)**: *MedSEO: A Dynamic Agentic Framework for Clinical Tasks via Interpretable Specialized Expert Orchestration*<br>
  Dinara Aliyeva, Farica Zhuang, Zhao Zhang, Shu Yang, Zixuan Wen, Nicholas Konz, Shyam Sriram, Jinhao Duan, Duy Duong-Tran, Christos Davatzikos, **Song Wang**, Li Shen, Tianlong Chen.

- **2026 · EMNLP Findings**: *NS-Copilot: An LLM-Driven Agent System for Autonomous Neuroscience Analysis* [**[PDF]**](https://aclanthology.org/2026.findings-emnlp.751.pdf)<br>
  Wuche Liu, Yiran Qiao, Linlin Hou, Rui Yang, Shusen Pu, **Song Wang**, Jing Ma.

- **2026 · Small Methods**: *GatorST: A Versatile Contrastive Meta-Learning Framework for Spatial Transcriptomic Data Analysis* [**[Paper]**](https://doi.org/10.1002/smtd.202600006)<br>
  Zhenhao Zhang, Yuxi Liu, **Song Wang**, Qin Ma, Qianqian Song, Jiang Bian.

- **2026 · arXiv**: *HeartAgent: An Autonomous Agent System for Explainable Differential Diagnosis in Cardiology* [**[PDF]**](https://arxiv.org/pdf/2603.10764)<br>
  Shuang Zhou, Kai Yu, **Song Wang**, Wenya Xie, Zaifu Zhan, Meng-Han Tsai, Yuen-Hei Chung, Shutong Hou, Huixue Zhou, Min Zeng, Bhavadharini Ramu, Lin Yee Chen, Feng Xie, Rui Zhang.

- **2026 · arXiv**: *AutoAdapt: Reliable Few-Shot Adaptation under Clinical Distribution Shifts* [**[PDF]**](https://arxiv.org/pdf/2610.11162)<br>
  **Song Wang**, Jie Peng, Davis Hobley, Zachary Plotkin, Tianlong Chen.

- **2026 · arXiv**: *UniMod: Enhancing Multi-Modal Medical Diagnosis through Cross-Modality and Within-Modality Alignment* [**[PDF]**](https://arxiv.org/pdf/2608.10316)<br>
  Zijian Gu, Weikai Lin, Shuang Zhou, Zihan Chen, **Song Wang**.

- **2026 · arXiv**: *PAMF: Prior-Aware Multimodal Fusion for Incomplete Time Series Data* [**[PDF]**](https://arxiv.org/pdf/2606.06328)<br>
  Ziwen Kan, Wugeng Zheng, Tianlong Chen, **Song Wang**.

- **2025 · AAAI <span style="color: red;">Oral</span>**: *BrainMAP: Learning Multiple Activation Pathways in Brain Networks* [**[PDF]**](https://arxiv.org/pdf/2412.17404)<br>
  **Song Wang\***, Zhenyu Lei\*, Zhen Tan, Jiaqi Ding, Xinyu Zhao, Yushun Dong, Guorong Wu, Tianlong Chen, Chen Chen, Aiying Zhang, Jundong Li.

- **2025 · WSDM**: *Demystify Epidemic Containment in Directed Networks: Theory and Algorithms*  [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3701551.3703575)<br>
  Yinhan He, Chen Chen, **Song Wang**, Guanghui Min, Jundong Li.

<details markdown="1">
<summary>Other publications in graph learning and trustworthy AI</summary>

- **2026 · ACM TKDD**: *A Survey of Deep Graph Learning under Distribution Shifts: From Graph Out-of-Distribution Generalization to Adaptation*  [**[PDF]**](https://arxiv.org/pdf/2410.19265) [**[Paper]**](https://doi.org/10.1145/3785475)<br>
  Kexin Zhang, Shuhan Liu, **Song Wang**, Weili Shi, Chen Chen, Pan Li, Sheng Li, Jundong Li, Kaize Ding.

- **2026 · IEEE TKDE**: *Safety in Graph Machine Learning: Threats and Safeguards*  [**[PDF]**](https://arxiv.org/pdf/2405.11034) [**[Paper]**](https://doi.org/10.1109/TKDE.2026.3660054)<br>
  **Song Wang**, Yushun Dong, Binchi Zhang, Zihan Chen, Xingbo Fu, Yinhan He, Cong Shen, Chuxu Zhang, Nitesh V. Chawla, Jundong Li.

- **2025 · KDD Dataset Track**: *Fairness-Aware Graph Learning: A Benchmark*<br>
  Yushun Dong, **Song Wang**, Zhenyu Lei, Zaiyi Zheng, Jing Ma, Chen Chen, Jundong Li.

- **2025 · ICLR <span style="color: red;">Spotlight</span>**: *CEB: Compositional Evaluation Benchmark for Fairness in Large Language Models* [**[PDF]**](https://arxiv.org/pdf/2407.02408) [**[GitHub]**](https://github.com/SongW-SW/CEB)<br>
  **Song Wang\***, Peng Wang\*, Tong Zhou, Yushun Dong, Zhen Tan, Jundong Li.

- **2025 · ICLR**: *Graph Neural Networks Are More Than Filters: Revisiting and Benchmarking from A Spectral Perspective* [**[PDF]**](https://arxiv.org/pdf/2412.07188)<br>
  Yushun Dong, Yinhan He, Patrick Soga, **Song Wang**, Jundong Li.

- **2025 · TMLR**: *Generative Risk Minimization for Out-of-Distribution Generalization on Graphs* [**[PDF]**](https://openreview.net/pdf?id=EcMVskXo1n)<br>
  **Song Wang**, Zhen Tan, Yaochen Zhu, Chuxu Zhang, Jundong Li.

- **2025 · AAAI**: *Revisiting Graph Contrastive Learning on Anomaly Detection: A Structural Imbalance Perspective*  [**[PDF]**](https://ojs.aaai.org/index.php/AAAI/article/view/33415)<br>
  Yiming Xu, Zhen Peng, Bin Shi, Xu Hua, Bo Dong, **Song Wang**, Chen Chen.

- **2025 · AAAI**: *Virtual Nodes Can Help: Tackling Distribution Shifts in Federated Graph Learning*  [**[PDF]**](https://ojs.aaai.org/index.php/AAAI/article/view/33830)<br>
  Xingbo Fu, Zihan Chen, Yinhan He, **Song Wang**, Binchi Zhang, Chen Chen, Jundong Li.

- **2024 · ICDM**: *Enhancing Distribution and Label Consistency for Graph Out-of-Distribution Generalization* [**[PDF]**](https://arxiv.org/pdf/2501.04102)<br>
  **Song Wang**, Xiaodong Yang, Rashidul Islam, Huiyuan Chen, Minghua Xu, Jundong Li, Yiwei Cai.

- **2024 · NeurIPS SoLaR Spotlight**: *On Demonstration Selection for Improving Fairness in Language Models*  [**[PDF]**](https://openreview.net/pdf?id=V9PCoMqqdO)<br>
  **Song Wang**, Peng Wang, Yushun Dong, Tong Zhou, Lu Cheng, Yangfeng Ji, Jundong Li.

- **2024 · CIKM**: *Understanding and Modeling Job Marketplace with Pretrained Language Models*<br>
  Yaochen Zhu, Liang Wu, Binchi Zhang, **Song Wang**, Qi Guo, Liangjie Hong, Luke Simon, Jundong Li.

- **2024 · PAKDD <span style="color: red;">Best Paper</span>**: *Interpreting Pretrained Language Models via Concept Bottlenecks*  [**[PDF]**](https://link.springer.com/content/pdf/10.1007/978-981-97-2259-4_5.pdf)<br>
  Zhen Tan, Lu Cheng, **Song Wang**, Yuan Bo, Jundong Li, Huan Liu.

- **2024 · TKDD**: *Learning Hierarchical Task Structures for Few-shot Graph Classification*  [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3635473)<br>
  **Song Wang**, Yushun Dong, Xiao Huang, Chen Chen, Jundong Li.

- **2023 · EMNLP**: *Noise-Robust Fine-Tuning of Pretrained Language Models via External Guidance*  [**[PDF]**](https://arxiv.org/pdf/2311.01108)<br>
  **Song Wang**, Zhen Tan, Ruocheng Guo, Jundong Li.

- **2023 · ECAI**: *Fair Few-shot Learning with Auxiliary Sets*  [**[PDF]**](https://arxiv.org/pdf/2308.14338)<br>
  **Song Wang**, Jing Ma, Lu Cheng, Jundong Li.

- **2023 · SIGKDD**: *Federated Few-shot Learning*   [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3580305.3599347)<br>
  **Song Wang**, Xingbo Fu, Chen Chen, Jundong Li.

- **2023 · SIGKDD**: *Contrastive Meta-Learning for Few-shot Node Classification*  [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3580305.3599288)<br>
  **Song Wang\***, Zhen Tan\*, Huan Liu, Jundong Li.

- **2023 · TKDE**: *Fairness in Graph Mining: A Survey*  [**[PDF]**](https://arxiv.org/pdf/2204.09888)<br>
  Yushun Dong, Jing Ma, **Song Wang**, Chen Chen, Jundong Li.

- **2023 · AAAI**: *Interpreting Unfairness in Graph Neural Networks via Training Node Attribution*<br>
  Yushun Dong, **Song Wang**, Jing Ma, Ninghao Liu, Jundong Li.

- **2023 · WSDM**: *Few-shot Node Classification with Extremely Weak Supervision*  [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3539597.3570435)<br>
  **Song Wang**, Yushun Dong, Kaize Ding, Chen Chen, Jundong Li.

- **2022 · LoG (Spotlight)**: *Transductive Linear Probing: A Novel Framework for Few-Shot Node Classification*  [**[PDF]**](https://proceedings.mlr.press/v198/tan22a/tan22a.pdf)<br>
  Zhen Tan\*, **Song Wang\***, Kaize Ding\*, Jundong Li, Huan Liu.

- **2022 · NeurIPS**: *Graph Few-shot Learning with Task-specific Structures*  [**[PDF]**](https://proceedings.neurips.cc/paper_files/paper/2022/file/fe47dd3fd8e7eb43187d42d65083e383-Paper-Conference.pdf)<br>
  **Song Wang**, Chen Chen, Jundong Li.

- **2022 · SIGKDD**: *Task-Adaptive Few-shot Node Classification*  [**[PDF]**](https://dl.acm.org/doi/pdf/10.1145/3534678.3539265)<br>
  **Song Wang**, Kaize Ding, Chuxu Zhang, Chen Chen, Jundong Li.

- **2022 · IJCAI**: *FAITH: Few-Shot Graph Classification with Hierarchical Task Graphs*  [**[PDF]**](https://arxiv.org/pdf/2205.02435)<br>
  **Song Wang**, Yushun Dong, Xiao Huang, Chen Chen, Jundong Li.

</details>

[Full Publication List (Google Scholar)](https://scholar.google.com/citations?user=H_xgjeAAAAAJ&hl=en)





## 💁 _Service and Volunteering_
- CIKM 2025 Resource/Demo Track Senior PC Member.  
- Conference Reviewer: NeurIPS, ICML, ACL, SIGKDD, NAACL, EMNLP.  
- Mentorship: Directly supervised 6 undergraduate and graduate students, many of whom have published at top venues like **NAACL** and **NeurIPS**.  

## 🐱 _Hobbies and Interests_
Beyond research, I enjoy:  
🏊‍🚴🏃 **Triathlon**    
⚾ **Baseball**   
🌟 **Exploration** Applications of AI for social good (e.g., personalized chatbot on social media)


Feel free to contact me for collaborations, research discussions, or just to connect!   

## 🌍 _Visits_

<div id="clustrmaps-container" style="width: 80%; max-width: 500px; height: auto;">
  <script type="text/javascript" id="clustrmaps"
          src="https://clustrmaps.com/map_v2.js?d=bTOBa6-Y762tr6vZjdXQ-78aTv2T-a2wjIMLKIuRjoE&cl=ffffff&w=a">
  </script>
</div>
