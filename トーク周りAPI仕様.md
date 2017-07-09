# トーク一覧取得
その家族IDのトーク一覧を取得します。  
本来であれば取得周りはwebsocket対応すべきだとは思いますが急ぎで作ったので対応できてないです。必要があれば対応します。

METHOD:GET  
エンドポイント:/v1/families/:id/talks  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
なし

レスポンス:
* family_id:その家族ID
* user_id:そのユーザのID
* user_type:ユーザの夫妻判別
* statement:発言内容  
のリスト

`curl localhost:3000/v1/families/1/talks -v -H "Authoritzaion: 1:Xft4jzW1TvfhTYzrV8sc" -H "UserType: hasband"`

# 日時範囲指定での検索
秒単位まで指定して取得可能です。

METHOD:GET  
エンドポイント:/v1/families/1/talks/search_from_range?start_time=YYYY-MM-DDThh:mm:ss&end_time=YYYY-MM-DDThh:mm:ss  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* なし

レスポンス:
* family_id:その家族ID
* user_id:そのユーザのID
* user_type:ユーザの夫妻判別
* statement:発言内容  
のリスト

`curl "localhost:3000/v1/families/1/talks/search_from_range?start_time=2017-07-09T17:48:30&end_time=2017-07-09T17:54:34" -v -H "Authorization: 1:Xft4jzW1TvfhTYzrV8sc" -H "UserType: hasband"`

# トーク投稿
トークの投稿です。

METHOD:POST  
エンドポイント:/v1/families/:id/talks  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* statement: 発言内容

レスポンス:
* サクセスメッセージ

`curl -XPOST localhost:3000/v1/families/1/talks -v -H "Authorization: 1:Xft4jzW1TvfhTYzrV8sc" -H "UserType: hasband" --data "statement=ああああああ"`