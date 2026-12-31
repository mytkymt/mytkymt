---
title: "interiqr"
japanese_translation: "eaterytag"
subtitle: "外観を保ちながら3Dプリント食品の内部に情報を埋め込みます"
summary: 
tags:
- "Fabrication"
date: "2022-04-27T00:00:00Z"

# Optional external URL for project (replaces project detail page).
external_link: ""
links:
  - name: "関連論文を探す ↗"
    url: "https://hci-research-trails.vercel.app/papers?scope=core&paper=10.1145%2F3526113.3545669&related=1"

authors:
  - Yamato Miyatake
  - Parinya Punpongsanon
  - Daisuke Iwai
  - Kosuke Sato

#image:
#  caption: 
#  focal_point: Smart

presented: 
- "ACM UIST'22 （口頭発表・デモ）"

#url_code: ""
url_pdf: "https://www.dropbox.com/s/0v4rypppd5t4pc8/UIST_2022_Interiqr_Miyatake.pdf?dl=0"
#url_slides: ""
url_video: "https://youtu.be/vAMmxEroSzs"
url_video_name: "Teaser"


# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides: ""
---

食品の外観を保ちながら**内部に情報を埋め込む**手法です。3Dプリント時に内部の空隙の配置を制御します。

食品の表面にラベルやコードを貼ると外観が変わります。おいしさの感じ方にも影響する可能性があります。そこで空隙の配置を符号として用いて食品内部に情報を記録します。読み取りには背面から光を当てて撮影した画像を用います。画像処理によって内部の符号を識別します。

産地・原材料・アレルギー情報などを食品自体に記録する用途を想定しています。

ACM UIST 2022 で口頭発表とデモ発表を行いました。海外メディア New Atlas にも取り上げられました。

日本語版のボタンから関連研究EateryTagの論文翻訳を読めます。interiqrの手法も含め、複数の食品加工法による情報埋め込みを扱っています。
