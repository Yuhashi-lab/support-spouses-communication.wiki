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

# しないといけないTODO個別取得
その家族IDのしないといけないTODOを個別取得します。 
一覧取得にほぼ全部情報載せているので必要ないとは思いますが。

METHOD:GET  
エンドポイント:/v1/families/:id/must_todos/:id  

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

`curl localhost:3000/v1/families/1/must_todos/1 -v -H "Authorization: 1:-juf8fe8YnxCQqZ1Ve4f" -H "UserType: wife"`


# しないといけないTODO作成
その家族IDのしないといけないTODOを作成します。 

METHOD:POST  
エンドポイント:/v1/families/:id/must_todos  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* deadline: 締め切り(YYYY-MM-DDThh:mm:ssの形式)
* statement: TODO内容
* personnel: 担当(hasband or wife)

レスポンス:  
サクセスメッセージ

`curl -XPOST localhost:3000/v1/families/1/must_todos -v -H "Authorization: 1:-juf8fe8YnxCQqZ1Ve4f" -H "UserType: wife" --data "deadline=2020-01-01T00:00&statement=ゴミ捨て&personnel=hasband"`

# しないといけないTODO編集
その家族IDのしないといけないTODOを編集します。 

METHOD:PUT  
エンドポイント:/v1/families/:id/must_todos/:id  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* deadline: 締め切り(YYYY-MM-DDThh:mm:ssの形式)
* statement: TODO内容
* personnel: 担当(hasband or wife)

レスポンス:  
サクセスメッセージ

`curl -XPUT localhost:3000/v1/families/1/must_todos/1 -v -H "Authorization: 1:-juf8fe8YnxCQqZ1Ve4f" -H "UserType: wife" --data "deadline=2020-01-01T00:00&statement=ゴミ&personnel=wife"`

# しないといけないTODO削除
その家族IDのしないといけないTODOを編集します。 
現在は論理削除じゃなくて実際に削除しています。そのあたり必要なら対応します。  

METHOD:DELETE  
エンドポイント:/v1/families/:id/must_todos/:id  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* なし

レスポンス:  
サクセスメッセージ

`curl -XDELETE localhost:3000/v1/families/1/must_todos/2 -v -H "Authorization: 1:-juf8fe8YnxCQqZ1Ve4f" -H "UserType: wife"`

# 一緒にしたいTODOのAPI
すべてしないといけないTODOと同じ仕様です。  
must_todosをwant_todosに読み替えてください。