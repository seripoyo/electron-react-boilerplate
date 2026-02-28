# Skill: Stripe 買い切りライセンス実装

## 概要

Stripe Checkout で一回限りの決済 → ライセンスキー発行 → アプリ内で入力して有効化

## アーキテクチャ

```
ユーザー → Stripe Checkout（ウェブ）→ Webhook → サーバーでキー生成
                                                       ↓
ユーザー ← メールでキー受領 ← キーをDBに保存
                                                       
アプリ内: キー入力 → ローカルDB に保存 → プラン判定
```

## ライセンスキー生成（サーバー側 / Stripe Webhook）

```typescript
// Webhook: checkout.session.completed
// ランダムなライセンスキーを生成してDBに保存
import crypto from 'crypto';

const generateLicenseKey = (): string => {
  // 形式: BVCX-XXXX-XXXX-XXXX（16文字 + ハイフン）
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  const segments = Array.from({ length: 3 }, () =>
    Array.from({ length: 4 }, () => chars[crypto.randomInt(chars.length)]).join('')
  );
  return `BVC-${segments.join('-')}`;
};
// 例: BVC-A3K9-M2P7-X8Q1
```

## アプリ内のライセンス検証（MVP: オフライン検証）

```typescript
// MVP ではシンプルなオフライン検証
// キーのフォーマットチェック + ローカルDB に保存
const LICENSE_PATTERN = /^BVC-[A-Z0-9]{4}-[A-Z0-9]{4}-[A-Z0-9]{4}$/;

export const activateLicense = (key: string): boolean => {
  if (!LICENSE_PATTERN.test(key)) return false;
  
  // DB に保存
  db.prepare(`
    INSERT OR REPLACE INTO license (id, license_key, plan, activated_at)
    VALUES ('default', ?, 'pro', CURRENT_TIMESTAMP)
  `).run(key);
  
  return true;
};

export const checkLicense = (): 'free' | 'pro' => {
  const row = db.prepare('SELECT plan FROM license WHERE id = ?').get('default');
  return (row as any)?.plan ?? 'free';
};
```

## プラン制限の適用

```typescript
const PLAN_LIMITS = {
  free: { workspaces: 1, projects: 5 },
  pro: { workspaces: Infinity, projects: Infinity },
} as const;

export const canAddProject = (currentCount: number): boolean => {
  const plan = checkLicense();
  return currentCount < PLAN_LIMITS[plan].projects;
};
```

## 注意

- MVP ではオンライン検証を省略（キーのフォーマットチェックのみ）
- 将来的にサーバー側でのキー検証を追加予定
- Stripe Checkout のセットアップは別途サーバー側の実装が必要
