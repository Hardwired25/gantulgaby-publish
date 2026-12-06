# Kindle book note template

Used by the Kindle Highlights plugin. Cover images stay in the note body; no image URL is stored in Properties.

## File content template

```nunjucks
---
title: {{ title | dump }}
author: {{ author | dump }}
{% if publicationDate %}
{% if "年" in publicationDate %}
published-year: {{ publicationDate.split("年")[0] }}
{% elif "/" in publicationDate %}
published-year: {{ publicationDate.split("/")[0] }}
{% elif "-" in publicationDate %}
published-year: {{ publicationDate.split("-")[0] }}
{% else %}
published-year: {{ publicationDate.split(" ") | last | replace(",", "") }}
{% endif %}
{% else %}
published-year:
{% endif %}
pages: {% if pages %}{{ pages }}{% endif %}
{% if asin %}kindle-asin: {{ asin | dump }}{% endif %}
{% if lastAnnotatedDate and lastAnnotatedDate != "Invalid date" %}kindle-lastAnnotatedDate: {{ lastAnnotatedDate | dump }}{% endif %}
status: reading
tags:
  - books
  - hobbies
my score: ""
---
| {% if imageUrl %}![Cover]({{ imageUrl }}){% endif %} | <strong>Author:</strong> {% if authorUrl %}<a href="{{ authorUrl }}">{{ author }}</a>{% else %}{{ author }}{% endif %}<br>{% if publicationDate %}<strong>Published:</strong> {{ publicationDate }}<br>{% endif %}{% if pages %}<strong>Pages:</strong> {{ pages }}<br>{% endif %}{% if url %}<a href="{{ url }}">Amazon</a>{% endif %}{% if appLink %} · <a href="{{ appLink }}">Kindle</a>{% endif %} |
| --- | --- |

## Highlights

---

{{ highlights }}

## My Notes
```

## Highlight template

```nunjucks
> {{ text }}{% if page and appLink %} — [p. {{ page }}]({{ appLink }}){% elif page %} — p. {{ page }}{% elif location and appLink %} — [p. {{ location }}]({{ appLink }}){% elif location %} — p. {{ location }}{% endif %}{% if note %}
> *Note:* {{ note }}{% endif %}
```

