# UserScriptの使い方

## 設定方法

アプリ画面の右上 `...` ボタンをタップし表示されるテキストエリアにスクリプトを設定することができます。

独立した各スクリプトは下へ続けるように設置してください。(個別管理機能を実装予定です)

公開されているscriptや例は[[こちら|UserScripts]]

## 提供されるAPI

簡単にmisskey webにアクセスするためいくつかのAPIが用意されています。

### `MKReady`

web UIのロードが完了したときにイベントが発火します。
次のようにlistenできます

```javascript
window.addEventListener("MKReady", () => { alert("ready!"); }
```
