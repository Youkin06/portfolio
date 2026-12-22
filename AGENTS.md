# AGENTS.md

矢追陽平のポートフォリオサイト（静的HTML/CSS/JS、ビルドなし）。

## 構成

- `index.html` … 公開用のトップページ（新しいデザイン＝白・色の札案）。`sh redesign/a-skins/build.sh` が `redesign/a-sidebar.html` と white-fill のスキンから作るので、**直接は編集しない**。
- `content.html` … サイトの中身（経歴・インターン・作品カード・モーダル）。以前のサイトのページで、新しいデザインはここから内容を読み取って表示する。**内容の修正はここだけでよい**。
  - ただし**目標を変えたときは3か所**をそろえる：`content.html` の「目標：」と大見出し（h1）、`redesign/a-sidebar.html` の `<meta name="description">` と `<noscript>`（そのあと `build.sh`）。トップページの本文は JS で組み立てるため、JS を動かさずに読む AI（ChatGPT など）や検索エンジンには description・noscript と `content.html` しか届かない。以前は `content.html` の h1 に古いキャッチコピー「時間を忘れてプレイできるゲームを。」が残っていて、AI に読ませるとそれが出ていた（2026-11-16 に修正）。ずれていると `tests/static-profile.test.cjs` が落ちる。
  - **画面（トップページ）に出していない内容は `content.html` に置かない。** AI はそれも読んで古い内容を答えてしまうため。2026-11-16 に、画面に出していなかった「経験」欄（小・中・高時代の話、株式会社シフト、BitSummit「参加します」など）・「スキル」欄（星の評価、ゲームアイデア、書道）・フッター（© 2025）を消した。内容を足したり新しいデザインの表示をやめたりしたら、`python3 tools/serve.py` を起動して http://127.0.0.1:8000/tools/hidden-text-check.html を開き、「画面に出ていない文はありません」と出るか確かめる（全ページを順に開いて、`content.html` の文と突き合わせる）。
- `style.css` … スタイル
- `script.js` ほか `*.js` … アコーディオン、モーダル、背景描画、動画の遅延読み込みなど
- `Images/` … 画像素材
- `tests/` … Node標準のテスト（`node --test tests/*.cjs`）
- `fonts/` … 公開用のトップページで使う Zen Maru Gothic（400・700・900）。Google Fonts から読み込むと 84 件・約 1MB になるため、サイトで使う文字（約900字）だけを切り出して置いている（3件・約 440KB）。`tools/subset-fonts.py` が作る（`python3 -m pip install fonttools brotli` が要る）。**`content.html` などに新しい漢字を書いたら `python3 tools/subset-fonts.py` をもう一度実行する**（忘れると `tests/font-subset.test.cjs` が落ちる。実行しないと、その字だけ別のフォントで表示される）。元のフォントは `fonts/.source/` に落とし、コミットしない。
- `redesign/` … 全体改修の試作4案（A〜D）。`redesign/shared/content.js` が `content.html` から内容を読み取って表示するため、内容の修正は `content.html` だけでよい。
  - 今後のベースは **A-白・色の札案（white-fill、`redesign/a-skin-white-fill.html`）**。A 案（`redesign/a-sidebar.html`）にスキンを重ねたものを使う。見た目違いの「スキン」は `redesign/a-skins/*.css` と `build.sh` で作る。
  - フォント比較は `redesign/font-compare.html`。現行（Zen Maru Gothic）と `font-original`・`font-zen`・`font-ud`・`font-mincho` の4案を同じページで比較できる。各案は store の文言・レイアウトを共用し、`build.sh` で生成する。
- `Images/research/` … 研究のページで流す動画と静止画。`content.html` の研究の枠に `data-video="Images/research/<名前>.mp4"` を書くと表示される（音を出せる動画は `data-video-audio` も付ける）。人の顔がはっきり映る動画は、顔をドット絵のアイコンで隠してから置く（VR ゴーグルを付けている人は隠さない）。動画はほかと同じ横長（16:9）にそろえる。
- `Images/sidebar-banner/` … 左上の「Youkin」の見出しの画像（20枚）。ページが出たときに全部そろって見えるよう、`redesign/a-sidebar.html` に直接埋め込んである（1枚ずつ読み込むとバラバラに出てくるため）。画像を作り直したら `python3 tools/inline-banner.py` → `sh redesign/a-skins/build.sh` の順に実行する。スマホの上の帯の「Youkin」も、中身の読み込みを待たずにすぐ出す。
- `Images/icons/`（devicon・simpleicons）… 技術スタックのアイコン。プロフィールと一緒に全部そろって出るよう、`redesign/a-sidebar.html` の `TECH_ICONS` に直接埋め込んである（1つずつ読み込むと作品一覧の画像やフォントと取り合いになり、遅い回線では 3.7〜5.5 秒にバラバラに出ていた。埋め込んで 3.1 秒で全部そろう）。アイコンを差し替えたり技術を足したりしたら、`tools/inline-tech-icons.py` の `ICONS` を直し、`python3 tools/inline-tech-icons.py` → `sh redesign/a-skins/build.sh` の順に実行する（忘れると `tests/tech-icons.test.cjs` が落ちる）。
- 顔写真（`Images/YoheiYaoi-600.jpg`）は、`content.html` が届くのを待たずに読み込み始めるよう、`redesign/a-sidebar.html` の `<head>` で先読み（`<link rel="preload">`）している。`content.html` の顔写真を差し替えたら、そこも同じ画像にする（`tests/photo-preload.test.cjs` が食い違いを見つける）。
- `Images/clips/` … 作品一覧で動かす6秒のループ動画と静止画（ファイル名は YouTube の動画 ID）。
- `Images/profile-character/` の歩くキャラクター（idle1・idle2・walk1・walk2）は、PNG と1画素も変わらない WebP（ロスレス）にしている（106KB → 65KB）。描き直したときも WebP（ロスレス）で置く。
- YouTube にない動画の作品（たびむすび）は、`content.html` の作品カードに `data-video-id="<名前>"` を書き、`Images/clips/<名前>.mp4`・`.jpg` と portfolio-media の `videos/<名前>.mp4` をその名前で置く（`redesign/shared/content.js` が YouTube の ID より先に読む）。以前のページ用に、カードの中は iframe ではなく `<video>` で6秒ループを流す。
- 作品ページの全編動画は別リポジトリ `Youkin06/portfolio-media`（GitHub Pages）に置き、`https://youkin06.github.io/portfolio-media/videos/<動画ID>.mp4` で読み込む。
- 公開用のトップページ（`index.html`）では、本文を組み立てる JS（`redesign/shared/*.js`）を `build.sh` が HTML の中に直接書き込む。別のファイルのままだと、遅い回線では JS が届くまで本文の場所が空のまま（以前は「読み込み中…」と出ていた）だったため。書き込んでからは、最初の表示で本文・写真・技術スタックまでそろって出る（遅い回線で 3.1秒 → 2.2秒）。JS を直すときは `redesign/shared/` を直して `build.sh` を実行する。`redesign/a-sidebar.html` の `<main id="main">` には「読み込み中…」などの文字を置かない（一瞬でも見えると目立つため。2026-11-08 にユーザーが「やばい」と指摘）。
- 動画の読み込み（`redesign/a-sidebar.html` の「動画の先読み」）：
  - ページを開いて一段落したら、作品一覧の6秒ループと静止画（全部で約1.3MB）を先読みする。
  - 作品・研究へのリンクに触れたら（マウスを乗せる・指が触れる・キーで選ぶ）、その全編動画の最初の 1.5MB だけ先読みする。
  - 作品ページでは、まず6秒ループを流し、それが動き出してから全編を読み込み始めて、全編が動いたら切り替える（6秒ループが来なくても 2.5 秒で全編を読み込む）。
  - 作品一覧の6秒ループは、画面の 800px 手前から読み込みを始めるが、再生するのは画面に見えている間だけ（見えなくなったら止める）。
  - 全編動画をまるごと先読みはしない（全部で約70MB あり、スマホのデータ量を使いすぎるため）。データ節約の設定や遅い回線（2G・3G）では先読みしない。

## ブランチ

- `main` … 公開中のサイト。`main` に push すると GitHub Actions（`.github/workflows/pages.yml`）が `tools/collect-site.sh` で公開するファイルだけを集め、https://youkin06.github.io/portfolio/ に出すので、**`main` への push は公開になる**。試作のページ（`redesign/` の中の HTML）・白案以外のスキン・テスト・道具・メモ（`.md`）は公開しない。公開される中身は `sh tools/collect-site.sh <フォルダ>` で手元に集めて確かめられる。
- `develop` … 作業をまとめる場所。push しても公開されない。**`develop` に直接コミットしない**（下の「作業の進め方」）。
- `visual-skins` … デザイン担当の作業場所（worktree `../portfolio-skins`）。`develop` を取り込み、`develop` に PR で戻す。

### 作業の進め方（複数のセッションで同時に開発しているため、必ず守る）

1. **作業を始めるたびに、`develop` から新しいブランチを切る。** ほかのセッションの作業中のファイルを巻き込まないよう、できるだけ worktree で別のフォルダに分ける。
   ```sh
   git fetch origin
   git worktree add ../portfolio-wt-<作業名> -b <種類>/<作業名> origin/develop
   cd ../portfolio-wt-<作業名>
   ```
   - ブランチ名は `feat/research-list`、`fix/hover-jitter`、`docs/branch-workflow`、`perf/video-prefetch` のように、コミットの接頭辞と同じ種類＋作業の名前にする。
   - 確認用のサーバーは、worktree ごとに別のポートで起動する（例：`python3 tools/serve.py 8002`）。
2. そのブランチでコミットし、push して、**`develop` に PR を出す**（`gh pr create --base develop`）。PR には、やったこと・確かめたこと・確認用リンクを書く。
3. `develop` にマージしたら、使い終わった worktree とブランチを片付ける（`git worktree remove ../portfolio-wt-<作業名>`、`git branch -d <ブランチ名>`）。
4. **公開するときは、`develop` から `main` への PR を出す。** ほかのセッションの、まだ公開しない変更が `develop` に入っているときは、`main` から公開用のブランチ（`release/<名前>`）を切り、公開するコミットだけを入れて `main` に PR を出す。
5. `main` への PR のマージ（＝公開）と push は、ユーザーに確かめてから行う。

## 改修の方針

- **今後のデザイン・改修のベースは「A-白・色の札案（white-fill）」とする。** 最新版は `redesign/a-skin-white-fill.html`（自己紹介は `#about`）。A 案（`redesign/a-sidebar.html`）に、スキン **white-fill**（`redesign/a-skins/white-fill.css`・`white-fill.js`。共通部分は `white-common.css`、その土台は `store.css`）を重ねたものを指す。白地で、About は赤・Works は青・Research は緑、選んでいる項目は各色で塗って白い文字。About me は白地に草原とキャラクター（空は出さない）。プロフィールは「すっきり」版（`SKIN.profile = 'simple'`。2026-11-06 に標準にした。以前の「数字で見る」版などは URL に `?profile=numbers|intro|history` を付けて確認できる）。すっきり版は、友達に「プロフィールの情報量が多い」と言われて作った版で、数字のタイルを出さず、名前 → 目標（赤字）→「大学 〜」「所属 〜」「メール 〜」の見出し付き3行（メールは大学の yohei0607@keio.jp だけ。Gmail は出さない。`content.html` は公開サイトでそのまま開けるので、Gmail はそこにも書かない（2026-11-11 に削除））、その下に SNS をアイコンだけで並べる。技術スタックは全部出す。箱とボタンは全ページで同じ形にそろえる（`redesign/a-skins/unify-common.css`）：2px の黒い線・角 6px・白地で、ふだんは影なし。触れると影は元の位置に残ったまま、箱やボタンだけが左上へ浮き上がる（押しても沈まない。沈むときと沈まないときがあって気持ち悪いとユーザーが言い、2026-11-27 にやめた。押したときの `:active` の動きは足さない）（影はその場所の色：About me 赤・Works 青・Research 緑）。浮き上がりなど「触れたときの見た目」はマウスのとき（`@media (hover: hover) and (pointer: fine)`）だけにする。スマホ（iPhone）では触れた見た目が変わると1回目のタップが「触れた」だけになり、2回押さないと開かなくなるため（2026-11-06）。顔写真には影を付けない。押せない札（タグ）は淡い色の札のまま。作品ページ・研究ページの動画は線で囲まない。大学・所属・目標は同じ書き方の3行で、目標だけ赤字。研究にも作品一覧と同じカードの「研究一覧」（`#research`）がある。研究の1件ずつのページにも、作品ページと同じ「← 研究一覧へ戻る」がある。スマホ（幅 960px 以下）では About me（プロフィール → 受賞歴 → インターン・バイト経験 → メディア掲載）→ 作品一覧 → 研究一覧 を1本のスクロールで見せ、上の帯には「Youkin」の見出しと「目次」ボタンを出す（「目次」ボタンもほかのボタンと同じ形：2px の黒い線・角 6px・白地。目次を開いている間は浮いて影が出る。上の帯の下の線は 2px の黒。開いた目次は枠線で囲まず、上の帯の下から画面いっぱいに出す。`redesign/a-skins/unify-common.css` の「スマホの目次」。2026-11-06）（作品・研究の1件ずつのページは別のページのまま）。白案の標準は「全部スクロール版」（`SKIN.view = 'scroll'`。2026-11-06 に標準にした。以前の項目ごとのページは URL に `?view=pages` で確認できる）で、パソコンでも同じ1本のスクロールにし、草原と空は出さず、キャラクターを箱の上で歩かせる（ぼくのにっき：受賞歴の1件目（いちばん新しい受賞。2件目より下に置くと、頭が上の箱の文字に重なるため。2026-11-27 に「神ゲー創造主エボリューション」から変更）、カモ：インターンの「Unityメンター」。置き場所は `redesign/a-sidebar.html` の `PERCHES`）。DEPTH DIARY のロケットは、メディア掲載の1件目の箱の上を左右にずっと行ったり来たりする（箱の線の少し上（2ドット分）に浮いていて、等速で進み、端でその場で左右反転する。見出しの文字の右側だけを飛ぶ。動きは `redesign/shared/profile-flight.js`。2026-11-08 にユーザーの指示で追加）。箱の位置は元のまま動かさず、キャラクターは見出し（「受賞歴」など）の文字に当たらないよう、その右側だけを歩く。見出しの右に歩ける場所が残らないとき（スマホのインターン）は、箱の右端に立ったままにする。カモは立ち止まっている間も、走るときと同じ2枚で上下に揺れる（触れて止めたときだけ止まる）。キャラクターに触れる・押すと頭の上に出る作品へのボタンは、受賞歴の「作品：〜」ボタンと同じ形・同じ文言（「作品：ぼくのにっき」など）で、触れると同じように浮き上がる。画面の端でははみ出さないよう横にずらす（`redesign/shared/profile-guests.js`）。キャラクターのコマ送りは、パソコンでは透明度（opacity）で、スマホ・タブレット（`(hover: none), (pointer: coarse)`）では切り抜き（clip-path）で隠す（`redesign/shared/profile-character.css` の最後）。iPhone はタップの直後に透明だったものが見えるようになると、そのタップを「触れた」だけにするため、透明度で切り替えると「詳しく見る」などを何回か押さないと開かなかった（2026-11-06）。受賞歴・インターン・メディア掲載の見出しは、ページの見出し（プロフィール）と同じ大きさ。技術スタックの説明は重ねず、下へ伸びる（インターンの「詳しく見る」と同じ速さ・同じ動き（どちらも 0.4 秒）で開き、閉じるときも説明を見せたまま同じ速さで縮む。伸び縮みさせるのは説明の窓そのもので、窓の下の線は動いている間もずっと見せる。窓が細い線のように見える前に、開くときは最初に、閉じるときは最後に、うすくする）。説明の窓は、どの技術でも C# の説明と同じ高さ。作品・研究のページから一覧へ戻るときは、上から流さずに一度でその場所へ移る（同じページの中の移動だけ、なめらかに流す）。目次の作品・研究は1件ずつ並べず、「＞ 作品ページ」「＞ 研究ページ」の中に畳んでおき、押すと開く（作品・研究のページを見ているときは開いた状態にする）開くときも閉じるときも 0.24 秒でなめらかに伸び縮みし、目次をスクロールしてから閉じても急に戻らない。中身（`.page`）は幅 1120px までにして、サイドバーを除いた残りの幅の真ん中に置く（左に寄せると、幅 1545px を超える画面（MacBook Pro 16インチなど）で右側だけに白い隙間が空くため。`redesign/a-skins/store.css`。2026-12-22）。標準フォントは **Zen Maru Gothic** とし、作品一覧のカードは枠線で囲む。見た目の確認・改善提案・フォント比較はこの案を基準にする。left-digital は以前の比較案として残す。
- スキンは `redesign/a-skins/<名前>.css` と `<名前>.js`（`window.SKIN` の設定）で作り、`sh redesign/a-skins/build.sh` で `redesign/a-skin-<名前>.html` を書き出す。
  - store のセクション色は main の配色を参考に、About me＝赤・Works＝水色・Research＝黄緑。白地の文字には濃い同系色、選択背景には淡い同系色を使う。
  - `window.SKIN` で変えられるもの（形 `layout`・画面の言葉 `text`・アイコン色・メールの出し方）と、CSS から使える目印は、`redesign/a-sidebar.html` の先頭のコメントにまとめてある。
  - `build.sh` は行頭の `</head>` を目印に差し込むので、`a-sidebar.html` の閉じタグ `</head>` は1行に単独で書く。
  - `build.sh` の3つめの引数を `local` にすると、Google Fonts の代わりに `fonts/zen-maru-gothic.css` を読み込み、Google Fonts への preconnect も消す（今は white-fill＝公開用のトップページだけ）。
  - スキンの CSS が `@import` でたどる CSS（white-fill なら white-common → store → left、unify-common）は、`build.sh` が `<link rel="preload" as="style">` を並べて同時に取りに行かせる。`@import` だけだと前の CSS が届くまで次を取りに行けず、遅い回線で最初の表示が 1 秒ほど遅れていた。効き方（並び順）は `@import` のまま。
  - フォントの preload（`as="font"`）は試したが、最初の表示がかえって遅くなったので入れていない（2026-11-08）。
  - 使わなくなったスキンは `redesign/a-skins/archive/` に置く。

## 改修の分担（複数の Claude セッションで作業するとき）

- **機能**（構造・JS・内容の読み込み・動画・本番への反映）：`develop` から切った作業用のブランチ（worktree）で作業し、`develop` に PR を出す。`redesign/a-sidebar.html` と `redesign/shared/` はこちらだけが編集する。
- **デザイン**（色・フォント・余白・飾り）：`visual-skins` で `redesign/a-skins/` だけを編集する。構造や動きを変えたいときは機能側に頼む。
- デザイン側は `develop` を取り込んでから `build.sh` でスキンを作り直し、`develop` に PR を出す。

## 作業ルール

- **編集したら毎回、確認用リンクを渡す。**
  - リポジトリ直下でローカルサーバーを起動する（起動していなければ）：
    `python3 tools/serve.py`（ブラウザにファイルを覚えさせないので、直した内容がすぐ反映される。ポートを変えるときは `python3 tools/serve.py 8001`）
  - `curl` で応答を確認してから、返答の最後に確認用リンクを貼る。
    - 公開用のトップページ：http://127.0.0.1:8000/ （以前のサイトのページ：http://127.0.0.1:8000/content.html）
    - 最新版のベース：http://127.0.0.1:8000/redesign/a-skin-white-fill.html#about
    - A 案の共通構造：http://127.0.0.1:8000/redesign/a-sidebar.html（スキンは `redesign/a-skin-<名前>.html`）
    - デザイン側の worktree は別のポートで起動する（例：`../portfolio-skins` で 8001）。
  - 変更箇所がどこにあるか（どのアコーディオン・どの作品カードか）も一言添える。
- 既存の書き方に合わせる。
  - 受賞歴は新しいものを上に書く（`content.html` の並び順が、そのまま表示順になる）。
  - インターン・バイト経験は `experience-item internship-experience` の枠を追加する（役割 / 会社名 / 期間）。
  - 新しいデザインでは、インターンの見出しを「役割 / 会社名」として、会社名も役割と同じ大きさ・太さで出す（会社名を小さくしない）。スマホ（幅 600px 以下）では「/」を出さず、会社名を2行目に分ける。
  - Colorful Palette のインターン（新規IPクライアントエンジニア）は、仕事の中身（何を作っているか・工夫・学び）を書いてはいけない。書くのは担当（役割）と、会社の紹介・参加した時期・公式サイトへのリンクだけにする（2026-12-11 にユーザーが確認）。
  - 作品は `project-item` のカードとモーダルを追加し、経験欄から `#project-...` でリンクする。
  - 作品カードの短い説明（`project-description` の `<p>`。作品ページの上の一言にもなる）は、末尾に「。」を付けない（詳しい説明などの文章には付ける）。2行になりそうなときは、区切りのよいところに `<wbr>` を書くと、そこだけで折り返す（`redesign/shared/content.js` と `a-sidebar.html` の `phrasesHTML`）。区切りで折ると3行になるほど長い説明には `<wbr>` を入れない（カードは2行で切れるため。例：あなたはシロです。）（2026-11-27）。
- 文章は日本語。です・ます調で、やったこと → 工夫 → 学びの順に書く。
- 変更後は確認・必要なテストを行い、作業用のブランチに自動でコミットする（`develop` や `main` に直接コミットしない）。ユーザーが「コミットしないで」などと指定した場合は、その指示を優先する。
- コミットメッセージは `feat: 作品動画を音声切り替えだけの表示に変更`、`fix: 音アイコンがカーソルを外しても残る問題を修正`、`docs: 自動コミットの運用ルールを追記` のように、変更の種類を表す接頭辞と、内容が分かる日本語で書く。
- 作業用のブランチの push と、`develop` への PR 作成は、作業が終わったら行ってよい。`main` への push・マージは公開になるので、ユーザーに確かめてから行う。
- **大事なことは、頼まれなくても自動でこの AGENTS.md にメモする。** 次の作業者（別の Claude セッションを含む）が会話を読まなくても分かるようにするため。
  - メモするもの：ユーザーが決めたデザインや仕様（例：影の色、ボタンの形）、やめたこと・やらないと決めたこと、ファイルの置き場所や仕組みの変更、公開の手順、保留中のこと。
  - 仕組みや決まりは、関係する節（構成・ブランチ・改修の方針・作業ルール）に書き足す。保留中のことは下の「保留中のこと」に書き、片付いたら消す。
  - メモを書き足したら、ほかの変更と同じように確認してコミットする（コミットメッセージは `docs:` で始める）。

## 保留中のこと

- **Sausage Smash の全編動画が重い。** 毎秒約2MB・全体で18.6MB あり（ほかの作品の4〜10倍）、遅い回線（1.6Mbps）では再生が始まらない。画質を少し下げて半分くらいにする案。「じいや！巨大ロボで紅茶を注ぎなさい！」（21MB）も大きめ。動画は別リポジトリ `Youkin06/portfolio-media` にあり、直すとそちらへの push が要る。ユーザーの指示で一旦保留（2026-11-06）。
- **スマホのプロフィールの数字タイルの並べ方。** 今は2つずつで、最後の「研究」が1つだけ残る。案 A（3つずつ）・B（最後だけ横いっぱい）・C（上に2つ、下に3つ。おすすめ）を見せて、返事待ち（2026-11-06）。標準をすっきり版（数字タイルなし）にしたので、「数字で見る」版を使うときだけの話になった。
- **GitHub のアイコンだけ外のサイト（flaticon）から読み込んでいる。** `content.html` の SNS のリンク。サイトの中に置けば外のサイトの調子に左右されない。未対応。
- **作品一覧の6秒ループのうち `Images/clips/YkrrAr-tfY4.mp4`（Sausage Smash）だけ 622KB と重い**（ほかは 40〜220KB。12本の合計 1.35MB の半分）。床の模様が細かく、カメラも動くため。すでに crf 30 で、330kbps にすると 247KB になるが床の模様がぼやける。画質を下げてよいか、ユーザーの返事待ち（2026-11-08）。
