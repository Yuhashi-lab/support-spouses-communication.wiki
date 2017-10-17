APIをまとめたものです。  
ドメインは移行とかして変わると思うのでその時々で読み替えてください。

# 新規登録
ユーザの種類としては夫と妻の2種類あります。作成するの時のエンドポイントも2種類あります。  
(スピード重視で書いてるので後回しですがユーザ周りのエンドポイントはできればひとつにまとめたい)  

## 夫
METHOD:POST  
エンドポイント:/v1/hasbands  
パラメータ:  
* email:メールアドレス
* password:パスワード

レスポンス:
* email:メールアドレス
* id:内部のID
* access_token:トークン

`curl localhost:3000/v1/hasbands --data '{"hasband": {"email": "user@example.com", "password": "mypass", "name": "aaaa", "birthday": "2017-01-01"}}' -v -H "Accept: application/json" -H "Content-type: application/json"`

## 妻
METHOD:POST  
エンドポイント:/v1/wives  
パラメータ:  
* email:メールアドレス
* password:パスワード

レスポンス:
* email:メールアドレス
* id:内部のID
* access_token:トークン

`curl localhost:3000/v1/wives --data '{"wife": {"email": "user@example.com", "password": "mypass", "name": "aaaa", "birthday": "2017-01-01"}}' -v -H "Accept: application/json" -H "Content-type: application/json"`

# ログイン
エンドポイントはひとつです。ただ夫か妻かを判別するtypeだけパラメータにつけてください。  
METHOD:POST  
エンドポイント:/v1/login  
パラメータ:  
* email:メールアドレス
* password:パスワード
* type:hasbandもしくはwife

レスポンス:
* email:メールアドレス
* id:内部のID
* access_token:トークン

`curl localhost:3000/v1/login --data 'email=user@example.com&password=mypass&type=wife'`

# ユーザ情報参照
ユーザ情報を出します。アクセストークンとかは必要ありません。レスポンスにアクセストークンは含まれないので必要ならログインの方を使ってください。

## 夫の情報参照
METHOD:GET  
エンドポイント:/v1/hasbands/:id  

パラメータ:  
* なし

レスポンス:
* id:内部のID
* email:メールアドレス  
* family_id:家族ID  
* birthday:誕生日  
* name:名前  

`curl localhost:3000/v1/hasbands/1`

## 妻の情報参照
METHOD:GET  
エンドポイント:/v1/wives/:id  

パラメータ:  
* なし

レスポンス:
* id:内部のID
* email:メールアドレス  
* family_id:家族ID  
* birthday:誕生日  
* name:名前  

`curl localhost:3000/v1/wives/1`

# ユーザ情報更新
ユーザ情報を更新します。

## 夫の情報更新
METHOD:PUT  
エンドポイント:/v1/hasbands/:id  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: hasband  

パラメータ:  
* email
* name
* birthday(YYYY-MM-DD)

レスポンス:
* サクセスメッセージ 

`curl -XPUT localhost:3000/v1/hasbands/1 --data '{"hasband": {"email": "user@example.com", "name": "aaaa", "birthday": "2016-01-01"}}' -v -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: 1:pxMrxNLjTuXHsxQcMAK3" -H "UserType: hasband"`

## 妻の情報更新
METHOD:PUT  
エンドポイント:/v1/wives/:id  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: wife  

パラメータ:  
* email
* name
* birthday(YYYY-MM-DD)

レスポンス:
* サクセスメッセージ 

`curl -XPUT localhost:3000/v1/wives/1 --data '{"wife": {"email": "user@example.com", "name": "aaaa", "birthday": "2016-01-01"}}' -v -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: 1:pxMrxNLjTuXHsxQcMAK3" -H "UserType: wife"`

# ユーザ検索
夫が妻を検索する場合と妻が夫を検索する場合の２つです。  
ログインは必須です。  
LIKEで曖昧検索するようにしているので候補を出しながら検索する形にでもしてください。  

## 夫が妻を検索
METHOD:GET  
エンドポイント:/v1/hasbands/search_partner?partner_email=user@example  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: hasband  

パラメータ:  
* クエリストリングのみ

レスポンス:
* id:内部のID
* email:メールアドレス  
の配列

`curl localhost:3000/v1/hasbands/search_partner?partner_email=user@example.c -v -H "Authorization: 1:hQwBqTTyJJy471xSGAtk" -H "UserType: hasband"`

## 妻が夫を検索
METHOD:GET  
エンドポイント:/v1/wives/search_partner?partner_email=user@example  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: wife  

パラメータ:  
* クエリストリングのみ

レスポンス:
* id:内部のID
* email:メールアドレス  
の配列

`curl localhost:3000/v1/wives/search_partner?partner_email=user@example.c -v -H "Authorization: 1:hQwBqTTyJJy471xSGAtk" -H "UserType: wife"`

# パートナー登録
片方が相手のIDを指定して登録します。  
headerのUserTypeがhasbandならpartner_idは夫のID、逆なら妻のIDを指定します。

METHOD:POST  
エンドポイント:/v1/families  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:  
* partner_id

レスポンス:  
サクセスメッセージ

`curl -XPOST localhost:3000/v1/families -v -H "Authorization: 1:abmLFXsHPNtWvbRNYooD" -H "UserType: wife" --data "partner_id=1"`

# 家族検索
自分の家族情報を取得します

METHOD:GET  
エンドポイント:/v1/families/search  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:  
* なし

レスポンス:  
* 家族ID
* 夫ID
* 妻ID

`curl localhost:3000/v1/families/search -v -H "Authorization: 1:abmLFXsHPNtWvbRNYooD" -H "UserType: wife"`

# 子供登録
家族に子供を追加します

METHOD:POST  
エンドポイント:/v1/children  
ヘッダ:  
* Authorization: ユーザID:アクセストークン
* UserType: wife or hasband  

パラメータ:  
* name
* birthday(YYYY-MM-DD)
* family_id

レスポンス:  
サクセスメッセージ

`curl localhost:3000/v1/children -v -H "Authorization: 1:abmLFXsHPNtWvbRNYooD" -H "UserType: wife" --data "name=太郎&birthday=2000-01-01&family_id=1"`