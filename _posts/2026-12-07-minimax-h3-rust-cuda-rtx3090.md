---
layout: post
title: "RTX 3090向けにMiniMax H3のRust+CUDA SM86推論エンジンを自作し、5.6秒動画(640×384)を5.95秒・15秒超の連続動画とFL2VA/Ref2VA・Web UIまで動かした"
date: 2026-12-07
description: "RTX 3090（24GB）でMiniMax H3とpi-H3 v1.5 DWDを実用速度で回すため、RustとCUDA SM86カーネルで単一バイナリの推論エンジンh3-engineを実装し、5.6秒（90フレーム・16fps・音声付き）の動画を5.95秒で生成できる環境と15秒超のMultiDiffusion・FL2VA/Ref2VA・組み込みWeb UIまで統合した記録。"
image: /images/posts/minimax-h3-rust-cuda-rtx3090/arch-rust-cuda.png
---

<style>
.post-body table { width: 100%; table-layout: auto; font-size: 0.92em; }
.post-body table th, .post-body table td { white-space: normal; word-break: break-word; vertical-align: top; }
.post-body table td:first-child { white-space: nowrap; }
.h3-vid-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0.9rem; margin: 1.1rem 0 1.5rem; }
@media (max-width: 640px) { .h3-vid-grid { grid-template-columns: 1fr; } }
.h3-vid-card { margin: 0; border: 1px solid #e2e8f0; border-radius: 10px; overflow: hidden; background: #0f172a; }
.h3-vid-card.is-full { margin: 1.1rem 0 1.5rem; }
.h3-vid-card video { display: block; width: 100%; height: auto; background: #000; }
.h3-vid-card figcaption { padding: 0.5rem 0.75rem; font-size: 0.8rem; line-height: 1.45; color: #cbd5e1; background: #0f172a; }
</style>

## はじめに

動画生成モデルの MiniMax H3 を自宅の RTX 3090（VRAM 24GB、SM86）で回そうとすると、Python と PyTorch ベースの実行系ではメモリーの断片化とカーネル起動のオーバーヘッドが大きく、待ち時間が実用ラインに乗りにくい。そこで、DiT 本体・DWD リファイナー・テキストエンコーダー・Video/Audio VAE をすべて Rust と手書き CUDA SM86 カーネルで束ねた単一バイナリの推論エンジン `h3-engine` を作った。

## 構成と高速化の要点

`h3-engine` は「Rust + CUDA」構成だが、GPU カーネルのコンパイルには **C++20（`nvcc -std=c++20`）** を使っている。理由は役割分担にある。SM86 の Tensor Core（WMMA）や CUTLASS テンプレート、`cp.async` 非同期転送といった GPU 低レイヤー命令は NVIDIA 公式ツールチェーンの CUDA C++20 で書くのが最も確実で速い。一方、2MiB Hugepage スラブのメモリー管理、MultiDiffusion や FL2VA/Ref2VA のスケジュール制御、safetensors ローダー、内蔵 HTTP サーバー・Web UI といったホスト側処理は Rust の方が安全かつ単一バイナリにまとめやすい。

そのため、`cargo build` 時に `build.rs` が `.cu` ファイル 9本を `nvcc -std=c++20` でコンパイルして静的ライブラリ `libh3_cuda.a` を生成し、C ABI（`extern "C"`）経由で Rust 実行ファイル 1本に静的リンクする構成にした。Python や PyTorch ランタイムは一切使わない。

![h3-engine の Rust × CUDA C++20 単一バイナリ構成](/images/posts/minimax-h3-rust-cuda-rtx3090/arch-rust-cuda.png)

主な高速化と省メモリー化の実装は次のとおりだ。

| モジュール | ファイル | 実装内容 |
|---|---|---|
| Attention（SM86） | `cuda/attention_sm86.cu` | SageAttention INT8-QK、`cp.async` による V-DMA オーバーラップ、SpargeAttn Stage-2 PV-Skip |
| DWD リファイナー | `cuda/dwd.cu` | WMMA 実装、ブロック境界をまたぐ正確な 3D シフトウィンドウ、無劣化 Dense Attention を既定化 |
| テキストエンコーダー | `cuda/nvfp4_qwen.cu` | 16要素 NVFP4 逆量子化、Qwen3-VL の単一スイープ複数プロンプト同時エンコード、LRU キャッシュ |
| Video / Audio VAE | `cuda/video_vae_enc.cu` / `cuda/audio_vae.cu` | 常駐 VRAM ゼロの単フレーム Video VAE エンコーダー（行ストライプ `im2col` + `cublasSgemm`）、音声 VAE デコード |
| ホスト転送・メモリー | `src/` | 2MiB `MADV_HUGEPAGE` pinned slab によるホスト側スラブ確保と動的 `frame_rows` 制御 |

<p class="table-caption">表1：<code>h3-engine</code>の主要モジュール構成。</p>

## 推論時間の実測

RTX 3090 単体で、標準尺である 5.625秒の音声付き動画（90フレーム / 16fps、`latent_t=27`、2ステップ）の生成時間を測った結果、段階的なカーネル最適化によって 640×384 で 5.95秒（ほぼリアルタイムの 1.06倍）、768×448 で 9.12秒まで短縮できた。

| 解像度（5.625秒 / 90f@16fps / 2ステップ） | 最適化段階 | 生成時間 |
|---|---|---:|
| 768×448 | SageAttention SM86 INT8-QK + WMMA DWD | 9.79秒 |
| 768×448 | + `cp.async` V-DMA + 動的 `frame_rows` + 16要素 NVFP4 逆量子化 | **9.12秒** |
| 640×384 | + `cp.async` V-DMA + 動的 `frame_rows` + 16要素 NVFP4 逆量子化 | **5.95秒** |

<p class="table-caption">表2：RTX 3090（SM86）での<code>h3-engine</code> 5.625秒（90フレーム / 16fps・音声付き）2ステップ動画生成時間の実測値。</p>

<div class="h3-vid-grid">
  <figure class="h3-vid-card">
    <video controls playsinline preload="metadata" src="/assets/videos/minimax-h3-rust-cuda-rtx3090/h3_640_2step_rt.mp4"></video>
    <figcaption>640×384 / 5.625秒（16fps・音声付き）— RTX 3090 で生成時間 5.95秒</figcaption>
  </figure>
  <figure class="h3-vid-card">
    <video controls playsinline preload="metadata" src="/assets/videos/minimax-h3-rust-cuda-rtx3090/h3_768_2step_v2.mp4"></video>
    <figcaption>768×448 / 5.625秒（16fps・音声付き）— RTX 3090 で生成時間 9.12秒</figcaption>
  </figure>
</div>

## 15秒超の連続動画とFL2VA・Ref2VA対応

短尺の T2VA だけでなく、実務や制作で使うための長尺生成と画像参照モードもエンジン本体へ組み込んだ。

- **Flat-VRAM MultiDiffusion（15秒超の連続動画）**：VRAM 使用量を一定に保ったまま時間軸をスライドして 15秒以上の動画を生成できる。プロンプトを `||` で区切るビート指定と、過去フレームの履歴を保つ `pin` モードに対応した。

<figure class="h3-vid-card is-full">
  <video controls playsinline preload="metadata" src="/assets/videos/minimax-h3-rust-cuda-rtx3090/v2_long_15s_kyoto_multidiffusion.mp4"></video>
  <figcaption>Flat-VRAM MultiDiffusion による 15.0秒連続動画（768×448 / 16fps・音声付き）</figcaption>
</figure>

- **FL2VA（先頭・末尾フレーム指定）と Ref2VA（参照キャラクター転移）**：`cuda/video_vae_enc.cu` を常駐 VRAM ゼロの単フレームエンコーダーとして実装し、生成前に参照画像や先頭・末尾フレームを潜在空間へエンコードしてから解放する構成にした。これにより RTX 3090 の 24GB 枠を圧迫せずに、ループ動画やキャラクター維持の Ref2VA 生成が回る。

<div class="h3-vid-grid">
  <figure class="h3-vid-card">
    <video controls playsinline preload="metadata" src="/assets/videos/minimax-h3-rust-cuda-rtx3090/v2_fl2va_kyoto_loop.mp4"></video>
    <figcaption>FL2VA：先頭・末尾フレーム指定のシームレスループ動画（768×448 / 5.625秒）</figcaption>
  </figure>
  <figure class="h3-vid-card">
    <video controls playsinline preload="metadata" src="/assets/videos/minimax-h3-rust-cuda-rtx3090/v2_ref2va_mage_hilltop.mp4"></video>
    <figcaption>Ref2VA：参照キャラクター維持による動画生成（768×448 / 5.625秒）</figcaption>
  </figure>
</div>

## 組み込みWeb UI

CLI だけでプロンプトや参照画像を切り替え続けるのは手間がかかるため、`h3-engine` 自体に HTTP サーバーと Web UI（ポート `8196`）を内蔵した。

- キャッシュ済み JPEG サムネイルのタイルギャラリー一覧（`/list`・`/thumb/`・`/files/`・`/upload`）
- 参照画像（`ref_image`）や先頭・末尾フレーム（`first_frame` / `last_frame`）のミニサムネイルをタイルとプレイヤーに表示
- 生成中の 0.1秒刻みライブ経過タイマー
- タイムスタンプ付きの一意な出力ファイル名と、生成条件を残す `.mp4.json` メタデータサイドカーの自動保存

## うまくいかなかったこと・ハマった箇所

実装と高速化の過程では、手書き CUDA と単一バイナリ化ならではの不具合にも何度か当たった。

- **DWD リファイナーの `illegal memory access`（`dwd.cu:493`）**：重み読み込み時のプレフィックス判定を `starts_with("dwd_pixel_refiner.")` と狭く書いていたため、一部の `dwd_` テンソルが未ロードのままカーネルへ渡りクラッシュした。判定を `starts_with("dwd_")` へ広げて解消した。
- **Video VAE エンコーダーの `cuBLAS status=7`**：`video_vae_enc.cu` でフレーム全体を一括 `im2col` しようとしてワークスペースが溢れた。行ストライプ単位の `im2col` と `cublasSgemm` へ組み直すことで、常駐 VRAM ゼロの単フレームエンコードが通るようになった。
- **組み込み Web UI の接続ハング**：最小構成の HTTP サーバーに読み込みタイムアウトを設定していなかったため、ブラウザの Keep-Alive 接続が残ったまま後続リクエストが詰まった。ソケットに 5秒の読み込みタイムアウト（`set_read_timeout(5s)`）を入れて解消した。

## 今後の改善計画

参考にした [sfumato-ai/tela](https://github.com/sfumato-ai/tela) 側では `v0.4.36`〜`v0.5.1`（2026年12月6〜7日）にかけて大きな更新が入っている。`h3-engine` にはまだ取り込めていないため、次の優先順で反映していく予定だ。

- **RoPE マスクのアライン修正と動きベクトル読み取り修正（`v0.5.1` / PR #102）**：長尺生成や参照動画入力時の位置埋め込みズレを防ぎ、映像の一貫性を上げる。
- **複数参照（`<Video 1..K>`）の同時 Ref2VA とマルチ LoRA スタック（`v0.4.36` / PR #93・`v0.5.0`）**：現在の単一参照画像から複数キャラクター・参照動画の同時指定へ拡張し、複数 LoRA の動的な重ね掛けにも対応する。
- **MultiDiffusion の音声キャリー対称キャップと `||` ビート分割改善（`v0.4.37` / PR #96）**：15秒超の連続動画でウィンドウ境界の音声つながりを安定させる。
- **コアのモデル非依存化と設定駆動の Qwen-VL ローダー（`v0.5.0` / PR #100）**：固定ハードコードを減らし、後続の蒸留チェックポイントや別モデルへの差し替えを容易にする。

## おわりに

Rust と手書き CUDA SM86 カーネルで `h3-engine` を組んだことで、RTX 3090 1枚のまま 5.625秒（90フレーム / 16fps・音声付き）の 640×384 動画を 5.95秒で回し、15秒超の MultiDiffusion・FL2VA・Ref2VA を内蔵 Web UI からそのまま操作できるようになった。
