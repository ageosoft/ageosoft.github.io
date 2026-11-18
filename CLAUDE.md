# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

ageosoft.com の公式ウェブサイト。GitHub Pages でホスティングされている静的サイト。
HTMLファイルはGoogle Sitesからエクスポートされたもので、各ページが個別のHTMLファイルとして存在する。

## Site Structure

- `index.html` — トップページ（Home）
- `azimuthmap-ios.html`, `azimuthmap-android.html`, `currency-conburger.html`, `digtune.html` — アプリ紹介ページ
- `privacy-azimuthmap.html`, `privacy-currency-conburger.html`, `privacy-digtune.html` — 各アプリのプライバシーポリシー
- `contact.html` — お問い合わせページ
- **スペース入りの古いファイル（`Azimuth Map for iOS.html`、`BMCalc.html`、`Privacy Policy - *.html` など）は、新しい URL へ移るだけのページ。消さないこと。** 古い URL は、App Store Connect などのストアの設定や、アプリの中のリンクに使われている（2026-11-18 に URL からスペースをなくした）
- 新しいページのファイル名には、スペースと大文字を使わない
- 各ページ名と同名のディレクトリ（`Home/`, `BMCalc/` など）に画像アセットが格納されている
- `CNAME` — カスタムドメイン設定（ageosoft.com）
- `app-ads.txt` — Google AdMob 広告設定

## Deployment

- `main` ブランチへの push で GitHub Pages に自動デプロイされる
- ビルドステップなし。HTMLファイルがそのまま配信される

## Notes

- HTMLファイルはGoogle Sites エクスポート由来のため非常に大きい（各約1.8MB）。インライン化されたCSS/JSを含む
- ファイル名・ディレクトリ名にスペースが含まれるため、パス指定時はクォートが必要
