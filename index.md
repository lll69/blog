---
layout: base
title: 主页
top_link: https://lll69.github.io/
---

# 页面

<ul>
    {%- for my_page in site.pages -%}
        {%- if my_page.title -%}
            {% unless my_page.is_changelog or my_page.url == "/" or my_page.url == "/index.html" %}
            <li>
            <a href="{{ my_page.url | relative_url }}">{{ my_page.title }}</a>
            <small>{{ my_page.date | date: "%Y-%m-%d" }}</small>
            </li>
            {% endunless %}
        {%- endif -%}
    {%- endfor -%}
</ul>

# 文章

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small>{{ post.date | date: "%Y-%m-%d" }}</small>
    </li>
  {% endfor %}
</ul>
