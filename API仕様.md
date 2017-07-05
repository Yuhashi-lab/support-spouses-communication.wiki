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

`curl localhost:3000/v1/hasbands --data '{"hasband": {"email": "user@example.com", "password": "mypass"}}' -v -H "Accept: application/json" -H "Content-type: application/json"`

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

`curl localhost:3000/v1/wives --data '{"wife": {"email": "user@example.com", "password": "mypass"}}' -v -H "Accept: application/json" -H "Content-type: application/json"`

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