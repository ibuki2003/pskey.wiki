# UserScriptの使い方

## 設定方法

アプリ画面の右上 `...` ボタンをタップし表示されるダイアログよりスクリプトを設定することができます。

右上の追加ボタンからスクリプトを追加していくことができます。

公開されているscriptや例は[[こちら|UserScripts]]

## 提供されるAPI

簡単にmisskey webにアクセスするためいくつかのAPIが用意されています。

### `MKReady`

web UIのロードが完了したときにイベントが発火します。
次のようにlistenできます

```javascript
window.addEventListener("MKReady", () => { alert("ready!"); }
```
