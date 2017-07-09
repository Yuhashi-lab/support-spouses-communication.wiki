# しないといけないTODO一覧取得
その家族IDのしないといけないTODOの一覧を取得します。 

METHOD:GET  
エンドポイント:/v1/families/:id/must_todos  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
なし

レスポンス:
* deadline:そのTODOの締め切り日時
* statement:TODOの内容
* user_id:作成したユーザのid
* user_type:作成したユーザの夫妻判別
* personnel:TODOの担当者  
のリスト

`curl localhost:3000/v1/families/1/must_todos -v -H "Authorization: 1:-juf8fe8YnxCQqZ1Ve4f" -H "UserType: wife"`
