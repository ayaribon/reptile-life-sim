# 爬虫類の生活シミュレーション(仮)

飼い主として爬虫類と暮らし、部屋をつくり、育てて増やして売り買いする、スマホ横画面向けのゲームの企画と試作です。

## 中身

| 場所 | 内容 |
|---|---|
| [docs/requirements.md](docs/requirements.md) | **ゲーム要件・決定事項(最初に読む)** |
| [docs/handoff-design-prompt.md](docs/handoff-design-prompt.md) | 描画AIに渡す、UIと爬虫類デザインの引継ぎプロンプト |
| [prototype/index.html](prototype/index.html) | ブラウザで遊べる試作。ファイル1つで動く |
| prototype/sprites/ | 試作で使うドット絵。サルバトールモニター、セイブシシバナヘビ(hognose/) |
| assets/source/ | オーナーから受け取った素材zip。最新は reptiles_v4.zip |
| assets/drafts/ | 使っていない草案。4畳の部屋の絵など |
| docs/screens/ | 試作の画面写真 |

## 試作の動かし方

スプライト画像を読み込むので、ローカルサーバーで開いてください。

```
cd prototype
python3 -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

セーブデータはブラウザの localStorage(キー `ootokage-v2`)に保存されます。
