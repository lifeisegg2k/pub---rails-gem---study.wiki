# Swagger?
<img width="1180" alt="screen shot 2018-08-11 at 18 03 46" src="https://user-images.githubusercontent.com/18433640/44302732-f14c4080-a369-11e8-8c76-0bab09c1192a.png">

APIで作業したことがあるならば、あなたはSwaggerについて聞いたことがあります。Swaggerは、OpenAPI仕様（OAS）を使用してAPIを開発するための最も広く使用されているツールエコシステムです。Swaggerは、オープンソースとプロの両方のツールで構成されており、ほぼすべてのニーズとユースケースに対応しています。      
<img width="445" alt="openapi" src="https://user-images.githubusercontent.com/18433640/44302735-fb6e3f00-a369-11e8-8ad8-36a111365fe0.png">

#### 簡単な歴史の教訓 

闊歩を  使用  仕様との大きな生態系から成るように  ツール  仕様を実装します。これらのツールには、フロントエンドのユーザーインターフェイス、低レベルのコードライブラリ、商用のAPI管理ソリューションなどが含まれます。2015年に  SmartBear Software  はSwagger仕様をLinux Foundationに寄贈し、仕様をOpenAPI仕様に改めました。また、SmartBearは、オープンで透明な方法でOASの開発を統治する機関であるOpenAPIイニシアティブ（OAI）の創設メンバーにもなりました。 

参考；https://swagger.io/tools/open-source/getting-started/

# Swaggerとは
RESTful APIのドキュメントや、サーバ、クライアントコード、エディタ、またそれらを扱うための仕様などを提供するフレームワーク

## Swaggerのメリット

- AMLの記法で書ける（※JSONでも書ける）
- YAMLで記述したAPI定義を元に、
  - 多数の言語によるAPIモックアプリケーションを簡単に作成できる
  - APIドキュメントの自動生成ができる
- 各エントリーポイントに対してパラメーターも指定できる　
- AWSのAPI Gatewayに反映できる

## Swaggerのデメリット

- 周辺ツールが豊富すぎてベストな開発方法を見つけるのに時間がかかる
- REST APIの定義のために作られているため、モックで実現したい記法がドキュメントになく迷うことがある

## Swaggerのツール
- Swagger Spec
  -> REST APIに対してSwaggerの仕様に準じたドキュメント
- Swagger Core
  -> API実装コードからSwagger Specで記載された設計を自動生成 
- Swagger Codegen
  -> Swagger Specで記載された設計からAPIのスタブを自動生成
- Swagger UI
  -> Swagger Specで記載された設計からドキュメントを自動生成
- Swagger Editor
  -> Swagger Specの設計書を記載するためのエディタ


