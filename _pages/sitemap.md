---
layout: plain
title: "Sitemap"
permalink: /sitemap/
---

- [Home]({{ '/' | relative_url }})
{% for link in site.data.navigation.main -%}
- [{{ link.title }}]({{ link.url | relative_url }})
{% assign children = site.pages | where: "parent", link.url -%}
{% for child in children %}  - [{{ child.title }}]({{ child.url | relative_url }})
{% endfor -%}
{% endfor %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})
