# API

## ATDN

http://api.atnd.org/

```
$ curl http://api.atnd.org/events/?keyword_or=google,cloud&format=json&count=1
```

```json
{
    "results_returned": 1,
    "results_start": 1,
    "events": [
        {
            "event": {
                "event_id": 60918,
                "title": "アニメ語りたいin梅田　1/25（日）",
                "catch": "梅田1/25(日)",
                "description": "<p>はじめに<br />\n登録の手順</p>\n<p>1.Google、Yahoo!、mixiなどのIDを利用しログインします。<br />\n2.名前を登録します。<br />\n3.設定にてメールアドレスを登録します。(メッセのやりとりがあると通知されます）</p>\n<p>内容はこちら。 <br />\nお酒を飲みますので未成年の参加はダメよー、ダメダメ。</p>\n<p>【日時（予定）】1/25（日）19:00スタート（2時間） <br />\n【場所（予定）】個室空間　楽宴の贈りもの　梅田店<br />\n【会費（予定）】男性3500円<br />\n　　　　　　　　女性2500円<br />\n【人数】20名<br />\n【募集期限】1/18（日）</p>\n<p>参加してくださる人は</p>\n<p>【名前】 <br />\n【性別】 <br />\n【成人ですか？】 <br />\n【好きな作品】 <br />\n【好きなキャラ】 <br />\n【何か一言】</p>\n<p>こちらをメッセにて送ってください。<br />\n名札を作成させていただきます。</p>\n<p>あと皆さん良い大人だと思いますので必要ないかもしれませんが <br />\n一応注意事項です。</p>\n<p>【注意事項】 <br />\n・未成年の参加はダメよー、ダメダメ。<br />\n・他人に迷惑をかける行為、悪質な行為は帰っていただきます。その際に返金はいたしません。 <br />\n・お酒に自信ニキでも節度ある行動お願いします。 一応終電の確認もオナシャス！！<br />\n・アドレスの登録はよく確認するアドレスでお願いします。一定期間、連絡が取れなかった場合はキャンセルとさせていただく場合がございます。<br />\n・開催の1週間程前にメッセを送らせていただきます。その後参加者リストの作成に取り掛かります。それまでは仮参加となりますのでご注意ください。</p>\n<p>何か質問等ございましたら、メッセか<br />\ntaconyan39@gmail.com</p>\n<p>までお願いします。</p>\n<p>それでは当日楽しみましょう！</p>",
                "event_url": "http://atnd.org/events/60918",
                "started_at": "2020-01-25T19:00:00.000+09:00",
                "ended_at": null,
                "url": null,
                "limit": 20,
                "address": "大阪府大阪市北区小松原町5-8　トリオビル４F、5Ｆ",
                "place": "梅田個室空間　楽宴の贈りもの　梅田店",
                "lat": "34.7033395",
                "lon": "135.5014871",
                "owner_id": 193806,
                "owner_nickname": "たこにゃん",
                "owner_twitter_id": "taconyan39",
                "accepted": 6,
                "waiting": 0,
                "updated_at": "2015-03-12T12:27:46.000+09:00"
            }
        }
    ]
}
```

## Connpass

https://connpass.com/about/api/


```
$ curl https://connpass.com/api/v1/event/?keyword=python&count=1
```

```json
{
    "results_returned": 1,
    "events": [
        {
            "event_url": "https://hfs.connpass.com/event/65307/",
            "event_type": "participation",
            "owner_nickname": "medellinjp",
            "series": {
                "url": "https://hfs.connpass.com/",
                "id": 1717,
                "title": "Hacker’s Free Space"
            },
            "updated_at": "2017-08-25T22:01:28+09:00",
            "lat": "35.682820300000",
            "started_at": "2017-09-05T18:00:00+09:00",
            "hash_tag": "プログラミング勉強会 #eLV勉強会",
            "title": "プログラミング勉強部屋　9月5日（ほぼ毎週開催）",
            "event_id": 65307,
            "lon": "139.739030000000",
            "waiting": 0,
            "limit": 15,
            "owner_id": 14295,
            "owner_display_name": "冨元 雅仁",
            "description": "<h2>プログラミングを学びたいITエンジニア（＆目指す人）向けの、無料で利用可能なもくもく会形式の自習の場です！！</h2>\n<h2>しかも、メンター（先生）が、あなたの質問や相談に応えてくれます！</h2>\n<p>キャッチアップしたい技術があり勉強したくても、ついつい自宅に帰ると仕事の疲れてダラ～っとしちゃいませんか？　</p>\n<p>安心してください。みんなそうです！！（笑</p>\n<p>そんな方へ朗報！　この自習の場に申込みさえ「ポチッ」っとすれば、もう大丈夫！！　勉強するしかありません！</p>\n<p>さあ、あなたも同じ学習テーマをもった仲間をつくり、その道のエキスパートにアドバイスを受け自己実現を果たしましょう！！</p>\n<ul>\n<li>プログラミング学習を始めたい！</li>\n<li>お金とスケジュール確保の問題でトレーニングコース受講を断念した!</li>\n<li>自分でどうしても解決できない問題を抱えている！</li>\n</ul>\n<p>というような方が、ご自身でテキストやノートPC等を持ち込んで自習する場です。下記のメンターが皆さんのフォローを行います。わからないことはどんどん聞きましょう！</p>\n<p>また初回参加者特典として「さくらのクラウド2万円分の無料クーポン」を、自宅でも継続して学習できるようプレゼントさせていただきます。</p>\n<p>※利用は全て無料ですがメンターからの告知をさせていただく場合があります。</p>\n<h2>■対象言語</h2>\n<p>JAVA、Python、ruby、JavaScript、Scheme、Lisp、PL/SQL、C/C++、PHP、Swift、Fortran、VBA、.NET(VB、c#)</p>\n<h3>注意!!）毎回メンターが変わります！！得意言語などメンターにより違いますので下記リンク（メンター紹介）からご確認願います。</h3>\n<h2>■メンターご紹介</h2>\n<p><a href=\"http://www.elv.tokyo/Mentor1\" rel=\"nofollow\">このリンク</a> からご参照ください！</p>\n<h2>■他の開催日</h2>\n<p><a href=\"http://hfs.connpass.com/\" rel=\"nofollow\">このリンク</a> からご確認ください！</p>\n<h2>■Timeスケジュール</h2>\n<table>\n<thead>\n<tr>\n<th align=\"left\">Time</th>\n<th align=\"left\">内容</th>\n<th>備考</th>\n</tr>\n</thead>\n<tbody>\n<tr>\n<td align=\"left\">18:00</td>\n<td align=\"left\">勉強部屋OPEN！</td>\n<td></td>\n</tr>\n<tr>\n<td align=\"left\">18:00~19:30</td>\n<td align=\"left\">自習タイム</td>\n<td>途中入場OK！</td>\n</tr>\n<tr>\n<td align=\"left\">途中どこかで</td>\n<td align=\"left\">ネットワーキングTime</td>\n<td>お茶でも飲みながら1分ほどの自己紹介をいただければ！</td>\n</tr>\n<tr>\n<td align=\"left\">20:00~21:30</td>\n<td align=\"left\">自習タイム</td>\n<td>途中退場OK！</td>\n</tr>\n</tbody>\n</table>\n<p>※途中参加、入場可能です！\n※メンターは19:00予定で入場します。</p>\n<h2>■参加資格</h2>\n<ul>\n<li>無断欠席しない人</li>\n<li>ITエンジニアまたはITエンジニアを目指す人</li>\n<li>事前アンケートに協力いただける人（所要時間約2分）</li>\n<li>初回参加者の方は名刺をご持参ください</li>\n</ul>\n<h2>■学習環境</h2>\n<p>Wi-Fi・Cloudの実行環境をお1人様1インスタンスご用意いたします。\nPCやテキストは持参ください。</p>\n<h2>■ご注意</h2>\n<p>メンターは現役エンジニアですので、仕事の都合等で参加できない可能性があることをご了承願います。その際は参加者同士でフォロー出来ればと思っております。\nまた、当企画は料金や参加規程など予告なく変更する可能性があります。</p>\n<h2>■開催中の各種勉強部屋（2016/06/21現在）</h2>\n<ul>\n<li>プログラミング勉強部屋　　　　　毎月第1・2・3・4火曜日（予定）</li>\n<li>Infrastructure as Code勉強部屋　毎月第2・4火曜日（予定）</li>\n<li>ITコンサルティング勉強部屋　　　不定期</li>\n</ul>\n<p><br>\n<br></p>\n<h2>■ITエンジニアコミュニティeLVとは？</h2>\n<p><img src=\"http://image.smart-frame.jp/clients/elv.tokyo/images/cache/732x180_1a4d8ec6a20f31b8653788071b3c1151.png\" alt=\"ロゴ画像\"></p>\n<p>eLVはスキルアップに資する誰でも参加可能なコミュニティです。</p>\n<p>※他のイベントはこちらからチェック下さい。<br>\n<a href=\"https://elv.connpass.com/\" rel=\"nofollow\">https://elv.connpass.com/</a></p>\n<p>※Co-Creation BAR（ICT関係者の集うBAR）のイベントはこちらからチェック下さい。<br>\n<a href=\"https://elv-ccb.connpass.com/\" rel=\"nofollow\">https://elv-ccb.connpass.com/</a></p>",
            "address": "102-0093　　東京都千代田区平河町1-4-3  (平河町伏見ビル 2F)",
            "catch": "毎週開催！いまなら初回参加者に「さくらのクラウドクーポン券（2万円分）」をプレゼント中♪",
            "accepted": 8,
            "ended_at": "2017-09-05T22:00:00+09:00",
            "place": "Co-CreationLABO"
        }
    ],
    "results_start": 1,
    "results_available": 2244
}
```

## Doorkeeper

https://www.doorkeeperhq.com/developer/api

```
$ curl https://api.doorkeeper.jp/events
```

```json
[
    {
        "event": {
            "title": "9/15(金)リニューアル☆からだスッキリ体操【大阪梅田】",
            "id": 62504,
            "starts_at": "2017-09-15T10:15:00.000Z",
            "ends_at": "2017-09-15T11:00:00.000Z",
            "venue_name": "リアルSNSクリエイティブラボBlue+(ブルータス)",
            "address": "大阪府大阪市北区芝田2-9-17　マエダビル4F",
            "lat": "34.70775",
            "long": "135.49637830000006",
            "ticket_limit": null,
            "published_at": "2017-08-25T12:04:59.816Z",
            "updated_at": "2017-08-25T12:04:59.818Z",
            "group": 9231,
            "banner": "https://dzpp79ucibp5a.cloudfront.net/events_banners/62504_normal_1498962153_62306_normal_1498268557_60599_normal_1494584817_%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E4%BD%93%E6%93%8D%EF%BC%91.jpg",
            "description": "<h1>肩こり・腰痛バイバイ(^.^)/~~~</h1>\n\n<h2>毎月第4金曜★からだスッキリ体操</h2>\n\n<p>※今回は開催日が異なりますのでご注意下さい。</p>\n\n<p>リニューアルしたからだスッキリ体操で<br>\nあなたもスッキリしませんか？</p>\n\n<p><strong>【あなたに合ったストレッチ】</strong>　<strong>【あなたに合ったアクティビティ】</strong><br>\nをすることで以前よりもさらにからだをスッキリさせましょう。</p>\n\n<p>イベントスタイルは変わりません。ただ、変わったのはいろいろな器具を使うことです。<br>\n器具を使うことにより、一人ひとりに合ったアクティビィティをすることが実現します。</p>\n\n<p>毎日頑張る自分のからだへ、月1回のご褒美を♪<br>\n普段着で参加できる、気軽なエクササイズです＾＾</p>\n\n<p>デスクワークで肩と腰が凝り固まっている、そこのあなた！<br>\n仕事帰りにからだをスッキリさせませんか？</p>\n\n<h2>[日時]</h2>\n\n<p>毎月第4金曜日 19時15分～20時00分(約45分)<br>\n※今回は開催日が異なりますのでご注意下さい。<br>\n※受付は19時～<br>\n※終了後、気になる部分は個別にご相談ください♪</p>\n\n<h2>[参加費]</h2>\n\n<p>一般 1,500円<br>\nBlue+（ブルータス）メンバー 1,000円<br>\n☆初参加の方は誰でも500円☆</p>\n\n<h2>[場所]</h2>\n\n<p>リアルSNSクリエイティブラボ　Blue+（ブルータス）<br>\n大阪市北区芝田2-9-17 マエダビル4F<br>\n※受付は4Fで行います。</p>\n\n<h2>[定員]</h2>\n\n<p>15名</p>\n\n<h1>◆おすすめポイント①　　　～オーダーメイド式～</h1>\n\n<p>「からだスッキリ体操」では、参加者ひとりひとりに耳を傾け、事前にからだの状態をヒアリングします。<br>\n数あるレパートリーの中から、最も効果的なエクササイズをピックアップするので、効果を実感できます！</p>\n\n<h1>◆おすすめポイント②　　　～女性インストラクターによる指導～</h1>\n\n<p>全国各地のフィットネスクラブで活躍する楮原一美氏が講師を担当します。<br>\n豊富なレパートリーで、あなたにぴったりのエクササイズを提案します！</p>\n\n<h1>◆おすすめポイント③　　　～駅チカ！アクセス抜群◎～</h1>\n\n<p>各線梅田駅から徒歩7分圏内の場所にあるので、お仕事帰りに気軽に参加できます。<br>\nまた、普段着やスーツでも参加できるから、荷物が増える心配もありません！<br>\n※着替えをご持参いただいてもOKです♪</p>\n\n<h2>■こんな方におすすめ！</h2>\n\n<p>・長時間パソコンを使った作業をする方<br>\n・立ち仕事が多く、膝、腰に不安がある方<br>\n・人に見られる機会が多く、綺麗な姿勢が要求される方<br>\n・下腹が気になりだした方　　　etc.</p>",
            "public_url": "https://bluetas.doorkeeper.jp/events/62504",
            "participants": 0,
            "waitlisted": 0
        }
    }
]
```

# Datastore

### events イベント情報

|項目名|説明|
|:----|:----|
|id|連番ID|
|id_str|連番ID（文字列）|
|identification|イベント識別子 "api_id"+"api_event_id"|
|api_id|APIの識別ID|
|api_event_id|API側で管理されてるID|
|title|イベント名|
|description|説明文|
|start_at|開始日時|
|end_at|終了日時|
|url|イベントURL|
|hash|情報ハッシュ値|
|address|住所|
|place|開催地（東京都 渋谷まで）|
|lat|緯度|
|lon|経度|
|limit|制限|
|tags|ジャンルタグ|
|accepted|参加済み|
|waiting|キャンセル待ち|
|created_at|作成日時|
|updated_at|更新日時|

## users ユーザー情報

|項目名|説明|
|:----|:----|
|id|連番ID|
|id_str|連番ID（文字列）|
|name|OAuthで取れた名前|
|password_hash|パスワードのハッシュ値|
|email|会員登録に使ったメールアドレス|
|facebook_id|OAuth2で取れたID|
|twitter_id|OAuth2で取れたID|
|github_id|OAuth2で取れたID|
|google_id|OAuth2で取れたID|
|created_at|作成日時|
|updated_at|更新日時|

## ユーザーのイベント既読情報 user_event_reads

|項目名|説明|
|:----|:----|
|id|連番ID|
|id_str|連番ID（文字列）|
|user_id|ユーザーID|
|event_id|イベントID|
|created_at|作成日時|

## ユーザーのイベントお気に入り情報 user_event_favorites

|項目名|説明|
|:----|:----|
|id|連番ID|
|id_str|連番ID（文字列）|
|user|Key(User, "hoge")|
|event_id|ユーザーID|
|created_at|作成日時|

# 