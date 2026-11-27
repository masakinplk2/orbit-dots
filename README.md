# orbit dots

Notion ページに埋め込む装飾アニメーションです。数学的な閉曲線の上を 4 色の点が走り続けます。
中身は `index.html` 1 ファイルだけで、ビルドは不要です。

## GitHub Pages で公開する

前提: [GitHub CLI](https://cli.github.com/) (`gh`) でログイン済みであること。
以下は、このフォルダ（`notion-embed/`）の中で実行します。リポジトリ名は `orbit-dots` としています。

1. GitHub にリポジトリを作って push する（無料プランの GitHub Pages は公開リポジトリが必要です）

   ```bash
   gh repo create orbit-dots --public --source=. --push
   ```

2. GitHub Pages を有効にする（`main` ブランチのルートを配信）

   ```bash
   gh api -X POST "repos/{owner}/orbit-dots/pages" -f "source[branch]=main" -f "source[path]=/"
   ```

   ブラウザで設定する場合は、リポジトリの Settings → Pages → Source を「Deploy from a branch」、
   Branch を `main` / `/ (root)` にして Save します。

3. 1〜2 分待つと、次の URL で表示されます。

   ```
   https://<GitHubのユーザー名>.github.io/orbit-dots/
   ```

   公開状況は次のコマンドで確認できます（`status` が `built` になれば完了）。

   ```bash
   gh api "repos/{owner}/orbit-dots/pages" --jq '.status, .html_url'
   ```

## Notion に埋め込む

1. Notion ページで `/embed` と入力し、「埋め込み」を選ぶ
2. 上の公開 URL を貼り付けて「リンクを埋め込む」を押す
3. 枠の端をドラッグして大きさを調整する（幅 280〜450px、高さ 200〜300px を想定）

背景は透明なので、Notion のライト／ダークどちらのテーマでもページの地の色がそのまま見えます。

## 更新する

`index.html` を編集してコミットし、push すると 1〜2 分で公開側に反映されます。

```bash
git add index.html
git commit -m "調整"
git push
```

Notion 側に古い表示が残るときは、ページを再読み込みしてください。

## 見た目の調整

`index.html` の冒頭にある「調整用の設定」の値（色・速さ・角度など）を変えます。

## 動作について

- 描画は `requestAnimationFrame` で行っているため、タブが非表示のあいだは描画が止まり、表示に戻ると再開します。
- OS の「視差効果を減らす」（`prefers-reduced-motion`）が有効な環境では、静止画として表示されます。
