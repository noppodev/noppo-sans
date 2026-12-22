# Noppo Sans JP

**Noppo Sans JP** は、欧文に [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans)、和文に [Noto Sans JP](https://github.com/notofonts/noto-cjk) をベースとした、和欧混植のバリアブルフォントです。

## 概要

現代的なジオメトリックな欧文と、読みやすい和文を組み合わせ、WebサイトやアプリのUIから本文まで幅広く使えることを目指したフォントです。1ファイルでウェイトを連続的に変えられるバリアブルフォント形式で配布しています。

## 特徴

- **バリアブルフォント**: `wght` 軸 200–800 を1ファイルでカバー
- **イタリック対応**: 欧文イタリック（`NoppoSans-Italic-Variable.woff2`）を収録
- **日本語対応**: ひらがな・カタカナ・漢字を含む和欧混植版（Noppo Sans JP）を収録
- **UD（ユニバーサルデザイン）配慮**: `I` / `l` / `1`、`O` / `0` など、紛らわしい文字を判別しやすく設計
- **ベースフォント**: Plus Jakarta Sans + Noto Sans JP
- **ライセンス**: SIL Open Font License 1.1

## ファイル一覧

| ファイル | 内容 | 形式 |
| --- | --- | --- |
| `NoppoSansJP-Variable.woff2` | Noppo Sans JP（和欧混植・Webフォント用） | WOFF2 バリアブル |
| `NoppoSansJP-Variable.ttf` | Noppo Sans JP（和欧混植・デスクトップ用） | TrueType バリアブル |
| `NoppoSans-Variable.woff2` | Noppo Sans（欧文） | WOFF2 バリアブル |
| `NoppoSans-Italic-Variable.woff2` | Noppo Sans Italic（欧文イタリック） | WOFF2 バリアブル |
| `noppo-sans.css` | `@font-face` 定義済みCSS | CSS |
| `OFL.txt` | SIL Open Font License 1.1 | テキスト |

## 使い方（CSS）

### 方法1: jsDelivr CDN（推奨）

付属のCSSを読み込むだけで使えます。

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/noppodev/noppo-sans@main/noppo-sans.css">
```

またはCSSから `@import` します。

```css
@import url("https://cdn.jsdelivr.net/gh/noppodev/noppo-sans@main/noppo-sans.css");

body {
  font-family: "Noppo Sans JP", sans-serif;
}
```

### 方法2: jsDelivr CDNで直接 `@font-face` を定義

```css
@font-face {
  font-family: "Noppo Sans JP";
  src: url("https://cdn.jsdelivr.net/gh/noppodev/noppo-sans@main/NoppoSansJP-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://cdn.jsdelivr.net/gh/noppodev/noppo-sans@main/NoppoSans-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://cdn.jsdelivr.net/gh/noppodev/noppo-sans@main/NoppoSans-Italic-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: italic;
  font-display: swap;
}
```

### 方法3: GitHub raw URLで直接 `@font-face` を定義

```css
@font-face {
  font-family: "Noppo Sans JP";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSansJP-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSans-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSans-Italic-Variable.woff2") format("woff2-variations");
  font-weight: 200 800;
  font-style: italic;
  font-display: swap;
}

body {
  font-family: "Noppo Sans JP", sans-serif;
}
```

### 方法4: ダウンロードして自前ホスティング

[Releases](https://github.com/noppodev/noppo-sans/releases) からフォントファイルをダウンロードし、`noppo-sans.css` と同じ階層に配置して読み込んでください。デスクトップアプリでは `NoppoSansJP-Variable.ttf` をインストールして利用できます。

## ウェイト

バリアブルフォントのため、`font-weight` に 200–800 の任意の値を指定できます。代表的なウェイト名は次のとおりです。

| `font-weight` | ウェイト名 |
| ---: | --- |
| 200 | ExtraLight |
| 300 | Light |
| 400 | Regular |
| 500 | Medium |
| 600 | SemiBold |
| 700 | Bold |
| 800 | ExtraBold |

```css
.thin { font-weight: 200; }
.regular { font-weight: 400; }
.bold { font-weight: 700; }
/* 中間の値も指定可能 */
.custom { font-weight: 550; }
```

## ライセンス

本フォントは [SIL Open Font License 1.1](OFL.txt) のもとで配布されます。商用・非商用を問わず、利用・複製・改変・再配布が可能です（フォント単体での販売は不可）。詳細は [OFL.txt](OFL.txt) を参照してください。

- Copyright 2020 The Plus Jakarta Sans Project Authors
- Copyright 2014-2021 Adobe, with Reserved Font Name 'Source'

## クレジット

- 欧文ベース: [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans)（Tokotype）
- 和文ベース: [Noto Sans JP](https://github.com/notofonts/noto-cjk)（Adobe / Google）
- Noppo Sans JP: noppodev
