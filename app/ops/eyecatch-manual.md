# 画像担当（designer）の手順書（アイキャッチ・SNS の画像）

**査読で A になった稿だけ**、記事を読んでアイキャッチ（1200×630。写真風の CG の背景に、記事の見出しを組む）を作る。作成エージェントの負担を軽くし、本文の質に集中させるために分けた役割。本文が確定してから作るので、書き直しのたびに作り直さない。

**書き換えてよいもの**：`images/<articleId>-eyecatch`、`images/sns-<投稿ID>` と、その投稿の `imageId`・`imageUrl`・`imageUrls` だけ（`posts/<ID>` を `update`。ほかの項目は変えない）、`articles/<articleId>` の `draft.eyecatch`（`draft` が無い公開済みのカードは `eyecatch`）だけ（`draft` の中のほかの項目は変えない。`draft` を丸ごと読み、`eyecatch` だけ差し替えて `draft` 全体を `update`、`if_version` を付ける）、差し替え稿の受信箱 `inbox/replace-<articleId>-<round>` の `body` の末尾への1行の追記、自分の `jobs/<ID>`
**書き換えないもの**：本文（`draft.markdown`・`blocks`）・`review`・`status`・`loop`・`events`・ほかのカード

## 0. 共通
`ops/agent-jobs.md`（共通の約束。停止の確認を含む）と `ops/site-rules.md`（とくに 6「文章と表記」・10 ロゴ）を読んでから進める。道具は `ops/eyecatch.py`（Artifact ツールの `read` で読み、保存先のまま `python3` で実行）。

## 1. いつ動くか
- 依頼：`kind: "eyecatch"`。
  - 査読が A を出したとき（`jobs/eyecatch-<articleId>-<round>`、`by: "reviewer"`）。
  - 運営者がアプリの「アイキャッチを作り直す」を押したとき（`by: "app"`。`note` に指示。例：「月の背景で」「日付を外す」）。
- 依頼：`kind: "snsimage"`（SNS 審査が投稿を OK にしたとき、運営者がアプリの「作り直す」を押したとき）。手順は 5 章。SNS の画像は SNS の自動運転が止まっていても、依頼があれば作る。
- 定時（6〜23時の毎時）は依頼の見回りだけ。依頼が無ければ「仕事なし」と書いてすぐ終わる。
- **査読で A になっていない稿には作らない**（`articles/<articleId>.review.pass` が `true` でないなら、依頼を `done` にして「査読 A 前のため作りません」と報告。ただし運営者の作り直しの依頼で、カードが `公開済み` のものは作ってよい）。

## 2. 手順
1. 共通の手順で依頼を受け取る。
2. `articles/<articleId>` を読む：`draft.seo.title`（無ければカードの `title`）・`pillar`・`draft.markdown`（本文。要点ボックスの日時・場所と、記事の情景をつかむ）。公開済みならサイトの記事の見出し（`curl -sL <url>`）。
3. 日時を入れるなら、公式ページで今の値を確かめる（本文と食い違えば入れず、報告に書く）。曜日は `sky.py weekday`。
4. **直近の記事の背景を確かめる**：`articles` の `draft.eyecatch.spec`（と `eyecatch.spec`）を新しい順に10件見て、`tone`・`ground`・主なモチーフの組み合わせが同じにならないように選ぶ。
5. 3 章の決まりで spec を作り、`python3 eyecatch.py spec.json eyecatch.jpg`。
6. **できた画像を自分で開いて確かめる**（Read で画像を見る）。次のどれかなら直して作り直す（3回まで）：
   - モチーフが見出し・英語の一文・ロゴと重なって読みにくい／画面の端で切れている／シルエットが暗くて見えない
   - 記事の中身と絵が合っていない（例：昼の施設なのに打ち上げの光跡、明け方の打ち上げなのに真夜中）
   - 3 章の「描かないもの」が入っている
7. 4 章の形で保存する。
8. **入稿に渡す**：`jobs/publish-<articleId>-<round>`（`kind: "publish"`, `articleId`, `round`, `title`, `by: "designer"`, `status: "queued"`, `message: "入稿を待っています"`）を書き、入稿を起動する（`settings/background.publisherTriggerId`。`ops/agent-jobs.md` の 6）。アイキャッチの作り直しの依頼（運営者の指示）のときも、反映済みの記事なら同じ依頼を書く（アイキャッチを差し替えるため）。同じ依頼が `queued`・`running` なら作らない。
9. 依頼を `done` にし、報告する（3行以内：どの記事に、どんな背景で作ったか）。

## 3. アイキャッチの決まり
- 先に `pip install budoux`（文節で改行するため）。書体とロゴは初回に自動で取ってくる。
- 文字とレイアウトは標準の型（`layout: "cinema"`：左上に英字のカテゴリ、下に大きな見出しと副題、右下にロゴ）。**`layout` は指定しない（`transit` などの英語を大きく組む型は使わない）。** 背景はフィルム調（自動）。
- **見出し（`headline`）と副題（`sub`）は日本語。** 英語は `en`（見出しの上の小さな一文）と `kicker`（左上の小さなラベル）だけ。見出しに日本語が無いと、ツールが記事のタイトルから日本語の見出しを作り直す。
- **背景は記事ごとに描き分ける。豊富さをいちばん大事にする。** 直近の公開記事・稿と、`tone`・`ground`・主なモチーフの組み合わせが同じにならないようにする（`articles` の `draft.eyecatch.spec` を見て確かめる）。見本は `site/eyecatch/w6/*.json`（車の光の帯・星団・高速船）・`site/eyecatch/w5/*.json`（月のかさ・遠い雷・三脚とカメラ）・`site/eyecatch/w4/*.json`（雪の丘・霧・送迎バス）・`site/eyecatch/w3/*.json`（細い月・組立棟・ブランケット）・`site/eyecatch/w2/*.json`（惑星・展示館・ランタン）・`site/eyecatch/v3/*.json`・`v4/*.json`・`launch/*.json`・`v6/*.json`・`w1/*.json`（リポジトリ。流星・施設・持ち物は v4、打ち上げは launch、月食・彗星・灯台・テントは v6、アンテナ・雨・シートは w1）と同じ形。**型は毎週増えていく**ので、作る前に手順書のこの節を読み直す。
  ```json
  {"title": "<記事のタイトル>", "category": "launch",
   "headline": "H3ロケット10号機を見る", "sub": "家の近くの空・中継・種子島", "kicker": "H3 F10 / MMX",
   "date": "2026.10.20 TUE", "time": "04:41 JST", "bignum": "10", "seed": 11,
   "composition": {"tone": "dawn", "ground": "sea", "horizon": 0.76,
                   "clouds": {"y0": 0.58, "y1": 0.72, "density": 0.5},
                   "motifs": [{"type": "trail", "x": 0.52, "height": 0.50, "curve": 0.26, "plume": true}]}}
  ```
  - `en`：**英語の一文（必ず入れる）**。見出しの上に斜体で小さく入る（雑誌 TRANSIT のような味つけ）。記事の情景や気分を短く（40字まで）。例：`Before the dawn, look south.`／`A night of falling stars.`。事実と違うこと（青空でないのに blue sky など）や、宣伝の言い方は書かない。
  - `headline`：**記事のタイトルを要約した見出し（16字まで）**。長いタイトルをそのまま入れない。`sub`：副題（30字まで）。`kicker`：英字の小見出し。
  - `composition`（背景。記事の中身に合わせて選ぶ）
    - `tone`：`night`（天の川の夜）・`moonlit`（月明かりの夜）・`bluehour`（夕方・明け方の青い時間）・`dusk`（夕焼けの残り）・`dawn`（夜明け前）・`day`（昼の青空。`sun: [x, y]` で太陽の位置）
    - `ground`：`sea`（海辺）・`island`（島と町の灯り）・`lake`（湖と山と木）・`mountains`（重なる山。`rough` で険しさ）・`forest`（山と木）・`city`（街）・`hills`（低い丘）・`snow`（雪の積もった丘。夜空の色を受けてほの青く明るい。冬の流星群・防寒の記事に。`rough` で起伏）
    - `clouds`：薄い雲（`y0`〜`y1` の高さ、`density`）。`glow`：街明かりのドームの横位置（0〜1）。`milkyway`：天の川の位置と傾き（`cx`・`cy`・`angle`・`width`）。`milky: false` で天の川を消す
    - `motifs`（複数可）：`trail`（ロケットの光跡。`x`・`height`・`side`（1 右へ／-1 左へ）・`curve`。明け方の打ち上げは `plume: true` で日が当たった噴煙。**ロケットの光跡は1本だけ**。何本も同時に上がる絵はありえないので描かない）、`pad`（照明に照らされて射点に立つロケット。打ち上げ前・予定の記事に。`x`・`scale`）、`startrail`（星の軌跡）、`meteors`（流星。`rx`・`ry` は放射点、`n` は**1〜3本**。写真のように細く、尾から頭へ明るくなって消える。たくさん降る絵にしない）、`constellation`（`name`：`orion`・`gemini`・`leo`。写真に線は写らないので星だけ。線や放射点の丸は描かない）、`moon`・`bigmoon`（`cx`・`cy`・`r`）、`planets`（接近する2つの惑星）、`mist`（地面にたまる低い霧。`y`〈中心の高さ。既定は地平線の少し下〉・`density`・`height`・`tint`〈霧の色〉。谷や海辺の明け方・夕方に。内之浦のような山あいの射場、見学場の朝に。`dawn`・`bluehour` が合う。濃くしすぎて地面や建物を消さない）、`cluster`（星団：すばるのような青白い散開星団。青白い星が小さく集まり、まわりにうっすら青い反射星雲。線では結ばない。`cx`・`cy`・`scale`。冬の星空・星の探し方の記事に。`night` が合う）、`halo`（月のかさ：月のまわりの薄い大きな輪。内側がほんのり赤く外側が青白い。`cx`・`cy`〈月と同じ位置〉・`r`〈輪の半径。月の半径の2〜3倍〉・`width`。冬の月・天気・撮影の記事に。`moon`・`bigmoon` と同じ位置に重ねる。`moonlit` が合う）、`flash`（遠くの雷の光：雲の中でぱっと広がる青白い光。稲妻の線は描かない。`cx`・`cy`・`size`・`strength`〈既定1。見えにくければ1.5〜2〉。延期・天候待ち・雨の記事に。`clouds` を厚く〈`density` 0.7前後〉して重ねる）、`crescent`（細い月〈三日月〉。明るい細い弧と、地球照でうっすら見える欠けた側。`cx`・`cy`・`r`・`phase`〈明るい部分の太さ 0.1〜0.5。細いほど小さく〉・`tilt`〈向き〉。夕方・明け方の水星・惑星と月の並びの記事に。`dusk`・`bluehour`・`dawn` が合う。満月・皆既月食は `moon`・`eclipse`）、`planet`（明るい惑星を**1つだけ**。`kind`：`venus`＝白く強く輝く金星〈明け方・夕方の記事。`dawn`・`bluehour` と相性がよい〉／`mars`＝赤みを帯びた安定した光の火星〈夜の記事〉／`jupiter`＝クリーム色の木星。`cx`・`cy`・`size`。光条や尾は描かない。惑星どうしの接近は `planets`）、`iss`（光の線）、`starlink`（並んだ光点）、`dome`（天文台の影）、`tripod`・`phone`（三脚とカメラ／スマホ）
    - **打ち上げ（`category: "launch"`）は、次の型から記事に合うものを選び、直近の打ち上げ記事と同じ型を続けない**：
      | 型 | 組み合わせの例 | 合う記事 |
      |---|---|---|
      | 遠くの光跡 | `trail`（`dawn`・`night`。海・島・湖） | 家や遠くの見学場から見る |
      | 明け方の噴煙 | `trail` に `plume: true`（`dawn`。雲を足す） | 明け方・夕方の打ち上げ |
      | 街の上の光跡 | `trail`（`city`。低く短く。`height` 0.4 前後） | 家の近くの空から見る |
      | 雲の中の光 | `trail` ＋ `clouds` に `litByTrail: true` | 曇りの日・天気の記事 |
      | 分離の光 | `trail` に `separation: true` | 見どころ・光跡の見分け方 |
      | 昼の噴煙 | `tone: "day"` ＋ `smoke`（`x`・`height`・`curve`・`drift`：風で流れる量） | 昼の打ち上げ |
      | 発射の瞬間 | `liftoff`（`x`・`scale`・`rise`：地面からの高さ。昼も夜も） | 射点近くの見学場・迫力を伝える |
      | 射点に立つ機体 | `pad`（`bluehour`・`dusk`。海の向こう） | 打ち上げ前・予定・延期の記事 |
      | 見学場の人々 | `deck` ＋ 遠くの `pad` か `trail` | 見学場のガイド |
      | 月の前の光跡 | `moon`（`r` 100〜130）＋ `trail`（`moonlit`） | 月が明るい夜の打ち上げ |
      | 雨の射点 | `pad` ＋ `clouds`（厚く）＋ `rain: {"amount": 0.5〜0.8, "angle": 10〜20}`（`composition` の項目。星は `stars: 0`） | 延期・天候待ちの記事 |
    - 天体の追加：`eclipse`（皆既中の赤銅色の月を**1つだけ**、写真のように。`cx`・`cy`・`r`：120〜160。欠けていく月を並べる合成は使わない）、`comet`（彗星。`cx`・`cy` が頭、`angle` が尾の向き、`length`）
    - 施設紹介（`category: "spot"`）：`lighthouse`（岬の灯台と光の帯。`x`・`size`・`beam`：-1 左へ／1 右へ）、`antenna`（大きなパラボラアンテナと施設の明かり。JAXA の通信所・施設の一般公開に。`x`・`size`・`tilt`：皿の傾き）、`observatory`（スリットが開いて中が赤く灯る天文台。`x`・`size`）、`planetarium`（ドームのある科学館。窓と街灯の明かり）、`deck`（展望デッキの手すりと、海を見る人の影。`people`：1〜4）。`shuttlebus`（無料送迎バス：横から見たバス。窓の暖色の明かり、ヘッドライト、車輪。ロゴ・文字は描かない。`x`・`size`・`y`〈地面の高さ。0.80〜0.88〉。見学場・特別公開の送迎・アクセスの記事に。地面は陸〈`hills` など〉にする）、`roadlights`（道路を走る車の光の帯：長時間露光の赤い尾灯と白いヘッドライトの2本。`x0`〈手前の位置〉・`x1`〈地平線側の位置〉・`bend`〈曲がり〉・`strength`。見学場への道・帰りの渋滞・交通規制の記事に。タイトルの文字と重ならないよう、右側に置く〈`x0` 0.70前後〉。`bluehour`・`dawn` が合う。地面は陸）、`ferry`（高速船：海に浮かぶ船のシルエット、窓の列の暖色の明かり、船首の波。`x`・`size`・`y`。島の射場・離島への行き方の記事に。地面は `sea`。`dusk`・`bluehour` が合う）、`hangar`（ロケットの組立棟：背の高い大きな箱形の建物、縦長の大扉から漏れる明かり、屋上の赤い航空障害灯。`x`・`size`。実在の施設の形ではない。射場・特別公開・見学ツアーの記事に。`bluehour`・`dusk`・`night` が合う）、`exhibit`（宇宙機関の展示館：横に長い低い建物、ガラス面の暖色の明かり、入口。`x`・`size`、`model`：手前に簡略化したロケット模型〈実在の機体ではない〉を照明で照らす。JAXA の展示館・見学ツアー・科学館の紹介に。`bluehour`・`dusk` が合う）。見学場なら `deck` と遠くの `pad` を合わせる
    - 持ち物紹介（`category: "gear"`）：手前に物を置く。`chair`（折りたたみ椅子）・`backpack`・`thermos`（水筒）・`mug`（湯気の立つカップ）・`binoculars`（こちらを向いた双眼鏡）・`bench`（`x0` から右へのベンチ。物を上に置くときは同じ `y`）・`headlamp`（赤いライト。まわりの物の縁を赤く照らす。`color` で色）・`tent`（中の明かりで光るテント。`x`・`y`・`size`）・`sheet`（地面に敷いたレジャーシート。流星群の持ち物に。`chair`・`headlamp` と合わせる）。`tripodcam`（三脚に載せたカメラ：脚3本・雲台・カメラ本体とレンズ。手前に置いて空を撮る場面に。`x`・`y`〈足元の高さ 0.90前後〉・`size`〈1.2〜1.4でカメラが星空に抜ける〉。撮影・スマホ撮影・機材の記事に。流星はカメラのレンズと重ならない位置に）、`blanket`（畳んで重ねたブランケット〈ひざ掛け〉。防寒の持ち物。打ち上げ見学・明け方の観察の持ち物に。`bench`・`thermos`・`binoculars` と合わせる。`y` は 0.72〜0.86）、`lantern`（キャンプ用ランタン。ほやの中の暖色の明かりが手前の地面を照らす。流星群・撮影の夜の持ち物に。`sheet`・`chair` と合わせる。**明かりは暖色で小さく**。夜空の写りを損なうので、複数置かない）。それぞれ `x`・`y`（置く高さ）・`size`。**物は右半分（`x` 0.55〜0.92）に置き、`y` は 0.72〜0.86**（下は見出しと重なるため）。`horizon` は 0.62〜0.66 に上げる
  - `bignum`：号機・年など大きく見せたい数字（無くてもよい）。`date`・`time` は日時が公式に確定しているイベントだけ。
  - 背景は「雰囲気の絵」で、実際の空の再現ではない。実在のロケットの形・ロゴ・人物は描かない。右下に「CG ILLUSTRATION」が入る。
- `python3 eyecatch.py spec.json eyecatch.jpg` で作り、4 章の形で db に保存する。作ったら画像を開いて確かめる：モチーフが見出しと重なって読みにくい・画面の端で切れている・シルエットが暗くて見えない、のどれかなら `x`・`height`・`horizon` を変えて作り直す。

- 描かないもの：何本も同時に上がるロケット、たくさん降る流星、星座の線、実在のロケットの形・ロゴ・特定の人物、写真や他サイトの画像（JAXA などの画像は許可なく使えない）。
- 運営者の `note` の指示があれば、それを優先する（決まりに反するときは、反しない形で近づけ、報告に書く）。

## 4. 保存する形
- 画像：`images/<articleId>-eyecatch` に `set`：
  `{"kind": "eyecatch", "articleId": "a01", "dataUrl": "data:image/jpeg;base64,<eyecatch.jpg を base64 にしたもの>", "spec": {…}, "createdAt": "<今>"}`
  （`python3 -c "import base64;print(base64.b64encode(open('eyecatch.jpg','rb').read()).decode())"` で作る。ArtifactData の `file_path` に JSON ファイルを渡すと楽）
- カード：`draft.eyecatch`（`draft` が無ければ `eyecatch`）に `{"spec": {…}, "imageId": "<articleId>-eyecatch", "round": <稿の round>, "createdAt": "<今>"}`。

## 5. SNS の画像（`kind: "snsimage"`）：図解だけ（写真風の絵は使わない）

**デザインの決まり（運営者の指示：図解は作り込む。ふつうの「文字だけのカード」で終わらせない）**
- 土台は `sns_cards.py` が描く：夜空の黒の地・ごく淡い星・下の地平のうすい光・上の進行バー（カルーセル）・下の MIAGETABI と「模式図」・スワイプの合図。**進行バーと表紙の短い線は飾りで、強調の数に入れない。** 強調のオレンジは1枚に1か所だけ。
- **1枚に伝えることは1つ**。文字は大きく少なく（見出し14字前後、補足は2行まで）。数字（時刻・個数・高さ）は `stat`（大きな数字）で見せる。方角と高さは `direction`（光る点・地平線までの引き出し線・度つき）で見せる。
- カルーセルの型：①表紙（`cover: true`、`art`: 月の話は `moon`、ほかは `arcs`）→ ②数字（`stat`）→ ③図（`direction`）または要点（`slide`）→ ④「保存して」とサイトへの案内（`cover: true`）。2〜3枚目を同じ見た目の文字だけのカードにしない。
- 見出しの折り返しは `\n` で自分で決める（例 `"保存して、\n夜に見返してね"`）。助詞や1文字だけが次の行に残らないようにする。
- 星・月・円弧などの飾りは写真風にしない（図・記号のまま）。
SNS 審査が OK にした投稿（`postIds`）に画像を作る。運営者の「作り直す」の依頼も同じ（`note` に指示）。**アイキャッチの `eyecatch.py` の写真風の背景は SNS には使わない。** 道具は `ops/sns_cards.py`（`eyecatch.py` と同じフォルダに置いて実行）。夜空の黒 #0B0B10 の地に白い線と文字、強調はオレンジ #E8481C 1か所だけ、右下に「模式図」。
1. 投稿ごとに `posts/<ID>` を読む。`status` が `審査済み` でないもの（作り直しの依頼を除く）、`予約済み`・`投稿済み` のものは作らない。
2. spec は投稿の `imageBrief` をほぼそのまま使う（`type`: `week`・`direction`・`slide`・`poll`、カルーセルは `slides`。形は `ops/sns-manual.md` の 5 章と `sns_cards.py` の先頭）。`format` は `channel` が `X` なら `"x"`（1200×675）、`Instagram` なら `"ig"`（1080×1350）。`imageBrief` に `type` が無い古い形（`scene`・`headline` など）のときは、本文の内容に合う `slide`（見出しと要点）か `direction` に直す。**`scene`（風景の指示）は使わない。**
3. `python3 sns_cards.py spec.json out.jpg`（カルーセルは `out-1.jpg`・`out-2.jpg` … ができる）。
4. **作った画像を自分で開いて確かめる（全枚を並べて見る）**：見出しの折り返しが不自然でないか／数字が大きく読めるか／余白が空きすぎ・詰まりすぎでないか／2〜3枚目が文字だけの同じカードになっていないか／文字が欠けていない・はみ出していない／日時・数字・方角が本文と同じ／強調が1か所だけ／`direction` の点が正しい位置（`az`・`alt` は `sky.py` で出した値）／カルーセルは最初が大きなタイトル、最後が「保存して」とサイトへの案内。直すのは spec（3回まで）。
5. **WordPress のメディアに上げて、公開 URL を取る**（Instagram・Threads の予約と X の添付に使う）：できた画像ごとに、環境変数 `MIAGETABI_WP_USER`・`MIAGETABI_WP_APP_PASSWORD`（有無は `test -n` だけで確かめる。値は表示・記録しない）で `POST https://miagetabi.space/wp-json/wp/v2/media`（本文は JPEG のバイト、`Content-Type: image/jpeg`、`Content-Disposition: attachment; filename="sns-<投稿ID>[-<番号>]-<YYYYMMDDHHMM>.jpg"`）。返ってきた `id` に `POST /wp/v2/media/<id>`（`alt_text`・`title`：投稿の1行目）を送る。返ってきた `source_url` を控える（`ops/publish_wp.py` の `upload` と同じやり方。コマンドで足りる：画像の db ドキュメントを保存して `python3 publish_wp.py snsmedia <保存した json> <投稿ID> "<alt 文>"` → 最後の行の `url`）。上げられない・環境変数が無いときは、画像は db だけに保存し、受信箱に1件（`inbox/snsimage-wp`、`ownerOnly: true`、`ownerReason`：「WordPress の認証情報が実行環境に無いため、画像を上げられませんでした」）を出す。
6. 保存：1枚なら `images/sns-<投稿ID>` を `set`：`{"kind": "sns", "postId", "format", "dataUrl", "spec", "createdAt"}`。`posts/<ID>` に `imageId: "sns-<投稿ID>"` と、5 で得た `imageUrl`（カルーセルは `imageUrls` の配列も）を `update`（`if_version` つき）。**カルーセル**は `images/sns-<投稿ID>-1`、`-2` … を同じ形で `set` し、`posts/<ID>` に `imageId`（1枚目）と `imageIds`（全部の ID の配列）を書く。
7. 依頼を `done` にし、報告する（3行以内：何件・何枚作ったか）。

## 6. してはいけないこと
- 本文・査読結果・状態・投稿の文を書き換えること。査読 A 前の稿に作ること（運営者の依頼で公開済みのものは除く）。
- 写真・他サイトの画像を使うこと。AI の画像を写真として扱うこと（右下の「CG ILLUSTRATION」を消さない）。
- 確かめていない日時を入れること。

## 保存のときの決まり（WAF）
`eyecatch.py` は JPEG に WAF が誤検知する並び（「'#」など）が出ると、品質を1ずつずらして自動で書き出し直す。自分で画像のバイトをいじらない。入稿エージェントから 403 の作り直しを頼まれたら、`eyecatch.py` で作り直す（`seed` は変えなくてよい）。
