# 🎁 Okuri Bit - アバター演出付きギフトサービス

## プロジェクト概要

**Okuri Bit** は、自分だけのアバターを作成して、感情表現・モーション付きの演出でギフトを贈れるウェブサービスです。受け取り手はアバターの演出を楽しんだ後、リアクションやメッセージを返すことができます。

---

## 🚀 機能一覧（実装済み）

### 送り手側
- ✅ ギフト選択（カテゴリフィルター・価格帯フィルター・キーワード検索）
- ✅ アバターカスタマイズ（肌・髪型・髪色・目・アクセサリー・服装）
- ✅ 表情選択（うれしい/愛してる/感謝/クール/感激/恥ずかしい/お祝い/応援）
- ✅ モーション選択（ジャンプ/手を振る/くるくる/ドキドキ/やったー/静止）
- ✅ 過去のアバターの再利用
- ✅ アバターのリアルタイムプレビュー（Canvasで描画）
- ✅ メッセージ入力
- ✅ 決済モック（クレジット/PayPay/LINE Pay/コンビニ）
- ✅ ギフトURL発行
- ✅ LINE/メール/コピーでURLを共有

### 受け取り手側
- ✅ 演出的なオープニング（星空・ギフトボックスアニメーション）
- ✅ タップでギフトを開封する体験
- ✅ アバターがモーション付きで登場
- ✅ 吹き出しでメッセージ表示
- ✅ ギフト内容の表示
- ✅ 絵文字リアクション選択（6種類）
- ✅ テキストメッセージの返信
- ✅ リアクション送信後の確認表示

### リアクション確認（送り手用）
- ✅ 送ったギフト一覧表示
- ✅ ステータス表示（未開封/開封済み/リアクションあり）
- ✅ リアクション絵文字・メッセージの確認
- ✅ 統計表示（合計/開封済み/リアクション数）
- ✅ フィルタリング機能
- ✅ 共有URLのコピー
- ✅ 自動リフレッシュ（15秒ごと）

---

## 📂 ファイル構成

```
index.html        - ギフト選択ページ（トップ）
avatar.html       - アバター作成・編集ページ
checkout.html     - メッセージ・決済・URL発行ページ
receive.html      - 受け取り手用ページ（演出あり）
reactions.html    - リアクション確認ページ（送り手用）
css/style.css     - 共通スタイル
README.md         - このファイル
```

---

## 🔗 ページ遷移フロー

### 送り手フロー
```
index.html
  → ギフトを選択
avatar.html
  → アバターをカスタマイズ
  → 表情・モーションを選択
checkout.html
  → メッセージを書く
  → 決済（モック）
  → URLを発行・共有
reactions.html
  → リアクションを確認
```

### 受け取り手フロー
```
receive.html?id={orderId}
  → 星空演出画面（ギフトボックスタップ待ち）
  → タップで開封
  → アバターが演出付きで登場
  → メッセージ・ギフトを確認
  → リアクションを送る
```

---

## 🗄️ データモデル

### gifts（ギフトマスター）
| フィールド | 型 | 説明 |
|---|---|---|
| id | text | ギフトID |
| name | text | ギフト名 |
| price | number | 価格 |
| emoji | text | 絵文字 |
| tags | array | カテゴリタグ |

### avatars（保存アバター）
| フィールド | 型 | 説明 |
|---|---|---|
| id | text | アバターID |
| sender_id | text | 送り手識別子 |
| name | text | アバター名 |
| face_color / hair_style / hair_color / eye_style / accessory / outfit | text | 外見設定 |

### orders（注文・ギフト）
| フィールド | 型 | 説明 |
|---|---|---|
| id | text | 注文ID（URLのキー） |
| sender_id | text | 送り手識別子 |
| sender_name / recipient_name | text | 送り手・受け取り手名 |
| gift_id / gift_name / gift_emoji / gift_price | text/number | ギフト情報 |
| avatar_data | rich_text | アバターJSON |
| expression / motion | text | 表情・モーション |
| message | rich_text | メッセージ |
| share_url | text | 共有URL |
| status | text | pending/opened/reacted |

### reactions（リアクション）
| フィールド | 型 | 説明 |
|---|---|---|
| id | text | リアクションID |
| order_id | text | 対応する注文ID |
| reaction_emoji | text | リアクション絵文字 |
| message | rich_text | メッセージ |
| recipient_name | text | 受け取り手名 |

---

## 🔧 技術スタック

- **HTML5 / CSS3 / Vanilla JavaScript**（フレームワークなし）
- **Canvas API**（アバター描画・アニメーション）
- **RESTful Table API**（データ永続化）
- **Google Fonts**（Noto Sans JP / Nunito）
- **Font Awesome**（アイコン）
- **CSS Custom Properties**（デザイントークン）
- **Web Animations API**（演出・トランジション）

---

## 📌 URIパラメータ

| ページ | パラメータ | 説明 |
|---|---|---|
| `receive.html` | `?id={orderId}` | ギフト注文IDを指定して受け取り画面を表示 |

---

## 🚧 今後の開発予定

- [ ] 実際の決済連携（Stripe等）
- [ ] ユーザー認証・ログイン機能
- [ ] アバターの3D化・Live2D対応
- [ ] プッシュ通知（リアクション受信時）
- [ ] ギフト送付後のトラッキング強化
- [ ] SNSシェア機能の拡充
- [ ] ギフトラッピング演出の追加
- [ ] グループギフト（複数人から1人へ）
- [ ] アバターのエクスポート機能
