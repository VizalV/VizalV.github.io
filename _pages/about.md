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

<style>
.page__content { font-size: 1.1em; }
.page__content h1 { font-size: 1.7em; }
.about-text { max-width: 860px; }
.about-text p { font-size: 1.15em; }
.about-text p.phd-note { font-family: Helvetica, Arial, sans-serif; font-size: 0.95em; font-weight: 600; color: #1f5f8b; background: #e8f4fc; border-left: 3px solid #4a9fd8; padding: 0.5em 0.8em; }
.llm-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1.5em; margin: 1.5em 0; }
.llm-card img { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; border: 1px solid #ddd; box-shadow: 3px 3px 6px #888; }
.llm-card .llm-title { margin: 0.5em 0 0.2em; font-weight: 600; line-height: 1.3; }
.llm-card .llm-links { font-size: 0.85em; }
</style>

<div id="main-view" markdown="1">

# About Me

<div class="about-text" markdown="1">

Welcome to my Homepage. I'm Vishal, an ML Research Engineer at Rutgers University, working with [Prof. Hao Wang](https://www.wanghao.in/teaching.html) (UIUC) and [Dr. Shafiq Joty](https://raihanjoty.github.io/) in collaboration with [Salesforce AI Research](https://www.salesforceairesearch.com/). I received my M.S. in Computer Science from Rutgers in May 2026. My thesis, [MAS-ProVe](https://openreview.net/forum?id=UoM3G7nKr0), studied process verification in Multi-Agent Systems (MAS) built on Large Language Models (LLMs).

I research MAS, specifically how we verify and reward the work of specialized, autonomous agents in reasoning tasks. In the future, I want to understand the reliability of the feedback we provide such agents, from the validity of individual judgments to the consequences of feedback and the limits of evaluating complex, long-horizon systems.

I am applying to PhD programs for Fall 2027 and am also open to research positions starting Spring 2027. Feel free to reach out if you think I'd be a good fit.
{: .phd-note}

</div>

# News
- *2026.11*: &nbsp;Served as a reviewer for **ICLR 2027**.
- *2026.09*: &nbsp;🎉🎉 [Reward Modeling for Multi-Agent Orchestration](https://openreview.net/forum?id=9HnmEMnWjg) is accepted to **NeurIPS 2026**!
- *2026.09*: &nbsp;Served as a reviewer for the **NeurIPS 2026 Workshop on the Agentic Web**.
- *2026.06*: &nbsp;📄 [Reward Modeling for Multi-Agent Orchestration](https://arxiv.org/abs/2606.13598) is on arXiv.
- *2026.05*: &nbsp;🎉🎉 [MAS-ProVe](https://openreview.net/forum?id=UoM3G7nKr0) is accepted to **ICML 2026**!
- *2026.05*: &nbsp;🎓 Completed my M.S. in Computer Science at Rutgers University.
- *2026.02*: &nbsp;📄 [MAS-ProVe](https://arxiv.org/abs/2602.03053) is on arXiv.
- *2025.06*: &nbsp;Started collaboration with [Salesforce AI Research](https://www.salesforceairesearch.com/) as a Machine Learning Research Engineer at Rutgers University.

# Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/Masprove.png' alt="MAS-ProVe overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems](https://openreview.net/forum?id=UoM3G7nKr0)

**Vishal Venkataramani**, Haizhou Shi, Zixuan Ke, Austin Xu, Xiaoxiao He, Yingbo Zhou, Semih Yavuz, Hao Wang, Shafiq Joty

[**Paper**](https://openreview.net/forum?id=UoM3G7nKr0) \| [**Code**](https://github.com/Wang-ML-Lab/MAS-ProVe)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/Orchrm.png' alt="Orch-RM overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Reward Modeling for Multi-Agent Orchestration](https://openreview.net/forum?id=9HnmEMnWjg)

King Yeung Tsang, Zihao Zhao, **Vishal Venkataramani**, Haizhou Shi, Zixuan Ke, Semih Yavuz, Shafiq Joty, Hao Wang

[**Paper**](https://openreview.net/forum?id=9HnmEMnWjg) \| [**arXiv**](https://arxiv.org/abs/2606.13598)
</div>
</div>

# Teaching
Teaching Assistant, Department of Computer Science, [Rutgers University](https://www.rutgers.edu/) (2x Excellent TA Award, 2024–25 & 2025–26).
- *Fall 2026*, CS210: Data Management for Data Science. Supervisor: Ananda D. Gunawardena.
- *Spring 2026*, CS461: Machine Learning Principles. Supervisor: Matthew Stone.
- *Spring 2025 - Fall 2025*, CS439: Introduction to Data Science. Supervisor: Ananda D. Gunawardena.
- *Fall 2024 - Fall 2026*, CS206: Introduction to Discrete Structures. Supervisor: Samaneh Hamidi.


</div>

<div id="showcase-view" markdown="1" style="display: none;">

# Where it Began

I created this open-source video series, with annotated Jupyter notebooks, to take students from the basics of language models to fine-tuning and building with LLM APIs.

[**All videos (Google Drive)**](https://drive.google.com/drive/folders/1g1gy1655bIoj9UQIdm5-f3oo1eDTU-2N) \| [**All notebooks (GitHub)**](https://github.com/VizalV/Introduction-to-LLMs)

<div class="llm-grid">

<div class="llm-card">
<a href="https://drive.google.com/file/d/1UEOh92D_uVw_l7i7ya9AhHf9aWZRk54o/view"><img src="images/llm/01.jpg" alt="Introduction to LLMs"></a>
<div class="llm-title">1. Introduction to LLMs</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1UEOh92D_uVw_l7i7ya9AhHf9aWZRk54o/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Introduction.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1hYbdLiORQN4h5NByW-z_ZxH0093GXWxj/view"><img src="images/llm/02.jpg" alt="Attention and Transformer Architecture"></a>
<div class="llm-title">2. Attention and Transformer Architecture</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1hYbdLiORQN4h5NByW-z_ZxH0093GXWxj/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Attention_and_Seq2Seq_Transformers.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1u1oNIlizt2AvE3kcA25cC9qOGgXuAwT9/view"><img src="images/llm/03.jpg" alt="More on Transformers and Seq2Seq Models"></a>
<div class="llm-title">3. More on Transformers + Seq2Seq Models</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1u1oNIlizt2AvE3kcA25cC9qOGgXuAwT9/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Attention_and_Seq2Seq_Transformers.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1ZF61vmtjmpqeRgZkhKwZ52ieRDnJWiT_/view"><img src="images/llm/04.jpg" alt="Sampling from an LLM"></a>
<div class="llm-title">4. Sampling from an LLM</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1ZF61vmtjmpqeRgZkhKwZ52ieRDnJWiT_/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Sampling%20from%20LLMs.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1qzkMaDUR6HSykiYToPDPEX3BhzBdOODK/view"><img src="images/llm/05.jpg" alt="Sentiment Analysis: Custom vs. Pretrained Transformer"></a>
<div class="llm-title">5. Sentiment Analysis: Custom vs. Pretrained Transformer</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1qzkMaDUR6HSykiYToPDPEX3BhzBdOODK/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Sentiment_Analysis_Using_Custom_Transformer.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/17czgOxTOVtTDN9Ytb7JgAJUHjALa2Bv8/view"><img src="images/llm/06.jpg" alt="Fine-Tuning, Part 1"></a>
<div class="llm-title">6. Fine-Tuning, Part 1</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/17czgOxTOVtTDN9Ytb7JgAJUHjALa2Bv8/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Fine_Tune_LLM.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1Px9vXRWNkCplSi1zRQUio4TFWyIe2f2-/view"><img src="images/llm/07.jpg" alt="Fine-Tuning, Part 2"></a>
<div class="llm-title">7. Fine-Tuning, Part 2</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1Px9vXRWNkCplSi1zRQUio4TFWyIe2f2-/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/Fine_Tune_LLM.ipynb">Notebook</a></div>
</div>

<div class="llm-card">
<a href="https://drive.google.com/file/d/1dXKU1kbwDjZmzIuJDA7NlKkC1Kh0hp7s/view"><img src="images/llm/08.jpg" alt="LLM APIs and a Chatbot"></a>
<div class="llm-title">8. LLM APIs + Building a Chatbot</div>
<div class="llm-links"><a href="https://drive.google.com/file/d/1dXKU1kbwDjZmzIuJDA7NlKkC1Kh0hp7s/view">Video</a> | <a href="https://github.com/VizalV/Introduction-to-LLMs/blob/main/openai_api_demo.ipynb">Notebook</a></div>
</div>

</div>

The repository also includes a notebook on the [OpenAI Agents SDK](https://github.com/VizalV/Introduction-to-LLMs/blob/main/OpenAI_Agents_SDK.ipynb).

</div>

<script>
(function () {
  var mainView = document.getElementById('main-view');
  var showcaseView = document.getElementById('showcase-view');
  function showShowcase() { mainView.style.display = 'none'; showcaseView.style.display = ''; window.scrollTo(0, 0); }
  function showMain() { showcaseView.style.display = 'none'; mainView.style.display = ''; }
  function route() {
    if (location.hash === '#showcase') { showShowcase(); return; }
    showMain();
    var target = location.hash && document.getElementById(location.hash.slice(1));
    if (target) { target.scrollIntoView(); }
  }
  // Runs before the template's smooth-scroll handler, so menu links can switch views in place.
  document.addEventListener('click', function (e) {
    var link = e.target.closest && e.target.closest('a[href*="#"]');
    if (!link || link.pathname !== location.pathname) { return; }
    if (link.hash === '#showcase') {
      e.preventDefault();
      e.stopPropagation();
      if (location.hash !== '#showcase') { history.pushState(null, '', '#showcase'); }
      showShowcase();
    } else if (mainView.style.display === 'none') {
      history.pushState(null, '', link.hash);
      showMain();
    }
  }, true);
  window.addEventListener('popstate', route);
  // Open the CV link in the top menu in a new tab.
  document.querySelectorAll('.masthead a[href$=".pdf"]').forEach(function (a) { a.target = '_blank'; a.rel = 'noopener'; });
  route();
})();
</script>
