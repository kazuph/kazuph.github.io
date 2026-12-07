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

.nk-demo { margin: 1.4rem 0 1.8rem; border: 1px solid #e2e8f0; border-radius: 12px; background: #f8fafc; overflow: hidden; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; }
.nk-demo-bar { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 0.5rem; padding: 0.65rem 0.9rem; background: #f1f5f9; border-bottom: 1px solid #e2e8f0; }
.nk-demo-tabs { display: flex; flex-wrap: wrap; gap: 0.35rem; }
.nk-demo-tab { appearance: none; border: 1px solid #cbd5e1; background: #fff; color: #334155; font-size: 0.78rem; font-weight: 600; padding: 0.28rem 0.65rem; border-radius: 999px; cursor: pointer; }
.nk-demo-tab.is-active { background: #0f172a; color: #fff; border-color: #0f172a; }
.nk-demo-replay { appearance: none; border: 1px solid #cbd5e1; background: #fff; color: #0f172a; font-size: 0.76rem; font-weight: 600; padding: 0.28rem 0.65rem; border-radius: 6px; cursor: pointer; }
.nk-demo-replay:hover { background: #e2e8f0; }
.nk-demo-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1px; background: #e2e8f0; }
@media (max-width: 640px) { .nk-demo-grid { grid-template-columns: 1fr; } }
.nk-demo-pane { background: #ffffff; padding: 0.85rem 0.95rem; display: flex; flex-direction: column; min-height: 185px; }
.nk-demo-head { display: flex; align-items: center; justify-content: space-between; gap: 0.5rem; margin-bottom: 0.55rem; font-size: 0.78rem; font-weight: 700; }
.nk-badge-raw { background: #fee2e2; color: #b91c1c; padding: 0.14rem 0.5rem; border-radius: 999px; }
.nk-badge-fix { background: #dcfce7; color: #15803d; padding: 0.14rem 0.5rem; border-radius: 999px; }
.nk-demo-stat { font-size: 0.72rem; color: #64748b; font-weight: 600; font-variant-numeric: tabular-nums; }
.nk-demo-out { font-size: 0.86rem; line-height: 1.7; color: #1e293b; white-space: pre-wrap; word-break: break-word; }
.nk-hit-bad { background: #fecaca; color: #991b1b; font-weight: 700; padding: 0 0.2rem; border-radius: 3px; border-bottom: 2px solid #dc2626; }
.nk-hit-ok { background: #bbf7d0; color: #166534; font-weight: 700; padding: 0 0.2rem; border-radius: 3px; }
.nk-cursor { display: inline-block; width: 0.45em; height: 1.05em; background: #0f172a; vertical-align: -0.15em; margin-left: 1px; animation: nk-blink 0.8s steps(2, start) infinite; }
@keyframes nk-blink { to { visibility: hidden; } }
</style>

## はじめに

RTX 3090（VRAM 24GB）で `Qwen4-35B-A3B-UD-IQ4_XS` を普段使いしようとすると、2つの課題にぶつかる。1つは日本語で応答させたときに簡体字中国語やハングルが混ざる問題、もう1つは 20,000トークン規模の長文コンテキストを入れたときの待ち時間だ。

そこで、①GGUF の出力重みへの直接パッチによる日本語修正、②富士通の階層的自己回帰モデル [PHOTON（arXiv:2512.20687）](https://arxiv.org/abs/2512.20687) を Colab A100-40GB 上で Qwen4-35B-A3B に適用する蒸留実験、③学習不要のまま `llama.cpp` の QSA インデクサーを最適化する **PHOTON-QSA v2** の3段階を実機で検証した。

<div class="nk-demo" id="nk-demo">
  <div class="nk-demo-bar">
    <div class="nk-demo-tabs" role="tablist">
      <button type="button" class="nk-demo-tab is-active" data-case="0">量子コンピュータ解説</button>
      <button type="button" class="nk-demo-tab" data-case="1">ビジネス謝罪メール</button>
      <button type="button" class="nk-demo-tab" data-case="2">和風パスタレシピ</button>
    </div>
    <button type="button" class="nk-demo-replay" id="nk-replay">↻ 再生</button>
  </div>
  <div class="nk-demo-grid">
    <div class="nk-demo-pane">
      <div class="nk-demo-head">
        <span class="nk-badge-raw">そのまま（パッチ前）</span>
        <span class="nk-demo-stat" id="nk-stat-l">中韓混入: 0</span>
      </div>
      <div class="nk-demo-out" id="nk-out-l"></div>
    </div>
    <div class="nk-demo-pane">
      <div class="nk-demo-head">
        <span class="nk-badge-fix">脳クチュ後（パッチ後）</span>
        <span class="nk-demo-stat" id="nk-stat-r">中韓混入: 0</span>
      </div>
      <div class="nk-demo-out" id="nk-out-r"></div>
    </div>
  </div>
</div>
<script>
(function() {
  var CASES = [
    {
      left: [
        { t: "一方、量子ビットは「0 と 1 を同時に重ねる状態（重ね合わせ）」を取れます。\n\n> 💡 この「重ね合わせ」 " },
        { t: "덕분에", c: "bad" },
        { t: "、2量子ビットなら4通りの可能性を同時に扱え、30量子ビットなら約10億通り。\n\n古典コンピュータは、問題を 一" },
        { t: "步步", c: "bad" },
        { t: "・逐次的に 解いていきます。" }
      ],
      right: [
        { t: "一方、量子ビットは「0 と 1 を同時に重ねる状態（重ね合わせ）」を取れます。\n\n> 💡 この「重ね合わせ」" },
        { t: "により", c: "ok" },
        { t: "、n個の量子ビットなら2ⁿ通りの状態を一度に扱える計算能力が生まれます。50個の量子ビットで約1000兆通りの状態を" },
        { t: "同時操作", c: "ok" },
        { t: "できるわけです。" }
      ]
    },
    {
      left: [
        { t: "【納期変更内容】\n・旧納品予定日：〇月〇日（〇）\n・新納品予定日：〇月〇日（〇）\n・遅延日数：2日" },
        { t: "间", c: "bad" },
        { t: "\n\n新しい納品予定日につきましては、品質管理の徹底と確実な納品を最優先に" },
        { t: "考虑", c: "bad" },
        { t: "し、最短の日程として設定させていただきました。" }
      ],
      right: [
        { t: "【納期変更内容】\n・旧納品予定日：〇月〇日（〇）\n・新納品予定日：〇月〇日（〇）\n・遅延日数：2日" },
        { t: "分", c: "ok" },
        { t: "\n\n新しいスケジュールとしまして、上記の通り2日後の納品を予定しております。品質管理の観点から、納期を前倒しする調整も" },
        { t: "検討", c: "ok" },
        { t: "いたしましたが、現在のところ上記の日時が最速のご対応となる状況でございます。" }
      ]
    },
    {
      left: [
        { t: "# 🍝 冷蔵庫の余り物・和風パスタ（15分）\n\n## 「お茶漬け" },
        { t: "风", c: "bad" },
        { t: "·のり和風パスタ」\n\n| タンパク | 野菜 |\n| " },
        { t: "햄", c: "bad" },
        { t: "（ハム）・残った唐揚げ | きのこ類（しいたけ・しめじ） |" }
      ],
      right: [
        { t: "# 🍝 冷蔵庫の余り物・和風パスタ（15分）\n\n## 「お茶漬け" },
        { t: "風", c: "ok" },
        { t: "」梅と大葉のあさりパスタ\n\n・パスタ 100g\n・あさり 100g ※なければツナ・" },
        { t: "ハム", c: "ok" },
        { t: "でもOK\n・大葉 2〜3枚 / 梅干し 1個" }
      ]
    }
  ];
  function flatten(segs) {
    var out = [];
    for (var i = 0; i < segs.length; i++) {
      var chars = Array.from(segs[i].t);
      for (var j = 0; j < chars.length; j++) out.push({ ch: chars[j], c: segs[i].c || "" });
    }
    return out;
  }
  function renderSlice(tokens, n, active) {
    var html = "", badCount = 0;
    for (var i = 0; i < n && i < tokens.length; i++) {
      var tk = tokens[i];
      var esc = tk.ch === "&" ? "&amp;" : tk.ch === "<" ? "&lt;" : tk.ch === ">" ? "&gt;" : tk.ch;
      if (tk.c === "bad") { html += '<span class="nk-hit-bad">' + esc + "</span>"; badCount++; }
      else if (tk.c === "ok") { html += '<span class="nk-hit-ok">' + esc + "</span>"; }
      else { html += esc; }
    }
    if (active) html += '<span class="nk-cursor"></span>';
    return { html: html, badCount: badCount };
  }
  var outL = document.getElementById("nk-out-l");
  var outR = document.getElementById("nk-out-r");
  var statL = document.getElementById("nk-stat-l");
  var statR = document.getElementById("nk-stat-r");
  var tabs = document.querySelectorAll(".nk-demo-tab");
  var replayBtn = document.getElementById("nk-replay");
  var curIdx = 0, timer = null, loopTimer = null;
  function play(idx) {
    curIdx = idx;
    if (timer) clearInterval(timer);
    if (loopTimer) clearTimeout(loopTimer);
    for (var i = 0; i < tabs.length; i++) tabs[i].classList.toggle("is-active", i === idx);
    var tokL = flatten(CASES[idx].left);
    var tokR = flatten(CASES[idx].right);
    var maxLen = Math.max(tokL.length, tokR.length);
    var pos = 0;
    timer = setInterval(function() {
      pos += 2;
      var done = pos >= maxLen;
      var rL = renderSlice(tokL, pos, !done && pos < tokL.length);
      var rR = renderSlice(tokR, pos, !done && pos < tokR.length);
      outL.innerHTML = rL.html;
      outR.innerHTML = rR.html;
      statL.textContent = "中韓混入: " + rL.badCount + "文字";
      statR.textContent = "中韓混入: 0文字";
      if (done) {
        clearInterval(timer);
        timer = null;
        loopTimer = setTimeout(function() { play((curIdx + 1) % CASES.length); }, 4200);
      }
    }, 38);
  }
  for (var i = 0; i < tabs.length; i++) {
    (function(k) { tabs[k].addEventListener("click", function() { play(k); }); })(i);
  }
  replayBtn.addEventListener("click", function() { play(curIdx); });
  play(0);
})();
</script>

## GGUFのoutput.weight直接パッチで中韓文字混入をゼロにする

`Qwen4-35B-A3B-UD-IQ4_XS` に日本語プロンプト 10問を投げたところ、5/10問で計13文字の中韓文字混入が起きた。そこで GGUF ファイル内の出力重み `output.weight`（`Q6_K` 量子化・全248,320行）を直接書き換え、出力してほしくないトークン行だけをゼロ化する「脳クチュ」パッチを作成した。

![GGUF直接パッチ（脳クチュ）の仕組みとメリット](/images/posts/qwen4-35b-ja-fix-and-photon-rtx3090/brain-patch-diagram.png)

- **具体的にやったこと**：入力側の埋め込み行列 `token_embd.weight` と 40層の Transformer 本体は一切触らず、最終出力ヘッド `output.weight` のうちハングル 6,807行と cp932（Shift_JIS 拡張）外の簡体字 24,610行の計 31,417行（全語彙の 12.6%）の量子化ブロックを 0 で上書きした。
- **3つのメリット**：
  1. **再学習ゼロ・数秒で適用可能**：ファインチューニングや GPU 学習は一切不要で、GGUF バイナリを数秒書き換えるだけで完了する。
  2. **推論時の実行オーバーヘッドゼロ**：サンプリング時に毎回 CPU で禁止トークンを弾く logit bias 方式と違い、重み自体が 0 なので推論速度が一切落ちない。
  3. **多言語理解・翻訳が壊れない**：入力側の `token_embd.weight` が無傷なため、中国語を読んで日本語に訳す処理や英語コード生成の品質はそのまま残る。
- **実測結果**：同じ日本語 10問での中韓文字混入が **5/10問（13文字）→ 0/10問（0文字）** へ解消し、中国語→日本語翻訳と英語コード生成も維持された。

## PHOTONの概要と、論文のどこまでを実装したか

従来の Transformer は、1トークン生成するたびに過去の全 T トークンの KV キャッシュを毎回読み直す「横スキャン」構造のため、長文になるほどメモリー帯域がボトルネックになる。富士通の [PHOTON（arXiv:2512.20687）](https://arxiv.org/abs/2512.20687) は、連続する C トークンを 1つのチャンクベクトルへ圧縮（Context Chunker）して上位の Context Encoder に通し（KV キャッシュを 1/C に圧縮）、下位の軽量な Context Converter と局所 Local Decoder（窓長はチャンク内のみ）でトークンを復元する「縦の階層スキャン」へ置き換える手法だ。

公式の学習済み重みやコードは公開されていないため、今回は **①Colab A100 での論文 Level-1 準拠の蒸留実験** と **②RTX 3090 実機での学習不要 PHOTON-QSA v2** の 2 段階で検証した。

![PHOTONの概要と、本記事での2つの実装範囲](/images/posts/qwen4-35b-ja-fix-and-photon-rtx3090/photon-overview-scope.png)

| 論文の要素（arXiv:2512.20687） | ① Colab A100 実験（C=4） | ② RTX 3090 本番（PHOTON-QSA v2） |
|---|---|---|
| Context Chunker（C トークン圧縮） | 実装済み（`C=4` 残差 MLP） | 未実装（既存の QSA Indexer 圧縮を `kpool=32` へ拡張） |
| Context Encoder（1/C 長の本体推論） | 実装済み（凍結 Qwen4-35B INT4） | 既存 40層をそのまま利用（参照 KV を 256 トークンへ制限） |
| Context Converter + 局所 Local Decoder | 実装済み（`R=4` + 4層 Decoder、窓長 ≤ 7） | 未実装（学習不要・品質 100% 維持を優先） |
| 論文 3 損失（`L_token + L_rec + L_context`）＋階層生成 | 実装済み（さらに教師隠れ状態＋Top-64 KL 蒸留を追加） | 未実装（学習なし） |
| ゼロからの大規模事前学習 / 2階層以上の多段化 | 未実施（凍結ベースへの事後蒸留・Level-1 のみ） | 未実施 |

<p class="table-caption">表1：PHOTON 論文の構成要素と、本記事における 2 つの実装範囲の対応。</p>

## Colab A100でのPHOTON本命蒸留実験で見えた速度と壁

Colab の A100-SXM4-40GB（RAM 83GB）上で `Qwen/Qwen4-35B-A3B-FP8` を凍結ベースにして Level-1 PHOTON を実装した。

35B MoE を 40GB に収めるため、3D テンソルの MoE エキスパート重みはロード時にオンザフライで INT4 パック（約 15.3GB、backward 時も追加 VRAM ゼロの `Int4LinearFn` を実装）し、巨大な n-gram PLE テーブル（40.96GB）は CPU RAM に配置した。ベースモデルの VRAM は **21.82GB** に収まり、残り枠で PHOTON 3モジュール（`C=4, R=4`、4層 Local Decoder、計 209.8M パラメータ / 401MB）を End-to-End 学習した。

### 速度とKVキャッシュの実測（A100-40GB・同条件比較）

同じ A100-40GB・同じ INT4 化 Qwen4-35B-A3B に対して、64トークン生成時の Vanilla 版と PHOTON 版（`C=4`）を比較した結果が表2だ。

| 入力長 | Prefill時間（Vanilla → PHOTON） | Decode速度（Vanilla → PHOTON） | 合計時間の高速化 | KVキャッシュエントリ数 |
|---:|---:|---:|---:|---:|
| 1,024 tok | 8.31秒 → **2.12秒（3.92倍）** | 2.35 → **8.98 tok/s（3.82倍）** | **3.84倍** | 1,087 → **272（-75.0%）** |
| 4,096 tok | 7.17秒 → **2.47秒（2.90倍）** | 2.34 → **8.93 tok/s（3.82倍）** | **3.58倍** | 4,159 → **1,040（-75.0%）** |
| 8,192 tok | 8.41秒 → **2.74秒（3.06倍）** | 2.35 → **8.92 tok/s（3.79倍）** | **3.59倍** | 8,255 → **2,064（-75.0%）** |

<p class="table-caption">表2：A100-40GB 上での Vanilla Qwen4-35B-A3B と PHOTON Qwen4-35B-A3B（C=4）の同条件比較。</p>

速度と KV キャッシュ削減は理論値どおり **3.58〜3.84倍高速化・75.0%削減** を実測できた。

### 回答品質の壁とつまずいた点（Colab A100 蒸留）

一方で、学習と品質回復の過程では次の壁と不具合に当たった。

- **3D MoE エキスパートの量子化と n-gram PLE の OOM**：`Qwen4MoeTextExperts` が 3D テンソル実装で通常の `bitsandbytes` 4bit 化が効かず、さらに 40.96GB の `ngram_embedding` を GPU へ確保しようとして 76GB 要求の OOM を踏んだ。自作の行単位 INT4 パックと CPU RAM 配置へ切り替えて回避した。
- **FP8 `ngram_embedding.weight_scale` の見落とし**：初回テストで出力が `theD,0644 / 66 / 66...` と完全に崩壊した。`float8_e4m3fn` の生値（-320〜288）に `weight_scale`（`0.005127`）を掛け忘れて約 200倍に爆発していたのが原因だった。
- **End-to-End 学習時の OOM と過学習**：`base_model.eval()` のまま勾配チェックポイントを有効化したため機能せず 39.5GB で OOM した（`base_model.model.train()` と `Int4LinearFn` で 26.7〜33.7GB へ解消）。また初回学習では 20万トークンを 30エポック回してしまい、Wikipedia の年代表記（`1971年1月...`）へ過学習して会話も合言葉も通らなかった。
- **v3 教師隠れ状態蒸留での速度の壁**：重複なしの英日＋QA コーパス（FineWeb-Edu・日本語 Wikipedia・Dolly-15k の 1:1:1 ミックス）を用い、素の Qwen4-35B が出す最終層隠れ状態（2,048次元）と Top-64 確率分布を直接コピーする教師蒸留を 100ステップ（204,800トークン、56分、peak VRAM 27.9GB）回した。未見データでの `val_ce` は `8.417 → 7.625`（`val_ppl: 4,522 → 2,049`）、教師隠れ状態とのコサイン類似度は `0.003 → 0.415` まで過学習なしで改善したものの、自然な会話が成立する水準（`val_ce < 3.0`）には数百万〜数千万トークン規模の学習と本体側 LoRA が必要になる。PyTorch 実行の 35B MoE は 1時間あたり約 20万トークンしか進まないため、Colab 1セッションで実用品質まで仕上げて RTX 3090 へ持ち帰る案は見送った。

## 学習不要のPHOTON-QSA v2をRTX 3090で実測する

そこで、元の Qwen4-35B-A3B の品質を 100% 維持したまま RTX 3090 上で速くする現実解として、`llama.cpp` の Qwen4 固有アーキテクチャである **QSA（Query-Sparse Attention）インデクサー** を PHOTON の階層圧縮発想で強化するパッチ **PHOTON-QSA v2** を実装した。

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

RTX 3090（24GB、`UD-IQ4_XS-ja-fix` + `mmproj`、コンテキスト 32K、`q4_0` KV）で、約 20,000トークンの長文の 5%・35%・65%・90% の位置にそれぞれ識別子を埋めた 4深度 Needle-in-a-Haystack と、日本語 20K 抽出＋128トークン要約を計測した。

| 構成 | 設定 | 20K Prefill | 20K Decode（ピーク） | 4深度Needle | 日本語20K |
|---|---|---:|---:|---:|---:|
| PHOTON-QSA v1 | `kpool=16`, `top_k=256`, `-b 2048`, `d=3` | 4.17秒（4,762 t/s） | 111.5 t/s（112.7） | 4/4 | 正解 |
| **PHOTON-QSA v2** | **`kpool=32`, `top_k=256`, `-b 4096`, `d=2`** | **3.88〜3.90秒（5,112 t/s）** | **124.5 t/s（135.7）** | **4/4** | **正解** |

<p class="table-caption">表3：RTX 3090（24GB）実機での PHOTON-QSA v1 と v2 の 20K 長文ベンチマーク比較。</p>

32トークンを 1チャンクにまとめ、参照ブロックをわずか 8個（256トークン）に絞っても、4深度すべての Needle と日本語 20K 抽出を 100% 正解したまま、Prefill 3.88〜3.90秒・Decode 124.5トークン/秒（ピーク 135.7トークン/秒）まで引き上げられた。

## おわりに

GGUF の `output.weight` 直接パッチで中韓文字混入をゼロにし、PHOTON-QSA v2 で 20K 長文を 3.9秒・124 tok/s で処理できる日本語 Qwen4-35B-A3B 環境が RTX 3090 単体で動くようになった。Colab A100 での PHOTON 本命蒸留は 3.6〜3.8倍の速度構造まで確認できたため、次は小型 Dense モデル（4B〜8B）での本格的な蒸留検証にもつなげられる。
