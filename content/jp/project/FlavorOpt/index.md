---
title: "FlavorOpt"
subtitle: "ひと口前の味の記憶を頼りに、好みの味を探ります"
date: 2026-12-18T18:34:08+09:00
tags: [Food, Fabrication]
authors:
  - Yamato Miyatake
  - Yuki Koyama
  - Parinya Punpongsanon
venue_label: "採択先"
presented: ["ACM CHI 2027（論文）"]
image:
  placement: 2
  alt_text: "食品3Dプリンターで作った一口分を試食し、前の味と比べて好みを入力すると、次の配合が決まります。"
  thumbnail_crops: ["1080x375 BottomRight", "686x332 TopLeft"]
---

二つの味を食べ比べるたびに両方を用意すると、試食の量が増えます。**FlavorOpt**では、直前の味を覚えているうちに次の一口を試すことで、一度に一つの試食で好みの味を探れるかを調べました。

食品3Dプリンターが、約3分ごとに一口分のマッシュポテトを作ります。試食者は二口目から、今の味と直前の味のどちらが好みかを答えます。FlavorOptはその回答をもとに、ベイズ最適化を使って次の一口の甘味・塩味・酸味・苦味・うま味の配合を決めます。

試食の直後に、最初に自分で選んだ味と最後にたどり着いた味を、どちらがどちらか知らせずに食べ比べてもらいました。**18人中14人**が最後の味を選びました。後日の調査では、その好みが続くかどうかはわかりませんでした。

[ACM CHI 2027に論文が採択されました]({{< relref "/news/flavoropt-chi-2027" >}})
