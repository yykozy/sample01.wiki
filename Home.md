## API利用手順
### 0. 認証用のunixアカウントを作成
### 1. クライアント認証グラント用クライアントシークレット発行
* clientコマンドを実行
~~~
$ php artisan passport:client
~~~
* クライアント情報を入力
* 作成済みの接続用アカウントのuserIDを入力
~~~
 Which user ID should the client be assigned to?:
 > 1
~~~
* API名を入力
~~~
 What should we name the client?:
 > order-status
~~~
* 接続先APIのエンドポイントを入力
~~~
 Where should we redirect the request after authorization? [http://local.onestop.jp/auth/callback]:
 > http://local.onestop.jp/api/v1/order-status
~~~
* クライアントIDとクライアントシークレットが発行されるので控えておく（アクセストークン発行時に使用）
~~~
New client created successfully.
Client ID: 3
Client secret: bE3ylWTlveFjjMuOS31ZeX66QgYz1yawVY1n5k3Q
~~~

### 2.　/oauth/token にPOSTしてアクセストークンを取得
~~~
　パラメータ
    - grant_type : "client_credentials"
    - client_id : (1で作成したクライアントID)
    - client_secret : (1で作成したクライアントシークレット)
    - scope : "*"

　レスポンス
　- access_token : アクセストークン
~~~
###### curlによるアクセス例
*  リクエスト
~~~
$curl -F "grant_type=client_credentials" -F "client_id=3" -F "client_secret=bE3ylWTlveFjjMuOS31ZeX66QgYz1yawVY1n5k3Q" -F "scope=*" http://local.onestop.jp/oauth/token
~~~
* レスポンス
~~~
{"token_type":"Bearer","expires_in":899,"access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImNmZTkzOGE4YjExMTYzMWViNDQxYzcwNGU1NWE2OGUyMmY2ODI2ODEyNzRkZWY0N2YxNzRjMTYzOWJhOTcyYTQ0NWYzYjBlY2FjYWM3YzQzIn0.eyJhdWQiOiIzIiwianRpIjoiY2ZlOTM4YThiMTExNjMxZWI0NDFjNzA0ZTU1YTY4ZTIyZjY4MjY4MTI3NGRlZjQ3ZjE3NGMxNjM5YmE5NzJhNDQ1ZjNiMGVjYWNhYzdjNDMiLCJpYXQiOjE1MjU5NzExMjgsIm5iZiI6MTUyNTk3MTEyOCwiZXhwIjoxNTI1OTcyMDI3LCJzdWIiOiIiLCJzY29wZXMiOltdfQ.WXRbZniKUF0KAClsUnZD50kMKjgt7EfeNs9d14m63FmXRZ7eHrYV7Crl7QnM4_EoaKS22U9dW0DtDB6hR9R0StWGh-UllWZos7GUn4CzMSmMnlIeO9QkMnTghltcaFaeySdsaWgSrZlcdjqg5kg8rLhKHmeaQC3QW6SiZf5h5mU0uWAxLtf8V_Ah_PbBf0q_sHl3POEQ97_D3wR8EBC_W0AjsE3B9iDF6aabQzP0JfT6LFIrV3GJ4PV0dk6Q_AQTt6-_TnjAcKWTFAKtTgMDQ6ba7RvNegRoU92XBvfbMcCJCXv9xogrBN96o4tuSeufnW3n07-Lpnx3qlEFx5sIuov3K4LxN3grzMvZP_4pUaPqx0QUXHvXe0nLH3BvNI-_24aKmFA-ham2FScRIWL_JB-PBwp1ENhT6U0amPWHgfEl9IHZiElq0TvhuuW2tNeyMG2Iwbn2mXZp4qom6vswLLdIHX3yFHgeNwvv9z372YPQIfcSDp_I1Sgdw4B6X6EXS5czF5uJ-_KskfSaquwK2075fnrVZ5SoI10AvmhTnsN1fUx3fHSVPKUoNAAK-v_EKfVWasDNwCdpiw2K0sS_icoLPlG2Lh_r4vlNQkWh9pEtASi4yAwVMQkj8Lqmddqu96Px_yPHXMqpxmFbZvk1FxOfnJn13Lb3ZVoHDPN7rDs"}
~~~

### 3.　/api/v1/order-status にPOSTしてワンストップ寄附情報ステータスを取得
~~~
　リクエストヘッダ（参考 https://readouble.com/laravel/5.5/ja/passport.html#passing-the-access-token ）
    - Accept: application/json
    - Authorization: Bearer (1で作成したアクセストークン)

　パラメータ
    - onestop_id : (Array) ワンストップIDを表すStringの配列

　レスポンス
    [
        {
            "onestop_id": (String) ワンストップID
            "order_status": (int) 寄附ステータス
        },
        (リクエストのonestop_id件数分繰り返し)
    ]
~~~
###### curl によるアクセス例
* リクエスト
~~~
curl -H "Accept:application/json" -H "Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImNmZTkzOGE4YjExMTYzMWViNDQxYzcwNGU1NWE2OGUyMmY2ODI2ODEyNzRkZWY0N2YxNzRjMTYzOWJhOTcyYTQ0NWYzYjBlY2FjYWM3YzQzIn0.eyJhdWQiOiIzIiwianRpIjoiY2ZlOTM4YThiMTExNjMxZWI0NDFjNzA0ZTU1YTY4ZTIyZjY4MjY4MTI3NGRlZjQ3ZjE3NGMxNjM5YmE5NzJhNDQ1ZjNiMGVjYWNhYzdjNDMiLCJpYXQiOjE1MjU5NzExMjgsIm5iZiI6MTUyNTk3MTEyOCwiZXhwIjoxNTI1OTcyMDI3LCJzdWIiOiIiLCJzY29wZXMiOltdfQ.WXRbZniKUF0KAClsUnZD50kMKjgt7EfeNs9d14m63FmXRZ7eHrYV7Crl7QnM4_EoaKS22U9dW0DtDB6hR9R0StWGh-UllWZos7GUn4CzMSmMnlIeO9QkMnTghltcaFaeySdsaWgSrZlcdjqg5kg8rLhKHmeaQC3QW6SiZf5h5mU0uWAxLtf8V_Ah_PbBf0q_sHl3POEQ97_D3wR8EBC_W0AjsE3B9iDF6aabQzP0JfT6LFIrV3GJ4PV0dk6Q_AQTt6-_TnjAcKWTFAKtTgMDQ6ba7RvNegRoU92XBvfbMcCJCXv9xogrBN96o4tuSeufnW3n07-Lpnx3qlEFx5sIuov3K4LxN3grzMvZP_4pUaPqx0QUXHvXe0nLH3BvNI-_24aKmFA-ham2FScRIWL_JB-PBwp1ENhT6U0amPWHgfEl9IHZiElq0TvhuuW2tNeyMG2Iwbn2mXZp4qom6vswLLdIHX3yFHgeNwvv9z372YPQIfcSDp_I1Sgdw4B6X6EXS5czF5uJ-_KskfSaquwK2075fnrVZ5SoI10AvmhTnsN1fUx3fHSVPKUoNAAK-v_EKfVWasDNwCdpiw2K0sS_icoLPlG2Lh_r4vlNQkWh9pEtASi4yAwVMQkj8Lqmddqu96Px_yPHXMqpxmFbZvk1FxOfnJn13Lb3ZVoHDPN7rDs" -X POST http://local.onestop.jp/api/v1/order-status -d 'onestop_id[]=19860815087954182272' -d 'onestop_id[]=20090608089635645777'
~~~
* レスポンス
~~~
[{"onestop_id":"19860815087954182272","order_status":9,"order_status_category_label":"\u7279\u4f8b\u7533\u8acb"},{"onestop_id":"20090608089635645777","order_status":33,"order_status_category_label":"\u5909\u66f4\u5c4a\u51fa"}]
~~~
