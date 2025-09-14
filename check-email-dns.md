# メール受信問題の確認と解決手順

## 1. 現在のDNS設定を確認

### Windowsコマンドプロンプトで確認
```cmd
# MXレコードの確認
nslookup -type=mx rumos-automation.com

# ネームサーバーの確認
nslookup -type=ns rumos-automation.com
```

## 2. 設定状況別の対処法

### A. ネームサーバーがVercelの場合（ns1.vercel-dns.com）

**Vercelダッシュボードで設定が必要：**

1. Vercelダッシュボードにログイン
2. 「Domains」→「rumos-automation.com」を選択
3. 「DNS Records」タブ
4. 以下のレコードを追加：

```
Type: MX
Name: @ (またはrumos-automation.com)
Value: mail.onamae-server.com (お名前.comから提供されたメールサーバー)
Priority: 10
```

### B. ネームサーバーがお名前.comの場合

**お名前.com管理画面で確認：**

1. お名前.com管理画面にログイン
2. 「ドメイン」→「ドメイン機能一覧」
3. 「DNS関連機能の設定」→「DNSレコード設定」
4. MXレコードが正しく設定されているか確認

## 3. メールサーバー情報の確認

お名前.comのメール設定情報を確認：
- 受信サーバー（POP/IMAP）: mail.onamae-server.com など
- 送信サーバー（SMTP）: mail.onamae-server.com など
- ポート番号が正しいか

## 4. 迷惑メールフォルダの確認

送信元によっては迷惑メールに振り分けられている可能性があります。

## 5. SPFレコードの追加（推奨）

DNSにTXTレコードを追加：
```
Type: TXT
Name: @
Value: "v=spf1 include:spf.onamae-server.com ~all"
```

## 緊急の解決策

### 一時的な転送設定
お名前.comの管理画面で、受信メールを既存のGmailなどに転送する設定を行う。

### サポートへの問い合わせ
- お名前.comサポート: 0120-921-091
- 受信できない旨を伝え、MXレコードの設定値を確認

## よくある間違い

1. **ネームサーバー変更後にMXレコード未設定**
   - Vercelに変更した場合、MXレコードは自動では引き継がれません

2. **メールサーバー名の間違い**
   - お名前.comから提供された正確なサーバー名を使用

3. **優先度（Priority）の設定忘れ**
   - 通常は10で設定

## 確認コマンド結果の見方

```
# 正常な場合の例
nslookup -type=mx rumos-automation.com
結果：
rumos-automation.com    MX preference = 10, mail exchanger = mail.onamae-server.com

# 異常な場合
結果：
Non-existent domain (ドメインが見つからない)
または
No MX record found (MXレコードがない)
```