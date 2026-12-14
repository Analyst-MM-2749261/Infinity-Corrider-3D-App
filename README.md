# 無限回廊3D ｜ Infinite Corridor 3D

[English](README.en.md)

和風建築が上下左右に果てしなく連なる空間を、ブラウザだけで眺めたり飛び回ったりできる3Dアプリです。
HTMLファイル1枚（約13.7MB）で動き、外部ファイルの読み込みや通信は行いません。

- **デモ**：https://analyst-mm-2749261.github.io/<REPO_NAME>/
- **動画**：https://youtu.be/xE0PnzXJgpQ
- **解説記事（Zenn）**：https://zenn.dev/hajimeteradio3/articles/1506ff27f6a11a

## 3つのモデル

| モデル | 内容 |
|---|---|
| 建物全体 | 和風の建物を外から眺めます。5つの視点の切り替えと、建物の中を自動で歩く「自動巡回」があります |
| 吹き抜け | 巨大な吹き抜け空間を、用意された飛行ルートで自動周遊します |
| 無限空間 | 部品を手続き的に無限に並べた空間を、自動飛行または自由飛行で進みます（起動時の表示） |

## 動作環境

- WebGL 2 に対応したブラウザ（最近のChrome・Edge・Firefox・Safari）
- PCとスマートフォン（縦向き）に対応しています
- データの展開に `DecompressionStream` を使うため、古いブラウザでは動きません

## 操作方法

**建物全体・吹き抜け**

- ドラッグ：視点の回転
- 右ドラッグ：移動
- ホイール：拡大・縮小

**無限空間の自由飛行（PC）**

- ドラッグ：視点移動
- W A S D：飛行
- E：上昇　Q：下降
- Shift：加速

**無限空間の自由飛行（スマートフォン）**

- 左下のスティック：移動
- 画面をドラッグ：見回す
- ↑ ↓ ボタン：上昇・下降

## 使い方

- **ブラウザで開く**：上のデモのURLを開きます。
- **手元で開く**：`index.html` をダウンロードし、ブラウザで開きます。サーバーは不要です。

## GitHub Pages での公開手順

1. このリポジトリの **Settings** → **Pages** を開きます。
2. **Build and deployment** の **Source** で **Deploy from a branch** を選びます。
3. **Branch** で `main`、フォルダで `/ (root)` を選び、**Save** を押します。
4. 数分後、`https://analyst-mm-2749261.github.io/<REPO_NAME>/` で公開されます。

## 制作について

このアプリは、AI（OpenAI Codex）を使って制作しました。Blenderでの3Dモデルの作成、アプリ用のデータ形式への変換、アプリ本体のコードは、すべてCodexが担当しています。

## ライセンス

このリポジトリは、アプリのプログラムと `index.html` に埋め込まれた3Dデータを含め、すべて [MIT License](LICENSE) で公開しています。同じ全文を `index.html` の先頭にもコメントで記載しています。

ただし、`index.html` に同梱している three.js r174（OrbitControlsを含む）の著作権は three.js authors にあり、three.js 自身のMITライセンスに従います。ライセンス全文は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) にあります。
