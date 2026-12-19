---
date: '{{ .Date }}'
draft: true
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
author: 'iNITAL'
tags: []
# pinned: true            # 首页“置顶文章”
# featured: true          # 首页“精选文章”
# groups: ['技术']          # 标签组；具体映射见 data/tag_groups.yaml
# columns: ['iNITAL 的垃圾站']
# cover:
#   image: "cover.webp"
#   alt: ""
#   caption: ""
---