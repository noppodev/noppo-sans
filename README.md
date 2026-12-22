# Noppo Sans JP

Noppo Sans JP は、欧文に [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans)、和文に [Noto Sans JP](https://github.com/notofonts/noto-cjk) をベースとしたバリアブルフォントです。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `NoppoSansJP-Variable.woff2` | Noppo Sans JP（和欧混植・Webフォント用） |
| `NoppoSansJP-Variable.ttf` | Noppo Sans JP（和欧混植・TrueType） |
| `NoppoSans-Variable.woff2` | Noppo Sans（欧文） |
| `NoppoSans-Italic-Variable.woff2` | Noppo Sans Italic（欧文イタリック） |

## 使い方（CSS）

```css
@font-face {
  font-family: "Noppo Sans JP";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSansJP-Variable.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSans-Variable.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Noppo Sans";
  src: url("https://raw.githubusercontent.com/noppodev/noppo-sans/main/NoppoSans-Italic-Variable.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: italic;
  font-display: swap;
}

body {
  font-family: "Noppo Sans JP", sans-serif;
}
```

## ライセンス

本フォントは [SIL Open Font License 1.1](OFL.txt) のもとで配布されます。

- Copyright 2020 The Plus Jakarta Sans Project Authors
- Copyright 2014-2021 Adobe, with Reserved Font Name 'Source'
