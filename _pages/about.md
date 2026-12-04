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

I am currently a Ph.D. student at Shanghai Jiao Tong University (SJTU), advised by Prof. Huadong Dai. My research lies at the intersection of robotics and embodied AI, with a primary focus on **dexterous manipulation**, **tactile perception**, and **multimodal sensory fusion**. Specifically, I am interested in how robots can integrate vision, touch, and proprioception to perceive fine-grained contact dynamics and acquire generalizable skills for complex contact-rich tasks in unstructured real-world environments.


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 <strong style="color: #224b8d;">DexMani</strong> is accepted by AAAI 2027
- *2026.03*: &nbsp;🎉🎉 <strong style="color: #224b8d;">GPS</strong> is accepted as findings by CVPR 2026

# 📝 Publications 
<p style="margin: -0.4em 0 0.5em 0; font-size: 0.9em; color: #666;">(<sup>*</sup> Equal contribution, <sup>†</sup> Corresponding author)</p>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/dexmani.png' alt="DexMani" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DexMani: Human-Derived Manipulability Guidance for Dexterous Rotation](https://arxiv.org/abs/2608.00554)

**Xiaoyang Chen**<sup>*</sup>, Shengcheng Luo<sup>*</sup>, Haoran Guo, Jiaming Jiang, Wanlin Li, Ziyuan Jiao<sup>†</sup>, Chenxi Xiao<sup>†</sup>

[**Paper**](https://arxiv.org/abs/2608.00554) \| [**Project**](https://dexmani.github.io/) \| [**Code**](https://dexmani.github.io/)
- Distills human visual-tactile demonstrations into contact-conditioned manipulability guidance for cross-embodiment dexterous rotation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/touch2robot.png' alt="Touch2Robot" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Touch2Robot: Robot Touch in the Human Demonstration Loop](https://arxiv.org/abs/2609.24660)

Shengcheng Luo<sup>*</sup>, **Xiaoyang Chen**<sup>*</sup>, Hong Ying<sup>*</sup>, Xiaoying Zhou<sup>*</sup>, Jiaming Jiang, Haoran Guo, Wanlin Li, Ziyuan Jiao<sup>†</sup>, Chenxi Xiao<sup>†</sup>

[**Paper**](https://arxiv.org/abs/2609.24660) \| [**Project**](https://touch2robot.github.io/) \| [**Code**](https://touch2robot.github.io/)
- Brings real-time robot touch feedback into the human demonstration loop for scalable and transferable dexterous manipulation data collection.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026 (Findings)</div><video src='images/gps_demo.mp4' poster='images/gps_poster.jpg' autoplay loop muted playsinline width="100%"></video></div></div>
<div class='paper-box-text' markdown="1">

[GPS: Geometric Primary Structure for Articulated Parts Perception in Robot Manipulation](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_Revisiting_Articulated_Parts_Perception_in_Robot_Manipulation_CVPRF_2026_paper.pdf)

Xiaoqian Wu, Yejie Guo, **Xiaoyang Chen**, Lixin Yang, Cewu Lu, Yong-Lu Li

[**Paper**](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_Revisiting_Articulated_Parts_Perception_in_Robot_Manipulation_CVPRF_2026_paper.pdf) \| [**Project**](https://enlighten0707.github.io/gps/) \| [**Code**](https://github.com/enlighten0707/Geometric_Primary_Structure)
- VR-based data collection system for articulated objects in real-world, which balances scalability and data quality.
</div>
</div>