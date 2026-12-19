# フェンリル 3Dリソースパック (Eaglercraft 26.3対応)

Blockbenchで作成した精巧なフェンリルを、Eaglercraft 26.3のゲーム内に登場させる3Dリソースパックです。
「くり抜かれたカボチャ（Carved Pumpkin）」の見た目をフェンリルに置き換えています。

## 📥 ダウンロード方法（重要）
画面右側の **「Releases」** から **`Fenrir_Pack_26.3.zip`** をダウンロードしてください。
※緑色の「Code」＞「Download ZIP」からダウンロードすると2重ZIPになり、ゲーム内で認識されないためご注意ください。

## 🎮 導入手順
1. Eaglercraft 26.3 を起動し、**「設定（Options）」＞「リソースパック（Resource Packs）」** を開きます。
2. ダウンロードした `Fenrir_Pack_26.3.zip` を画面にドラッグ＆ドロップ（またはファイル選択）します。
3. 右側の「選択中（Selected）」に移動させて「完了」を押します。

## 🐺 オオカミをフェンリルにするコマンド
手懐けたオオカミの近くで、以下の2つのコマンドを順番に実行してください。

1. オオカミの頭にフェンリルを装備させる：
`/item replace entity @e[type=wolf,limit=1,sort=nearest] armor.head with carved_pumpkin`

2. 元のオオカミの体を透明にする：
`/effect give @e[type=wolf,limit=1,sort=nearest] invisibility infinite 1 true`
