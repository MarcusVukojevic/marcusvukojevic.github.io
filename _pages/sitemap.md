---
layout: plain
title: "Sitemap"
permalink: /sitemap/
---

- [Home]({{ '/' | relative_url }})
{% for link in site.data.navigation.main -%}
- [{{ link.title }}]({{ link.url | relative_url }})
{% endfor %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})
