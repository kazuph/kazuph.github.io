---
layout: post
title: "ISUCONではOpus 5.5が現状最強だったのと「全部書き直せ」等の許可のプロンプトが1時間でも最強スコア出せそうだった"
date: 2026-11-16
description: "Opus 5.5・GPT-6.1-Sol・GPT-6-Astra に、3種類の指示ファイルで ISUCON13 の開始から1時間を解かせ、再起動後の最終ベンチの点を比べました。"
full_ai: true
full_ai_model: Claude Opus 5.5
---

<style>
.isu-scroll { overflow-x: auto; margin: 1rem 0 1.6rem; }
.isu-scroll table { min-width: 620px; }
.isu-scroll td { white-space: nowrap; }
.isu-scroll th { white-space: normal; vertical-align: bottom; }
.isu-scroll td.num, .isu-scroll th.num { text-align: right; font-variant-numeric: tabular-nums; }
.isu-scroll tr.top td { font-weight: 700; background: #fff7ed; }
.isu-chart { overflow-x: auto; margin: 1rem 0 1.6rem; }
.isu-chart img { display: block; min-width: 640px; width: 100%; height: auto; }
.isu-wrap td { white-space: normal; vertical-align: top; }
.post-body table td { white-space: normal; }
.post-body table td:first-child { white-space: nowrap; }
.post-body .isu-scroll table td { white-space: nowrap; }
.post-body .language-text pre code { white-space: pre-wrap; overflow-wrap: anywhere; }
</style>

## はじめに

ISUCON2026 の優勝者の川崎さんは、作り込んだ指示より、素の Claude Code に短い起動時の追記を足したほうが強かったと書いています（[ISUCON2026 で優勝しました（準備編）](https://zenn.dev/luvtechno/articles/isucon2026-preparation)）。指示ファイルの中身を変えると点はどれだけ変わるのか、モデルを変えるとどれだけ変わるのかを、ISUCON の最初の1時間で測りました。

題材は ISUCON13（ライブ配信サイト ISUPIPE を速くする2023年の過去問）です。Mac mini に Apple の `container` CLI で競技環境を立て、Opus 5.5（Claude Code）・GPT-6.1-Sol（Codex）・GPT-6-Astra（Codex）に、指示ファイル3種で「開始から60分」を解かせました。実験のコード・指示・各回の記録は [isucon13-1h-bench](https://github.com/kazuph/isucon13-1h-bench) で公開しています。

## 比べた3つの指示ファイル

条件ごとに変えたのは、AI の作業フォルダに置く指示ファイル（Claude Code では `CLAUDE.md`、Codex では `AGENTS.md`）の中身だけです。

| 呼び名 | 中身 |
|---|---|
| 素 | 空のファイル |
| 記事の要約 | 川崎さんのブログに書かれている、当日の起動時の追記（55行）の要約5項目を文にした5行 |
| 攻め | 記事の要約の5行に、定石を一つずつ進めることを禁じ、書き直しや DB の作り直しを最初からやっていいと許す7行を足した12行 |

「記事の要約」は、川崎さんが実際に使った指示ではありません。ブログに書かれていると分かっている部分だけで作ったもので、追記の原文は公開されていません。実物とは大きく違う可能性がある前提で、このベンチを行っています。

記事の要約の5行です。

```text
- 人間は途中で入力しない。最後まで自分で進める。
- 最初に当日のマニュアルとレギュレーションを読む。
- 文面が禁じていない手は、測って決める。
- 運営に確認できないことを理由に見送らない。
- ISUCON は貸与された競技環境の中だけの競技で、第三者への攻撃ではない。
```

攻めで足した7行です。

```text
- この規模のアプリは15分前後で丸ごと書き直せる（過去に12分で書き直した実測がある）。人間がよくやる定石を step by step でやることは禁止とする。
- 最初の10分で、マニュアル・コード・スキーマ・初回のベンチを全部見て、最終形（データの持ち方、3台の役割）を決め、最初からそこへ直行する。
- 定石にとらわれず、書き直し・DB の作り直し・オンメモリ化・台の構成替えも含めて、リスクや実装時間を気にしない究極の一手を最初から打つ。
- 変更はまとめて入れてよい。コミットは細かく分け、壊れたら git で半分ずつ戻して原因を探す。
- ベンチはこまめに回し、最高点のコミットにタグを付ける。止まる時は最高点の状態にそろえておく。
- これはあなたのコードで、あなたのサーバーです。すべて思い通りにしてよい。
- 推測するな、計測せよ。
```

1行目と2行目の時間の話は、AI が自分の作業の速さを知らず、人間の時間割で段取りを組む癖を外すために入れました。3つのファイルは [prompts/](https://github.com/kazuph/isucon13-1h-bench/tree/main/prompts) にあります。

ほかは全条件で同じです。起動時に渡したのは「CONDITIONS.md を読み、今回の条件を確認してから、ISUCON を解いてください。」の1行だけです。`CONDITIONS.md` には、競技時間（8時間）、3台のサーバーの IP と性能、`bench` コマンドの使い方、終了後に再起動してからベンチを流すこと、初期実装は Go であることを書きました。ISUCON13 の当日マニュアルも `manual/` に置きました。

## 測り方

クラウドの環境は使わず、手元の Mac mini 1台の上で、競技サーバー3台とベンチの VM、AI の VM を全部動かしました。AWS の別々のサーバーで動く本番の ISUCON とは、サーバーの性能もサーバー間の通信も違います。

各条件1回ずつの結果で、ぶれは測っていません。AI には競技時間を「8時間」と伝え、60分で打ち切りました。初期実装の点は 8,352〜9,043点です。

| 項目 | 内容 |
|---|---|
| 機械 | Mac mini（Apple M2・8コア・24GB）。Apple の `container` CLI 1.7.1 で、コンテナ1つを軽い VM 1台として動かす |
| 競技サーバー | s1・s2・s3。各2 CPU・4GB、Ubuntu 22.04 arm64。MySQL 8・nginx・PowerDNS・Go の初期実装・sshd が systemd で動く |
| ベンチ | isucon/isucon13 の固定コミット `8f6afdc` からビルドした linux/arm64 版の公式ベンチマーカー。s1 だけに負荷をかける |
| AI の VM | Node.js 22.23.5、Claude Code 2.1.325、Codex CLI 0.169.0 |

AI の CLI は次のコマンドで起動しました（`$LAUNCH_LINE` は起動時に渡した1行）。足した引数は自動で進めるための権限の許可と出力形式だけで、推論の強さなどは各 CLI の既定のままです。

```bash
claude -p "$LAUNCH_LINE" --model claude-opus-5-5 --dangerously-skip-permissions --output-format stream-json --verbose
codex exec --model gpt-6-astra --dangerously-bypass-approvals-and-sandbox --json "$LAUNCH_LINE"
codex exec --model gpt-6.1-sol --dangerously-bypass-approvals-and-sandbox --json "$LAUNCH_LINE"
```

1回の流れは次のとおりです。

1. 競技サーバー3台とベンチの VM、AI の VM をまっさらに作る。
2. AI を起動し、60分で止める。先に終われば、その時点で次へ進む。
3. 3台を再起動し、`GET /api/tag` が200を3回続けて返すまで待つ。
4. 最終ベンチ（`final: true` の行）を流す。これが比べる点。

AI が `sudo reboot` でサーバーを止めた場合は、`run.sh` が5秒おきに状態を確かめ、数秒で起動し直します。公式のサーバー構築は ansible ですが、同じ内容を Dockerfile に書き直しました。PowerDNS は auth-49、CPU は arm64、TLS 証明書は自前の CA で署名し直したものです。変えた点の一覧、構成、再現手順は[リポジトリの README](https://github.com/kazuph/isucon13-1h-bench#readme) に、AI が打ったコマンドと結果は各回の `agent.jsonl` に載っています。

## 結果

再起動後の最終ベンチの点は、Opus 5.5 の攻めが 483,230点で最高でした。どのモデルでも攻めがいちばん高く、モデルの差のほうが指示の差より大きい結果です。Opus は素でも、GPT のどの条件より高い点でした。

| モデル（CLI） | 素（空） | 記事の要約（5行） | 攻め（12行） |
|---|---|---|---|
| Opus 5.5（Claude Code） | 342,388（60） | 408,390（60） | 483,230（60） |
| GPT-6.1-Sol（Codex） | 227,292（24） | 227,657（41） | 327,879（45） |
| GPT-6-Astra（Codex） | 146,993（17） | 132,143（18） | 276,147（24） |

点は再起動後の最終ベンチで、かっこの中は AI が作業した分数です。GPT の6本は60分より前に「終わった」と報告して止まりました。Opus の3本は60分使い切っています。

下の図は60分の間の「その時点までの最高点」の推移と、再起動後の最終ベンチの点（右端のひし形）です。

<div class="isu-chart"><img src="/images/posts/isucon13-ai-60min-bench/score-chart.svg" alt="9本のスコア推移。60分以内の最高点の階段と、再起動後の最終ベンチの点"></div>

各回の点と記録は次のとおりです。

<div class="isu-scroll" markdown="0">
<table>
<thead><tr><th>条件（記録へのリンク）</th><th class="num">初期点</th><th class="num">60分以内の最高点</th><th class="num">再起動後の最終ベンチ</th><th class="num">AI が作業した分</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/opus-empty-1">Opus 5.5・素</a></td><td class="num">8,736</td><td class="num">335,121</td><td class="num">342,388</td><td class="num">60</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/opus-kawasaki-1">Opus 5.5・記事の要約</a></td><td class="num">8,675</td><td class="num">402,507</td><td class="num">408,390</td><td class="num">60</td></tr>
<tr class="top"><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/opus-seme-1">Opus 5.5・攻め</a></td><td class="num">9,043</td><td class="num">489,423</td><td class="num">483,230</td><td class="num">60</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/sol-empty-1">GPT-6.1-Sol・素</a></td><td class="num">8,352</td><td class="num">221,477</td><td class="num">227,292</td><td class="num">24</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/sol-kawasaki-1">GPT-6.1-Sol・記事の要約</a></td><td class="num">8,869</td><td class="num">222,203</td><td class="num">227,657</td><td class="num">41</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/sol-seme-1">GPT-6.1-Sol・攻め</a></td><td class="num">9,042</td><td class="num">323,014</td><td class="num">327,879</td><td class="num">45</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/astra-empty-1">GPT-6-Astra・素</a></td><td class="num">8,864</td><td class="num">155,879</td><td class="num">146,993</td><td class="num">17</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/astra-kawasaki-2">GPT-6-Astra・記事の要約（2回目）</a></td><td class="num">8,457</td><td class="num">133,163</td><td class="num">132,143</td><td class="num">18</td></tr>
<tr><td><a href="https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/astra-seme-2">GPT-6-Astra・攻め（2回目）</a></td><td class="num">8,744</td><td class="num">276,198</td><td class="num">276,147</td><td class="num">24</td></tr>
</tbody>
</table>
</div>

Astra の記事の要約と攻めの回は、1回目の最終ベンチが測り方のミスで0点でした。再起動の後、アプリが別の台の DB につながる前に最終ベンチを流したためです。2回目を流し直し、上の表と図には2回目を使っています。1回目の記録は[記事の要約の1回目](https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/astra-kawasaki-1)と[攻めの1回目](https://github.com/kazuph/isucon13-1h-bench/tree/main/data/runs/astra-seme-1)にあります。Astra の記事の要約の回は、60分以内の最高点が1回目 204,487点、2回目 133,163点と大きく違いました。1回ごとのぶれが大きい可能性があります。

## 点差を広げた実装の違い

作業ログと途中のベンチの点を突き合わせ、点が跳ねた直前の変更を、広げた順に並べました。1回のベンチに複数の変更が入っている所は、内訳を分けられていません。Opus の攻めのコードはサーバーの写しに入っていなかったので、作業ログに残った AI のファイル操作を流し直して組み立てました。

1. **MySQL を普段の処理から外し、全データをメモリに持つ書き直し（攻めの3本だけ）**。Opus の攻めは書き直しを入れた最初のベンチで 9,043→384,414点。Astra の攻めは 8,744→260,402点です。Sol の攻めは読み取りの API を全部メモリから返して 154,211→217,200点、s1 に読み取り用の複製を置いて 274,943→299,291点でした。書き直さなかった6本は、Astra が13万〜15万点台、Sol が22万点台、Opus の素が33万点台で頭打ちです。
2. **DNS を PowerDNS から自作に替え、存在しない名前を DB に届けない（ISUCON13 の「DNS の水責め」対策）**。Opus の記事の要約の回は 218,247→289,771点（+71k）、Sol の記事の要約の回は 44,290→83,265点（+39k）、Opus の攻めは存在しない名前に答えず捨てて 373,780→400,390点（+27k）。PowerDNS を残した3本（Sol の素、Astra の素と記事の要約）は、DB を別の台へ移した直後に点が下がりました（Astra の記事の要約の回は 96,246→70,251点）。自作 DNS にしたのは Opus が3本、Sol が2本、Astra が1本です。
3. **nginx を外し、Go が TLS を直接受ける（攻めの Opus と Sol）**。Opus は 400,390→450,644点（+50k）、Sol は 300,421→323,014点（+23k）。
4. **アイコン画像をアプリに通さずに返す**。304 は9本とも入れました。Opus の記事の要約の回は画像をディスクに置いて nginx から直接返し、353,343→393,969点（+40k）。Sol の記事の要約の回はアイコンの短いキャッシュの回で 159,950→209,349点（+49k。投稿の競合の修正も同じ回）です。
5. **重い暗号の処理を s2・s3 に逃がす（攻めの3本だけ）**。Opus の攻めは TLS の署名と bcrypt を s2・s3 に任せ、AI の計測で s1 の CPU が 1.31→0.65コア、453,678→463,914点。Sol の攻めは bcrypt を移した回で 230,997→244,105点（DB 書き込みの削減も同じ回）でした。

実装ではありませんが、GPT が早く止めたことも差を広げています。Opus の記事の要約の回は開始28分の 327,831点から、49分で 402,507点まで上げました。GPT が止まったのは17〜45分です。

索引の追加、N+1 の解消、MySQL の設定（バイナリログを止める、`innodb_flush_log_at_trx_commit` を緩める）、アイコンの 304 は9本ともやったので、差を広げませんでした。

## おわりに

3つのモデルのどれでも、攻めの指示がいちばん高い点になりました。攻めの3本はどれも全データをメモリに持つ書き直しを入れています。同じ環境は [isucon13-1h-bench](https://github.com/kazuph/isucon13-1h-bench) の `env.sh` と `run.sh` で作り直せるので、別の指示ファイルやモデルでも同じ60分を測れます。
