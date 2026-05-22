# CONTRIBUTING.md

## Commit Messages

[Conventional Commits](https://www.conventionalcommits.org/) に従う。

```text
<type>(<scope>): <summary>
```

### Types

| type | 用途 |
| --- | --- |
| `feat` | 新機能 |
| `fix` | バグ修正 |
| `refactor` | 振る舞いを変えないリファクタリング |
| `docs` | ドキュメントのみの変更 |
| `style` | フォーマット・空白など（ロジック変更なし） |
| `test` | テストの追加・修正 |
| `chore` | ビルド・設定・依存関係など |

### Scopes

| scope | 対象 |
| --- | --- |
| `schedule` | 研修スケジュール |
| `teacher` | 講師マスタ |
| `assign` | 講師アサイン・変更 |
| `api` | APIエンドポイント |
| `ui` | フロントエンド・画面 |
| `db` | データベース・マイグレーション |
| `config` | 設定ファイル |
| `docs` | ドキュメント |

### Examples

```text
feat(assign): 講師変更時に変更前後を確認ダイアログで表示
fix(api): schedules.php で日付未指定時に500エラーが返る問題を修正
refactor(db): ScheduleRepository のクエリ生成を共通メソッドに集約
docs(schedule): URL検索条件の仕様を ASSIGNA_CONCEPT.md に追記
chore(config): SQLiteファイルパスを config/app.php に集約
```
