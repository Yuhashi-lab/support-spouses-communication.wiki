# トーク一覧取得
その家族IDのトーク一覧を取得します。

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

`curl localhost:3000/v1/families/1/talks -v -H "Authorition: 1:Xft4jzW1TvfhTYzrV8sc" -H "UserType: hasband"`