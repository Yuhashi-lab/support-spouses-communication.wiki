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

# スケジュール日時範囲検索
スケジュールを日時範囲を指定して一覧で取得します。 

METHOD:GET  
エンドポイント:/v1/families/1/talks/search_from_range?start_time=YYYY-MM-DDThh:mm:ss&end_time=YYYY-MM-DDThh:mm:ss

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

`curl "localhost:3000/v1/families/1/schedules/search_from_range?start_time=2010-07-09T17:48:30&end_time=2020-07-09T17:54:34" -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband"`

# スケジュール個別取得
カレンダー内に記録されたスケジュールを個別取得します。 

METHOD:GET  
エンドポイント:/v1/families/:id/schedules/:id  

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

`curl localhost:3000/v1/families/1/schedules/1 -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband"`

# スケジュール作成
スケジュールを作成します。 

METHOD:POST  
エンドポイント:/v1/families/:id/schedules  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* datetime:スケジュールの日時(YYYY-MM-DDThh:mm:ss)
* statement:スケジュールの内容

レスポンス:
サクセスメッセージ

`curl -XPOST localhost:3000/v1/families/1/schedules -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband" --data "datetime=2017-07-10T10:10:10&statement=予防接種"`

# スケジュール編集
スケジュールを編集します。 

METHOD:PUT  
エンドポイント:/v1/families/:id/schedules/:id  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* datetime:スケジュールの日時(YYYY-MM-DDThh:mm:ss)
* statement:スケジュールの内容

レスポンス:
サクセスメッセージ

`curl -XPUT localhost:3000/v1/families/1/schedules/1 -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband" --data "datetime=2017-07-10T10:10:10&statement=予防接種"`

# スケジュール削除
スケジュールを削除します。 

METHOD:PUT  
エンドポイント:/v1/families/:id/schedules/:id  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* なし

レスポンス:
サクセスメッセージ

`curl -XDELETE localhost:3000/v1/families/1/schedules/1 -v -H "Authorization: 1:u6cYyWcopDWM1UfVFgYx" -H "UserType: hasband"`