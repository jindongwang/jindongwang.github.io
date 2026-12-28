---
layout: page
permalink: /research/
title: Research
nav: true
---

The long-term research goal is to understand and improve modern AI models (e.g., pre-trained models, large language models, and multimodal models). We create new theory, algorithms, applications, and open-sourced library to achieve our goal. The following lists some of the key research focuses and my full publications can be found at [Google Scholar](https://scholar.google.com/citations?hl=en&user=hBZ_tKsAAAAJ&view_op=list_works&sortby=pubdate). 

You are welcome to read the *annual review of my research*: [2026](https://jd92wang.notion.site/My-Research-in-2026-A-Review-443b4ea70d8e8028bcd2fe7c38ff8a7f?source=copy_link), [2025](https://jd92wang.notion.site/My-Research-in-2025-A-Review-2cdb4ea70d8e80248b6feec9fdc3a99b), [2024](https://jd92wang.notion.site/My-Research-in-2024-A-Review-157b4ea70d8e80cf9cabe45c72844846?source=copy_link), [2023](https://jd92wang.notion.site/My-Research-in-2023-A-Review-e8501114977d44b99cb01ae57e1f0856?source=copy_link).

<center>
<a href="../assets/img/research-overview-2026.svg"><img src="../assets/img/research-overview-2026.svg" alt="Reliable Foundation Models: Evaluation, Robustness, and Alignment. Research overview of AI evaluation, personalization and alignment, agentic AI, consistent unified multimodal models, catastrophic inheritance, and trustworthy machine learning, contributing theory, algorithms, applications, and open-source tools." style="width: 100%; height: auto;"/></a>
</center>

<div class="research-content" markdown="0">
  <div class="research-columns research-themes">
    {% for theme in site.data.research.themes %}
      <section class="research-theme">
        <header>
          <h2>{{ theme.title }}</h2>
          <p>{{ theme.description }}</p>
        </header>
        <div>
          {% for topic in theme.topics %}
            <div class="research-topic">
              <details>
                <summary>{{ topic.title }}</summary>
                <div class="research-topic-body">
                  {{ topic.description | markdownify }}
                  <ul>
                    {% for paper in topic.further %}
                      <li>{{ paper | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
                    {% endfor %}
                  </ul>
                </div>
              </details>
              <div class="research-featured">{{ topic.featured | join: ' · ' | markdownify }}</div>
            </div>
          {% endfor %}
        </div>
      </section>
    {% endfor %}
  </div>

  <details class="research-earlier">
    <summary>Earlier research <span>Transfer learning, federated learning, and more</span></summary>
    <p>Other research spans machine learning, transfer learning, out-of-distribution generalization, and federated learning.</p>
    {{ site.data.research.earlier | join: ' · ' | markdownify }}
  </details>

  <div class="research-columns research-archives">
    {% for archive in site.data.research.archives %}
      <section>
        <h2 id="{{ archive.title | slugify }}">{{ archive.title }}</h2>
        {% assign preview = archive.entries | slice: 0, 3 %}
        {% include research-entries.liquid entries=preview %}
        {% if archive.entries.size > 3 %}
          {% assign remaining = archive.entries | slice: 3, archive.entries.size %}
          <details class="research-more">
            <summary>
              <span class="research-when-closed">View all {{ archive.entries.size }} {{ archive.unit }} ▾</span>
              <span class="research-when-open">Show less ▴<span class="sr-only"> ({{ archive.title }})</span></span>
            </summary>
            {% include research-entries.liquid entries=remaining %}
            {% if archive.image %}
              <img src="{{ archive.image | relative_url }}" alt="Research sponsors" loading="lazy">
            {% endif %}
          </details>
        {% endif %}
      </section>
    {% endfor %}
  </div>
</div>
