---
name: dev-check
description: 開発サーバーを起動して動作確認するときに使う。古いサーバーを止め、.next を消してから起動し直す。スマホで確認したいときは LAN の IP で起動し、URL と QR コードを示す。「動作確認して」「サーバー起動して」「スマホで見たい」と頼まれたときに使う。
---

# 開発サーバーでの動作確認

このPCは Windows 11 です。コマンドは PowerShell の書き方で書きます。

## 1. 既存の開発サーバーを止める

ポート 3000 を使っているプロセスを調べ、開発サーバー（node）なら止める。

```powershell
Get-NetTCPConnection -LocalPort 3000 -State Listen -ErrorAction SilentlyContinue |
  ForEach-Object { Get-Process -Id $_.OwningProcess }
```

node 以外のプロセスなら止めずに、何が使っているかをユーザーに伝える。

## 2. 古いビルドを消す

プロジェクトのルートにいることを確認してから（`.next` の中にいないこと）消す。

```powershell
if (Test-Path .next) { Remove-Item -Recurse -Force .next }
```

## 3. 起動する

- PCだけで確認するとき：`npm run dev`
- スマホで確認するとき：LAN の IP で待ち受ける。Next.js なら `npm run dev -- -H 0.0.0.0`

サーバーはバックグラウンドで起動し、起動ログにエラーがないか確認する。

## 4. スマホで確認するとき

1. LAN の IP アドレスを調べる。

   ```powershell
   Get-NetIPAddress -AddressFamily IPv4 |
     Where-Object { $_.InterfaceAlias -notmatch 'Loopback|vEthernet|WSL' -and $_.IPAddress -notlike '169.254*' } |
     Select-Object InterfaceAlias, IPAddress
   ```

2. URL（例：`http://192.168.1.10:3000`）を示す。
3. QR コードをターミナルに表示し、PNG でも保存する。

   ```powershell
   npx -y qrcode "http://192.168.1.10:3000"
   npx -y qrcode -o "$env:USERPROFILE\Pictures\dev-server-qr.png" "http://192.168.1.10:3000"
   ```

4. ユーザーに次の3点を伝える。
   - URL
   - QR コードの PNG の保存先（`C:\Users\kazuk\Pictures\dev-server-qr.png`）
   - スマホと PC が同じ Wi-Fi につながっている必要があること

つながらないときは、Windows ファイアウォールが node の通信を止めていないかを確認する。

## 5. 引き渡す前に

- このスキルで起動したサーバーをすべて止める（特にポート 3000）。
- ユーザーが自分で起動するときのコマンドを、そのままコピーできる形で伝える。
