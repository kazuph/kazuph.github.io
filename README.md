# kazuph.github.io

This repository powers <https://kazuph.github.io/>.

The site is a blog-first GitHub Pages site. Existing HTML slides under `presentation/` are preserved and listed from the sidebar.

## Write a Post

Markdown:

```txt
_posts/YYYY-MM-DD-title.md
```

HTML:

```txt
_posts/YYYY-MM-DD-title.html
```

Every post should include front matter:

```yaml
---
title: Title
description: Short summary
---
```

## Local Preview

```sh
nix-shell
bundle install
ruby scripts/fetch_zenn_articles.rb
bundle exec jekyll serve
```

Flakes are also available:

```sh
nix --extra-experimental-features 'nix-command flakes' develop
```

Open <http://127.0.0.1:4000/>.

## Zenn Articles

Published Zenn articles are fetched from Zenn public pages at build time. The
generated Jekyll posts are intentionally ignored by Git:

```txt
_posts/zenn/
```

Run the fetch script before building:

```sh
ruby scripts/fetch_zenn_articles.rb
bundle exec jekyll build
```

Each generated post keeps the original Zenn URL as `source_url` and
`canonical_url`.

## Slides

Keep existing slide directories under `presentation/`. Add sidebar entries to `_data/slides.yml`.

## News

`/news/` は、IT・プログラマー・AI 系の新しい発表を1件1枚のカードで並べるページです。データは `_data/news.yml`、タグの名前と色は `_data/news_tags.yml` にあります。ページ側で日付の新しい順に並べ替えるので、追記する位置はどこでも構いません。

1件の形式:

```yaml
- date: "2026-11-30"          # 発表日（日本時間、YYYY-MM-DD、文字列）
  title: "OpenCode Automations" # 固有名詞は英語表記のまま
  org: "anomalyco"             # 会社・組織名
  tags: [agent]                # _data/news_tags.yml のキー（複数可、先頭がカードの色）
  summary: "2〜3文の要約。"
  note: "注意点（任意）。"
  links:                       # 一次情報。先頭がタイトルのリンクになる
    - "https://github.com/anomalyco/opencode/releases/tag/v2.4.3"
```

同じ出来事の続報は、新しいカードを足さずに既存のカードの `date`・`summary`・`note`・`links` を更新します。文字列は `"` で囲み、中で `"` を使わない（引用は「」）。追記後は `bundle exec jekyll build` で確かめてから push します。
