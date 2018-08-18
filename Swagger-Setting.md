# Swagger Setting

## CentOS
OS : CentOS Linux release 7.5.1804 (Core)

```console
# yum update
$ sudo yum update

# nodejs install
$ sudo yum install -y wget nodejs gcc-c++ make unzip

# yumでInstall出来ない場合、nodejs install
$ curl -sL https://rpm.nodesource.com/setup_8.x | bash -
$ sudo yum install -y wget nodejs gcc-c++ make unzip

# httpサーバーセット
$ sudo npm install -g http-server
# swagger editor download
$ wget https://github.com/swagger-api/swagger-editor/releases/download/v2.10.4/swagger-editor.zip
$ unzip ./swagger-editor.zip
# swagger editor 実行する
$ http-server swagger-editor
Starting up http-server, serving swagger-editor
Available on:
  http://127.0.0.1:8080
  http://10.0.2.15:8080
  http://192.168.33.10:8080
Hit CTRL-C to stop the server
```
ブラウザで実行すれば
<img width="1033" alt="screen shot 2018-08-19 at 5 07 43" src="https://user-images.githubusercontent.com/18433640/44302917-e5627d80-a36d-11e8-8656-cc7172cc84ee.png">


![image](https://user-images.githubusercontent.com/18433640/44303134-e26a8b80-a373-11e8-81fa-4b6a2adff9fb.png)
![image](https://user-images.githubusercontent.com/18433640/44303136-f1513e00-a373-11e8-9800-0b6a1196fb86.png)