# clinic-chatbot

Ladies clinic LOG 原宿 のためのリポジトリです。

## 日本語の成果物は、必ず日本の漢字字体で表示する

スライド、PDF、HTML、画像、確認用のスクリーンショットなど、日本語を表示する成果物はすべて対象です。中国語フォントの字形で描画されたものは、院長に見せてはいけません。

院長から繰り返し指摘されている事項です(2026年11月29日、講演スライドの確認用画像について再度の指摘)。

- HTML には `lang="ja"` を付ける。
- 日本語フォントを明示する。例: `'Noto Sans JP', 'Hiragino Sans', 'Hiragino Kaku Gothic ProN', 'Yu Gothic', 'Meiryo', sans-serif`。`sans-serif` や Arial だけに任せない。
- この実行環境で画像や PDF を描画するときも同じ。既定の `sans-serif` は中国語フォント(WenQuanYi Zen Hei)に解決されるため、IPAGothic などの日本語フォントを明示する。
- 見せる前に、描画結果を自分の目で見て字形を確認する。

手順の詳細は `.claude/skills/japanese-glyphs/SKILL.md` にあります。
