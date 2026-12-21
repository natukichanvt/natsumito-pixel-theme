# natsumito-pixel-theme

Google Antigravity 用のカスタム UI テーマプラグインです。  
『なつみとラジオ』の **なつきちゃん** と **みとあちゃん** が、Home 画面とチャット入力欄の上で可愛くアニメーションします（**Dark / Light 両対応**）。

![Home Preview](preview/home_dark_preview.png)

## 特徴

- **Dark / Light ペアテーマ**
  - Dark: 深いネイビーベースにターコイズ＆パステルピンクのアクセント
  - Light: 温かみのあるクリームベースに落ち着いたターコイズ＆ローズのアクセント
- **Home 壁紙（`1280×720`・16フレーム ロスレス WebP）**
  - 挨拶ピルの上に2人が並び、待機・まばたき・両手バンザイのジャンプを披露
  - グラデーション空、三日月（Dark）、流れる雲、草ドット＆お花のミニステージ、音符＆ハート
- **Chat 壁紙（`1280×720`・72フレーム / 約16.6秒 自律ループ ロスレス WebP）**
  - チャット入力欄のすぐ上を2人が自律的にお散歩
  - **待機 → 左へお散歩 → 出会い＆雑談（`…` / `♪` / `♥`）→ 両手バンザイジャンプ（`！` / `✨`）→ ひと休み（閉じ目 `zZz`）→ 帰還（`♪`）**
- **滑らかな `LANCZOS` 高品質縮小（Premultiplied Alpha）**・`rendering: "auto"` 設定済み

![Chat Roaming Preview](preview/chat_roam_contact_dark.png)

## インストール方法

このリポジトリの内容を、Antigravity のグローバルプラグインディレクトリへ配置してください。

### Windows (PowerShell)
```powershell
git clone https://github.com/natukichanvt/natsumito-pixel-theme.git "$env:USERPROFILE\.gemini\config\plugins\natsumito-pixel-theme"
```

### macOS / Linux
```bash
git clone https://github.com/natukichanvt/natsumito-pixel-theme.git ~/.gemini/config/plugins/natsumito-pixel-theme
```

## 適用手順

1. Antigravity の **Plugins Manager / Themes** を開き、**Natsumito Pixel** のテーマカードで **Apply** をクリックします。
2. **New chat（Home）** またはチャット画面を開くと、アニメーション壁紙が表示されます。
3. 元のテーマに戻す場合は、**Settings > Appearance > Preset** から `Default` などを選択してください。

## ファイル構成

```text
natsumito-pixel-theme/
├── plugin.json                         # プラグインマニフェスト
├── themes/
│   ├── natsumito-pixel-dark.json       # ダークテーマ定義
│   └── natsumito-pixel-light.json      # ライトテーマ定義
├── assets/
│   ├── home_dark.webp                  # Home ダーク壁紙 (504 KiB)
│   ├── home_light.webp                 # Home ライト壁紙 (523 KiB)
│   ├── chat_dark.webp                  # Chat ダーク壁紙 (1.96 MiB)
│   └── chat_light.webp                 # Chat ライト壁紙 (1.64 MiB)
├── preview/                            # README 用プレビュー画像
├── docs/CREDITS.md                     # 参考元クレジット
├── LICENSE                             # ライセンス（MIT + キャラ権利表記）
└── .gitignore
```

## ライセンス

- 設定ファイル・マニフェスト・ドキュメント（`plugin.json`, `themes/`, `README.md`, `docs/`）: **MIT License**
- キャラクター画像・アニメーション壁紙・プレビュー（`assets/`, `preview/`）: **著作権留保**（なつみとラジオ）。Antigravity 上での個人利用・インストールは自由ですが、画像素材の無断再配布・販売はご遠慮ください。
- 詳細は [LICENSE](LICENSE) および [docs/CREDITS.md](docs/CREDITS.md) をご覧ください。
