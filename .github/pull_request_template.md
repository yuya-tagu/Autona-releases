<!-- プラグイン・テンプレート・外部ツールの掲載申請はこのチェックリストに答えてください。
     For listing requests, please answer this checklist. Details: https://github.com/yuya-tagu/Autona/blob/main/docs/plugins/README.md -->

## 掲載申請 / Listing request

- リポジトリ / Repository: <!-- owner/name -->
- `plugins.json` に足した行の id / id of the row: <!-- e.g. you.hello -->

### チェックリスト / Checklist

- [ ] リポジトリは公開で、`repo_id` は `gh api repos/<owner>/<repo> --jq .id` の値と一致する / The repository is public and `repo_id` matches
- [ ] 最新のリリース（下書き・プレリリースではない）に zip と `autona-plugin.json` があり、ダウンロードできる / The latest release (not a draft or pre-release) has the zip and `autona-plugin.json`
- [ ] 展開した zip の中の `<id>/` で `python autona_plugin.py check` が通る / `python autona_plugin.py check` passes on the `<id>/` folder inside the zip
- [ ] LICENSE がある / The repository has a LICENSE
- [ ] 同梱物（ffmpeg など）のライセンス表示を入れた / Bundled third-party files carry their license notices
- [ ] `plugin.json` の `permissions`（network・files・autona_api）に、実際に使うものを申告した / `permissions` declare what the plugin actually uses
- [ ] `id` は既存の掲載と重ならず、作者部分（`.` より前）がほかの作者の掲載と同じでない / The `id` is new and its author part is not another author's

<!-- 中身の審査はしません。版の更新に PR は要りません。 / Contents are not reviewed. Version updates need no PR. -->
