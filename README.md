# ToDo アプリ

シンプルでおしゃれなToDo管理アプリです。

## 機能

- タスクの追加（Enter キーまたは「追加」ボタン）
- 完了チェック（丸いチェックボックスをクリック）
- タスクの削除（タスクにホバーして × ボタン）
- フィルター（すべて / 未完了 / 完了済み）
- 完了済みをまとめて削除
- ブラウザの localStorage にデータを保存

## 技術スタック

- **Next.js 14** (App Router)
- **TypeScript**
- **Tailwind CSS**

## ローカル開発

```bash
npm install
npm run dev
```

http://localhost:3000 で起動します。

## Vercel へのデプロイ

### 方法1: Vercel CLI

```bash
npm i -g vercel
vercel
```

### 方法2: GitHub 連携

1. このリポジトリを GitHub に push
2. [vercel.com](https://vercel.com) でプロジェクトをインポート
3. 設定不要でそのままデプロイ完了
