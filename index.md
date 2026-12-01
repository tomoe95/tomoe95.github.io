# Checker-chan（チェッカーちゃん）

**Choose your language / 言語を選んでください：** [English](en/) · [日本語](ja/)

<script>
// 閲覧者のブラウザの第一言語で振り分け（何も保存しない）/ forward by the browser's first language (nothing is stored)
(function () {
  var lang = (navigator.languages && navigator.languages[0]) || navigator.language || 'en';
  location.replace(/^ja\b/i.test(lang) ? 'ja/' : 'en/');
})();
</script>
