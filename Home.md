# こいつでやってること概説

- 認可チェックを行いたいリソースをすべてphpファイルにします。

- どのphpファイルでも、もれなく、実行冒頭で `/inc/tgcheck.php` を呼びます。

- `/inc/tgcheck.php` では、アクセス認可済みの旨をCookieみて確かめます。
  - （OKならそのまま掲示板スクリプトの本体処理へ）

- 未認可の人は `/login_tg.php` に飛ばされます。
  - ここ、Apache&mod_rewriteで `.htaccess` でクッキーみてログイン状態を判定＆飛ばす、の方が汎用性あっていいかもしんない。
https://tenman.info/labo/snip/archives/1535

- `/login_tg.php` では、TG公式のTGログイン用JSウィジェットが動作します。

- TG公式JSウィジェット上では識別・認証を行い、結果を `/check_authorization.php` にPOSTします。

- `/check_authorization.php` では、POSTされた内容のhashを比較し、内容の正当性を調べます。
  - 正当性がOKならば、bot向けTG HTTP APIの `getChatMember` にて問合せします。
  - 問合せにより、認証されたユーザが所定のグループ(chat_id)に所属してるいるかを確認します。
    - chat_idの調べかた：["Telegram event handler | InfluxData Documentation"](https://docs.influxdata.com/kapacitor/v1.5/event_handlers/telegram/#get-your-telegram-chat-id)

  - OKならば、アクセスを認可し、その旨をユーザ情報とともにcookieに保存します。

- アクセスを認可したコンテンツのトップページへとリダイレクトします。


## しかしまー

だりーわ(;´Д`)改造元がシンプルで画像添付できる奴と思ってふたばクローン選んでみたけど、シンプルゆえに無法極まりない書き方になってて大変しんどい疲れた。せめてファイルキャッシュせず、テンプレートエンジン使ってるやつ選ぼう。