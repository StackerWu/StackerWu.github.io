---
title: 全部笔记
---

```base
filters:
  and:
    - file.ext == "md"
    - file.path != "index.md"
views:
  - type: list
    name: 全部笔记
    order:
      - file.name
```
