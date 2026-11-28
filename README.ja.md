# mcp-peek-forgejo

Forgejo サーバへのアクセス機能を持つ HTTP MCP v2 サーバ。  
参照用のツールメソッドのみを持っています。  

## ツールメソッド

メソッドには利用可能なレベルがあり、接続時に指定した認証キーによって呼び出し可能な対象が異なります。  
これはセキュリティ機能ではなく、単に利用可能な対象を絞るための機能です。  
アクセスレベルとキーについては後述の設定を参照してください。  

提供されるツールメソッドとレベルは以下のようになります。  

| メソッド名                       | レベル | 概要                                   |
|----------------------------------|:------:|----------------------------------------|
| get_server_version               |   -    | Forgejoサーババージョン取得            |
| search_users                     |   1    | ユーザ検索                             |
| search_repositories              |   1    | リポジトリ検索                         |
| get_repository_branches          |   1    | リポジトリのブランチ一覧取得           |
| get_repository_file_list         |   2    | リポジトリのファイルリスト取得         |
| get_repository_file_content      |   2    | リポジトリのファイル内容取得(テキスト) |
| get_repository_commits           |   2    | コミット一覧取得                       |
| get_repository_commit_diff       |   2    | コミット差分取得                       |
| get_repository_issues            |   1    | イシュー/プルリクエスト一覧取得        |
| get_repository_pull_request      |   2    | プルリクエスト内容取得                 |
| get_repository_pull_request_diff |   2    | プルリクエスト差分取得                 |
| get_organizations                |   1    | 組織一覧取得                           |
| get_organization_repositories    |   1    | 組織リポジトリ一覧取得                 |
| get_organization_members         |   1    | 組織メンバ一覧取得                     |


## 実行

コンテナで実行されることを想定しています。  
参考として compose ファイルを [container/playground](./container/playground) に含めています。  

### Forgejo 設定

アクセス先の Forgejo サーバの設定は、MCPサーバの `appsettings.json` 内の `Mcp`セクションに記述します。  

```json
{
  // …
  "Mcp": {
    "Service": {
      "Secrets": {
        "Level1": "secret-keyword-level-1",
        "Level2": "secret-keyword-level-2"
      }
    },
    "Forgejo": {
      "InstanceName": "My Forgejo",
      "Url": "http://localhost:8000",
      "ApiToken": "aaaabbbbccccddddeeeeffffgggghhhhiiiijjjj"
    },
    "Repository": {
      "IncludePrivate": false
    }
  }
  // …
}
```

セクション配下の各キーの意味は以下です。  

| キー名                      | 型      | 説明                                                                                                                              |
|:----------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------|
| **`Service.Secrets`**       | object  | シークレットキーワード設定。<br>このセクション自体を省略または null にするとアクセスレベルによる制限は無効となる。                |
| `Service.Secrets.Level1`    | string  | レベル1のシークレットキー。<br>HTTP Authorization ヘッダにより指定する。                                                          |
| `Service.Secrets.Level2`    | string  | レベル2のシークレットキー<br>HTTP Authorization ヘッダにより指定する。                                                            |
| **`Forgejo`**               | object  | Forgejo連携設定                                                                                                                   |
| `Forgejo.InstanceName`      | string  | インスタンスの表示名。MCPツールの説明文に含められます。<br>固有の呼び名を付けて明示できるようにすることを目的としています。 |
| `Forgejo.Url`               | string  | **[必須]** アクセス先ForgejoサーバーのURL                                                                                         |
| `Forgejo.ApiToken`          | string  | **[必須]** アクセスに利用するAPI認証用トークン<br>必要なアクセススコープを持っている必要があります。                              |
| **`Repository`**            | object  | リポジトリ関連設定                                                                                                                |
| `Repository.IncludePrivate` | boolean | プライベートリポジトリを含めるか（既定値: `false`）                                                                               |

アクセスレベルを使う場合、クライアントの設定では `Authorization` ヘッダで `Bearer` スキーマの値として指定します。  

```json
{
  "mcpServers": {
    "mcp-peek-forgejo": {
      "url": "http://localhost:5000",
      "headers": {
        "Authorization": "Bearer secret-keyword-level-1"
      }
    }
  }
}
```

### その他の設定

アプリケーションは `appsettings.json` の `ForwardedSettings` セクションからフォーワードヘッダー設定も読み取ります。  
これについては [ForwardedSettings](https://github.com/toras9000/ToraNith.WebNook/blob/main/doc/ForwardedSettings.md) を参照してください。  

その他の ASP.NET Core 一般的設定項目については公式ドキュメントを参照してください。  


## 自身でのビルド

ツールメソッドの実装は [ForgejoTools.cs](src/Tools/ForgejoTools.cs) に含まれます。  
とてもシンプルな構造であるため、必要とするメソッドを自身で追加することも容易かと思います。  

イメージのビルドは、例えばリポジトリトップをカレントディレクトリとしている状態で、以下のようにして構築できると思います。  

```shell
docker build -t my-mcp-forgejo -f ./container/build/Dockerfile ./src
```
