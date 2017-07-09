# 質問一覧取得
すべての質問の一覧を取得します。  
質問は仕様が固まりきってないかつ抽象化が難しい部分があるのでAPIに変更が入るかある程度クライアント依存の実装になるかと思います。

METHOD:GET  
エンドポイント:/v1/questions  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
なし

レスポンス:
* content:質問内容
* category:before or after(事前質問か事後質問か)

`curl localhost:3000/v1/questions -v -H "Authorization: 1:C4SXQ2HMVhZomgWdKsrE" -H "UserType: wife"`

# 質問回答
質問に対して回答します。

METHOD:POST  
エンドポイント:/v1/question_answers  

ヘッダ:
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:
* question_id
* answer

レスポンス:
* サクセスメッセージ

`curl localhost:3000/v1/question_answers -v -H "Authorization: 1:C4SXQ2HMVhZomgWdKsrE" -H "UserType: wife" --data "question_id=1&answer=はい"`