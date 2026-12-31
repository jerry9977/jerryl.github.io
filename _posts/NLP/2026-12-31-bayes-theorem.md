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

拖动滑块，看先验 (prior) 和似然 (likelihood) 怎么改变后验 (posterior)。后面有公式推导、一个手算例子，还有自测题 (self-test)。

[单独打开这个互动页面]({{ site.baseurl }}/interactive/bayes/)

<iframe id="bayes" src="{{ site.baseurl }}/interactive/bayes/" title="贝叶斯数学复习互动页面" style="width:100%;height:4600px;border:0"></iframe>
<script>
addEventListener('message', function (e) {
  if (e.origin === location.origin && e.data && e.data.bayesHeight) {
    document.getElementById('bayes').style.height = e.data.bayesHeight + 'px';
  }
});
</script>
