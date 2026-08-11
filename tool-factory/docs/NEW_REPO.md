# 専用リポジトリへの移設手順

このプロジェクトは **単独のリポジトリのルートに置かれること** を前提に作ってあります
（`.github/workflows/` がこのフォルダの中にあるのはそのためです。いまの
`tatsuhideimao-afk/roulette` のサブディレクトリにある状態では、ワークフローは動きません）。

このセッションではリポジトリ作成のAPI権限が無く（`POST /user/repos` が 403）、
新規リポジトリを作れませんでした。作成はブラウザから1分で終わります。

---

## 手順

### 1. GitHub で空のリポジトリを作る

<https://github.com/new> で `tool-factory` を作成する。
**README・.gitignore・ライセンスのいずれも追加しない**（空のまま作る）。

### 2. このフォルダを新リポジトリの中身として push する

```bash
# このブランチをローカルに取得済みの状態から
git clone https://github.com/tatsuhideimao-afk/roulette.git /tmp/rl
cd /tmp/rl
git checkout claude/new-repository-setup-smlnbx

# tool-factory/ の中身だけを取り出して、新しい履歴として初期化する
mkdir -p /tmp/tool-factory
cp -a tool-factory/. /tmp/tool-factory/
cd /tmp/tool-factory
rm -rf node_modules apps/web/node_modules packages/shared/node_modules build

git init -b main
git add -A
git commit -m "feat: tool-factory v1.0 (Phase 1)"
git remote add origin https://github.com/tatsuhideimao-afk/tool-factory.git
git push -u origin main
```

`git subtree split` でコミット履歴ごと切り出すこともできますが、
このフォルダは1コミットで作られているので、上のコピー方式で十分です。

### 3. push したあとに確認すること

- [ ] Actions タブに `CI` / `Deploy (Web)` / `Daily measure & report` の3つが出ている
- [ ] `CI` が緑になる
- [ ] Settings → Secrets に必要な値を登録した（[`OPERATIONS.md`](OPERATIONS.md) 1-6）
- [ ] `config/site.json` の `origin` を本番ドメインに変えた

### 4. roulette 側の後片付け

移設が済んだら、`roulette` リポジトリの
`claude/new-repository-setup-smlnbx` ブランチと、そこから開かれた Pull Request は
閉じて構いません（`roulette` にマージする必要はありません）。
