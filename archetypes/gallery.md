---
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: '{{ .Date }}'
draft: true
description: ''
image: 'assets/gallery/{{ dateFormat "2006_01_02" .Date }}/your-image.png'
categories: []
tags: []
---

Describe this image.
