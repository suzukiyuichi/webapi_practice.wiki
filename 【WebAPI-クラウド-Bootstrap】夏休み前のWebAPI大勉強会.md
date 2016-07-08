## 【WebAPI+クラウド+Bootstrap】夏休み前のWebAPI大勉強会

### 1. Web API を実際に使ってみよう
簡単なWebAPIの例と動作確認
* http://weather.livedoor.com/weather_hacks/webservice

ヘッダー認証のいるWebAPIの例と動作確認
* http://api.biz.crooz.jp/

WebAPIの動作確認に使うツール
* [Postman](https://www.google.co.jp/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwje3f2hu-PNAhXGGpQKHcgFCu8QFggfMAA&url=https%3A%2F%2Fchrome.google.com%2Fwebstore%2Fdetail%2Fpostman%2Ffhbjgbiflinjbdggehcddcbncdddomop&usg=AFQjCNEKwgqPDcgrMAsS6iZ8PUYhTzB58A)から操作してみる。


### ２. クラウド上にWebサーバを立ててみよう
#### 2.1 クラウド環境を構築する。<br/>
p.73までは以下の手順で行って下さい
* http://www.slideshare.net/IDCFrontier/wordpress-55641963
<br/>
以降は以下の手順で実施して下さい。<br/><br/>
#### 2.2 Webサーバをインストールする
``` bash
yum -y install httpd php-cli php php php-common php-fpm php-devel php-mbstring php-pear php-gd
```
<br/>
#### 2.3 Webサーバを起動する
``` bash
systemctl start httpd
```
<br/>
#### 2.4 サーバが再起動してもWebサーバが自動で起動するように設定する
``` bash
systemctl enable httpd
```
<br/>
### ３. FTPで接続できるようにしよう
#### 3.1 FTPサーバをインストールする
``` bash
yum -y install vsftpd
```
<br/>
#### 3.2 FTPサーバを起動する
``` bash
systemctl start vsftpd
```
<br/>
#### 3.3 サーバが再起動してもFTPサーバが自動で起動するように設定する
``` bash
systemctl enable vsftpd
```
<br/>
#### 3.4 FTP接続用のユーザを作成する。(仮にユーザ名をftpuserの場合)
``` bash
useradd ftpuser 
```
<br/>
#### 3.5 FTPユーザのパスワードを設定する。(仮にユーザ名をftpuserの場合)
``` bash
passwd ftpuser
```
<br/>
#### 3.6 Webサーバのソース置き場に対して読み書きができるようにする。
``` bash
chmod -R 777 /var/www/html/
```
<br/>
#### 3.7 FTPプロトコルでクラウドサーバに接続できるようにネットワーク設定を行う。
* ファイアウォールで21番ポートの接続を許可
* ポートフォワードで21番ポートをマッピング
<br/>

#### 3.8 一連の動作の確認を行う。
##### 自分のパソコンでphpinfo.phpというファイルを作成して以下の内容を記載する。
```php
<?php
phpinfo();
``` 
<br/>
##### FTPでサーバにアップする
FTPクライアント（FFFTPなど）を使って、以下の設定でファイルをアップする
* アカウント : 自分の作成したFTPアカウント
* パスワード : 自分の作成したFTPのパスワード
* 接続先 ： 自分のクラウドのIPアドレス
* ポート ： 21
* 接続先のディレクトリ ： /var/www/html

<br/>
### ４. 実際にWeb APIから データを取得して見る
##### WebAPIの全結果を表示するサンプル
sample.php
```code
<?php

$url = 'http://weather.livedoor.com/forecast/webservice/json/v1';

// WebAPIを呼び出す準備
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url . '?city=130010'); // URLをセット
curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET'); // HTTPメソッドをセット
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false); // 証明書の検証を行わない
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);  // curl_execの結果を文字列で返す

// Web APIを呼び出して結果を取得
$response = curl_exec($ch);

// Web APIの結果を操作しやすいように加工
$result = json_decode($response, true);
curl_close($ch);

// 結果を表示

echo '<pre>';
print_r($result);
echo '</pre>';
```
<br/><br/>
##### WebAPIの結果の中から特定の結果のみを表示する。
sample2.php
```code
<?php

$url = 'http://weather.livedoor.com/forecast/webservice/json/v1';

// WebAPIを呼び出す準備
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url . '?city=130010'); // URLをセット
curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET'); // HTTPメソッドをセット
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false); // 証明書の検証を行わない
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);  // curl_execの結果を文字列で返す

// Web APIを呼び出して結果を取得
$response = curl_exec($ch);

// Web APIの結果を操作しやすいように加工
$result = json_decode($response, true);
curl_close($ch);

// 明日の天気だけを表示して見る
echo $result["forecasts"]["0"]["telop"];
```

### ５. BootStrapで見やすくする
* http://www.tohoho-web.com/ex/bootstrap.html