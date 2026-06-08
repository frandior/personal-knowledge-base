# 前端工程化配置

> 由于eslint9.x版本升级，许多插件或者规范文件滞后，改为采用antfu大神预设配置 替代prettier和eslint设置
保留stylelint原因是暂时antfu不支持。

## 1 前置条件

### node版本

> node 最好>20 因为eslint9的需要
> 包管理器  采用pnpm

### vscode 插件

> vscode 插件 eslint  prettier stylelint unocss  vue-official  postcss
- .vscode/extensions.json
```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "stylelint.vscode-stylelint",
    "antfu.unocss",
    "vue.volar",
    "csstools.postcss"
  ]
}
```

### git 

>用代码仓库

```shell
git init
```
- .gitignore

```
.DS_Store
node_modules
/dist


# local env files
.env.local
.env.*.local

# Log files
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# Editor directories and files
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# lock
package-lock.json
yarn.lock
pnpm-lock.yaml
```


### .npmrc 

> npm配置文件

```js
# 使用淘宝镜像源
registry = https://registry.npmmirror.com
# registry = https://registry.npmjs.org

# 根据需要提升含有以下的依赖包到根 node_modules 目录下
public-hoist-pattern[]=husky
public-hoist-pattern[]=*eslint*
public-hoist-pattern[]=@eslint*
public-hoist-pattern[]=*prettier*
public-hoist-pattern[]=lint-staged
public-hoist-pattern[]=*stylelint*
public-hoist-pattern[]=@commitlint* 
public-hoist-pattern[]=core-js 

# 提升所有依赖到根 node_modules 目录下，相当于 public-hoist-pattern[]=*，与上面一种方式一般二选一使用
# 极不推荐用这样的方式解决依赖问题，这样没有充分利用 pnpm 依赖访问安全性的优势，又走回了 npm / yarn 的老路。
# shamefully-hoist=true

enable-pre-post-scripts=true
engine-strict=true
package-manager-strict=false
```

### 工具约束

> 强制使用pnpm  & 限制node & pnpm版本
- package.json
```json
 "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=9.0.0"
  },
"scripts": {
    "preinstall": "npx only-allow pnpm",
   	// ...
  },
```
## 2 styleLint 

> sass

### 安装依赖包 

```js
# 选择sass
pnpm i sass postcss postcss-html postcss-scss sass stylelint stylelint-config-recess-order stylelint-config-standard -D
```

### 配置文件

- stylelint.config.mjs

```js
/** @type {import('stylelint').Config} */
export default {
// stylelint-config-standard 基础配置
// stylelint-config-recess-order 样式顺序
extends: ['stylelint-config-standard', 'stylelint-config-recess-order'],
// 不同文件类型用不同解析器 
overrides: [
  {
    files: ['**/*.(css|html|vue)'],
    customSyntax: 'postcss-html',
  },
  // 选less可以注释scss 
  {
    files: ['*.less', '**/*.less'],
    customSyntax: 'postcss-less',
  },
  // 选sass可以注释上面的less
  {
    files: ['*.scss', '**/*.scss'],
    customSyntax: 'postcss-scss',
    rule: {
      'scss/percent-placeholder-pattern': null,
      'scss/at-mixin-pattern': null,
    },
  },
],
rules: {
  // 'prettier/prettier': true,
  'media-feature-range-notation': null,
  'selector-not-notation': null,
  'import-notation': null,
  'function-no-unknown': null,
  'selector-class-pattern': null,
  'selector-pseudo-class-no-unknown': [
    true,
    {
      ignorePseudoClasses: ['global', 'deep'],
    },
  ],
  'selector-pseudo-element-no-unknown': [
    true,
    {
      ignorePseudoElements: ['v-deep',':deep'],
    },
  ],
  'at-rule-no-unknown': [
    true,
    {
      ignoreAtRules: [
        'tailwind',
        'apply',
        'variants',
        'responsive',
        'screen',
        'function',
        'if',
        'each',
        'include',
        'mixin',
        'extend',
        'use',
        'forward',
        'at-root'
      ],
    },
  ],
  'no-empty-source': null,
  'named-grid-areas-no-invalid': null,
  'no-descending-specificity': null,
  'font-family-no-missing-generic-family-keyword': null,
  'rule-empty-line-before': [
    'always',
    {
      ignore: ['after-comment', 'first-nested'],
    },
  ],
  'unit-no-unknown': [true, { ignoreUnits: ['rpx'] }],
  'order/order': [
    [
      'dollar-variables',
      'custom-properties',
      'at-rules',
      'declarations',
      {
        type: 'at-rule',
        name: 'supports',
      },
      {
        type: 'at-rule',
        name: 'media',
      },
      'rules',
    ],
    { severity: 'error' },
  ],
},
ignoreFiles: ['**/*.js', '**/*.jsx', '**/*.tsx', '**/*.ts'],
}

```

 ### 新增脚本 

- package.json

  ```js
  {
      "scripts": {
          // ...
          "lint:stylelint": "stylelint  \"**/*.{css,scss,less,vue,html}\" --fix"
      }
  }
  ```


### 忽略文件 

- .stylelintignore

```js
/dist/*
/public/*
```

## 3 antfu 组合prettier&eslint

> 参考：https://github.com/antfu/eslint-config/tree/feat/support-eslint-9?tab=readme-ov-file 
>
> 多选一个unocss 免得后续再去安装unocss的@unocss/eslint-plugin

### 命令行界面安装

```js
npx @antfu/eslint-config@latest
```
在package.json中注入依赖：
- "@antfu/eslint-config": "^2.27.3",
- "eslint": "^9.9.1",
- "eslint-plugin-format": "^0.1.2",
- "@unocss/eslint-plugin": "^0.62.3",

### 安装依赖包

```js
pnpm i
```

 ### 配置文件

> 修改生成配置文件eslint.config.js为eslint.config.mjs 用于eslint规则校验

- eslint.config.mjs

```js
import antfu from '@antfu/eslint-config'

export default antfu({
  // @stylistic/eslint-plugin-plus
  stylistic: true,
  // eslint-plugin-format
  formatters: true,
  // unocss 检测&格式化 暂时注释 等配置了unocss再开放为true
  // unocss: true,
  // vue的eslint配置
  vue: true,
  // 保存删除未引入的代码
  // isInEditor: false,
  // 9x版本 忽略文件这种配置方式 废弃掉eslintignore
  ignores: [
      '*.sh',
      'node_modules',
      '*.md',
      '*.woff',
      '*.ttf',
      '.idea',
      '/public',
      '/docs',
      '.husky',
      '.local',
      '/bin',
      'Dockerfile',
  ],
})
```

### 新增脚本

- package.json

```js
{
    "scripts": {
       // ...
      "lint": "eslint .",
      "lint:fix": "eslint . --fix"
    }
}
```



### .vscode 配置文件  

> 用于保存带代码格式化

- 生成.vscode/setting.json 修改为

```js
{
// 保存文件缓慢时，可以考虑开启以下 3 行配置。
"vue.server.maxOldSpaceSize": 4096,
"vue.server.hybridMode": true,
"typescript.tsserver.maxTsServerMemory": 4096,
//换行符
"files.eol": "\n",
//自动补全.value
"vue.autoInsert.dotValue": true,
//复制路径\改成/
"explorer.copyRelativePathSeparator": "/",
"search.exclude": {
  "**/node_modules": true,
  "**/*.log": true,
  "**/*.log*": true,
  "**/bower_components": true,
  "**/dist": true,
  "**/elehukouben": true,
  "**/.git": true,
  "**/.gitignore": true,
  "**/.svn": true,
  "**/.DS_Store": true,
  "**/.idea": true,
  "**/.vscode": false,
  "**/pnpm i.lock": true,
  "**/tmp": true,
  "out": true,
  "dist": true,
  "node_modules": true,
  "CHANGELOG.md": true,
  "examples": true,
  "res": true,
  "screenshots": true,
  "pnpm i-error.log": true,
  "**/.pnpm i": true
},
"files.exclude": {
  "**/.cache": true,
  "**/.editorconfig": true,
  "**/.eslintcache": true,
  "**/bower_components": true,
  "**/.idea": true,
  "**/tmp": true,
  "**/.git": true,
  "**/.svn": true,
  "**/.hg": true,
  "**/CVS": true,
  "**/.DS_Store": true
},
"files.watcherExclude": {
  "**/.git/objects/**": true,
  "**/.git/subtree-cache/**": true,
  "**/.vscode/**": true,
  "**/node_modules/**": true,
  "**/tmp/**": true,
  "**/bower_components/**": true,
  "**/dist/**": true,
  "**/pnpm i.lock": true
},
"eslint.useFlatConfig": true,
"stylelint.enable": true,
"stylelint.validate": ["css", "less", "postcss", "scss", "vue", "sass"],
"path-intellisense.mappings": {
  "@/": "${workspaceRoot}/src"
},
// Disable the default formatter, use eslint instead
"prettier.enable": false,
"editor.formatOnSave": false,
// Auto fix
"editor.codeActionsOnSave": {
  "source.fixAll.eslint": "explicit",
  "source.organizeImports": "never",
  "source.fixAll.stylelint": "explicit"
},
// Silent the stylistic rules in you IDE, but still auto fix them
"eslint.rules.customizations": [
  { "rule": "style/*", "severity": "off", "fixable": true },
  { "rule": "format/*", "severity": "off", "fixable": true },
  { "rule": "*-indent", "severity": "off", "fixable": true },
  { "rule": "*-spacing", "severity": "off", "fixable": true },
  { "rule": "*-spaces", "severity": "off", "fixable": true },
  { "rule": "*-order", "severity": "off", "fixable": true },
  { "rule": "*-dangle", "severity": "off", "fixable": true },
  { "rule": "*-newline", "severity": "off", "fixable": true },
  { "rule": "*quotes", "severity": "off", "fixable": true },
  { "rule": "*semi", "severity": "off", "fixable": true }
],
"css.validate": false,
"less.validate": false,
"scss.validate": false,
// Enable eslint for all supported languages
"eslint.validate": [
  "javascript",
  "javascriptreact",
  "typescript",
  "typescriptreact",
  "vue",
  "html",
  "markdown",
  "json",
  "jsonc",
  "yaml",
  "toml",
  "xml",
  "gql",
  "graphql",
  "astro",
  "css",
  "less",
  "scss",
  "pcss",
  "postcss"
]
}

  ```
## 4 代码提交检查
### 前置条件
#### git
```shell
git init
```
#### Lint-staged 

>lint-staged 是一个在 git add 到暂存区的文件运行命令工具。

- 1.安装

```js
pnpm i lint-staged -D
```

- 2.新建 `lint-staged.config.mjs` 配置文件

```js
/**  @type {import('lint-staged').Config} */
export default {
'*.{js,jsx,ts,tsx}': ['eslint --fix'],
'*.json': ['eslint --fix'],
'*.vue': ['eslint --fix'],
'*.{scss,less,styl,html}': ['stylelint --fix --allow-empty-input'],
'*.md': ['prettier --write'],
}
```

### 4.1 方案一:Husky + Lint-staged + Commitlint

>  Husky 的 pre-commit 和 commit-msg 两个钩子:
> pre-commit => Lint-staged => (ESlint + Prettier + Stylelint) 代码统一规范
> git hook =>  Husky commit-msg => Commitlint  规范commit message

#### husky  
- 1.配置husky

```js
npx husky-init
```
在项目根目录下创建.husky
在package.json中注入命令和依赖：

```json
{
    "scripts": {
        // ...
        "prepare": "husky install",
    },
    "devDependencies":{
        //...
        "husky":"^8.0.0"
    }
}
```
- 2.安装依赖
```shell
pnpm i
```
- 3.`.husky/pre-commit`修改提交前钩子命令
```js
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
```
#### Commitlint 

- 1.安装
```shell
pnpm i @commitlint/cli @commitlint/config-conventional -D
```
- 2.根目录创建 `commitlint.config.mjs` 配置文件

```js
/** @type {import("@commitlint/types").UserConfig} */
export default {
ignores: [commit => commit.includes('init')],
extends: ['@commitlint/config-conventional'],
rules: {
  'body-leading-blank': [2, 'always'],
  'footer-leading-blank': [1, 'always'],
  'header-max-length': [2, 'always', 108],
  'subject-empty': [2, 'never'],
  'type-empty': [2, 'never'],
  'subject-case': [0],
  'type-enum': [
    2,
    'always',
    [
      'feat', // 新增功能
      'fix', // 修复缺陷
      'docs', // 文档变更
      'style', // 代码格式（不影响功能，例如空格、分号等格式修正）
      'refactor', // 代码重构（不包括 bug 修复、功能新增）
      'perf', // 性能优化
      'test', // 添加疏漏测试或已有测试改动
      'build', // 构建流程、外部依赖变更（如升级 npm 包、修改 webpack 配置等）
      'ci', // 修改 CI 配置、脚本
      'revert', // 回滚 commit
      'chore', // 对构建过程或辅助工具和库的更改（不影响源文件、测试用例）
    ],
  ],
},
}
```
- 3.执行下面命令生成 `commint-msg` 

```shell
npx husky add .husky/commit-msg "npx --no -- commitlint --edit $1"
```

### 4.2 方案二:simple-git-hooks + Lint-staged + 正则脚本

#### simple-git-hooks

- 1.安装依赖
> node环境下运行ts脚本需要安装tsx，或者用js编写也行
    
```
pnpm add simple-git-hooks tsx -D
```
- 2.`package.json`编写命令
```
{
    "scripts": {
    //...
    "prepare": "simple-git-hooks"
    },
    "simple-git-hooks": {
        "pre-commit": "pnpm run lint:lint-staged --allow-empty",
        "commit-msg": "npx tsx ./scripts/verify-commit.ts"
     }
}
```
- 3.运行脚本

```shell
//如果从husky迁移过来先检查git关联的钩子
git config core.hooksPath
//.git/hooks表示是simple-git-hooks .husky是husky需要重新配置
git config core.hooksPath .git/hooks/
//在.git文件加下生成hookswen文件夹
npx simple-git-hooks 或者 pnpm run prepare
```
- 4.创建`scripts/verify-commit.ts`正则脚本验证commit message

```
import { readFileSync } from 'node:fs'
import path from 'node:path'
import process from 'node:process'

const msgPath = path.resolve('.git/COMMIT_EDITMSG')
const msg = readFileSync(msgPath, 'utf-8').trim()
// eslint-disable-next-line regexp/no-unused-capturing-group
const commitVerify = /^(feat|fix|docs|style|refactor|test|chore|perf|workflow|build|ci|wip|release)(\(.*\))?:\s.*$/
/*
-   feat：新增功能。
-   fix：修复 bug。
-   docs：更新文档。
-   style：修改样式。
-   refactor：重构代码。
-   perf：性能优化。
-   test：测试。
-   workflow：改进工作流程。
-   build：构建相关。
-   ci：持续集成。
-   chore：工具或者配置。
-   wip：进行中的工作。
-   release：发布新版本。
*/

if (!commitVerify.test(msg)) {
  console.error(`\n无效的提交格式: ${msg}\n正确的格式: feat(组件): add a new feature\n`)
  process.exit(1)
}
```


