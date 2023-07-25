# インストールできる既存のscript

_随時追加予定。_
増やしてくれてもええんやで…!

<details>
<summary>全ユーザーに猫耳を生やす</summary>

```js
// ==UserScript==
// @name        Misskey Cat Paradise
// @version     0.1
// @description Nyaaaaaaa
// @author      @fuwa2003@misskey.io
// @match        https://misskey.io/*
// ==/UserScript==

window.addEventListener("load", function () {
  'use strict';
  const observerConfig = {
    childList: true,
    subtree: true
  };

  function observerCallback(mutationsList, observer) {
    for (let mutation of mutationsList) {
      if (mutation.type === 'childList') {
        const el = document.querySelectorAll('.x6tH3'); // Avatar
        el.forEach(e => {
          if (e.classList.contains('xyRmg')) return;
          e.classList.add('xyRmg');
          const ears = document.createElement('div');
          ears.classList.add('xbyxl');
          ears.innerHTML = '<div class="xhUxx"></div><div class="xudJZ"></div>';
          e.appendChild(ears);
        });
      }
    }
  }

  const observer = new MutationObserver(observerCallback);
  observer.observe(document.body, observerConfig);
});
```

</details>

## サンプル
動作確認のためのサンプルです

<details>
<summary>文字色を赤に変える</summary>

```js
window.addEventListener("MKReady", () => { document.getElementById("misskey_app").style.color = "red"; });
```
</details>

## その他

[GreasyForkで公開されているUserScript](https://greasyfork.org/ja/scripts/by-site/misskey.io) も動作するはずですが、
PC操作を前提としている可能性があることに注意してください。