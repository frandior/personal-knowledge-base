# Mcp

## 通过 MCP 使用 Apifox 项目内的 API 文档

Apifox MCP Server 可以将项目内的 API 文档提供给 AI 使用。

### 配置 MCP 客户端

#### 前置条件

- 已安装 Node.js 环境（版本号 >= 18，推荐最新的 LTS 版本）
- 任意一个支持 MCP 的 IDE：
  - Cursor
  - VSCode + Cline 插件
  - 其它

#### 获取个人访问令牌和项目 ID


<Steps>
  <Step title="在 Apifox 生成 API 个人访问令牌">
   - 打开 Apifox，将鼠标悬停在页面右上角的头像上，点击 “账号设置 -> API 访问令牌”
   - 创建新的 API 访问令牌，替换下面配置文件中的 `<access-token>`

    <Background>
    
![CleanShot 2025-03-26 at 12.05.49@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/507113/image-preview)
    </Background>
      
  </Step>
  <Step title="获取 Apifox 项目 ID（可选）">
   - 打开 Apifox 里对应的项目
   - 在左侧边栏点击 “项目设置”，在 “基本设置” 页面即可复制项目 ID
   - 拿到项目 ID，替换下面配置文件中的 `<project-id>`
      
    <Background>

![CleanShot 2025-03-26 at 12.06.32@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/507115/image-preview)
    </Background>

  </Step>
      
  <Step title="复制项目内的 MCP 配置">
   你可以打开任意接口，通过 “AI 编程” 入口来复制 MCP 配置
    <Background>
    
![03-apifox.gif](https://api.apifox.com/api/v1/projects/5097254/resources/546120/image-preview)
    </Background>

  </Step>
</Steps>


#### 在 Trae 中配置 MCP

<Steps>
  <Step title="编辑 MCP 配置文件">
    打开最新版 Trae 编辑器，点击右上角 「AI 侧栏 -> 设置」图标，选择「MCP」选项，点击「+ 添加 MCP Servers」按钮。
      
<Background>
![CleanShot 2025-04-24 at 11.44.50@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/517858/image-preview)
</Background>
    然后在 MCP 市场中选择 “手动配置”。
      

    <Background>
    ![CleanShot 2025-04-24 at 11.48.56@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/517862/image-preview)
    </Background>


  </Step>
  <Step title="添加配置内容">
在打开的 `mcp.json` 文件中添加以下配置，注意替换 `<access-token>` 和 `<project-id>` 为你自己的值：
      
    <Tabs>
      <Tab title="macOS / Linux">
        ```json
        {
          "mcpServers": {
            "API 文档": {
              "command": "npx",
              "args": [
                "-y",
                "apifox-mcp-server@latest",
                "--project=<project-id>"
              ],
              "env": {
                "APIFOX_ACCESS_TOKEN": "<access-token>"
              }
            }
          }
        }
        ```
      </Tab>
      <Tab title="Windows">
        ```json
        {
          "mcpServers": {
            "API 文档": {
              "command": "cmd",
              "args": [
                "/c",
                "npx",
                "-y",
                "apifox-mcp-server@latest",
                "--project=<project-id>"
              ],
              "env": {
                "APIFOX_ACCESS_TOKEN": "<access-token>"
              }
            }
          }
        }
        ```
      </Tab>
    </Tabs>  
  </Step>
  <Step title="验证配置">
    配置完成后，你可以通过向 AI 询问以验证连接是否正常工作（智能体模式），例如：

    ```
    请通过 MCP 获取 API 文档，并告诉我项目中有几个接口
    ```

    如果 AI 能够返回你 Apifox 项目中的 API 信息，说明连接成功。
    <Background>

![CleanShot 2025-04-24 at 11.59.46@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/517877/image-preview)
    </Background>
</Step>
</Steps>
          
#### 在 Claude Code 中配置 MCP

<Steps>
  <Step title="编辑 MCP 配置文件">
    打开本地项目，在根目录新建一个 `.mcp.json` 文件
      
  </Step>
  <Step title="添加配置内容">
在打开的 `.mcp.json` 文件中添加以下配置，注意替换 `<access-token>` 和 `<project-id>` 为你自己的值：
      
    <Tabs>
      <Tab title="macOS / Linux">
        ```json
        {
          "mcpServers": {
            "API 文档": {
              "command": "npx",
              "args": [
                "-y",
                "apifox-mcp-server@latest",
                "--project=<project-id>"
              ],
              "env": {
                "APIFOX_ACCESS_TOKEN": "<access-token>"
              }
            }
          }
        }
        ```
      </Tab>
      <Tab title="Windows">
        ```json
        {
          "mcpServers": {
            "API 文档": {
              "command": "cmd",
              "args": [
                "/c",
                "npx",
                "-y",
                "apifox-mcp-server@latest",
                "--project=<project-id>"
              ],
              "env": {
                "APIFOX_ACCESS_TOKEN": "<access-token>"
              }
            }
          }
        }
        ```
      </Tab>
    </Tabs>  
  </Step>
  <Step title="验证配置">
    配置完成后，你可以通过向 AI 询问以验证连接是否正常工作，例如：

    ```
    请通过 MCP 获取 API 文档，并告诉我项目中有几个接口
    ```

    如果 AI 能够返回你 Apifox 项目中的 API 信息，说明连接成功。
    <Background>
    
![image.png](https://api.apifox.com/api/v1/projects/5097254/resources/616202/image-preview)
    </Background>
</Step>
</Steps>
                    
  
## 注意事项

- 请将上面的 `<access-token>` 和 `<project-id>` 替换为你个人的 Apifox API 访问令牌和 Apifox 项目 ID。
- 如果需要使用到多个项目的 API 文档，在配置文件里添加配置多个 MCP Server 即可（不同项目有不同的`<project-id>`）。
- 如果团队习惯将 MCP 配置文件同步到代码仓库里，建议删除配置里的"APIFOX_ACCESS_TOKEN": "`<access-token>`"，改成每个成员在自己电脑里配置名为 APIFOX_ACCESS_TOKEN 的环境变量，以避免 APIFOX_ACCESS_TOKEN 泄漏问题。
- 使用私有化部署版本的用户，请在 IDE 的 MCP 的配置文件添加参数："--apifox-api-base-url=`<私有化部署服务器的 API 地址，以 http:// 或 https:// 开头>`"。另外，请确保网络可以正常访问 `www.npm.com`。
      
    ```json
    {
      "mcpServers": {
        "API 文档": {
          "command": "npx",
          "args": [
            "-y",
            "apifox-mcp-server@latest",
            "--project=<project-id>",
            // 私有化部署必须添加以下参数
            "--apifox-api-base-url=<私有化部署服务器的API地址>"
          ],
          "env": {
            "APIFOX_ACCESS_TOKEN": "<access-token>"
          }
        }
      }
    }
    ```

  
## 其他使用方法


<Card title="通过 MCP 使用公开发布的 API 文档" href="https://docs.apifox.com/6327890m0.md">
</Card>

<Card title="通过 MCP 使用 OpenAPI/Swagger 文档" href="https://docs.apifox.com/6327891m0.md">
</Card>
      
      
## 常见问题


<Accordion title="Windows 系统配置问题" defaultOpen>

如果在 Windows 操作系统上，前述配置无法正常工作，请使用以下配置：

```json
{
  "mcpServers": {
    "API 文档": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "apifox-mcp-server@latest",
        "--project=<project-id>"
      ],
      "env": {
        "APIFOX_ACCESS_TOKEN": "<access-token>"
      }
    }
  }
}
```
</Accordion>



<Accordion title="Node.js 版本问题" defaultOpen={false}>

如果遇到错误提示 Node.js 版本过低，请确保你安装了 18 或更高版本的 Node.js。你可以通过以下命令检查当前版本：

```bash
node -v
```
</Accordion>


<Accordion title="API 文档更新后，如何让 AI 读取最新数据？" defaultOpen={false}>
API 文档数据会缓存在本地，如果接口文档有更新，记得告诉 AI 刷新接口文档数据，以确保代码生成时使用的是最新版本。

例如：

```js
请重新读取 API 文档数据，在 Pet DTO 里添加 API 文档新增的几个字段
```
</Accordion>


# Cli
## 安装和运行 CLI

Apifox CLI 是一个命令行工具，可用于在本地终端、CI/CD 平台或 AI Agent 中调用 Apifox 能力。

它不仅可以运行场景用例和测试套件，也可以管理接口文档、数据模型、Mock、环境变量、测试用例、分支、文档等项目资源。使用前需要先安装 Node.js 和 Apifox CLI。

### 安装 Apifox CLI

Apifox CLI 是基于 Node.js 开发的，所以得先装好 [Node.js](https://nodejs.org/en/download/package-manager/)，要求 Node.js 版本不能低于 `v16`。

在系统上全局安装 Apifox CLI，这样就能在任何地方运行它。


<Tabs>
   <Tab title="国内镜像源">
    ```bash
    npm i -g apifox-cli@latest --registry=https://registry.npmmirror.com/
    ```
  </Tab>
  <Tab title="npm 源命令">
   ```bash
   npm install -g apifox-cli
   ```
  </Tab>
  <Tab title="通过 AI Agent 安装">
   ```text
   阅读说明并帮我安装 Apifox CLI：https://apifox.com/apifox-cli-installation-guide.md
   ```
  </Tab>
</Tabs>

可以通过以下命令确认是否安装成功。

<Tabs>
  <Tab title="macOS / Linux">
    ```bash
    node -v && apifox -v && which node && which npm && which apifox
    ```
如果安装成功，运行上面的命令后会直接显示版本号和安装路径。

<Background>

![image.png](https://api.apifox.com/api/v1/projects/5097254/resources/481928/image-preview)
</Background>


  </Tab>
  <Tab title="Windows">
请在 Windows 的 cmd（命令提示符） 中运行以下命令，不要在 PowerShell 中执行：
    ```bash
    node -v && apifox -v && where node && where npm && where apifox

    ```
   如果安装成功，运行上面的命令后会直接显示版本号和安装路径。


<Background>


![image.png](https://api.apifox.com/api/v1/projects/5097254/resources/612074/image-preview)
</Background>

  </Tab>
</Tabs>


<Accordion title="安装命令一直卡住，没有进度，也没有报错？" defaultOpen>
如果你在执行 Apifox CLI 安装命令时，发现命令一直卡住、没有任何输出，也没有报错，通常是网络或权限相关问题。

建议直接将「完整命令 + 终端输出」交给 AI，让其协助判断具体原因。
</Accordion>

### 更新 Apifox CLI

用下面的命令可以升级 Apifox CLI。

```bash
npm install apifox-cli@latest -g
```

### 登录账号

安装完成后，建议先登录 Apifox 账号。登录后，CLI 会把账号信息保存在本机，后续命令默认使用当前账号。

```bash
apifox auth login
```

如果你已经有访问令牌，也可以直接使用：

```bash
apifox auth login --with-token <your-token>
```

查看已登录账号和当前使用的账号：

```bash
apifox auth status
```

如果本机登录了多个账号，可以切换当前账号：

```bash
apifox auth switch
```

### SKILL：配合 AI Agent 使用

如果你希望在 Cursor、Claude Code、Trae、Codex 等 AI Agent 中使用 Apifox CLI，可以安装配套 Skill：

```bash
apifox skill install
```

安装后，AI Agent 可以更好地理解 Apifox CLI 的命令、参数和工作流，用于查询项目资源、创建或更新接口文档、运行测试、管理分支等操作。

### 常用命令入口

查看 CLI 支持的完整命令：

```bash
apifox --help
```

查看某个命令的详细用法：

```bash
apifox <command> --help
```

例如：

```bash
apifox endpoint --help
apifox run --help
```

### 运行测试场景

运行场景用例是 Apifox CLI 的常见用途之一。你需要先在 Apifox 中创建并编排好场景用例，之后就能像在图形界面一样，在命令行中运行场景用例并得到测试报告。

Apifox CLI 支持两种运行方式：

1. **运行在线数据**：适合实时场景
2. **导出数据运行**：适合离线场景

#### 运行在线数据

<Steps>
  <Step>
在场景用例中，切换到 CI/CD 标签页。

<Background>

![image.png](https://api.apifox.com/api/v1/projects/5097254/resources/482009/image-preview)
</Background>

  </Step>
  <Step>
配置运行环境、测试数据、循环次数、间隔停顿时间等。界面上更改不同的值，会影响下方生成的实际命令。
- 运行环境，影响 `-e <environmentId>`
- 测试数据，影响 `-d <testDataId>`
- 循环次数，影响 `-n <n>`
- 间隔停顿，影响 `--delay-request <n>`
- 环境/全局变量值，如果选择 “导出本地值使用”，则可以在界面发现导出入口将当前项目的环境/全局变量本地值导出到文件内，并且影响 `--variables <path>`。需要将这个导出文件放到 CLI 运行机器内，并将此文件路径填入 `--variables <path>` 中。关于 “使用远程值” 和 “导出本地值使用” 的区别，[在此处了解更多](https://docs.apifox.com/5632037m0#不同运行方式间使用不同的环境全局变量值的规则)。
-       如果你的场景用例中同时使用了保存在本地的数据库连接配置，则产品界面会引导导出配置到本地文件，并且影响 `--database-connection <path>`。需要将这个导出文件放到 CLI 运行机器内，并将此文件路径填入 `--database-connection <path>` 中。
      
:::tip[]
建议数据库连接配置，使用变量形式保存，这样可以协同使用并且**无需**在 CLI 运行时增加`--database-connection <path>`选项。[了解更多](https://docs.apifox.com/database-connections.md)
:::
  </Step>
  <Step>
在 CI/CD 平台中，选择 “CLI 命令行”。
  </Step>
  <Step>
点击 “添加 Access Token” 按钮，然后 “生成 Token”。

:::highlight purple 
了解更多关于[访问令牌](https://docs.apifox.com/api-access-token.md)的信息。
:::
  </Step>
  <Step>
点击命令复制。
  </Step>
  <Step>
把命令粘贴到命令行中运行，即可在命令行看到测试报告。
  </Step>
</Steps>

### 导出数据运行

<Steps>
  <Step>
在场景用例中，切换到 CI/CD 标签页。
  </Step>
  <Step>
配置运行环境、测试数据、循环次数、间隔停顿时间等。
  </Step>
  <Step>
在 CI/CD 平台中，选择 “CLI 命令行”，然后切换到 “导出数据运行”。

<Background>

![image.png](https://api.apifox.com/api/v1/projects/5097254/resources/482018/image-preview)
</Background>

  </Step>
  <Step>
把场景用例导出成 JSON 文件。
  </Step>
  <Step>
复制下方显示的命令。
  </Step>
  <Step>
把命令粘贴到命令行中运行，即可看到命令行测试报告。
  </Step>
</Steps>

:::tip[]
第二步中，在界面内的设置如 “运行在线数据” 一样会自动影响下方 CLI 使用的选项及值。需要注意的是通过此种方式运行，环境/全局变量使用的是随场景用例一起导出的文件内的值。[在此处了解更多](https://docs.apifox.com/5632037m0#不同运行方式间使用不同的环境全局变量值的规则)。
:::

## CLI 测试报告

跑完 CLI 后，你会得到一份命令行测试报告，包含场景用例的执行统计数据，以及失败请求的验证和断言信息。


<Background>

![CleanShot 2024-12-06 at 18.17.22@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/482020/image-preview)
</Background>


在运行 CLI 的文件夹里还能找到 `/apifox-reports/` 目录，里面有 HTML 格式的 CLI 测试报告。


<Background>
![CleanShot 2024-12-06 at 18.21.03@2x.png](https://api.apifox.com/api/v1/projects/5097254/resources/482023/image-preview)
</Background>


## 命令选项

Apifox CLI 提供了丰富的配置选项来自定义测试集合的运行。详情可以看  [CLI 命令选项](https://docs.apifox.com/cli-command-options.md)。

## 在 CI/CD 中使用 Apifox CLI

Apifox CLI 支持和各种流水线工具集成，比如 Jenkins、GitLab、GitHub Actions 等。想了解更多可以看看 [CI/CD 集成](https://docs.apifox.com/cicd.md)。

# 注解
## 枚举注解
### 实现步骤
1. 每个枚举类上方加Javadoc
```java
public enum demoEnum{
	/**
	*说明1
	*/
	ENUMTYPE1("1","说明1"),
	/**
	*说明2
	*/
	ENUMTYPE2("2","说明2"),
	/**
	*说明3
	*/
	ENUMTYPE2("3","说明3"),
}
```
2. 引用字段 Javadoc + `@see`全限定名#取值字段
```java
/**
*类型说明
*@see cn.iocoder.hodo.system.enums.demoEnum#code
*/
@Schema(description = "类型说明"，example = 1)
private String type;
```
3. 上传Controller

### 解析规则

| 枚举要素 | 来源 | 可配置性 |
| --- | --- | --- |
| 枚举值 | `@see 类名#字段` 指定的字段值（如 `code`） | ✅ 可用插件规则 `enum.use.custom` / `enum.use.by.type` 等全局配置 |
| 名称 | Java 枚举常量名（`DEPTTYPE1`） | ❌ 无配置项，固定行为 |
| 说明 | 枚举项 Javadoc 注释 | 依赖注释写法：Javadoc 可靠，行尾 `//` 注释不可靠 |