---
title: "pull request 前に rebase と squash をすると force-push が必要な理由"
description: "pull request を開く前に rebase と squash をすると、なぜ force-push が必要になるのか。Git が commit を作り直す仕組みと、squash と amend の使い分け、rebase 中の conflict 解決の手順を順番に解説します。"
permalink: ""
lang: ja
publish: true
updated: 2026-12-29
tags:
  - GenAI
  - Beginner
  - git
  - rebase
  - pull-request
  - workflow
aliases:
cssclasses:
socialDescription: "rebase と squash の後に force-push が必要になるのはなぜか。Git の履歴と conflict 解決の仕組みを整理します。"
socialImage: ""
---

%%wtb-lang%% 他の言語: [[git-rebase-force-push.vi|Tiếng Việt]]

pull request を開く前に feature branch を rebase して squash すると、push 済みの branch では force-push が必要になります。rebase は既存の commit をそのまま動かすのではなく、新しい commit を作り直すため、remote 上の履歴とずれてしまうからです。force-push は履歴の上書きなので、何を書き換えるのかを理解してから使います。

## pull request の前に feature branch を rebase する

pull request の review を始める前に、feature branch を base branch の最新状態へ rebase しておくと、履歴が一直線に保たれ、変更だけを review しやすくなります。[GitHub の pull request merges の説明](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)では、rebase and merge は merge commit を作らずに pull request の commit を base branch へ載せる方法だと説明されています。チームによっては merge ではなく rebase を必須にし、conflict があれば手元で解決してから更新した branch を push します。

## squash と amend で commit を整理する

review の前に、作業中の細かい commit を一つの意味のある単位へまとめることがあります。[GitHub の説明](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)によれば、squash は pull request 内のすべての commit を base branch 上の一つの commit にまとめ、履歴を簡潔にして後から読み返しやすくします。

直近の commit だけをまとめたい場合は `git commit --amend` を使います。Pro Git でも、`git commit --amend` は直前の commit を新しい commit に置き換えると説明されています（[Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)）。それより古い commit をまとめたり並べ替えたりしたい場合は interactive rebase を使い、`git rebase -i HEAD~n` で直近 n 個の commit を一覧で編集します（[git-rebase のドキュメント](https://git-scm.com/docs/git-rebase)）。

## rebase 後に force-push が必要になる理由

rebase は commit の内容を同じ場所に動かす操作ではなく、元の commit を捨てて新しい commit を作り直す操作です。[Pro Git の Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)は、rebase すると既存の commit を捨て、似ているが別物の新しい commit を作るため、公開済みの履歴を書き換えると注意を促しています。

そのため、すでに push した branch を rebase すると、local の branch と remote の branch が分かれます。ふつうの `git push` は fast-forward できない更新を拒否するので、[git-push のドキュメント](https://git-scm.com/docs/git-push)にあるように、rebase 済みの履歴で remote の履歴を置き換えるには fast-forward のルールを迂回する必要があります。これが force-push です。

> [!tip]
> 共有 branch では `--force` より `--force-with-lease` を使うと、他の人の push を上書きする事故を防げます。

## rebase 中の conflict を解決する

rebase の途中で conflict が起きると、Git は問題の commit で処理を止めて conflict marker を残します。[git-rebase のドキュメント](https://git-scm.com/docs/git-rebase)は、conflict を解決したうえで `git rebase --continue` を実行して処理を再開すると説明しています。

GitHub Docs の [rebase 後の conflict 解決](https://docs.github.com/en/get-started/using-git/resolving-merge-conflicts-after-a-git-rebase)でも、conflict を修正したら `git rebase --continue` を呼び出して残りの rebase を続ける必要があると書かれています。ファイルを修正して `git add` で stage し、`git rebase --continue` を実行する流れを、rebase が終わるまで繰り返します。

```bash
# conflict を修正したあと
git add <file>
git rebase --continue
```
