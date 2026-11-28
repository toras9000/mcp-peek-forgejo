# mcp-peek-forgejo

An HTTP MCP v2 server with access to a Forgejo server.  
It provides read-only tool methods only.  

## Tool Methods

Methods have availability levels, and the callable methods depend on the authentication key specified when connecting.  
This is not a security feature; it is simply intended to narrow down the available scope.  
See the configuration section below for details on access levels and keys.  

The provided tool methods and their levels are as follows:  

| Method Name                      | Level | Summary                            |
|----------------------------------|:-----:|------------------------------------|
| get_server_version               |   -   | Get Forgejo server version         |
| search_users                     |   1   | Search users                       |
| search_repositories              |   1   | Search repositories                |
| get_repository_branches          |   1   | List repository branches           |
| get_repository_file_list         |   2   | List repository files              |
| get_repository_file_content      |   2   | Get repository file content (text) |
| get_repository_commits           |   2   | List commits                       |
| get_repository_commit_diff       |   2   | Get commit diff                    |
| get_repository_issues            |   1   | List issues / pull requests        |
| get_repository_pull_request      |   2   | Get pull request details           |
| get_repository_pull_request_diff |   2   | Get pull request diff              |
| get_organizations                |   1   | List organizations                 |
| get_organization_repositories    |   1   | List organization repositories     |
| get_organization_members         |   1   | List organization members          |


## Running

It is designed to run in a container.  
A Compose file is included in [container/playground](./container/playground) for reference.  

### Forgejo Configuration

Configure the target Forgejo server in the `Mcp` section of the MCP server's `appsettings.json`.  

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

The keys under this section have the following meanings:

| Key Name                    | Type    | Description                                                                                                                                         |
|-----------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **`Service.Secrets`**       | object  | Secret keyword settings.<br>Omitting this section or setting it to `null` disables restrictions by access level.                                    |
| `Service.Secrets.Level1`    | string  | Level 1 secret key.<br>Specified via the HTTP `Authorization` header.                                                                               |
| `Service.Secrets.Level2`    | string  | Level 2 secret key.<br>Specified via the HTTP `Authorization` header.                                                                               |
| **`Forgejo`**               | object  | Forgejo integration settings.                                                                                                                       |
| `Forgejo.InstanceName`      | string  | Display name of the instance. Included in MCP tool descriptions.<br>Intended to let you give each instance a distinct name and identify it clearly. |
| `Forgejo.Url`               | string  | **[Required]** URL of the target Forgejo server.                                                                                                    |
| `Forgejo.ApiToken`          | string  | **[Required]** API authentication token used for access.<br>Must have the required access scopes.                                                   |
| **`Repository`**            | object  | Repository settings.                                                                                                                                |
| `Repository.IncludePrivate` | boolean | Whether to include private repositories (default: `false`).                                                                                         |

When using access levels, specify the value with the `Bearer` scheme in the `Authorization` header in your client configuration:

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

### Other Settings

The application also reads forwarded header settings from the `ForwardedSettings` section of `appsettings.json`.  
For details, see [ForwardedSettings](https://github.com/toras9000/ToraNith.WebNook/blob/main/doc/ForwardedSettings.md).  

For other general ASP.NET Core configuration options, refer to the official documentation.


## Building Yourself

Tool methods are implemented in [ForgejoTools.cs](src/Tools/ForgejoTools.cs).  
The structure is straightforward, so it should be easy to add any methods you need yourself.  

You can build the image with a command like the following, assuming the repository root is your current working directory:

```shell
docker build -t my-mcp-forgejo -f ./container/build/Dockerfile ./src
```
