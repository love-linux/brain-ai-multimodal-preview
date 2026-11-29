# brainAI マルチモーダルプレビュー（最悪のマルチモーダル）

Sharp Brain（電子辞書）実機で動く日本語マルチモーダルのプレビューです。
テキストモデル本体は [brain-AI-preview](https://github.com/love-linux/brain-AI-preview) にあります。こちらは音声・画像・動画モデルだけを分けた置き場です。

同じモデルを Hugging Face にも置いています: [yamada2wasabi/brain-ai-multimodal-preview](https://huggingface.co/yamada2wasabi/brain-ai-multimodal-preview)

実機用の一式パッケージは、このリポジトリのリリースにあります。

- 音声認識 `aud/asr_int8.bin`（284KB）
- 音声合成 `aud/tts_int8.bin`（560KB）: 声は単一話者（男性ナレーター）1種類のみ。漢字の読み変換に `yomi.bin` を使います（辞書のライセンスは `aud/YOMI_LICENSE.txt`）
- 画像生成 `img/`（生成器＋復号器）: 64×64px。同じ条件では構図が似通う多様性不足があります
- 画像分類 `img/cls.bin`
- 動画生成 `vid/vid.bxv`（743KB）: **プロトタイプ**。32×32px・16フレーム。動きラベルの条件付けは効いていません

## 作者とライセンス

作者: **love-linux**

再配布するときは、作者名「love-linux」と配布元のリンクを必ず明記してください。

- **モデル**（このリポジトリの全ファイル）: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ja) で公開しています。使うときは作者として「love-linux」の表示を残し、改変した場合は同じライセンスで公開してください。
- **読み辞書 `yomi.bin`**: JMdict / KANJIDIC2（EDRDG）由来です。同梱の `aud/YOMI_LICENSE.txt` に従ってください。

## Source policy

The models (weights) are open under CC BY-SA 4.0. The brain-ai application itself is closed-source and distributed as binaries only.

## コミュニティ

Discord サーバ「brainAI / Edge AI Lab」で実機報告と技術話をしています。
招待リンク: https://discord.gg/NRrf4Xuh
