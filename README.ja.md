<div align="center">

# Git・GitHub 入門チュートリアル

**バージョン管理を仕組みから理解する：3つの領域、blob / tree / commit、ブランチの正体、実際に打つコマンド**

[简体中文](README.md) | [English](README.en.md) | 日本語 | [한국어](README.ko.md)

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

初心者向けの **Git チュートリアル** と **GitHub 入門ガイド** です。コマンドを丸暗記するのではなく、「ファイルはどこにあるのか」「コミットの中身は何か」「なぜブランチ作成は一瞬で終わるのか」を先に説明し、そのあと実際に打つコマンドを示します。

読み終わるころには、**リポジトリ作成 → ステージング → コミット → ブランチ → マージ → GitHub へプッシュ** まで一人でできるようになります。

ビジュアルでインタラクティブな解説ページ [`index.html`](index.html) も同梱しています（単一ファイル、外部依存なし）。

## 目次

- [Git と GitHub の違い](#git-と-github-の違い)
- [Git の3つの領域](#git-の3つの領域)
- [コミットの中身：blob・tree・commit](#コミットの中身blobtreecommit)
- [1文字変えるとハッシュが全部変わる理由](#1文字変えるとハッシュが全部変わる理由)
- [何千回コミットしても容量が増えない理由](#何千回コミットしても容量が増えない理由)
- [ブランチはただのラベル](#ブランチはただのラベル)
- [最初の落とし穴：消せない履歴](#最初の落とし穴消せない履歴)
- [ゼロから最初のプッシュまで](#ゼロから最初のプッシュまで)
- [よく使うコマンド一覧](#よく使うコマンド一覧)
- [GitHub での協力：fork・PR・star](#github-での協力forkprstar)
- [FAQ](#faq)

## Git と GitHub の違い

| | Git | GitHub |
| --- | --- | --- |
| 正体 | 自分の PC に入れる**バージョン管理ツール** | Git リポジトリを置く**ウェブサイト** |
| 由来 | Linus Torvalds が 2005 年に Linux カーネル開発用に作成 | 2008 年開始、2018 年に Microsoft が 75 億ドルで買収 |
| ネット | 不要。履歴はすべてローカルの `.git` に保存 | 必要。クラウドバックアップと協力の場 |
| 解決する課題 | 「何を・誰が・なぜ変えたか」の記録 | 「どこに置くか・誰と作業するか・どう貢献するか」 |

GitLab、Gitee、Bitbucket も同種のホスティングサービスで、GitHub はその中で最も普及しているものです。

## Git の3つの領域

![Git の3つの領域：作業ディレクトリ、ステージングエリア、ローカルリポジトリ](assets/git-three-areas.svg)

1. **作業ディレクトリ**：普段編集しているフォルダ。自由に変更してよい。
2. **ステージングエリア**：今回コミットする変更を入れる「箱」。
3. **ローカルリポジトリ**：実際のアーカイブ。プロジェクト内の隠しフォルダ `.git` に保存される。

コマンドは結局、変更をこの3つの間で移動させているだけです。

```bash
git add .                  # 作業ディレクトリ → ステージング
git commit -m "メッセージ"  # ステージング → ローカルリポジトリ
git push                   # ローカルリポジトリ → リモート（GitHub）
```

なぜステージングが必要か。複数箇所を同時に変更していても、その一部だけを1つのコミットとして記録したいことが多いからです。先に選んでからまとめることで、履歴が「1コミット＝1つの意味のある変更」になります。

## コミットの中身：blob・tree・commit

![blob が tree を構成し、commit が tree を参照する](assets/git-objects.svg)

- **blob**：1つのファイルの中身。ファイル名は持ちません。
- **tree**：ディレクトリの一覧表。この階層にどのフォルダ・ファイルがあり、各ファイルがどの blob に対応するか。
- **commit**：1回のスナップショット。どの tree を使ったか、作者・時刻・メッセージ、そして**直前のコミット**を記録します。

この「直前のコミット」へのポインタが、何千ものスナップショットを1本の時系列につなげています。

## 1文字変えるとハッシュが全部変わる理由

Git はすべてのオブジェクトを**ハッシュ**（内容から計算した40文字の指紋）で識別します。

- 内容が同じ → ハッシュも同じ
- 1文字でも違う → ハッシュは全く別

改ざん検知ができ、同じ内容は一度しか保存されない、という2つの利点があります。

## 何千回コミットしても容量が増えない理由

プロジェクトに100個のファイルがあり、今回1個だけ変更したとします。

- 変更していない99個は前回と同じハッシュ → 既に保存済みと判定
- 新しいコミットは**既存の blob を再利用**し、書き込まれるのは変更したファイルだけ
- さらに定期的に圧縮（GC）される

リポジトリを肥大化させるのは、履歴に入れてしまった大きなバイナリファイルです（次節参照）。

## ブランチはただのラベル

新機能を試したいが本体を壊したくないとき、ブランチを作ってその中で作業します。成功すればマージ、失敗すれば捨てるだけ。チーム開発でも、各自がブランチを切って作業し、最後にマージします。

内部では、ブランチは**あるコミットを指すポインタ**にすぎないため、作成は一瞬で、容量もほぼ消費しません。既定のブランチは通常 `main` で、コミットするたびにラベルが自動で前へ進みます。

同じ行を2人が変更した場合、Git は処理を止めて知らせます。これが**コンフリクト**で、どちらを残すかは自分で決めます。

```bash
git switch -c feature    # 作成して切り替え（-c = create）
git switch main          # 本線に戻る
git merge feature        # 変更を取り込む
git branch -d feature    # マージ後に削除
```

## 最初の落とし穴：消せない履歴

数百メガのファイルや `.env` の秘密情報を誤ってコミットし、削除して再コミットしても、**リポジトリは小さくなりません**。以前のスナップショットがその blob を参照しており、履歴から復元できてしまうからです。秘密情報も同じで、ログを見れば誰でも読めます。

コミットする**前に**除外しましょう。

```gitignore
node_modules/
.venv/
.env
*.pem
*.key
```

すでにコミット済みのファイルを追跡対象から外す（ローカルのファイルは残す）：

```bash
git rm --cached .env
```

履歴に入った大きなファイルの削除は [`git filter-repo`](https://github.com/newren/git-filter-repo) による履歴書き換えが必要です。最初から `.gitignore` を正しく書くのが最も安上がりです。

## ゼロから最初のプッシュまで

```bash
# 1. 初回だけの身元設定
git config --global user.name "あなたの名前"
git config --global user.email "you@example.com"

# 2. リポジトリ作成と状態確認
git init
git status

# 3. スナップショットを記録
git add .
git commit -m "初回コミット"
git log --oneline --graph --all

# 4. GitHub と接続（先にウェブで空のリポジトリを作る。README は作らない）
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main

# 5. 日々の流れ
git pull
# …コードを書く…
git add .
git commit -m "Safari でのログイン画面のレイアウト崩れを修正"
git push
```

## よく使うコマンド一覧

| 目的 | コマンド |
| --- | --- |
| 状態を見る | `git status` |
| 差分を見る | `git diff` |
| すべて／1ファイルをステージ | `git add .` / `git add ファイル` |
| コミット | `git commit -m "説明"` |
| 履歴を見る | `git log --oneline --graph` |
| ブランチ作成＋切替 | `git switch -c ブランチ名` |
| ブランチ切替 | `git switch ブランチ名` |
| マージ | `git merge ブランチ名` |
| ファイルの変更を破棄 | `git restore ファイル` |
| ステージから戻す | `git restore --staged ファイル` |
| 直前のコミットを取り消す（変更は保持） | `git reset --soft HEAD~1` |
| 特定のコミットを安全に打ち消す | `git revert ハッシュ` |
| 変更を一時退避 | `git stash` / `git stash pop` |
| リモートを登録 | `git remote add origin URL` |
| 初回プッシュ | `git push -u origin main` |
| リモートの変更を取り込む | `git pull` |
| クローン | `git clone URL` |

## GitHub での協力：fork・PR・star

- **fork**：他人のリポジトリを自分のアカウントに複製し、自由に変更する。
- **pull request（PR）**：変更を本家に提案し、レビューとマージを依頼する。
- **star**：お気に入り登録。人気度の指標にもなる。
- **オープンソース**：ソースコードを公開し、誰でも閲覧・利用・改善できるようにする。

プッシュが拒否された（`rejected: fetch first`）場合は、チームメイトが先にプッシュしています。`git pull --rebase` で取り込み、コンフリクトを解消してから再度プッシュします。

## FAQ

**プログラミングができないと Git は使えない？**
使えます。Git はあらゆるファイルの版管理に向いており、文書や論文でも活用できます。

**`main` と `master` の違いは？**
既定ブランチの名前の違いだけです。GitHub は 2020 年から `main` を使用。`git branch --show-current` で確認できます。

**コミットメッセージはどう書く？**
「何をしたか」を1行で。`Safari でのログイン画面のレイアウト崩れを修正` のように。`update` だけは避けましょう。

**秘密情報を誤ってコミットしたら？**
まず該当サービスで鍵を**失効**させ、そのあと履歴を整理します。履歴に残っていれば公開状態と同じです。

## ライセンス

[MIT](LICENSE) · 出典を明記すれば自由に利用・再配布できます。

**キーワード**：Git 入門 · GitHub 使い方 · バージョン管理 · ステージング · コミット · ブランチ · プルリクエスト · gitignore

## 友好リンク

同一アカウントの他のプロジェクト（GitHub Pages があればページ、なければリポジトリ）。古い順。

### チュートリアル・ツール・マネー

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)

### 安全・権利・緊急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)

### 社会・公共の話題

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)

### データ・観察・エッセイ

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)

### サイト入口

- [站点首页](https://dujeongil-galaxy.github.io/) — 同一账号下所有项目的入口


## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
