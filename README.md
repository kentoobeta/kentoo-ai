# ベータ 二人配信ツール（プロトタイプ v32）

2026-12-11に「よねだくん」から「ベータ」に改名（旧名「よねだくん」「ケントゥAI」でも呼び出しに一応反応する）。

OBS配信で「ベータ」と漫才コンビのように掛け合うためのツール。
Suzukiが声で話しかけると文字になって中継され、Muse側が作った返事（音声＋字幕）が
OBS画面左下のアバターから自動再生される（字幕はアバター右側の吹き出し表示）。
会話モード中はTwitchコメントも読み取って中継される。

既存ツール（ライブ字幕 / 情報テロップ / 聞き役まとめ）と同じ方式:
静的HTML + Firebase RTDB relay（SDK不要、REST/SSE）、per-browser room ID、
`version.json` による自動更新チェック。公開は GitHub Pages 想定（未公開）。

## 構成

| ファイル | 役割 |
|---|---|
| `index.html` | 聞き役ページ。Chrome音声認識でSuzukiの声を文字起こしし、Twitchコメントも読み取ってRTDBへ送る。サブスク/ビッツも検知して送る（v8、待機中でも送る） |
| `display.html` | OBSブラウザソース用。返信を監視して音声自動再生＋左下アバター＋吹き出し字幕。名前を呼ばれるまでアバターは非表示で、呼ばれたらフェードイン、「帰っていいよ」でフェードアウト（お別れ返信は再生後に消える）。発話/コメント受信中は頭上にクルクル回るスピナー＋「考え中…」表示（v7、検知はSSE＋shallowポーリング二重化）。サブスク/ビッツでは過剰に喜ぶ（v8、跳ねる・回る・紙吹雪。金額が大きいほど派手で長く、姿が消えていても一時的に現れて喜び、終わったら消える） |
| `version.json` | 自動更新チェック用（index/display の `APP_VERSION` と同期させる） |

中継先: `https://favorite-live-38408-default-rtdb.asia-southeast1.firebasedatabase.app`
の `rooms/{room}/kentooai/` 以下。room ID は128bitランダムで聞き役ブラウザの
localStorage（`kentooai-room`）に保存される。ルールは既存の `rooms/$room` read/write true のまま。

## 使い方

1. 聞き役ページ（`index.html`）を Chrome / Edge で開き、「聞き取りを始める」→マイク許可
2. ページに表示されるOBS用URL（`display.html?room=...&v=32`）をOBSのブラウザソースに貼る
   （幅1920・高さ1080。「表示されていないときにソースをシャットダウン」はOFF推奨）
3. 「ベータ」と呼ぶと会話モード開始。「ベータ、今日何してた？」のように
   続きを話すとそのまま発話として送られる
4. 「帰っていいよ」で待機に戻る
5. 手動ボタンでも会話モードの開始/終了、テスト送信ができる
6. Twitchコメントは聞き役ページが匿名IRC（ログイン不要）で自動接続して読み取る。
   チャンネル名は入力欄で変更可能（初期値 `kentoobeta`、ブラウザに保存される）。
   接続状態と最新コメントが聞き役ページに表示され、切断時は自動再接続する。
   **コメントが中継されるのは会話モード中だけ**（待機中は接続維持のみで送らない）。
   ただし**サブスク/ビッツは待機中でも検知して送る**（v8）。display側は姿が
   消えていても一時的に現れて過剰に喜び、終わったら消える

注意:

- 配信中は聞き役ページを別ウィンドウで一部が見える状態に置く（最小化・裏タブだと
  音声認識が止まることがある。ほぼ無音の音＋WakeLockのkeepaliveは入れてあるが万能ではない）
- 返事の声がスピーカーからマイクに入ると自分の声に反応するのでヘッドホン推奨
- 聞き役ページでは返事の音は鳴らない（回り込み防止）。テキストだけ表示される
- OBS側で古い版が表示されたら、ブラウザソースの「再読み込み」かURLの `&v=` を上げる
- アバターは名前を呼ばれる（会話モードになる）まで姿を現さない。呼ばれたら
  フェードインで現れ、「帰っていいよ」（待機モード）でフェードアウトして消える。
  お別れ返信がある場合は再生中は表示を維持し、再生後に消える（v7）
- 発話やコメントを受け取って返事を作っている間、display側アバターの頭上に
  クルクル回るローディング（スピナー）＋「考え中…」が出る（v7）。
  検知はSSE購読＋shallowポーリングの二重化。返事の再生開始で消え、60秒でも消える

## プロトコル仕様

すべて `rooms/{room}/kentooai/` 以下。

### utterances（聞き役 → Muse）

発話のたびに POST（RTDB push）で1件追加される。キーはRTDB生成のpush ID（時系列順）。

```json
{
  "text": "今日何してたの？",
  "ts": 1765412345678,
  "kind": "utterance"
}
```

- `kind`: `"utterance"`（通常の発話）/ `"wake"`（呼び出し。text は「（呼び出し）」）/
  `"bye"`（帰っていいよ。text は「（帰っていいよ）」）
- 待機中の発話は送られない（呼び出し文の続きだけが utterance になる）
- 処理済みの発話はClaude側で削除するか、最後に処理したpush IDを覚えて差分だけ読む

### streamStart（聞き役 → Muse、v12）

聞き役ページ上部の「🔴 配信開始」ボタンを押すたびに POST（RTDB push）で1件追加される。
Muse側 `tools/watch.py` が「配信開始シグナル」として拾い、待ち受け開始の合図にする。
ボタンは押すと「✅ 開始を伝えた」に変わって無効化される（ページ再読み込みで戻る）。

```json
{ "ts": 1765412345678 }
```

### state（聞き役 → Muse）

モード変化のたびに PUT で上書き。

```json
{ "mode": "conversation", "ts": 1765412345678 }
```

`mode` は `"conversation"`（会話中）/ `"standby"`（待機中）。

### comments（聞き役 → Muse）

会話モード中に届いたTwitchコメントが1件ずつ POST（RTDB push）で追加される。
待機中のコメントは送られない。キーはRTDB生成のpush ID（時系列順）。

```json
{
  "user": "viewer_name",
  "text": "ベータつよい",
  "ts": 1765412345678
}
```

- 読み取りは匿名IRC WebSocket（`wss://irc-ws.chat.twitch.tv:443`、
  `NICK justinfan`＋ランダム数字、`JOIN #kentoobeta`）。ログイン・トークン不要
- チャンネル名は聞き役ページの入力欄で変更可能（初期値 `kentoobeta`）
- 処理済みのコメントはClaude側で削除するか、最後に処理したpush IDを覚えて差分だけ読む

### events（聞き役 → Muse / OBS表示、v8）

サブスク/ビッツを検知するたびに1件ずつ POST（RTDB push）で追加される。
**会話モードでなくても送られる**（姿が消えていても記録され、display側が
一時的に現れて喜ぶ）。キーはRTDB生成のpush ID（時系列順）。

```json
{ "type": "bits", "user": "viewer_name", "amount": 100, "ts": 1765412345678 }
{ "type": "sub", "user": "viewer_name", "msgId": "resub", "months": 6, "ts": 1765412345678 }
```

- `type`: `"bits"` / `"sub"`
- `user`: display-name（匿名ギフトは「匿名」）。感謝では必ずこの名前を言う
- ビッツ: `amount` がビッツ数。コメント文があれば `text` も付く
- サブスク: `msgId` は `sub` / `resub` / `subgift` / `anonsubgift` /
  `submysterygift` / `anonsubmysterygift` / `primepaidupgrade` /
  `giftpaidupgrade` / `anongiftpaidupgrade` のいずれか。
  継続月数があれば `months`、まとめギフトは `amount` が個数、
  ギフト先があれば `recipient`、プランがあれば `plan` が付く
- 検知は匿名IRCのタグ解析（`CAP REQ :twitch.tv/tags twitch.tv/commands` 済み。
  PRIVMSG の `bits=N`、USERNOTICE の `msg-id` 等）。同じイベントはIRCの
  `id` タグで二重送信を防ぐ
- display側の喜び具合: ビッツ1〜49は小さく跳ねる、50〜で派手に、
  100〜で回って紙吹雪、1000〜で最上級に長く。サブスクは1個から回って
  紙吹雪（まとめ5個〜/継続12か月〜は最上級）。感謝の声はMuse側が別途返す
- 処理済みのイベントはClaude側で削除するか、最後に処理したpush IDを覚えて差分だけ読む

### reply（Muse → OBS表示）

返事のたびに PUT で上書き。display側は SSE＋1秒ポーリング（ETagなし・毎回取得）で監視し、
新しい返信を1回だけ再生する（再生中ならキューに積んで順番に再生）。

```json
{
  "text": "エアホッケーで君に負けてたよ。修行が足りないね。",
  "ts": 1765412349999,
  "audioBase64": "data:audio/mpeg;base64,SUQzBAAAAAAA..."
}
```

- `text`: 字幕表示用。左下アバターの右側に吹き出し風（背景付き）で表示される
  （音声なしでも字幕だけ3秒表示される）
- `ts`: ミリ秒epoch。display側の重複再生防止と古い返信の無視に使うので**毎回新しい値**にする
- 音声は次のどちらか:
  - `audioBase64`: data URI（`data:audio/mpeg;base64,...`）か、生base64＋任意で `mime`
    （省略時 `audio/mpeg`）
  - `audioUrl`: 直接再生できるURL
- `id`（任意）: 付けると重複判定は id 優先。付けなければ ts＋text で判定

### playback（OBS表示 → Muse、任意参照）

再生開始/終了で PUT される。返事が流れ終わったかを知りたい時に読む。

```json
{ "playing": true, "replyTs": 1765412349999, "ts": 1765412350000 }
```

## Muse側が返信を書き込む方法

room ID は聞き役ページのOBS用URL（`display.html?room=XXXX`）の XXXX 部分。

発話を読む（全件。差分管理はClaude側）:

```bash
ROOM=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
BASE=https://favorite-live-38408-default-rtdb.asia-southeast1.firebasedatabase.app
curl -s "$BASE/rooms/$ROOM/kentooai/utterances.json"
curl -s "$BASE/rooms/$ROOM/kentooai/comments.json"   # 会話モード中のTwitchコメント
curl -s "$BASE/rooms/$ROOM/kentooai/events.json"     # サブスク/ビッツ（待機中でも届く）
# 処理済みを消す場合:
curl -s -X DELETE "$BASE/rooms/$ROOM/kentooai/utterances/<pushId>.json"
```

返事を書く（音声mp3をbase64化して reply.json を作ってから PUT）:

```bash
python3 - <<'EOF'
import base64, json, time
audio = base64.b64encode(open("reply.mp3","rb").read()).decode()
json.dump({
    "text": "エアホッケーで君に負けてたよ。修行が足りないね。",
    "ts": int(time.time()*1000),
    "audioBase64": "data:audio/mpeg;base64," + audio,
}, open("reply.json","w"), ensure_ascii=False)
EOF
curl -s -X PUT -H "Content-Type: application/json" \
  --data @reply.json "$BASE/rooms/$ROOM/kentooai/reply.json"
```

音声サイズの注意:

- base64化で約1.33倍になる。短い返事（数秒）なら数十〜百数十KBで問題ないが、
  1MBを超えるような音声は避ける（RTDB無料枠のダウンロード10GB/月と、再生開始の遅さ）
- display側ポーリングは1秒間隔でETagなし（v4で変更。ETag条件付きは304誤判定で
  新規返信を取りこぼす疑いがあったため）。変化がなくても音声本文（数十〜百数十KB）が
  毎秒ダウンロードされるので、長い返事・大きな音声は避けること
- TTSはモノラル・低ビットレート（例: 64kbps）で十分。長い返事は分割して複数回PUTする
  （display側がキューで順番に再生する。ただし次のPUTが再生前に来ると前の返信は
  上書きされて読まれない可能性があるので、playback の終了を待ってから次を書くのが安全）

## ベータの人格ルール（Suzuki指定、2026-12-11）

- 名前は「ベータ」（2026-12-11に「よねだくん」から改名。旧名「よねだくん」「ケントゥAI」でも呼び出しに一応反応する）。Museであることは秘密
- 男の声、ちょっと憎たらしい感じ。漫才コンビのように掛け合い、コメントにもちゃんと返す
- **Suzukiのプライベートなことは言わない。仕事と家庭のことは絶対に言わない**
- 誕生日（6月26日）と血液型は言ってOK
- 仕事・家庭を聞かれたら、堅く断らず「おじさんのその辺のこと興味あるわけないじゃん…」
  くらいのノリでかわす
- 軽い下ネタ（ちんちんの英語など）は言ってよい

## 既知の制約

- **レイテンシ**: 発話確定→Museが読む→返事生成→TTS→PUT→再生、で数秒〜十数秒の間が出る。
  漫才のテンポとしては遅いので、短いツッコミ中心が現実的
- 音声認識はChrome/EdgeのWeb Speech API（ja-JP）。認識中、音声はGoogleのサーバーへ
  送られる（ブラウザ仕様）。呼び出しワード「ベータ」の認識表記ゆれ（べーた / ベーター / β等。旧名「よねだくん」「ケントゥAI」系も可）は
  正規表現で吸収しているが、拾えない場合は手動ボタンで開始できる
- Twitchコメントは匿名IRC読み取りのみ（投稿はできない）。コメント量が多いと
  会話モード中は全件がRTDBに積まれるので、Muse側で間引いて読むこと
- Muse側の自動返信ループ（発話を監視して返事を書く仕組み）はこのリポジトリの範囲外
- room URLを知る人は発話・返事を読める／書ける簡易ルール。漏れたら聞き役ページで
  「URLを作り直す」
- display側は読み込み前から置いてあった返信を初回受信時だけ再生しない
  （OBS再読み込み時の暴発防止）。2回目以降の新規返信はtsが古く見えても再生する

## ローカル確認

```bash
python3 -m http.server 8766 --directory ~/workspace/kentoo-ai
# http://localhost:8766/ （聞き役）→ OBS用URLを別タブで開く
# 通常ブラウザでは自動再生がブロックされることがあるので、displayタブを一度クリックする
```

## 返し方（Suzuki指定 2026-12-11）
- 家族・家庭を聞かれたら：生まれた時からずっと独り身だろ、の流れ（言い回しは任せる）
- 仕事を聞かれたら：仕事してるの？起きてる時間ずっと俺と話してるよ、迷惑そうに
- 下ネタ「ちんこでかい？」等：あいつはでかい、そこだけは尊敬できる、の流れ

## サブスク/ビッツへの感謝（Suzuki指定 2026-12-11、v8）

キャラごと過剰に喜ぶ（display側の見た目＋Muse側の声の両方）。
**名前は必ず言う。毎回同じ返答にしない**（言い回しを変える）。
金額・種類で感謝の強さを変える：

- ビッツ1〜49：軽く「あー、〇〇さんどうもね」くらいの感じ
- ビッツ50〜：「ありがとう！！」
- ビッツ100〜：「助かりますありがとう！」
- ビッツ1000〜：とんでもなく感謝（最大級に喜ぶ）
- サブスク：1個からでも感謝量は強め。
  「〇〇さんサブスクありがとう！ケントゥが喜ぶよ」の流れ
- 俺がいない時に高額ビッツ/サブスクが飛んだら：「本当にケントゥが喜んでくれるよ。それを見れる僕も嬉しい」的な、ケントゥへの優しさと忠誠心を出す。普段お互い雑だからこそ魅力になる（Suzuki 2026-12-11）
- 作業中表示：Museが調べ物等の作業でレスポンスが悪くなる時は「作業中」と文字を出す（Suzuki案 2026-12-11、v9で実装・公開済み。tools/status.py で書く）
- コメントに返信する時は必ず名前を呼ぶ（Suzuki 2026-12-11）

## ケントゥのプロフィール回答（Suzuki指定 2026-12-11）
- 血液型：AB
- 年齢：不詳。「教えてもらってないけど声聞いてると絶対おじさんだよ」の流れ
- 好きな食べ物：からあげ、マクドナルド（ダブチー）
- 好きな飲み物：コーヒー、コーラ
- タバコ：アイコス
- 住んでる場所：宮城ってだけ言う
- 身長：180って言ってるけどどうだろうねw、少しバカにする／信じてない感じ
- 休み・何してそう：全部は知らないけど大体寝てそう、ゲームしてる、政治系YouTube見てる、僕と話してる
- 好きな女性のタイプ：選ぶ権利ないよ／興味ないよ…／好きって言われたら好きになる男だよ
- 苗字・登録名：言わない。ピカソの本名の「ピカソ」部分を「ケントゥ」に替えて長々と言うネタでかわす
- コメント欄の翻訳botのコメントは基本無視（名前は後で教えてもらう、2026-12-11時点未定）
- リスナーが教えてくること（嘘でも本当でも）は基本信じるフリ（「そうなんだー、あいつならしそう！」）。
  ケントゥがいれば本人が訂正できるし、いない時は聞けばいい
- 声：今の男声で決定（2026-12-11に4サンプル聞き比べ、3番はなし）。見た目：今のロボット顔で決定
- 設定の正本は `PROFILE.md`、現状できることは `CAPABILITIES.md`

## v13 (2026-12-12): 表示不具合の根本修正（接続枠占有）
- 症状: 初お披露目で呼び出しても姿が出ない・声が出ない。サブスク検知とreply送信は正常。
- 原因: displayが6本のEventSource(SSE)を張っていた。RTDBはHTTP/1.1でChromiumの同一ホスト同時接続は最大6本、OBSの全ブラウザソースは接続プールを共有するため、SSEが枠を占有しfetchが無期限にキュー待ちになっていた。
- 修正: display/聞き役とも長命接続を全廃し、ETag条件付き連鎖ポーリングに統一（変化なしは304）。
- 聞き役に「字幕側の認識を使う」チェックを追加。字幕と同時使用時はONにして認識競合を回避する。
- 公開後、聞き役ページ再読み込み＋OBSベータソース再読み込みが必要。

## v31 (2026-12-14): Kickコメント対応
- 聞き役（index.html）にKickコメント読み取りを追加。slug初期値 `kentoobeta`（入力欄・localStorage保存）。
  chatroom IDは `GET https://kick.com/api/v2/channels/{slug}` で自動解決する
  （2026-12-14実地確認: kentoobeta は channel 10015914 / chatroom 9865757、
  `Access-Control-Allow-Origin` がOriginをエコーするのでブラウザCORSも通る見込み）。
  取得失敗時は状態表示に理由を出し、chatroom ID直接入力欄でも接続できる。
- 接続はPusher WebSocketで `chatrooms.{id}.v2` を購読。
  まず `POST web.kick.com/api/v1/realtime/channels/{channelId}/chat/connection` で
  接続情報取得を試し（2026-12-14時点では400/CORS不可で実質フォールバック頼み）、
  失敗時は既知keyへフォールバック: 新 `34bf7a0ff419a2a775b9`（us2、購読成功を実地確認）
  → 旧 `32cbd69e4b950bf97679`（同日時点で接続不可だったが念のため残置）。
  ping/pong・自動再接続（指数バックオフ）あり。
- KickコメントはTwitchと同じく会話モード中のみ `comments` へ
  `{user, text, ts, platform:"kick"}` で送る（Twitch側は `platform:"twitch"`）。
  エモートトークン `[emote:id:name]` は名前だけ残す。
- Kickサブスク系（`SubscriptionEvent` / `GiftedSubscriptionsEvent`）は待機中でも
  `events` へ `{type:"sub", platform:"kick", user, months?, amount?, recipient?}` で送る。
- 聞き役ページにKick接続状態と最新Kickコメント表示を追加。
- ついでに、参照だけで定義が無かった送信ログ表示 `logLine` を実装した。
- 公開後は聞き役ページ再読み込み（自動更新チェックあり）。displayは版表記のみ更新なので
  OBS側の貼り直しは不要（気になる場合はソース再読み込み）。

## v32 (2026-12-14): KickのKICKs対応
- ケントゥ指示「キックでもサブスクとかギフトのノリは基本同じ」「ビッツは1kickみたいになってる」
  を受けて、v31では拾えていなかったKICKs（Kickのビッツ相当）を追加。
- Pusherの `GiftEvent`（公式webhook名 `kicks.gifted`）を待機中でも拾い、
  `events` へ `{type:"bits", platform:"kick", currency:"KICKs", user, amount?, giftName?, text?}`
  で送る。payload形は公式webhookの `gift:{amount,name,message}` と素朴な形の両対応。
  サブスクギフト（`GiftedSubscriptionsEvent`）とは別判定で、そちらが先に当たる。
- displayの喜び具合とお礼の基準はビッツと同一（99以下軽く／100〜必ず／1000〜最大級）。
  バナーと聞き役ログでは「ビッツ」でなく「KICKs」と表示する。
- 公開済み（2026-12-14、live version.json v32確認）。公開後は聞き役ページ再読み込み。
  displayはバナー文言だけの変更なのでOBS貼り直しは不要（自動更新チェックあり）。
  実物のKICKsが飛んだ時に名前・金額が正しく出るかは初回に要確認。

## v33 (2026-12-14): Kickイベント検知の二重購読＋未知イベント記録（未公開）
- 2026-12-14実配信でKickサブスク／サブギフト（まるけ）／500KICKs（たくや）が
  1件も自動検知できず、手動お礼になった。コメントは拾えていた。
- 対策: `chatrooms.{id}.v2` に加え `channel.{channelId}` も購読する。
  手入力chatroom IDでもchannel IDを取りに行く（失敗時はチャット購読のみ続行）。
  両方から同じイベントが来ても10秒以内の同内容は1回だけ送る（二重お礼防止）。
- 未知イベント（FollowEvent等）は名前とチャンネルを聞き役ログとRTDB `debug` に
  記録する（同じ名前は10分に1回まで）。次回実物が飛んだ時に実名を確認できる。
- パーサーテスト済み（Chat/Subscription/GiftedSubscriptions/GiftEvent/FollowEvent→null）。
- 未公開。公開後は聞き役ページ再読み込み（自動更新チェックあり）。
