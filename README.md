# slide-assets

LT（ライトニングトーク）スライド用の公開アセット置き場。
配布PDFからリンクするデモ動画などを GitHub Pages で配信する。

## 構成

登壇ごとにフォルダを分ける。

```
slide-assets/
├── .nojekyll                         # Jekyll処理を無効化（静的ファイルをそのまま配信）
├── README.md
└── {YYYY-MM-DD}_{topic-slug}/        # 登壇ごと
    └── *.mp4                         # デモ動画
```

## 配信URL

GitHub Pages 有効化後、以下の形式で配信される。

```
https://aym-sekiguchi.github.io/slide-assets/{YYYY-MM-DD}_{topic-slug}/{ファイル名}
```

例：
```
https://aym-sekiguchi.github.io/slide-assets/2026-06-17_parallel-agent-care/demo_subagents.mp4
```

このURLを配布PDF内のデモスライドのリンク先に使う。
