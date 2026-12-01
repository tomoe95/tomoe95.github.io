---
title: Checker-chan
---

<div class="chooser" markdown="0">
<h1>Checker-chan</h1>
<p>Choose your language · 言語を選んでください</p>
<div class="choices"><a href="en/" hreflang="en">English</a><a href="ja/" hreflang="ja">日本語</a></div>
</div>

<script>
// 閲覧者のブラウザの第一言語で振り分け（何も保存しない）/ forward by the browser's first language (nothing is stored)
(function () {
  var lang = (navigator.languages && navigator.languages[0]) || navigator.language || 'en';
  location.replace(/^ja\b/i.test(lang) ? 'ja/' : 'en/');
})();
</script>
