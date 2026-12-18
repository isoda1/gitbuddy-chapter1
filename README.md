# GitBuddy 第 1 章 練習用リポジトリ

GitBuddy の第 1 章で使う、あなた専用の練習用リポジトリです。
ここで commit・push・ブランチ・Pull Request を実際に試してみましょう。
失敗しても大丈夫です。このリポジトリは練習用なので、何度でもやり直せます。

## クエストの流れ

1. このリポジトリを自分の PC に clone する
   ```
   git clone <このリポジトリの URL>
   ```
2. `hello.md` に一言書いて commit し、push する
   ```
   git add hello.md
   git commit -m "hello.md に一言書く"
   git push
   ```
3. 新しいブランチを作り、`hello.md` をもう一度書き換えて push する
   ```
   git switch -c my-first-branch
   git add hello.md
   git commit -m "hello.md を書き換える"
   git push -u origin my-first-branch
   ```
4. GitHub のこのリポジトリの画面で、作ったブランチから `main` へ Pull Request を作る

## 進み具合を確かめる

クエストができたら、GitBuddy の画面に戻って「確認する」ボタンを押してください。
GitBuddy がこのリポジトリを見て、クエストを達成できたかを判定します。
