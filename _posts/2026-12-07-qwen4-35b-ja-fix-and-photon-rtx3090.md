---
layout: post
title: "Qwen4-35B-A3Bの中韓文字混入をGGUF直接パッチ(脳クチュ)でゼロにし、PHOTON蒸留検証とRTX 3090向けPHOTON-QSA v2で20K 124 tok/sまで高速化した"
date: 2026-12-07
description: "Qwen4-35B-A3B（UD-IQ4_XS）のoutput.weight直接パッチによる日本語修正、Colab A100での富士通PHOTON（arXiv:2512.20687）蒸留実験、そしてRTX 3090実機で20K Prefill 3.88秒・Decode 124.5 tok/sを出した学習不要PHOTON-QSA v2の実測まとめ。"
full_ai: true
full_ai_model: Gemini 4 Neon
---

<style>
.post-body table { width: 100%; table-layout: auto; font-size: 0.88em; }
.post-body table th, .post-body table td { white-space: normal; word-break: break-word; vertical-align: top; padding: 0.45rem 0.55rem; }
.post-body table td:first-child { white-space: nowrap; }
</style>

## はじめに

RTX 3090（VRAM 24GB）で `Qwen4-35B-A3B-UD-IQ4_XS` を普段使いしようとすると、2つの課題にぶつかる。1つは日本語で応答させたときに簡体字中国語やハングルが混ざる問題、もう1つは 20,000トークン規模の長文コンテキストを入れたときの待ち時間だ。

そこで、①GGUF の出力重みへの直接パッチによる日本語修正、②富士通の階層的自己回帰モデル [PHOTON（arXiv:2512.20687）](https://arxiv.org/abs/2512.20687) を Colab A100-40GB 上で Qwen4-35B-A3B に適用する蒸留実験、③学習不要のまま `llama.cpp` の QSA インデクサーを最適化する **PHOTON-QSA v2** の3段階を実機で検証した。使用したスクリプトとパッチはすべて [kazuph/qwen-3.5-chat（ops/photon-qwen4）](https://github.com/kazuph/qwen-3.5-chat/tree/main/ops/photon-qwen4) と [patch_qwen4_ja.py](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/scripts/patch_qwen4_ja.py) に置いている。

## GGUFのoutput.weight直接パッチで中韓文字混入をゼロにする

`Qwen4-35B-A3B-UD-IQ4_XS` に日本語プロンプト 10問を投げたところ、5/10問で計13文字の中韓文字混入が起きた。入力側の理解力（中国語から日本語への翻訳など）を壊さず出力側だけを抑えるため、入力埋め込み `token_embd.weight` には一切触れず、出力ヘッド `output.weight`（`Q6_K`、全248,320行）の該当トークン行だけを直接ゼロ化するパッチ（[patch_qwen4_ja.py](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/scripts/patch_qwen4_ja.py)）を作成した。

- ゼロ化対象：ハングル 6,807行 + cp932 外の簡体字 24,610行 = 計 31,417行（全体の 12.6%）
- 結果：同じ日本語 10問での中韓文字混入が **5/10問（13文字）→ 0/10問（0文字）** へ解消した。中国語から日本語への翻訳と英語のコード生成も維持された。

## Colab A100でのPHOTON本命蒸留実験で見えた速度と壁

富士通の PHOTON 論文は、コンテキストを C トークン単位でチャンク圧縮（Context Chunker）して上位モデル（Context Encoder）に通し、下位の軽量な局所デコーダー（Context Converter + Local Causal Decoder）で復元することで、Prefill と KV キャッシュを 1/C に削減する設計だ。公式の学習済み重みやコードは公開されていないため、Colab の A100-SXM4-40GB（RAM 83GB）上で `Qwen/Qwen4-35B-A3B-FP8` を凍結ベースにして再現実装（`ops/photon-qwen4/`）を動かした。

35B MoE を 40GB に収めるため、3D テンソルの MoE エキスパート重みはロード時にオンザフライで INT4 パック（約 15.3GB、backward 時も追加 VRAM ゼロの `Int4LinearFn` を実装）し、巨大な n-gram PLE テーブル（40.96GB）は CPU RAM に配置した。ベースモデルの VRAM は **21.82GB** に収まり、残り枠で PHOTON 3モジュール（`C=4, R=4`、4層 Local Decoder、計 209.8M パラメータ / 401MB）を End-to-End 学習した。

### 速度とKVキャッシュの実測（A100-40GB・同条件比較）

同じ A100-40GB・同じ INT4 化 Qwen4-35B-A3B に対して、64トークン生成時の Vanilla 版と PHOTON 版（`C=4`）を比較した結果が表1だ（計測コード：[run_bench.py](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/photon-qwen4/run_bench.py)、生データ：[bench_results.json](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/photon-qwen4/checkpoints/bench_results.json)）。

| 入力長 | Prefill時間（Vanilla → PHOTON） | Decode速度（Vanilla → PHOTON） | 合計時間の高速化 | KVキャッシュエントリ数 |
|---:|---:|---:|---:|---:|
| 1,024 tok | 8.31秒 → **2.12秒（3.92倍）** | 2.35 → **8.98 tok/s（3.82倍）** | **3.84倍** | 1,087 → **272（-75.0%）** |
| 4,096 tok | 7.17秒 → **2.47秒（2.90倍）** | 2.34 → **8.93 tok/s（3.82倍）** | **3.58倍** | 4,159 → **1,040（-75.0%）** |
| 8,192 tok | 8.41秒 → **2.74秒（3.06倍）** | 2.35 → **8.92 tok/s（3.79倍）** | **3.59倍** | 8,255 → **2,064（-75.0%）** |

<p class="table-caption">表1：A100-40GB 上での Vanilla Qwen4-35B-A3B と PHOTON Qwen4-35B-A3B（C=4）の同条件比較。</p>

速度と KV キャッシュ削減は理論値どおり **3.58〜3.84倍高速化・75.0%削減** を実測できた。

### 回答品質の壁とつまずいた点（Colab A100 蒸留）

一方で、学習と品質回復の過程では次の壁と不具合に当たった。

- **3D MoE エキスパートの量子化と n-gram PLE の OOM**：`Qwen4MoeTextExperts` が 3D テンソル実装で通常の `bitsandbytes` 4bit 化が効かず、さらに 40.96GB の `ngram_embedding` を GPU へ確保しようとして 76GB 要求の OOM を踏んだ。自作の行単位 INT4 パックと CPU RAM 配置へ切り替えて回避した。
- **FP8 `ngram_embedding.weight_scale` の見落とし**：初回テストで出力が `theD,0644 / 66 / 66...` と完全に崩壊した。`float8_e4m3fn` の生値（-320〜288）に `weight_scale`（`0.005127`）を掛け忘れて約 200倍に爆発していたのが原因だった。
- **End-to-End 学習時の OOM と過学習**：`base_model.eval()` のまま勾配チェックポイントを有効化したため機能せず 39.5GB で OOM した（`base_model.model.train()` と `Int4LinearFn` で 26.7〜33.7GB へ解消）。また初回学習では 20万トークンを 30エポック回してしまい、Wikipedia の年代表記（`1971年1月...`）へ過学習して会話も合言葉も通らなかった。
- **v3 教師隠れ状態蒸留での速度の壁**：重複なしの英日＋QA コーパス（FineWeb-Edu・日本語 Wikipedia・Dolly-15k の 1:1:1 ミックス）を用い、素の Qwen4-35B が出す最終層隠れ状態（2,048次元）と Top-64 確率分布を直接コピーする教師蒸留（[train_v3_distill.py](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/photon-qwen4/train_v3_distill.py)）を 100ステップ（204,800トークン、56分、peak VRAM 27.9GB）回した。未見データでの `val_ce` は `8.417 → 7.625`（`val_ppl: 4,522 → 2,049`）、教師隠れ状態とのコサイン類似度は `0.003 → 0.415` まで過学習なしで改善したものの、自然な会話が成立する水準（`val_ce < 3.0`）には数百万〜数千万トークン規模の学習と本体側 LoRA が必要になる。PyTorch 実行の 35B MoE は 1時間あたり約 20万トークンしか進まないため、Colab 1セッションで実用品質まで仕上げて RTX 3090 へ持ち帰る案は見送った。

## 学習不要のPHOTON-QSA v2をRTX 3090で実測する

そこで、元の Qwen4-35B-A3B の品質を 100% 維持したまま RTX 3090 上で速くする現実解として、`llama.cpp` の Qwen4 固有アーキテクチャである **QSA（Query-Sparse Attention）インデクサー** を PHOTON の階層圧縮発想で強化するパッチ **PHOTON-QSA v2**（[qwen4exp_photon_v2.patch](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/photon-qwen4/qwen4exp_photon_v2.patch)）を実装した。

### 効いた変更と効かなかった変更

- **採用した最適化**：
  - `kpool >= 16` のプーリングを逐次 `ggml_add` ループからベクトル化演算（`permute` + `sum_rows`）へ置換し、圧縮単位を `kpool=32`・予算を `top_k=256`（選択わずか 8ブロック）まで圧縮
  - Prefill バッチサイズを `-b 4096 -ub 4096` へ拡大
  - Qwen4 の MTP 層が 1ステップ先予測で学習されている特性に合わせ、投機的デコードのドラフト長を `--spec-draft-n-max 3 → 2` へ最適化
- **うまくいかず見送った実験案**：
  - **Salience Pooling（L2 エネルギー重み付きプーリング）と層別 Pyramid Top-K**：合言葉の希釈を防ぐ狙いで入れたが、学習済みインデクサーの均等平均分布からズレて 20K 90% 位置の `VECTOR-SKY-513` が `515` や `511` と末尾 1桁ズレたため、環境変数オプションとして残しつつ既定値は OFF とした。
  - **極端な予算削減（`top_k=128`）**：`kpool=32, top_k=128`（4ブロック）では 4深度 Needle が 2/4 へ落ち、日本語抽出でも `ハヤブサ2026` を `ハヤブサ2025` と誤答した。`kpool=16, top_k=128` でも 3/4（`513 → 512`）となり、`top_k=256` が精度維持の下限だった。
  - **MTP ドラフト長 `4`・`MTP_TOP_K=64`・`--draft-p-min 0.5`**：Qwen4 の MTP 層は 1ステップ先予測のため、ドラフト長を 4 に伸ばしたり確率打ち切りや MTP 側予算削減を入れたりすると採択率が下がり、20K Decode が 111.5 t/s から 90.9〜94.0 t/s へかえって低下した。

### RTX 3090 実測結果（20K 4深度 Needle + 日本語抽出）

RTX 3090（24GB、`UD-IQ4_XS-ja-fix` + `mmproj`、コンテキスト 32K、`q4_0` KV）で、約 20,000トークンの長文の 5%・35%・65%・90% の位置にそれぞれ識別子を埋めた 4深度 Needle-in-a-Haystack と、日本語 20K 抽出＋128トークン要約を計測した（計測スクリプト：[bench_photon_v2.py](https://github.com/kazuph/qwen-3.5-chat/blob/main/ops/photon-qwen4/bench_photon_v2.py)）。

| 構成 | 設定 | 20K Prefill | 20K Decode（ピーク） | 4深度Needle | 日本語20K |
|---|---|---:|---:|---:|---:|
| PHOTON-QSA v1 | `kpool=16`, `top_k=256`, `-b 2048`, `d=3` | 4.17秒（4,762 t/s） | 111.5 t/s（112.7） | 4/4 | 正解 |
| **PHOTON-QSA v2** | **`kpool=32`, `top_k=256`, `-b 4096`, `d=2`** | **3.88〜3.90秒（5,112 t/s）** | **124.5 t/s（135.7）** | **4/4** | **正解** |

<p class="table-caption">表2：RTX 3090（24GB）実機での PHOTON-QSA v1 と v2 の 20K 長文ベンチマーク比較。</p>

32トークンを 1チャンクにまとめ、参照ブロックをわずか 8個（256トークン）に絞っても、4深度すべての Needle と日本語 20K 抽出を 100% 正解したまま、Prefill 3.88〜3.90秒・Decode 124.5トークン/秒（ピーク 135.7トークン/秒）まで引き上げられた。

## おわりに

GGUF の `output.weight` 直接パッチで中韓文字混入をゼロにし、PHOTON-QSA v2 で 20K 長文を 3.9秒・124 tok/s で処理できる日本語 Qwen4-35B-A3B 環境が RTX 3090 単体で動くようになった。Colab A100 での PHOTON 本命蒸留は 3.6〜3.8倍の速度構造まで確認できたため、次は小型 Dense モデル（4B〜8B）での本格的な蒸留検証にもつなげられる。
