# DOM操作でtextを変更する練習

document.getElementById()は、HTMLのid属性を基に特定の要素（DOM要素）を1つだけ取得するメソッド

addEventListenerとは
マウスによるクリックやキーボードからの入力といった様々なイベント処理を実行するメソッド。

```text
対象の要素.addEventListener(種類, () => {
  // 処理を記述
});
_________________
イベント種類	内容
load	Webページの読み込みが完了したとき（画像などのリソースすべて含む）
DOMContentLoaded	Webページが読み込みが完了したとき（画像などのリソースは含まない）
click	マウスボタンをクリックしたとき
mousedown	マウスボタンを押しているとき
mouseup	マウスボタンを離したとき
mousemove	マウスカーソルが移動したとき
keydown	キーボードのキーを押したとき
keyup	キーボードのキーを離したとき
keypress	キーボードのキーを押しているとき
change	フォーム部品の状態が変更されたとき　
submmit	フォームのsubmitボタンを押したとき
scroll	画面がスクロールしたとき
```

innerTextは、JavaScriptでHTML要素内の「ブラウザに表示されているテキスト」を取得・変更するプロパティです。タグ（<span>など）は無視し、非表示（display:none）の文字は取得しません。
