---
layout:     post
title:      "贝叶斯定理和朴素贝叶斯 (Bayes' Theorem & Naive Bayes)"
subtitle:   "互动数学复习"
date:       2026-12-31 14:00:00
author:     "Jerry"
header-img: "img/post-bg-unimelb.png"
catalog: false
no-catalog: true
tags:
    - ML
    - NLP
---

<iframe id="bayes" src="{{ site.baseurl }}/interactive/bayes/" title="贝叶斯数学复习互动页面" style="width:100%;height:4600px;border:0"></iframe>
<script>
addEventListener('message', function (e) {
  if (e.origin === location.origin && e.data && e.data.bayesHeight) {
    document.getElementById('bayes').style.height = e.data.bayesHeight + 'px';
  }
});
</script>
