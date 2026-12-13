---
name: vercel-deploy
description: Vercel にデプロイするとき、またはデプロイの前後確認をするときに使う。プロジェクトの重複、Framework Preset、環境変数、デプロイの状態とログ、静的ファイルへのアクセスを確認する。「デプロイして」「Vercel を確認して」と頼まれたときに使う。
---

# Vercel へのデプロイと確認

このPCは Windows 11 です。コマンドは PowerShell の書き方で書きます。Vercel CLI（`vercel`）を使います。入っていなければ `npx vercel` で実行します。

## デプロイ前の確認

### 1. Vercel プロジェクトが1つだけか

- `.vercel\project.json` を読み、紐づいているプロジェクト名と ID を確認する。
- `vercel project ls` で、同じリポジトリ向けのプロジェクトが重複していないか確認する。
- 重複していたら、デプロイせずにユーザーに報告する。

### 2. Framework Preset がアプリと合っているか

- `package.json` から何のアプリか判断する（`next` があれば Next.js）。
- Vercel のプロジェクト設定の Framework Preset を確認する（`vercel project inspect <プロジェクト名>`、または Vercel のダッシュボードの Settings → General）。
- 合っていなければ報告する。

### 3. 環境変数がそろっていて、値が正しいか

1. コードが読む環境変数を探す。

   ```powershell
   Get-ChildItem -Recurse -File -Include *.ts,*.tsx,*.js,*.jsx,*.mjs |
     Where-Object { $_.FullName -notmatch '\\(node_modules|\.next)\\' } |
     Select-String -Pattern 'process\.env\.([A-Z0-9_]+)' -AllMatches |
     ForEach-Object { $_.Matches.Groups[1].Value } | Sort-Object -Unique
   ```

   `node_modules` と `.next` の中は対象外にする。

2. `vercel env ls` で、それぞれが Production（必要なら Preview）に登録されているか確認する。
3. 値の打ち間違い、引用符、末尾の空白を確認する。
   - `vercel env pull .env.vercel-check --environment=production` で一時的に取り出す。
   - 値が `"` や `'` で囲まれていないか、前後に空白や改行がないかを調べる。
   - 値そのものはチャットに表示しない（変数名と「問題あり/なし」だけを書く）。
   - 確認が終わったら `.env.vercel-check` を必ず削除する。

## デプロイ

- GitHub 連携の場合はプッシュでデプロイされる。プッシュはユーザーの了承を得てから行う。
- CLI の場合は `vercel --prod`。

## デプロイ後の確認

### 4. デプロイの状態とログ

- `vercel ls` で最新のデプロイの状態（Ready / Error）を確認する。
- `vercel inspect <デプロイのURL> --logs` でビルドログを確認する。
- 失敗していたら、ユーザーが気づくのを待たずにすぐ報告する。原因になったログの行も示す。

### 5. 静的ファイルにアクセスできるか

- 確認用の静的ファイル（例：Google のサイト所有権確認ファイル `googleXXXX.html`）が `public\` にあれば、本番 URL で開けるか確認する。

  ```powershell
  (Invoke-WebRequest "https://<本番ドメイン>/googleXXXX.html" -UseBasicParsing).StatusCode
  ```

- 200 以外なら原因を調べる。リダイレクトやリライトが邪魔している場合は `vercel.json` を調整する。

## 報告の形（日本語）

最初に結論を1行で書く（例：「デプロイ成功、確認5項目すべて問題なし」）。その後、5項目それぞれの結果を1行ずつ書く。
