# スケジュール一覧取得
カレンダー内に記録されたスケジュール一覧を取得します。 

METHOD:GET  
エンドポイント:/v1/families/:id/schedules  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
なし

レスポンス:
* datetime:スケジュールの日時
* statement:スケジュールの内容
* user_id:作成したユーザのid
* user_type:作成したユーザの夫妻判別
のリスト

`curl localhost:3000/v1/families/1/schedules -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband"`