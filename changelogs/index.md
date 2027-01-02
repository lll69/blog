---
layout: post
title: "项目更新日志"
categories: [changelog]
lang: zh-CN
exclude_nav: true
---

<ul>
    {%- for my_page in site.pages -%}
        {%- if my_page.title and my_page.categories contains "changelog" and my_page.is_changelog -%}
        <li>
        <a href="{{ my_page.url | relative_url }}">{{ my_page.title }}</a>
        <small>{{ my_page.date | date: "%Y-%m-%d" }}</small>
        </li>
        {%- endif -%}
    {%- endfor -%}
</ul>
