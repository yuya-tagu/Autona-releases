# Autona

**格闘ゲーム大会の配信支援デスクトップアプリ**
スコアボード管理・大会データ連携・統計表示・OBS 用オーバーレイ出力をひとつに統合します。

*A streaming companion for fighting-game tournaments: scoreboard control, tournament data, stats, and OBS overlays.*

> このリポジトリは **公式配布物（ビルド済みバイナリ）の配布専用** です。ソースコードは [yuya-tagu/Autona](https://github.com/yuya-tagu/Autona) で MIT License の下に公開しています。
> *This repository hosts the official prebuilt binaries only. The source code is published under the MIT License at [yuya-tagu/Autona](https://github.com/yuya-tagu/Autona).*

[![最新リリース](https://img.shields.io/github/v/release/yuya-tagu/Autona-releases?label=latest)](https://github.com/yuya-tagu/Autona-releases/releases/latest)

---

## ダウンロード / Download

最新版の `release-windows.zip` を [**Releases**](https://github.com/yuya-tagu/Autona-releases/releases/latest) から取得してください。

正式版は Windows 向けです。macOS（Apple Silicon）向けには、ウィンドウなしで動くヘッドレス版の**試験版**をプレリリースとして置いています（正式版ではありません）。対象と制限は [リリース一覧](https://github.com/yuya-tagu/Autona-releases/releases) の該当リリースを参照してください。

*The official release is for Windows. An experimental headless build for macOS (Apple Silicon) is available as a pre-release; see the [release list](https://github.com/yuya-tagu/Autona-releases/releases) for its scope and limitations.*

### 動作環境（Windows 版）

- Windows 10 / 11（64-bit）
- 空き容量 約 600 MB（描画用の Qt WebEngine ランタイムを同梱しているため）
- 追加のランタイムインストールは不要です

### インストールと起動

1. `release-windows.zip` をダウンロードして展開する
2. 展開された `Autona` フォルダ内の **`Autona.exe`** を実行する

`Autona.exe` にはコード署名がありません。初回起動時に「Windows によって PC が保護されました」と表示された場合は、この [公式の Releases](https://github.com/yuya-tagu/Autona-releases/releases) から取得したものだと確認したうえで、「詳細情報」→「実行」を選ぶと起動できます。

*`Autona.exe` is not code-signed. If Windows shows "Windows protected your PC" on first launch, confirm that you downloaded it from the [official Releases](https://github.com/yuya-tagu/Autona-releases/releases) of this repository, then choose "More info" → "Run anyway".*

初回起動時、設定や選手データは空の状態から自動生成されます。

> **重要**: `Autona.exe` と同じ階層にある **`_internal/` フォルダは必須** です。
> ランチャ単体では起動しません。移動・コピーは必ずフォルダごと行ってください。
>
> *`Autona.exe` needs the `_internal/` folder beside it — move/copy the whole folder, never the exe alone.*

### 自動アップデート

アプリ内アップデーターが本リポジトリの最新リリースを確認し、ワンクリックで更新できます。更新はアプリ終了後に外部ヘルパーが安全に適用するため、Qt ランタイムが変わる更新も自動で行えます。

---

## 主な機能 / Features

**配信・スコアボード**

- **スコアボード管理** — チーム/選手・スコア・キャラ選択をリアルタイム編集
- **配信オーバーレイ** — OBS 等で使える HTML アニメーション付きテンプレート
- **サムネイル生成** — 大会サムネイル画像の自動生成

**大会データ**

- **トーナメント連携** — Start.gg からブラケット・対戦表・参加者を取得
- **統計表示** — H2H（直接対決）・Last Sets・Tournament History
- **ローカル選手 DB** — タグ・国籍・メインキャラを保存

**運用支援**

- **Web リモート操作** — 同一ネットワークのブラウザからスコアボードを操作
- **グローバルホットキー** — キーボードからスコアを直接操作

---

## ご利用について・お問い合わせ / Usage & Contact

Autona は [MIT License](https://github.com/yuya-tagu/Autona/blob/main/LICENSE) で提供しています。利用形態（個人・コミュニティ・法人）による条件の違いはなく、利用にあたって事前のお問い合わせは不要です。配布バイナリを使うときの注意事項（無保証・外部サービスの規約・ユーザーデータの扱い）は、配布物同梱の `TERMS.md`（[ソースリポジトリの TERMS.md](https://github.com/yuya-tagu/Autona/blob/main/TERMS.md) と同じもの）を参照してください。

*Autona is provided under the [MIT License](https://github.com/yuya-tagu/Autona/blob/main/LICENSE). The terms are the same for personal, community, and business use, and no prior contact is required. For notes on using the distributed binary (no warranty, third-party service terms, handling of user data), see the bundled `TERMS.md`.*

開発元の **HiveeWorks** は、大会・イベントの運営支援や配信サポートも行っています。導入支援・運用サポートをご希望の場合は、お気軽にご相談ください（任意のご案内で、Autona の利用条件ではありません）。

*HiveeWorks, the developer, also offers tournament/event operations and streaming support. If you would like help with setup or operation, feel free to get in touch — this is optional and not a condition of using Autona.*

**お問い合わせ窓口 / Contact**: [公式 Discord コミュニティ](https://discord.gg/yAFAmhaUqn)

---

## ライセンス / License

| 対象 | ライセンス |
|------|-----------|
| Autona（ソースコード・配布バイナリ） | [MIT License](https://github.com/yuya-tagu/Autona/blob/main/LICENSE)（© 2026 taguyan and Autona contributors） |
| 上流 [TournamentStreamHelper](https://github.com/joaorb64/TournamentStreamHelper)（© 2024 João Ribeiro Bezerra）由来の部分 | MIT License（著作権表示は `LICENSE` に保持） |
| Qt / PySide6 | LGPL v3（動的リンク。`_internal/` 内のライブラリは利用者が差し替え可能） |

配布バイナリのご利用上の注意は `TERMS.md`、「Autona」の名称・アイコンの扱いは `TRADEMARK.md` を参照してください。いずれも配布物に同梱しており、正本は [ソースリポジトリ](https://github.com/yuya-tagu/Autona) にあります。

同梱する第三者ソフトウェアのライセンスは `THIRD-PARTY-NOTICES.md` と `licenses/` フォルダに、素材（フォント・国旗画像等）の出典は `ATTRIBUTIONS.md` に集約しています。これら第三者のファイルには MIT License は及びません。特に `layout/include/gsap.min.js`（GSAP）は、オープンソースライセンスではない GSAP Standard "No Charge" License（`licenses/GSAP-LICENSE.txt`）の下で同梱しています。

*Autona (source code and distributed binaries) is released under the [MIT License](https://github.com/yuya-tagu/Autona/blob/main/LICENSE) (© 2026 taguyan and Autona contributors). The copyright notice of the upstream TournamentStreamHelper (MIT License) is preserved in `LICENSE`. For notes on the distributed binary see `TERMS.md`; for the use of the "Autona" name and icon see `TRADEMARK.md`. Qt / PySide6 is used under the LGPL v3 (dynamically linked). The MIT License does not extend to bundled third-party files; in particular, GSAP (`layout/include/gsap.min.js`) is bundled under the GSAP Standard "No Charge" License (`licenses/GSAP-LICENSE.txt`), which is not an open-source license.*

## 謝辞 / Acknowledgements

設計・UX の着想にあたり、同じく格闘ゲーム大会向けスコアボードツールである [LatteCon](https://github.com/KameLatte0313/LatteCon)（© Kamelatte） [BraceBracket](https://bracebracket.app/) Copyright 2022 BraceBracketを参考にしました（着想のみで、コード・素材の流用はありません）。
