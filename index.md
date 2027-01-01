---
layout: homepage
---

<div class="terminal-hero" id="home">
  <div class="terminal-hero__bar">
    <span class="terminal-dot terminal-dot--red"></span>
    <span class="terminal-dot terminal-dot--yellow"></span>
    <span class="terminal-dot terminal-dot--green"></span>
    <span class="terminal-hero__title">youlu@fudan:~</span>
    <span class="terminal-hero__status">● online</span>
  </div>
  <div class="terminal-hero__body">
    <div class="terminal-line"><span class="terminal-prompt">$</span> hi, I'm <strong>You Lu</strong></div>
    <div class="terminal-output terminal-output--name">You Lu</div>
    <div class="terminal-output terminal-output--muted">Ph.D. Student · Fudan University · AI system engineering</div>
    <div class="terminal-line terminal-line--spaced"><span class="terminal-prompt">$</span> research --focus</div>
    <div class="terminal-output terminal-output--accent">LLM agents · runtime assurance · autonomous driving safety</div>
    <div class="terminal-facts">
      <div>
        <span class="terminal-facts__label">CURRENT RESEARCH</span>
        <span>Agent reliability, execution harnesses, sandbox environments, and safety assurance.</span>
      </div>
      <div>
        <span class="terminal-facts__label">EDUCATION</span>
        <span>Ph.D. student at Fudan University · Software Engineering, Soochow University.</span>
      </div>
    </div>
    <div class="terminal-actions">
      <a href="#research-interests">[ explore research ]</a>
      <a href="{{ site.cv_link | relative_url }}" target="_blank" rel="noopener">[ open cv ]</a>
      <a href="mailto:{{ site.email }}">[ contact ]</a>
    </div>
  </div>
</div>

## About Me

I am a PhD student in the [College of Computer Science and Artificial Intelligence](https://ai.fudan.edu.cn/) at [Fudan University](https://www.fudan.edu.cn/en/), under the supervision of Prof. [Bihuan Chen](https://chenbihuan.github.io/) and Prof. [Xin Peng](https://cspengxin.github.io/). I received my bachelor's degree in software engineering from [Soochow University](http://eng.suda.edu.cn/) in 2022.

My work connects software engineering with reliable AI systems. I study how agents plan, use tools, recover from failures, and operate within execution environments that can be monitored and trusted.

## Research Interests

<div class="research-grid">
  <div class="research-card">
    <span class="research-card__index">01</span>
    <strong>AI system engineering</strong>
    <span>SE4AI, AI4SE, fuzzing, testing, and empirical methods for engineering AI-enabled software.</span>
  </div>
  <div class="research-card">
    <span class="research-card__index">02</span>
    <strong>LLM-based agents</strong>
    <span>Planning, tool use, memory management, runtime monitoring, evaluation, and reliable execution.</span>
  </div>
  <div class="research-card">
    <span class="research-card__index">03</span>
    <strong>Autonomous driving safety</strong>
    <span>Simulation-based testing, scenario generation, dynamic NPC behavior modeling, and runtime safety assurance.</span>
  </div>
</div>

I am especially interested in the boundary between an agent's reasoning and the system that executes it. This includes how tools are selected, how state is stored and recovered, how failures are diagnosed, and how runtime monitors can keep autonomous systems within safe operating limits.

{% include_relative _includes/news.md %}

{% include_relative _includes/featured-publications.md %}

<div class="split-sections">
  {% include_relative _includes/awards.md %}
  {% include_relative _includes/services.md %}
</div>
