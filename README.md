# renovate-config

[dev-hato](https://github.com/dev-hato)で使うRenovateの共通設定を[default.json](default.json)で管理します。

## 利用方法

利用するリポジトリの`renovate.json`に、次の設定を追加します。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dev-hato/renovate-config"]
}
```

このリポジトリの[renovate.json](renovate.json)も同じプリセットを参照します。

## 更新方針

| 設定             | 内容                                                |
| ---------------- | --------------------------------------------------- |
| 基本設定         | `config:best-practices`を継承する                   |
| タイムゾーン     | `Asia/Tokyo`を使う                                  |
| 自動マージ       | major 更新を含めて有効にする                        |
| 同時 PR 数       | 原則として 2 件までに制限する                       |
| リリース後の待機 | `dev-hato/*`以外の通常更新に7日間の待機期間を設ける |
| Go               | 依存の更新後に`go mod tidy`を実行する               |
| ロックファイル   | 定期更新を有効にする                                |
| npm              | npm本体の単独更新を除外する                         |
| ワークフロー     | `# renovate:`コメントの次の行の値を更新する         |

ロックファイルの定期更新ではパッケージマネージャーが依存を解決するため、[待機期間](https://docs.renovatebot.com/key-concepts/minimum-release-age/)を過ぎていないパッケージも含まれる場合があります。

利用先のGitHub設定で[自動マージ](https://docs.renovatebot.com/configuration-options/#automerge)を有効にし、ブランチ保護またはルールセットで必須のCIチェックを指定します。

利用先で設定を変える場合は、`extends`と同じ階層で上書きします。
たとえば同時PR数の上限を5件にする場合は、次のように指定します。

```json
{
  "extends": ["github>dev-hato/renovate-config"],
  "prConcurrentLimit": 5
}
```

## 共通設定を変更するとき

- [ローカルでの検証](docs/local-validation.md)で設定と文書を検査する。
- [依存関係の更新除外](docs/dependency-exclusions.md)で除外の理由と解除時の検証記録を確認する。
- [pre-commit](https://pre-commit.com/#installation)の導入後に`pre-commit install`でフックを登録する。[Gitleaks](.pre-commit-config.yaml)で全ファイルを検査するには`pre-commit run --all-files`を実行する。
