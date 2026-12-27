<h1 align="center">
  <img src="assets/star-on-download.png" width="96" alt="">
  <br>
  star-on-download
</h1>

<p align="center">
  Thank creators. Find their work again.
</p>

<p align="center">
  日本語 / <a href="#english">English</a>
</p>

AI に頼んでダウンロードしたツールやモデルの配布元に、Star や Like を付けるスキルです。作者へ感謝を伝えながら、あとで配布元を探し直すための目印を残せます。

以前入れたツールを探すときは、[GitHub の Stars](https://github.com/stars) などからたどれます。スキル導入前のダウンロードも、[過去の依頼から候補を出して](#過去に頼んだ分の候補を出す)残したいものを選べます。

## 使い方と結果の例

有効にしておけば、普段どおり導入を頼むだけで使えます。

```text
依頼  owner/repo を clone してセットアップして
結果  clone 完了後に https://github.com/owner/repo へ Star を付けました
```

## インストール

```bash
npx skills add yebisu0529-ship-it/star-on-download --skill star-on-download
```

手動で導入するには、[スキルのフォルダー](skills/star-on-download)を `.agents/skills/star-on-download/` にコピーします。AI が読む[手順](skills/star-on-download/SKILL.md)と MIT ライセンスが入っています。常駐プログラムはありません。

## 有効化（オプトイン）

インストールだけではアカウント操作への同意になりません。使いたいサービスを選び、次のような一文を伝えて有効にします。

```text
star-on-download を有効にして。私が頼んだ導入やダウンロードが成功したら、
作者へのお礼と自分の目印に、GitHub では Star、Hugging Face では Like を付けて。
```

ModelScope も含める場合は対象に `ModelScope` を足してください。ユーザー管理の信頼できる個人設定に書いておけば以降の依頼でもそのまま使え、毎回の指示は不要です。会話の中だけで伝えた場合は、その会話限りで有効になります。

## 対象とルール

| サービス | 対象 | 実行方法 |
| --- | --- | --- |
| GitHub.com | リポジトリ | 認証済みの `gh` CLI で Star |
| Hugging Face | モデル・データセット・Spaces | 本人ログイン済みの公式 UI に Like がある場合のみ |
| ModelScope（.ai / .cn） | モデル・データセット・Studios | 本人ログイン済みの公式 UI に Like / 点赞 がある場合のみ |

- 直接依頼して取得に成功したときだけ、配布元ごとに 1 回記録します。
- Star や Like は各サービス上で公開され得ます。
- すでに付いている Star や Like はそのままにします。自動で入った依存関係、調べただけのもの、取得に失敗したものは対象外です。一括巡回やランキング操作には使えません。
- 配布元が不明なときや権限・UI が足りないときは、導入自体は成功のまま残し、未実施の理由を伝えます。
- [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies#4-spam-and-inauthentic-activity-on-github) などの各サービス規約を守って利用してください。

## 過去に頼んだ分の候補を出す

通常の同意は過去へ遡らず、全履歴を自動で探すこともありません。指定した会話や渡した履歴の抜粋だけを確認し、閲覧のみや単なる所持を除いた候補と保留を先に出します。実行するのは選んだ番号だけで、既存の Star / Like や保留は触りません。

```text
依頼  この会話で以前ダウンロードを頼んだOSSを調べて
結果  候補1 foo/tool（導入成功）
      候補2 bar/lib（Star済み）
      保留 demo/trial（成功記録なし）
依頼  1だけにStarを付けて
結果  foo/tool に Star を付けました（bar/lib と demo/trial は対象外）
```

## ライセンス

MIT ライセンスです。詳細は [LICENSE](LICENSE) を参照してください。

---

## English

**Thank the creators of the tools and models you download, and find their work again later.** When your AI agent finishes an install or download you requested, it can star the GitHub repository or like the project on Hugging Face or ModelScope.

Forgot where you found a tool? Search [your GitHub Stars](https://github.com/stars). You can also [review past downloads](#reviewing-past-requests) and choose which ones to bookmark.

### Quick example

Once enabled, you can ask for installs or downloads as usual.

```text
Request  Clone and set up owner/repo
Result   Cloned the repo and starred https://github.com/owner/repo
```

### Install

```bash
npx skills add yebisu0529-ship-it/star-on-download --skill star-on-download
```

To install manually, copy [the skill folder](skills/star-on-download) to `.agents/skills/star-on-download/`. It contains the [agent instructions](skills/star-on-download/SKILL.md) and the MIT license. Nothing runs in the background.

### Opt-in

Installing the skill alone does not grant permission to act on your accounts. Choose the services you want and enable it with a short line like this.

```text
Enable star-on-download. After a successful install or download I requested,
star the GitHub repo or like the Hugging Face project to thank the creator
and help me find it again.
```

Add `ModelScope` if you want it included too. Put this in your own trusted personal settings to reuse it on future requests without repeating yourself. If you only write it in chat, it applies to that conversation only.

### Scope and rules

| Service | Supported targets | Method |
| --- | --- | --- |
| GitHub.com | Repositories | Star via authenticated `gh` CLI |
| Hugging Face | Models, datasets, Spaces | Only when a Like button is available in your logged-in official UI |
| ModelScope (.ai / .cn) | Models, datasets, Studios | Only when a Like / 点赞 button is available in your logged-in official UI |

- Runs once per repo or page, and only after a directly requested install, clone, or download succeeds.
- Stars and Likes may be publicly visible on each platform.
- Never duplicates or removes existing Stars/Likes, touches transitive dependencies, acts on research-only or failed downloads, runs unapproved bulk actions, or manipulates rankings.
- If the source is unclear or permissions or UI access are missing, the finished install or download stays as-is and the reason for skipping is reported.
- Follow each platform's rules, including [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies#4-spam-and-inauthentic-activity-on-github).

### Reviewing past requests

Ongoing opt-in does not apply retroactively, and the skill never scans all history on its own. It checks only a scope you allow, such as the current chat or an excerpt you share, excludes browsing-only items or files merely on disk, and lists candidates and held items first. It only stars or likes the items you pick, leaving existing and held items untouched.

```text
Request  Check which OSS I asked you to download earlier in this chat
Result   Candidate 1 foo/tool (install succeeded)
         Candidate 2 bar/lib (already starred)
         Held demo/trial (no success record)
Request  Star only 1
Result   Starred foo/tool (skipped bar/lib and demo/trial)
```

### License

Licensed under the MIT License. See [LICENSE](LICENSE).
