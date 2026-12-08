---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am Ling Lin, a Ph.D. candidate at the University of Science and Technology of China (中国科学技术大学), in the [SCAI Lab](http://scai.sz.ustc.edu.cn/main.htm), under the supervision of Professor [Jingrun Chen (陈景润)](https://sz.ustc.edu.cn/rcdw_show/46.html). My research interests lie primarily in **computer vision**, **multimodal learning**, and **embodied perception**.

<h1 id="education">🎓 Education</h1>
<div style="display: flex; align-items: center; gap: 20px; margin: 24px 0;">
  <img src="https://jbyang1987.github.io/ustclogo/%E6%A0%A1%E5%BE%BD/ustc%E6%A0%A1%E5%BE%BD%20%E7%A7%91%E5%A4%A7%E8%93%9D.png" alt="USTC logo" style="width: 80px; height: 80px; object-fit: contain; flex-shrink: 0;">
  <div><strong>University of Science and Technology of China (USTC)</strong><div style="font-size: 0.85em; line-height: 1.6;">Ph.D. Candidate<br>Sep. 2024 &ndash; Jun. 2028 (expected)<br>Advisor: <a href="https://sz.ustc.edu.cn/rcdw_show/46.html">Prof. Jingrun Chen</a></div></div>
</div>
<div style="display: flex; align-items: center; gap: 20px; margin: 24px 0 32px;">
  <img src="https://www.nus.edu.sg/images/default-source/identity-images/nus-vlogo-color.png" alt="NUS logo" style="width: 80px; height: 100px; object-fit: contain; flex-shrink: 0;">
  <div><strong>National University of Singapore (NUS)</strong><div style="font-size: 0.85em; line-height: 1.6;">Visiting Ph.D. Student (Joint Ph.D. Training)<br>Aug. 2026 &ndash; Aug. 2027<br>Host Advisor: <a href="https://wangm92nus.github.io/">Prof. Meng Wang</a></div></div>
</div>

🔥 News
======
* 2026.12 🎉 Our paper has been accepted to **AAAI ’27**. Congratulations to Yaoxing!
* 2026.05 ✈️ Awarded the CSC Scholarship to visit the National University of Singapore (NUS) as a joint Ph.D. student.
* 2026.01 🎉 One first-authored paper has been accepted by **IEEE TNNLS** (<font color=orange>CCF-B</font>, IF=8.9)
* 2024.09 🧑‍🎓 Started Ph.D. journey at USTC.
* 2024.06 🎉 One first-authored paper has been accepted by **IEEE TCSVT** (<font color=orange>CCF-B</font>, IF=8.3)
* 2024.01 🎉 One first-authored paper has been accepted by **IEEE TIP** (<font color=red>CCF-A</font>, IF=10.8)
* 2023.12 🎉 Two papers have been accepted by **ICASSP 2024** (<font color=orange>CCF-B</font>)


📖 Publications
======
<div style="margin: 0 0 1em;">
  <a href="https://scholar.google.com/citations?user=Ik3Y1h0AAAAJ&amp;hl=en" style="display: inline-flex; overflow: hidden; border-radius: 3px; font: 11px/20px Verdana, sans-serif; color: white; text-decoration: none; vertical-align: middle;" title="View my Google Scholar profile">
    <span style="background: #555; padding: 0 6px;">Google Scholar Citations</span><span id="scholar-citation-count" style="background: #03228D; padding: 0 7px;" aria-live="polite">44</span>
  </a>
  <small id="scholar-citation-updated" style="display: block; margin-top: 4px; color: #777; font-size: 11px;">Last verified: 2026-12-08</small>
</div>
<script>
(function () {
  var cacheKey = 'linglin-scholar-citations-v1';
  var displayedAt = Date.parse('2026-12-08');
  function display(data) {
    var date = Date.parse(data.updated_at);
    if (data.scholar_id !== 'Ik3Y1h0AAAAJ' || !Number.isSafeInteger(data.total_citations) || data.total_citations < 0 || !Number.isFinite(date)) {
      throw new Error('Invalid citation data');
    }
    if (date < displayedAt) return;
    displayedAt = date;
    document.getElementById('scholar-citation-count').textContent = data.total_citations.toLocaleString('en-US');
    var label = data.updated_at.length === 10 ? data.updated_at : new Date(date).toLocaleString('en-GB', {timeZone: 'Asia/Singapore', year: 'numeric', month: 'short', day: '2-digit', hour: '2-digit', minute: '2-digit'}) + ' (UTC+8)';
    document.getElementById('scholar-citation-updated').textContent = 'Last verified: ' + label;
    try { localStorage.setItem(cacheKey, JSON.stringify(data)); } catch (_) {}
  }
  try {
    var cached = localStorage.getItem(cacheKey);
    if (cached) display(JSON.parse(cached));
  } catch (_) {}
  async function refresh() {
    // Read the repository directly: automated commits need not rebuild GitHub Pages.
    var sources = [
      'https://raw.githubusercontent.com/LingLin-ll/LingLin-ll.github.io/master/assets/data/scholar-citations.json',
      '/assets/data/scholar-citations.json'
    ];
    for (var source of sources) {
      var controller = new AbortController();
      var timeout = setTimeout(function () { controller.abort(); }, 10000);
      try {
        var response = await fetch(source + '?hour=' + Math.floor(Date.now() / 3600000), {cache: 'no-store', signal: controller.signal});
        if (!response.ok) throw new Error('Citation data unavailable');
        display(await response.json());
        return;
      } catch (_) {
        // Retain the last verified number and date when a request fails.
      } finally {
        clearTimeout(timeout);
      }
    }
  }
  refresh();
  setInterval(refresh, 3600000);
})();
</script>

(*: Equal contribution, †: Corresponding author )

## Preprints:
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">arXiv 2026</span> Yang Bai, Yingzhi Xia, **Ling Lin**, Jun Cheng, Lin Fu, Huazhu Fu. [Clinical3D-Bench: Evaluating and Improving Spatial Intelligence of Multimodal LLMs in Hospital Environments](https://arxiv.org/abs/2611.32094). arXiv preprint arXiv:2611.32094, 2026.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">arXiv 2026</span> **Ling Lin**, Heng Su, Xiangzeng Liu, Yang Bai, Congcong Zhu, Jingrun Chen. [Can Vision-Language Models Truly Understand Images? A Benchmark Beyond Commonsense Bias](https://arxiv.org/abs/2611.22360). arXiv preprint arXiv:2611.22360, 2026.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">arXiv 2026</span> **Ling Lin**, Yang Bai, Congcong Zhu, Jiangming Shi, Meng Wang, Yang Long, Jingrun Chen, Ling Shao, Huazhu Fu. [Advantage-Guided Gate: Reshaping Open-Ended Reasoning for Vision-Based Spatial Intelligence](https://arxiv.org/abs/2608.07987). arXiv preprint arXiv:2608.07987, 2026.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">arXiv 2026</span> **Ling Lin**, Yang Bai, Heng Su, Congcong Zhu, Yaoxing Wang, Yang Zhou, Huazhu Fu, Jingrun Chen. [OODBench: Out-of-Distribution Benchmark for Large Vision-Language Models](https://arxiv.org/abs/2602.18094). arXiv preprint arXiv:2602.18094, 2026.

## Conference Publications:
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">AAAI 2027</span> (<font color=red>CCF-A</font>) Yaoxing Wang, Chenxu Gu, Yuheng Li, **Ling Lin**, Shan Gao. [Eq-TGS: Equilibrium-Aware Gaussian Splatting for Thermal Temporal Extrapolation](https://openreview.net/forum?id=Gd4bzcOA4K). AAAI Conference on Artificial Intelligence (AAAI), 2027.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">ICASSP 2024</span> (<font color=orange>CCF-B</font>) **Ling Lin**, Congcong Zhu<sup>†</sup>, Lin Zhou, Jingrun Chen. [Toward quantifiable face age transformation](https://ieeexplore.ieee.org/abstract/document/10448304). In Proceedings of IEEE International Conference on Acoustics,Speech and Signal Processing (ICASSP), 2024.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">ICASSP 2024</span> (<font color=orange>CCF-B</font>) Yaoxing Wang, Qian Yu, **Ling Lin**, Zhendong Li, Hao Liu. [Language-driven ordinal learning for imbalanced head pose estimation](https://ieeexplore.ieee.org/abstract/document/10448404/). In Proceedings of IEEE International Conference on Acoustics,Speech and Signal Processing (ICASSP), 2024.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">ICME 2023</span> (<font color=orange>CCF-B</font>) Mei Ma<sup><font size=4>* </font></sup>, **Ling Lin**<sup><font size=4>*</font></sup>, Heng Wang<sup>†</sup>, Zhendong Li<sup>†</sup>, Hao Liu. [Cross-modality fourier feature for medical image synthesis](https://ieeexplore.ieee.org/abstract/document/10219611). In Proceedings of IEEE International Conference on Multimedia& Expo (ICME), 2023. (<font color=red>Oral</font>)

## Journal Publications:
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">TNNLS 2026</span> (<font color=orange>CCF-B</font>) **Ling Lin**<sup><font size=4>* </font></sup>, Yaoxing Wang<sup><font size=4>*</font></sup>, Congcong Zhu<sup>†</sup>, Jingrun Chen. 
[A2Net: Affiliation Alignment Networks for Whole-Body Pose Estimation with Vision-Language Models](https://ieeexplore.ieee.org/document/11373586). In Proceedings of IEEE Transactions on Neural Networks and Learning Systems (TNNLS), 2026.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">TCSVT 2024</span> (<font color=orange>CCF-B</font>) **Ling Lin**<sup><font size=4>* </font></sup>, Tao Wang<sup><font size=4>*</font></sup>, Hao Liu, Congcong Zhu<sup>†</sup>, Jingrun Chen. [Toward Quantifiable Face Age Transformation Under Attribute Unbias](https://ieeexplore.ieee.org/abstract/document/10583942). In Proceedings of IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2024.
* <span style="background-color: #03228D; color: white; font-size: 14px; padding: 1px 4px; white-space: nowrap;">TIP 2024</span> (<font color=red>CCF-A</font>) **Ling Lin**, Hao Liu<sup>†</sup>, Jinqiao Liang, Zhendong Li, Jiao Feng, Hu Han. [Consensus-Agent Deep Reinforcement Learning for Face Aging](https://ieeexplore.ieee.org/abstract/document/10458950). In Proceedings of IEEE Transactions on Image Processing (TIP), 2024.

🥇 Honors and Awards
======
* 2026.09 Doctoral First-Class Academic Scholarship, (博士一等学业奖学金), USTC
* 2025.10 Doctoral First-Class Academic Scholarship, (博士一等学业奖学金), USTC
* 2024.10 Doctoral First-Class Academic Scholarship, (博士一等学业奖学金), USTC

<!--Academic Service
======
* Conference Reviewers: 
* Journal Reviewers: TMM -->

